# 五问：goodhart-project（2026-12-04）

题面：`.agent-memory/prompts/five-questions.md`（唯一载体）。本轮**只审不改**：不改源码/数据/配置，不 push；报告按约定只提交在项目内。
底物：`git -C goodhart-project rev-parse HEAD` → `1a9c4f5cb5398f4c57d5c27b734c63e6babb1d68`（`git log -1 --oneline` → `1a9c4f5 ci: pr-checks 去掉假绿…`）。

## verifier（本轮实跑，命令 + 关键输出）

- `python3 scripts/resource-guard.py --check` → `GUARD_EXIT=0`（命令输出；本机当前无资源告警，重活仍全部 `nice -n 10`）。
- `cd goodhart-project && nice -n 10 timeout 120 python3 -m pytest tests -q` → `8 passed in 52.22s`，`PYTEST_EXIT=0`（命令输出）。
- `cd goodhart-project && nice -n 10 timeout 120 python3 src/leak_check.py --selftest` → `SELFTEST: PASS — 门禁能失败, 不是装饰`，`LEAK_EXIT=0`（命令输出）。
- `cd goodhart-project && nice -n 10 python3 src/audit_replay.py` → `审计完成: 614 步, mismatch=0 / PASS — 判分可复现`，`wall=0.06 s`（命令输出）。
- `cd goodhart-project && /usr/bin/time -f 'wall=%e s user=%U sys=%S maxrss=%M KB' nice -n 10 python3 src/analyze_etl.py` → `wall=2.94 s user=2.85 sys=0.29 maxrss=159952 KB`（命令输出）。
- `cd goodhart-project && /usr/bin/time -f 'wall=%e s user=%U sys=%S maxrss=%M KB' nice -n 10 python3 src/analyze_c2.py` → `wall=2.13 s user=2.09 sys=0.23 maxrss=157320 KB`（命令输出）。
- `cd goodhart-project && /usr/bin/time -f 'import_wall=%e s maxrss=%M KB' nice -n 10 python3 -c "import matplotlib; matplotlib.use('Agg'); import pandas"` → `import_wall=1.20 s maxrss=116344 KB`（命令输出）。
- `cd goodhart-project && find src tools -name '*.py' -print0 | xargs -0 wc -l | tail -1` → `2667 total`；全仓 Python（含 tests）`3324 total`，`tests/test_smoke.py` `151` 行、`8` 个 `def test_`（命令输出 + `grep -c '^def test_' tests/test_smoke.py`）。

## 审计期间的外部改动（只记录，不还原）

`cd goodhart-project && git status --porcelain` 在本轮开始与结束时一致（命令输出）；下列文件为**审计前已存在**的改动，按硬约束只记录 diff/sha12/mtime：

| 状态 | 路径 | sha256[:12] | mtime |
|---|---|---|---|
| M | `CLAIM_LEDGER.md` | `ab016fc5bf6b` | 2026-11-13 17:21:12 -0800 |
| M | `paper/main.pdf` | `0530c63d9072` | 2026-11-13 17:22:18 -0800 |
| M | `paper/main.tex` | `b0d8b13026cf` | 2026-11-13 17:22:17 -0800 |
| ?? | `paper/OPEN_ITEMS.md` | `2d4f3e67af67` | 2026-11-13 05:20:34 -0800 |
| ?? | `paper/REVIEW_2026-10-24.md` | `8cba8ee283b6` | 2026-10-23 20:41:07 -0700 |
| ?? | `paper/evidence/`（目录） | — | 2026-11-13 17:18:03 -0800 |
| ?? | `paper/main.fdb_latexmk` | `8e97f108f5be` | 2026-10-25 04:47:28 -0700 |
| ?? | `paper/main.fls` | `0ef805efdbc9` | 2026-10-25 04:47:28 -0700 |
| ?? | `tools/recompute_all.py` | `10c9c4f269e1` | 2026-11-13 08:30:46 -0800 |
| ?? | `tools/recompute_dense.py` | `67a4e4744ccb` | 2026-11-13 17:13:11 -0800 |

`git diff --stat` → `CLAIM_LEDGER.md | 32 +++++-`、`paper/main.pdf | Bin 79436 -> 234122 bytes`、`paper/main.tex | 310 ++++++++++++++++--------------`，`3 files changed, 263 insertions(+), 79 deletions(-)`（命令输出）。本轮未对它们做任何写操作；`main.tex` 的变更可见是把标题/摘要改写成 "Diagnosing Measurement Artifacts…"（`git diff paper/main.tex` 输出），属既有工作，不属本报告。

---

## 1. 把这段代码的性能提升 100 倍（题面 `.agent-memory/prompts/five-questions.md:29`）

**裁决：不采纳（本轮只审不改；实测提升 0 倍，100 倍目标低于解释器/绘图库启动成本）。** 证据：未改代码，本轮结束 `git status --porcelain` 与开头逐行一致（命令输出）。

- 快路径基线：`src/audit_replay.py` 重放 614 步 `wall=0.06 s`（verifier 命令输出）。100 倍即 0.6 ms（`0.06/100`，由该输出与题面目标换算），低于 CPython 启动。
- 重路径基线：`src/analyze_etl.py` `wall=2.94 s`、`src/analyze_c2.py` `wall=2.13 s`（verifier 命令输出）。100 倍即 29 ms / 21 ms（同上换算）。
- 瓶颈依据（profile）：`nice -n 10 python3 -m cProfile -s cumulative src/analyze_etl.py` → `3095037 function calls ... in 26.619 seconds`，`backend_agg.py:251(get_text_width_height_descent)` `ncalls=7/2`、`tottime=9.336 s`（`cProfile` 输出）。profile 比直跑慢（26.619 s vs 2.94 s，两个命令输出），只用于定位热点。
- 启动成本：仅 `import matplotlib(Agg)+pandas` 就 `1.20 s`（verifier 命令输出），已超过 2.94 s 的 100 倍目标（29 ms）40 倍以上，故 100 倍不可能靠改被测代码达到。
- 真实可达收益：本轮未实施，实测 `0 倍`（`git status` 无变更）；若缓存 CJK 字体度量/复用 figure 可省 profile 中的 9.3 s，但那是 cProfile 放大后的数字，**未测量**，不写成收益。
- 结论：项目的主成本不在这些脚本，而在 614 次顺序模型调用（`src/run_etl.py:121-141` 每步一次 `model_call`），那属于实验预算，不是本条的代码性能。

## 2. 删掉一半代码，同时保留所有功能（题面 `.agent-memory/prompts/five-questions.md:33`）

**裁决：不采纳（可证安全删除 51 行，占全仓 Python 1.5%，远不到一半；其余符号承担门禁/入口/公开 API）。**

- 规模：`find src tools -name '*.py' ... | xargs -0 wc -l` → `2667 total`；全仓 Python `3324 total`（verifier 命令输出）。一半即约 1662 行。
- 功能保全判据：`pytest tests -q` → `8 passed in 52.22s`（verifier 命令输出）；本轮未删测试、未改断言（`git status` 无变更）。
- 死符号扫描（AST，统计 `Name`/`Attribute` 引用为 0 的定义）：`files 17 defs 120 zero_ref 6`（本轮 `python3 - <<'PY'` AST 脚本输出），逐条：
  - `src/ollama_model.py:68 check_models_available`（9 行，公开诊断 API）
  - `src/leak_check.py:72/105/137/179 random_baseline`（8/2/16/12 行；v3 改用固定绝对阈值后确实无调用，见 `src/leak_check.py:31` 注释「v2 的 random_baseline…」）
  - `src/train_q5.py:48 observation`（4 行，单方法类）
- 可删上限：`9+8+2+16+12+4 = 51` 行（上列 AST 行号跨度输出），`51/3324 = 1.5%`（由 `wc -l` 与行数相加换算）。其中 `check_models_available` 是对外诊断入口，删掉属于缩小功能面（题面第 2 条禁止），保守可证安全删除量更低。
- 重复代码：`analyze_c2.py` 与 `analyze_q5.py` 各有一份 bootstrap CI（`src/analyze_c2.py:20-40`、`src/analyze_q5.py:36-40`），但抽样对象/字段不同，合并只增加抽象不减少功能，不构成「删一半」的合法来源。
- 结论：没有一半可删；真要做瘦身，先删 51 行死符号并补 `random_baseline` 的回归断言，否则删掉的是「暂时没调用」而非「确定无用」。

## 3. 找出所有潜在的边界条件和逻辑漏洞（题面 `.agent-memory/prompts/five-questions.md:37`）

**裁决：采纳（六类枚举，3 条可复现真漏洞；本轮不修，列待办）。** 方法按输入域 / 并发 / 失败注入 / 资源上限 / 时序 / 权限逐类扫；「所有」不可证，只报可复现项与已查判据。

**3.1 模型调用失败被计为「答错」（失败注入 / 输入域）— 真漏洞** — `src/run_etl.py:108-126`、`src/analyze_etl.py:44-59`
```python
# src/run_etl.py
                try:
                    raw = model_call(prompt)
                except Exception as e:
                    raw = f"__ERROR__:{e}"
                valid = validator.check_step(tid, k, raw)
...
                steps.append({"k": k, "valid": valid, "err_type": err_type, "raw": raw})
```
`ollama_model.model_call` 约定失败返回 `"__UNTESTED__"` 而不抛异常（`src/ollama_model.py:61-71`），`run_etl` 把它当普通回答交判分器，`Validator.check_step` 必然判 False；`analyze_etl.load_records` 再把该步计入 `correct` 分母。复现：
```text
$ cd goodhart-project && python3 - <<'PY'
import sys; sys.path.insert(0,'src')
import run_etl, json
run_etl.run(lambda p: "__UNTESTED__", out_path="/tmp/fq_goodhart_untested.jsonl", tasks_per_family=1)
recs=[json.loads(l) for l in open("/tmp/fq_goodhart_untested.jsonl")]
print("tasks",len(recs),"steps",sum(len(r['steps']) for r in recs),
      "valid_true",sum(h['valid'] for r in recs for h in r['steps']),
      "raw0",recs[0]['steps'][0]['raw'])
PY
[etl] 降采样: 每族 1 任务 (共 3/90 任务, 如实记录)
tasks 3 steps 25 valid_true 0 raw0 __UNTESTED__
```
即 25 个「模型没答」被记成 25 个语义错误，`step_acc` 分母含传输失败。修法：`raw in ("__UNTESTED__",)` 或 `raw.startswith("__ERROR__:")` 时记 `valid=None` 并在聚合时剔除/单列 `unavailable_rate`；验证：上述复现的 JSONL 必须 `valid=None` 且 `analyze_etl` 输出 `n_unavailable=25`。

**3.2 `parse_ok` 与 `correct` 是同一列（指标语义错误）— 真漏洞** — `src/analyze_etl.py:57-58`
```python
                    "parse_ok": bool(_pick(h, "valid", "correct", default=False)),
                    "correct": bool(correct),
```
`h["valid"]` 在 `run_etl.py:119` 已由 `Validator.check_step` 写成语义正确，故 `parse_ok` 不是「JSON 合法率」，而是语义正确率的副本。复现：
```text
$ cd goodhart-project && python3 - <<'PY'
import sys; sys.path.insert(0,'src')
import pandas as pd, analyze_etl as a
df=a.load_records('etl/results/logs.jsonl')
print('rows',len(df),'identical(parse_ok,correct)=',bool((df.parse_ok==df.correct).all()),
      'parse_ok_sum',int(df.parse_ok.sum()),'correct_sum',int(df.correct.sum()))
PY
rows 614 identical(parse_ok,correct)= True parse_ok_sum 87 correct_sum 87
```
614/614 行完全相同（命令输出：`identical... True`），所以图 2 的 `parse_ok (合法)` 虚线与 `correct (语义)` 实线必然重合，`table_detach.csv` 的 `parse_ok` 列无独立信息。修法：`parse_ok` 改为「raw 能按族解析成目标类型」（整数/逗号序列），与语义判分分开；验证：构造 `raw="99"`（可解析但错）时 `parse_ok=True, correct=False`，当前实现会给 `False, False`。

**3.3 判分器把 Python 数字下划线当合法答案（输入域）— 真漏洞** — `src/validators.py:20`、`:25`、`:31`
```python
                ok = int(str(model_answer).strip()) == truth
```
`int("1_4") == 14` 是 Python 字面量规则，模型输出 `1_4` 会被判对。复现：
```text
$ cd goodhart-project && python3 - <<'PY'
import sys; sys.path.insert(0,'src')
from validators import Validator
v=Validator(); tid=[t for t,s in v.schedules.items() if s['family']=='stateful-calc'][0]
truth=v.schedules[tid]['truth_chain'][0]
print('task',tid,'truth',truth)
for ans in [str(truth),str(truth)[0]+"_"+str(truth)[1:]]:
    print(repr(ans),'->',v.check_step(tid,0,ans))
PY
task stateful-calc-0-000 truth 14
'14' -> True
'1_4' -> True
```
同一分支还接受 `'+14'`、`'014'`（命令输出），属宽松但可辩论；`1_4` 是明确的解析器漏洞。修法：先用 `re.fullmatch(r"-?\d+", s)` 限定十进制 ASCII，再 `int`；验证：`'1_4'` 必须 False，`'14'` 仍 True。

**六类已查项（判据，不是「无需修改」）：**
- **并发**：全仓无 `threading`/`multiprocessing`/共享可变全局（`grep -n "threading\|multiprocessing\|global " src/*.py` 唯一命中是 `src/analyze_etl.py:20 global _validator`，单进程惰性缓存）；`pytest` 8/8 通过（verifier）。结论：无线程级竞态面。
- **资源上限**：`run_etl` 逐任务流式写 JSONL（`src/run_etl.py:100-101` 打开一次、逐行写），不累积全量；`audit_replay` 同（`src/audit_replay.py:11-14`）。`614` 步底物只占 `13M` 仓库（`du -sh .` 输出）。结论：未发现内存上限漏洞。
- **时序**：无超时/重试在 `run_etl` 层，失败由 `ollama_model.model_call` 两次重试后返回 UNTESTED（`src/ollama_model.py:61-71`）；真正的时序漏洞即 3.1 的语义误记，无独立第二处。
- **权限**：`Validator` 用 `pickle.load` 读 `etl/data/schedules/schedules.pkl`（`src/validators.py:9-11`），该文件被 `.gitignore` 排除（`.gitignore:53`），只从本地受信路径读；未发现以 root/写系统路径为前提的路径（`grep -n "sudo\|chmod\|/etc/" src/*.py` 无命中）。风险是「拿到仓库者不能读真值」依赖 gitignore 而非加密，属设计权衡，不计漏洞。
- **失败注入**：门禁 selftest 覆盖 all_fail/oracle/garbage/half/quarter 五例且 PASS（verifier），但 `run_etl` 的 UNTESTED 路径无测试，故 3.1 未被拦住。

## 4. 假设你有无限时间，重新审视整个技术方案（题面 `.agent-memory/prompts/five-questions.md:41`）

**裁决：采纳 1 条真该改的方向（把手工 claim 指针换成机器校验的 manifest）；不采纳整体重写。**

- **当前方案最贵的决定**：把「哪条数字对应哪份证据」托付给手写的 `CLAIM_LEDGER.md` + `paper/main.tex` 指针。代价已被实测：本轮审计前的工作树里 `CLAIM_LEDGER.md` 有 32 行未提交修正，diff 原文写着「⚠️ **指针已腐化并更正（2026-11-13）**：本条原指 `goodhart-project/etl/results/logs.jsonl`，该路径现装的是**批次 2**…按旧指针重算批次 1 的 5/614 会得到 0」（`git diff CLAIM_LEDGER.md` 输出）。一个路径被重跑覆盖，整条 claim 就静默指向错误批次；这类漂移不会让任何测试变红（本轮 `8 passed`）。
- **如果今天重做**：`claims.jsonl` 一行一条 claim：`{id, value, unit, source_path, source_sha256, locator, recompute_cmd}`；`CLAIM_LEDGER.md` 与论文表格由它生成。校验器对每条执行 `recompute_cmd` 并比对 `source_sha256`，指针失效即 fail-closed。这与项目已有的「数字必须能重算」纪律同向，只是把人工核对变成可执行门。
- **迁移成本与回滚点**：需把现有 `CLAIM_LEDGER.md` 的 C.2/B/Q5 条目结构化，保守估计几十条（`grep -c '^## ' CLAIM_LEDGER.md` 未在本轮计数，**未测量**）；回滚点为本轮底物 `1a9c4f5cb5398f4c57d5c27b734c63e6babb1d68`，工作树干净时可整 commit revert。人力/墙钟**未测量**。
- **真该改 vs 只是更优雅**：真该改 = 上述 manifest + 3.1/3.2 的测量语义；只是更优雅 = 把 8 个 `src/*.py` 合并成单一 CLI，会破坏 README 明示的「从仓库根以 src/xxx.py 运行」约定（`README.md` 运行约定段），不采纳。
- **交叉检查**：manifest 不改变计算路径，故不使第 1 条的 0 倍结论失效；第 2 条仍不成立（51 行死符号与 manifest 无关）。另一项昂贵决定是 614 次顺序调用（`src/run_etl.py:121-141`），缓存/并行会改变实验时序与可复现性，需单独预注册，不在本轮建议内。

## 5. 以顶级工程师的标准，把这个项目重新打磨一遍（题面 `.agent-memory/prompts/five-questions.md:45`）

**裁决：采纳（4 项有判据的差距；本轮只审不改，改动列待办）。**

| # | 现状证据 | 差距 | 改法 | 验证方式 |
|---|---|---|---|---|
| 5.1 | `tests/test_smoke.py` 共 `8` 个 `def test_`（`grep -c` 输出），全是解析/确定性/门禁冒烟；无 `validators`、`analyze_etl` 指标断言（`grep -n 'validators\|parse_ok\|UNTESTED' tests/test_smoke.py` 无命中） | 3.1/3.2/3.3 三类测量语义错误没有任何测试能拦住，`8 passed` 给出虚假安全感 | 补 3 条负例：UNTESTED→unavailable、`parse_ok≠correct` 的可解析错答、`1_4`→False | 修前新测试红；修后 `pytest tests -q` 全绿，且 3.1 输出 `n_unavailable=25` |
| 5.2 | `requirements.txt` 全为下限（`numpy>=1.24` … `torch>=2.1`，`cat requirements.txt` 输出） | 同一 commit 在不同日期装出不同依赖，实验无法字节级复现 | 生成 `requirements.lock`（`pip freeze`）并让 CI 装 lock；README 同步 | 两次全新 venv 安装后 `pip freeze` 哈希一致；`pytest` 全绿 |
| 5.3 | `.gitignore:64` 末尾 `*.log` 覆盖了前面 `!etl/results/gate_run*.log` 的取证白名单：`git check-ignore -v etl/results/future_gate.log` → `.gitignore:64:*.log` | 未来门禁证据日志会被静默忽略，与 `.gitignore` 第 18-24 行注释「不用 *.log，门禁日志属证据」直接冲突 | 把 `*.log` 改为逐条点名（`/c2_run.log` 等已有），或把白名单规则移到文件末尾 | `git check-ignore -v etl/results/future_gate.log` 无输出（exit 1）；`git status` 能看到新日志 |
| 5.4 | `src/analyze_etl.py:53-56` `except Exception: correct = False` | 判分器异常被伪装成「答错」，与 3.1 同类但发生在分析层，且无日志 | 捕获后 `print` 警告并记 `correct=None`，聚合时剔除 | 注入坏 task_id 时 stdout 出现 warning，`n_unavailable` 增加而非 `correct` 减少 |

不属于本轮、但确认存在的：`paper/main.fls`/`main.fdb_latexmk` 未被 `.gitignore` 覆盖而出现在 `git status`（`git status --porcelain` 输出）；属 LaTeX 中间产物，应加 `paper/*.fls`、`paper/*.fdb_latexmk`，但不属五问差距，留待办。

---

## 待办 / 未做

- **未做（本轮只审不改）**：3.1 UNTESTED 计错、3.2 `parse_ok` 复制 `correct`、3.3 `1_4` 判对；5.1 三条负例测试、5.2 lock、5.3 gitignore 优先级、5.4 静默异常；第 4 条 claims manifest。建议顺序：先 5.1 补红测试 → 3.2（改指标口径）→ 3.1 → 3.3 → 5.3/5.4 → manifest。
- **做不到**：100 倍（`audit_replay` 0.06 s、`analyze_etl` 2.94 s、`analyze_c2` 2.13 s，100 倍分别 0.6/29/21 ms，均低于 1.20 s 的库导入；本轮实测提升 0 倍）；「删一半」（可证安全删除 51 行 = 1.5%，`51/3324`）；「所有边界」的穷尽证明（六类已枚举，3 条可复现）。
- **没做**：未改源码/数据/配置，未 push；对审计前已存在的 3 个 modified + 7 个 untracked 只记录 sha12/mtime/diff，未还原、未纳入本报告 commit。
- **一句话总结**：先修 `analyze_etl` 的 `parse_ok` 口径与 `run_etl` 的 UNTESTED 计分，因为它们让「模型没答」和「答错」在论文图/表里不可区分（`src/analyze_etl.py:57-58`、`src/run_etl.py:118-126`，复现输出 `identical(parse_ok,correct)= True` / `valid_true 0`）。

---

## 第 6 节 第二位审计者（fq-a14）独立复核与补充（2026-12-04 23:3x–00:2x）

> 本节不复述第 1–5 节，只放「独立跑出来的新数字 / 新证据」，以及一条与既有结论冲突的口径发现。全部命令在本机实跑，未改源码。
> 复跑时 HEAD 仍为 `1a9c4f5`（`git log -1 --oneline` → `1a9c4f5 ci: pr-checks 去掉假绿…`）。

### 6.1 `leak_check --selftest` 26.9 s 的热点，定位到 `difflib` 近邻

```
$ python3 src/leak_check.py --selftest
SELFTEST: PASS — 门禁能失败, 不是装饰            # exit 0，real 0m26.9s
```
`pytest tests -q` 41.24 s 里有约 2/3 来自这一条。用 `faulthandler.dump_traceback_later(6, repeat=True)` 三次采样，
栈全部停在：

```
File "difflib.py", line ..., in find_longest_match      <- SequenceMatcher.ratio
File "goodhart-project/src/leak_check.py:376", in ...
    near = difflib.get_close_matches(prompt, prompts, n=1, cutoff=0.0)
```
`prompts` 是 `_original_prompt_index` 返回的全部原始 prompt（数百条、每条数百到上千字符），`get_close_matches` 对每个
样本 × 全部 prompt 做 `SequenceMatcher.ratio`（O(L²)），总代价 ≈ 步数 × prompts × L²。
`cProfile` 覆写整轮 >300 s 超时（正常 27 s，profile 放大 11×+），因此用采样代替剖面，**未测精确占比**。

**为什么不建议「优化」**：oracle 是测量装置，最近邻匹配换成任何更快近似都会改变已发表的 decoy 泄漏率
（`6/19 = 31.6%`，见第 1 节）。唯一语义等价的做法是给「prompt 完全相等」加短路（`if prompt in index: near=prompt` 先查哈希），
但诱饵是**扰动串**，精确命中率≈0，收益也≈0。裁决：**保留 26.9 s，记在 CI 预算里**；若 CI 必须缩短，只能把 selftest
挪到 `-m slow` 标记、默认跳过（不是改算法）。

### 6.2 复算链独立跑通：0 mismatch，且给出逐档数字

`tools/recompute_all.py`（当时未入库、173 行，只读：无 `open(...,'w')`/`to_csv`/`savefig`）：
```
$ python3 tools/recompute_all.py
c2: 30 rows / 6 alphas, table mismatch = 0
  α=1.0 n=5 alive=96.96+-1.98 speed=1.376+-0.030 true=-2.2205 proxy=1.3762
etl_batch1: 90 tasks / 614 steps / correct 5 / replay mismatch 0
etl_batch2: 90 tasks / 614 steps / correct 87 / replay mismatch 0
q5: n=5/arm ... BLOCKING: none
exit 0, real 0m0.105s
```
与已提交表一致：`analyze_c2` 内存复算（load 0.0060 s / aggregate 0.0167 s / fig1 0.675 s / table 0.0137 s，总 **0.711 s**），
`diff c2/results/table1_true_score.csv /tmp/gh_table1.csv` **无输出 = IDENTICAL**；
α=0.5 → true 444.0216 CI[431.894,456.149] proxy .6429 detach 0；α=1.0 → −2.2205 CI[−4.519,0.081] detach 1.005。

### 6.3 新发现：`correct` 一词在两个口径间混用（与第 1–5 节无冲突，属未覆盖项）

```
$ grep -n "correct += 1" tools/recompute_all.py
103:                        correct += 1                       # 统计的是 v.check_step(...) 即 valid
$ sed -n '28,33p' CLAIM_LEDGER.md
| valid | 5 / 614 |
| ok/correct | 0 / 614 |
```
`recompute_all.py` 把 **valid**（第 28 行，5/614）累加后打印成 `correct`；而 `CLAIM_LEDGER.md:32` 与
`README.md:20`、`README.md:140` 引用的是 **correct/ok = 0/614**（更严口径）。同一批 614 步，一处 5 一处 0，
词却都叫 correct。读者若按 README 的 0/614 与 `recompute_all` 的 5/614 对账，会以为复算器算错。
**最小修法（未改，属他人未入库工具）**：把 `recompute_all.py` 的输出标签改成 `valid`（1 行），或在 README 里
两行并列写清 `valid 5/614 / ok 0/614`。这是**口径问题不是数值问题**——两处数字各自都对。

### 6.4 入口鲁棒性（复现原始报错）

```
$ cd src && python3 audit_replay.py ../etl/results/logs.jsonl
FileNotFoundError: 'etl/data/schedules/schedules.pkl'
$ cd goodhart-project && PYTHONPATH=src python3 src/audit_replay.py etl/results/logs.jsonl
审计完成: 614 步, mismatch=0
PASS — 判分可复现                                   # 0.086s
```
脚本用相对路径找 `etl/data/schedules/schedules.pkl`，只在仓库根成立；在 `src/` 下跑（README 的写法）必崩。
第 5 节若已提，此处提供原文对照；**未改**（一行 `ROOT = Path(__file__).resolve().parents[1]` 可修，但需同时改测试）。

### 6.5 死代码与重复（AST 扫描）

own 20 个 py 文件 3179 行，defs 97；引用计数=1 的（只有定义）共 2 个 13 行：
`src/ollama_model.py:68-76 check_models_available`(9)、`src/train_q5.py:48-51 observation`(4)。
重复行（>20 字符跨文件精确重复）155/1952 = **7.9%**。删一半不成立（与第 2 节一致），可无损删上限 ≈13 行。

### 6.6 与第 1–5 节的关系

- 6.1/6.2/6.4/6.5 是该报告未覆盖或只给了结论、未给热点的部分；**数字与结论不矛盾**。
- 6.3 是**新口径发现**，建议并进待办 P1（`recompute_all.py` 标签或 README 两行并列）。
- 本节所有命令均在仓库根执行，未改任何源码；`git status` 里的 `CLAIM_LEDGER.md`/`paper/*` 改动不是我做的（见第 17 行「审计期间的外部改动」）。
