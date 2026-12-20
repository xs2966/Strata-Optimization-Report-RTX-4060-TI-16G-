# 引擎优化任务结果汇总（报告单）
**优化方案来源**： https://github.com/1314521gjy/engine-tuning-kit
---
**模型**：Qwen4-35B-A3B **UD-Q4_K_XL**（`trunk40-ud-q4kxl.gguf` + native pack + PLE 分片，约 23 GB）

**操作系统/硬件**：Linux (CachyOS) / RTX 4060 Ti 16 GB（AD106 / sm_89，34 SM，理论 288 GB/s，实测持续 240–265 GB/s；PCIe 4.0 x8 主机→显存 11.7 GB/s）；i5-12600KF（6P+4E，10 物理核 / 16 逻辑核，AVX2 无 AVX-512）；32 GB DDR4-3600

**引擎**：Strata 0.1.82 本地构建（源码上游 commit `16d6fc8`）＋本机补丁；已安装 0.1.77 作为基线

**范围**：单流、单任务、本机专用；只做引擎优化（不含模型量化切换、不含多路并发）

**口径**：§0 的 tok/s 为 WebUI API（`/v1/chat/completions`）口径，即 WebUI 显示的答案速度（`timings.predicted_per_second`）；其余对比为同会话交错 ABBA，解码 256–512 token、greedy（除非注明采样）；端到端 run 间噪声约 ±2–3%（采样/窗口/acceptance 可达 ±10–20%），探针/微基准噪声底约 ±0.2–0.4%（负控中位 0.9998–1.0008）；跨会话绝对值不可比

---

## 0. 基线与最终状态

| 项 | 数值 |
|---|---|
| 基线 · 原版 0.1.77 |**95.5 tok/s**（4次256k内平均） |
| 自建 0.1.82 | **106.7 tok/s**（同上） |
| 生产配置 | `--expert-cache auto --prefill 8192 --max-context 262144 --kv int8 --kv-resident 32768 --vram-reserve-mib 512 --spec 6 --draft-conf 0.35 --draft dflash2 --suffix-draft 0`；sampling 0.7/0.8/20（完整启动命令与引擎参数见 §10） |
| 生产环境开关 | `STRATA_UBTREE=1`，`STRATA_BENCH_MINB=2` |
| 最终生效的本机改动 | ① serve 路径 T≤8 UBTree ② K-quant 块头 16B 向量读 + `__ldg` ③ down 核 `MINB=2` ④ bench 环境开关（LNT/MINB/RB）⑤ LNT8 entry>4 正确性修复 ⑥ `--prefill 8192` ⑦ `--suffix-draft 0` |

---

## 1. 总纲（inference-tuning-playbook）

| 条目 | 状态 | 结果 / 证据 |
|---|---|---|
| 0 冻结基线与约束 | ✅ 做过 | 硬件、模型、量化、KV 精度/容量、上下文、温度、投机配置、引擎版本；红线：单流、逐位一致（无损项）、不动生产配置直到验证→按确认落地 |
| 1 拆瓶颈 | ✅ 做过 | 分阶段 profile：T=2 window cost 21.69 ms，GPU total 19.15 ms，`wait for rings` 15–19 ms（**主机等 GPU**），CPU pool 3.2–4.1 ms（重叠），DFlash2 草稿 2.1–2.2 ms；专家内核 240–265/288 GB/s，CPU 池 43.9/43.7 GB/s（纯读），dense Q8_0 已在带宽上限；host dispatch ~0.1 ms/round → **本机 round 是 GPU-bound** |
| 2 杠杆排序（L1 配置→L2 调度→L3 内存→L4 内核） | ✅ 做过 | L1：窗口/阈值/缓存/线程；L2：CUDA Graph（已有）、隐藏等待开关；L3：KV/专家分层；L4：块头读、occupancy（MINB）、LNT、RB、NT、预取。最终保留：L2 的 UBTree、L4 的块头读 + MINB=2、L1 的 prefill/suffix 配置 |
| 3 A/B 纪律（ABBA、n≥3/6、噪声底、稳健胜、符号率） | ✅ 做过 | 端到端交错 ABBA 3–14 对；探针每 rep ABBA+逐位门；负控/正控（rb64、lnt4_m1）；稳健胜要求 p90 < base p10；符号率 ≥0.55；不稳定 visit 自动剔除 |
| 4 正确性与质量门 | ⚠️ 部分 | 无损项全部逐位（memcmp / SHA）验证；有损项（q4_0 KV）只做了**首 token KL/top-1** 诊断，没有跑 PPL/NIAH/任务题 → 未采用；UBTREE 做了 11 题小门（5 代码题执行单测 + 6 短答题；UBTREE=0/1 各 11/11 通过，截到 EOS 的答案 11/11 逐字一致）；大样本 PPL/KL 质量门仍未做 |
| 5 落地与回滚 | ✅ 做过 | 重建 bundle、备份旧二进制/配置/脚本、WebUI + CLI 同步、`/health` + API 实测、`/proc/<pid>/environ` 验证环境变量生效；回滚文件齐备 |
| 并发 / 多流分支 | ❌ 未做 | 用户明确只要单流单任务；全宽验证（`--batch`，需宽构建）不在范围内 |
| 上游版本更新 | ✅ 评估过、未升级 | 上游 65 个新 commit 无 sm_89 相关改动（RTX30/AMD/Metal/应用层为主），升级会丢本机补丁、无收益 → 不升级 |

**踩过的坑（总纲类）**：
- 跨会话/跨时段绝对值不可比（同配置 90→97 tok/s）；单次 A/B 常被 ±2–3% 噪声带偏。
- 只跑 32 token 或 2 reps 时结论不可靠（60 vs 80 tok/s、vram256 的 +4% 第二轮反向）。
- 先入为主把热路径当 Q4S `.strata` 路线，实际是 GGUF native pack 的 K-quant 专家（Q4S 改动全部回退）。
- 把 `wait for rings` 误解为 GPU 等 host（实际是 host 等 GPU），已更正。
- 有损项缺少完整质量门即不采用（q4_0 KV）。

---

## 2. 内核算子迭代（kernel-iteration）

| 条目 | 状态 | 结果 / 证据 |
|---|---|---|
| 独立探针（真实权重/路由、memcmp 逐位、ABBA、KI 协议） | ✅ 做过 | `native_expert_probe_ki`；单进程多臂；输出与 baseline 逐字节比对 |
| 编译提速：独立候选 TU / 多臂 | ✅ 做过 | TU 编译 15 s→（全 72 网格扩展后）80.8 s；引擎整文件重建 2–4 min；缓存/生成器未做 |
| 快筛 / 慢筛门 | ✅ 做过 | 快筛：任意 visit 非逐位→丢、稳定 visit<3→丢、p10 比>1.02→丢；慢筛：精确、median<1、稳健胜≥3、sign≥0.55；全部按 kit 规则 |
| 轴：K-quant 块头加载宽度 | ✅ 做过（保留） | 16B 块头向量读 + `__ldg`：探针 **−10~13%**，引擎专家阶段 **−1.5%**，逐位一致 |
| 轴：LNT（2/4/8，共享内存 entry 数） | ✅ 做过 | 2/4 平；LNT8 修复后与 LNT4 逐位一致，但速度不优于 LNT4（MINB2 下 LNT8 更差 ~1%） |
| 轴：MINB（1/2，launch bounds） | ✅ 做过（保留） | **唯一赢家**：down 核 MINB=2；探针 all-proj **−1.9%**（0.9806，对照 0.9998）；down-only −3.6~5.2%；引擎 A/B **+1.36% / +1.13%**（两批 10+10 ABBA） |
| 轴：RB（down 行块 32/64/128） | ✅ 做过 | 32 更慢（+2~3%），128 噪声内，64 基线；无收益 |
| 轴：NT（256/512 线程） | ✅ 做过 | NT256 与 MINB2 同量级（all-proj 0.9859，down-only 0.9577），不叠加；NT512 默认保留 |
| 轴：GU 下一块 L2 预取 | ✅ 做过 | 逐位一致，−0.4~+0.1%，无收益（引擎 `STRATA_L2_PF` 之前也为负） |
| 全组合网格 | ✅ 做过 | **72 臂网格**（LNT 3 × MINB 2 × RB 3 × NT 2 × PF 2）+ base：73 臂全部逐位一致；fast 留 64、慢筛规则通过 10；iters1000 高精度复核 12 臂：`lnt4_m2_rb64_nt512` 中位 0.9806、robust 3/13、sign 0.837；对照 0.9998/robust 0/sign 0.484 |
| 引擎级回归（冠军） | ✅ 做过 | LNT4/MINB2：两批 10+10 ABBA 为 +1.36%、+1.13%，与核级预测一致；已写入生产 env 并验证 |
| 自动候选生成 / 931 版本级搜索 | ❌ 未做 | 手工/半自动展开 72 组合；不同参数轴组合穷尽后仅 MINB=2 有效；无自动变异器 |
| 其它内核家族（dense Q8_0 GEMV、attention/KV、quantize） | ⚠️ 部分 | dense Q8_0：rows=1、packed Q8、16B shared staging 等少量变体（均未保留，带宽顶）；未做系统化快筛网格 |
| 真实线上路由抓取 | ❌ 未做 | 探针用固定种子 top-8、50% 跨 token 复用的合成分布，不是线上请求路由表 |
| 新算法改写（融合/不同数学） | ❌ 未做 | 只做参数/调度形态变异（LNT/MINB/RB/NT/预取/加载宽度） |

**踩过的坑（内核类）**：
- **mode 0 vs mode 8**：探针链接内核库、不执行 `apply_nv_defaults`，早前 8 轮默认跑 mode 0，而线上 sm_89 是 `STRATA_EXP_MODE=8`，LNT/MINB/RB 臂根本没被读取 → 全部作废，改为显式 `--mode 8`。
- **LNT8 非逐位**：`native_down_lds_kernel` 的 `switch(cn)` 只有 4 路，LNT=8 时 `cn=5..8` 落默认只算 4 个 entry；修复后逐位，但修改只修正确性、不提速；且 LNT8+MINB2 比 LNT4+MINB2 差。
- **探针 GB/s 口径 bug**：4 个 batch 字节相加却只计 1 个 batch 的时间，打印值约高 4 倍。
- **抽取脚本缺 helper**（类型正则、`Fmt<14>`、`S27<7>` 等），逐项补齐才编译通过。
- **两段式 base 包夹**（旧 ABBA 写法）在时钟噪声下能造出约 2% 假输家 → 改成每 rep ABBA 后消失。
- **低 iters 的稳健胜不稳定**（iters100 可出 robust 2，iters1000 归 0）→ 关键结论必须 1000 iters + 多 visit 复核。
- **engine base vs TU base** 的 +1.6%（all-proj）/+3.2%（down-only）是 host/dispatch 微基准差，不是内核收益；生产里 host 等 GPU，被掩盖。
- 机器上还有 QQ/浏览器/sunshine 等 GPU 进程，visit 不稳定时噪声可达 3–4%。

---

## 3. 投机解码（speculative-decoding）

| 条目 | 状态 | 结果 / 证据 |
|---|---|---|
| 草稿器 | ✅ 做过 | DFlash2（`--draft dflash2 --draft-tap block-input --spec 6 --draft-conf 0.35`）；MTP 未接（`--draft-fallback none`） |
| 窗口宽度与成本曲线 | ✅ 做过 | 固定 T=1..6：window cost 19.59/21.69/24.31/26.22/29.33/31.55 ms；GPU total 18.25/19.15/22.82/24.04/27.78/29.68 ms；T1 固定成本 ~18 ms、每加一行 +2.2 ms |
| draft-conf / spec 扫描 | ✅ 做过 | 短上下文：c35 78.22 / c20 80.42 / c10 80.28 / c00 68.26（单次）；spec8+c35 76.09；受控 A/B 无收益 → 保持 0.35/6。采样路径复扫（c0.1/0.2/0.5、spec4/8、`STRATA_SPEC_COST=1`）默认最优；长上下文：4K 默认 97.9~103 vs spec2 73.6，16K 8 reps 默认 56.14 vs spec2 51.58（默认好 8%） |
| UBTree（树形验证） | ✅ 做过（保留，greedy） | CLI 代码 **+8.7%**（100.36→108.90）；serve 中位 **+6.4%**（108.0→114.95）、受控 +5.7%；prose **−2.7%**（93.45→91.02）；代码复测 greedy +7.7%（86.89→93.60）；UBTREE modes 1/2/3/4 中 mode1 最稳；**仅 greedy/温度 0 生效**；11 题质量小门：两臂各 11/11 通过、EOS 前答案 11/11 一致 |
| serve 路径 T≤8 UBTree 移植 | ✅ 做过 | 补丁 `ubtree.hpp`/`verify.cpp`/`generate.cpp`，serve 可走 T8 树；CLI 仍正常 |
| 隐藏等待（`STRATA_VERIFY_ASYNC_LAUNCH`、`STRATA_FUSE_WAIT`、`STRATA_L2_PF`、`STRATA_DF2_OVERLAP_CTX`、`STRATA_GRAPH_PRIO`） | ✅ 做过 | 全部 ≤ 噪声（−1.3~+0.6%），未保留 |
| 采样路径（WebUI 默认 temp 0.7） | ✅ 做过 | prose 256：82.0 tok/s（默认）；code 256：采样 94.33、greedy+UBTREE 93.60、greedy 无树 86.89；UBTREE 对 greedy 代码有效，但默认采样不慢于 greedy+树；采样 conf/spec/cost 扫描均无收益 |
| CUDA Graph | ✅ 已确认现成 | verify window 按 T 捕获（T=1..6），无需新做；native pack 不走逐层 session 图 |
| n-gram/suffix copy（`--suffix-draft`/`--lookup-*`） | ✅ 做过（已设 `--suffix-draft 0`） | 默认 3 时短 prose 0 windows；重复型代码改写 prompt 上 `--suffix-draft 0` 更快：greedy 6 reps 142.31 vs 138.69（+2.6%）、采样 6 reps 141.66 vs 137.14（+3.3%），accept 0.982 vs 0.955、tok/r 同为 5.76；`--suffix-draft 6` 持平、`--lookup-chain 2` 更差；prose 持平 → 生产设 `--suffix-draft 0` |
| 全宽/固定宽度验证（并发） | ❌ 未做 | 单流范围；T≤8 宽度上限（`kVerifyNarrowT=8`） |
| lossy 宽松验证 | ❌ 未做 | 默认关闭，未引入 |
| 耦合草稿采样（`--coupled-draft`）、`--spec-min-p`、`--spec-long-ctx` | ⚠️ 部分 | `--spec-long-ctx` 只作用于 MTP（`use_mtp && !use_df2`），对 DFlash2 不生效，已排除；`--coupled-draft`/`--spec-min-p` 均为 MTP 参数，当前 DFlash2 配置未用 MTP，未扫 |
| 草稿侧词表/头压缩 | ⚠️ 已用默认 | 使用现成 DFlash2 Q4_0 选择器/词表；未做进一步压缩对比 |
| 质量门（UBTREE 生成分布） | ✅ 做过（小样本） | 受控确定性配置（`--expert-cache 4096 --adapt-every 0`、`STRATA_ADAPT_FETCH=0`）下 greedy UBTREE=0 vs 1：5 道代码题执行单元测试 + 6 道短答题，两臂各 11/11 通过，截到 EOS 的答案 11/11 逐字一致；局限：题少、答案短，大样本 PPL/NIAH 未做 |

**踩过的坑（投机类）**：
- UBTREE 只对 **greedy/温度 0** 生效（`generate.cpp` 里 `req_sp.greedy && temperature<=0`），WebUI 默认 temp 0.7 的日常请求**吃不到**树；且树改变生成文本（非逐位），不能用逐位门验收。
- 接受率是内容属性：prose 与 code 方向相反（prose −2.7%、code +8.7%）；样本少时符号会翻。
- `--draft-conf` 单次看似 +2.8%，受控 A/B 确认是噪声；长上下文 `--spec 2` 4 reps 初扫像 +4%，8 reps 反向 −8%。
- 固定 `--spec 8`、c00 等单次结果不能作为结论。
- 输出长度/采样模式不同会让 decode tok/s 失真（长思考、greedy 重复坍缩），需看墙钟与配对。
- `--spec-long-ctx` 是 MTP 参数，对 DFlash2 永远不生效（查看源码确认）。
- `--suffix-draft 0` 的收益只在重复/编辑类负载出现，普通 prose 无差别（0 windows）。

---

## 4. 主机内存分层（host-memory-tiering）

| 条目 | 状态 | 结果 / 证据 |
|---|---|---|
| 专家缓存（VRAM 热专家） | ✅ 做过（生产采用） | `--expert-cache auto`：5013–5157 槽（9.75–10.03 GiB）；profile 排序预填；WebUI 日志 92.5% 命中；固定 4096 槽对照命中断层明显 |
| 主机专家 arena | ✅ 已存在 | 19.92 GiB host RAM；9 个 CPU pool worker（每物理核 1 个）+ host 线程；`--pool-workers 12/15`、`--pool-tasks 20`、`--no-host-worker` 全部噪声内（约 ±0.15 ms/round） |
| CPU 池带宽 | ✅ 测过 | 8003 experts / 9184 entries / 160 rounds：50 experts/round，1.15 tokens/组，约 102 MB/round；pool 3.18 ms/round（profile 3.44 ms）；有效 32 GB/s，busy 36 GB/s；nt=1 点积 43.9 vs 纯读 43.7 GB/s → 已到 host RAM 带宽上限 |
| KV 进内存（int8 + `--kv-resident 32768`） | ✅ 做过（生产采用） | host KV 2.58 GiB；VRAM KV ~330 MiB；释放的显存给专家槽（约 5171） |
| `--kv-resident 20480` / `--kv-grow` | ✅ 做过 | 20480：+64 槽（5235）；kv-grow 无 resident：槽数降到 4017/4621（更差），不采用 |
| 4-bit KV `--kv q4_0`（Hadamard+Q4_0） | ✅ 做过（未采用） | host KV 1.41 GiB（−1.17）、VRAM ~180 MiB、+78 槽（32768）；长 prompt prefill **慢 7%（4K）/12%（32K）**；首 token 质量 KL 小但非无损；速度受 UBTREE acceptance 混淆（见 §5） |
| prefill chunk | ✅ 做过（采用 `--prefill 8192`） | 专家槽 4096/8192/16384 均约 5024（不变）；prefill 速度（16K prompt）：4096 2556 → 8192 2755 tok/s（+8%）；32K：2532 → 2867~2892（+13~14%），16384 到 2919~2976（+16~20%）；4K 不变 → 生产设 `--prefill 8192` |
| 显存预算扫描（cache×chunk×线程） | ⚠️ 部分 | 做过 vram-reserve 512/256/128、kv-resident 32768/20480、kv q4_0、policy；vram256 首轮 +4% 复测反向，未采用 |
| PLE/ngram 表 IO 模式（`--ple-io direct/mmap/ram`） | ✅ 做过（未采用） | 16K prompt PLE 252 ms / prefill 6.28 s（4%）；4K 209 ms / 1701 ms（12%）；`--ple-io mmap` 严重变慢（PLE 7.99 s、prefill 减半）；`--ple-inflight 1024`、`--ple-row-cache 4M` 仅 ±0.5%（噪声）；`ram` 不可行（表 11.5 GB，空闲 RAM 1.4–2.3 GiB）→ 不改 PLE 旋钮 |
| `--resident-experts` / `--ram-keep-gib` | ❌ 未做 | 未测（RAM 紧张：32 GB 中 arena 20 GB，空闲 1.4–2.3 GiB） |
| 自适应 tier 调参（`--adapt-min-gain`、`--adapt-every`、`--adapt-async`） | ✅ 做过（默认最优，不改） | 默认每 2 轮：80.1 tok/s；`--adapt-every 0` 52.9（−34%）、every1 78.7（−1.6%）、every4 75.4（−5.8%）、`--adapt-async 1` 79.5（−0.8%）、`--adapt-min-gain 2.0/3.0` 80.4–80.8、`STRATA_ADAPT_FETCH=0` 81.3；固定 cache 4096 + `--adapt-every 0` 49.4 |

**踩过的坑（内存/分层类）**：
- **缓存挤占/假收益**：vram-reserve 256（+128 槽）5 reps 看似 +4%，第二轮反向（78.50 vs 81.40）→ 不接受；槽位变化会让 acceptance/窗口波动。
- **prefill CPU share 自动开关**：空闲 RAM 不足时默认关闭（1.4–2.3 GiB 空闲）；q4_0 省 1.17 GiB 后自动开启，改变了答案与 prefill 时间 → A/B 需显式 `STRATA_PREFILL_CPU_SHARE=0`。
- **缓存路径非逐位**：GPU 缓存专家与 CPU 计算专家舍入不同，生成文本可与无缓存路径不同（引擎文档已注明）。
- **短 prompt/长 prompt 方向相反**：KV 分层/量化对短 prompt 可能负收益；只报单一指标会误导。
- CPU 线程不是越多越好：12/15 线程无收益（甚至略差）。
- `--adapt-every 0`/固定 cache 会让 decode 掉到 49–53 tok/s，自适应 tier 是当前最大单项（默认已开）。
- `--prefill 16384` 在 16K prompt 反不如 8192，且 prompt 路径临时借用更多专家槽（5.07 GiB vs 3.30 GiB）。
- `--ple-io mmap` 在低空闲 RAM 下页缓存抖动，比 direct 慢数倍。

---

## 5. 4-bit KV 量化（rk4v4-kv-quantization）

| 条目 | 状态 | 结果 / 证据 |
|---|---|---|
| 方案可行性评估 | ✅ 做过 | 本机只有 GGUF UD-Q4_K_XL，无 `.strata` 模型；引擎的 Seal4/Seal2 只在 `strata-q4-lite` + `.strata` 路径；主 `strata` 最接近的是 `--kv q4_0`（256 点 FWHT + Q4_0 block，576 B/cell vs int8 1056 B/cell） |
| `--kv q4_0` 显存/内存 | ✅ 做过 | host KV 2.58→1.41 GiB；VRAM ~330→180 MiB；专家槽 5171→5249（+78，32768）/ 5235→5284（+113，20480） |
| 质量诊断（首 token KL vs fp16） | ⚠️ 部分 | 4K：int8 5.7e-7 / q4_0 3.9e-7；16K：0.0396 / 0.0414；32K：0.00525 / 0.00717；top-1 一致，top-5 在 16K/32K 有 1 个不同；**不是完整质量门** |
| 速度 | ⚠️ 有混淆 | 37-token 3 对：int8 87.06/89.01/93.89，q4_0 99.40/100.05/99.95，但 acceptance 不同（0.548 vs 0.573–0.635）、tree gate 不同 → 不能全算 KV 收益；采样一对 +2.4%；长 prompt prefill −7~12% |
| rk4v4 精确实现（旋转 K + Lloyd-Max + V G32 INT4） | ❌ 未做 | 需要模型格式/内核改造（`.strata` 或移植 SealKV），本机 GGUF 路径不可用 |
| 完整质量门（32K PPL / NIAH / 任务题） | ❌ 未做 | 只做了首 token KL；未采用 q4_0 |
| 1M 容量测算 | ❌ 未做 | 未做 |

**踩过的坑（KV 量化类）**：
- 以为引擎有现成 rk4v4/Seal4 可直接用 → 实际只在另一条 `.strata` 路径；只能是 `--kv q4_0`。
- 用 **UBTREE 的 acceptance 差异**混淆成 KV 速度收益（两臂 tree gate 不同）。
- 只测首 token KL 就宣称质量可接受不可取（skill 要求 32K/65K PPL + NIAH + 任务题）。
- 长 prompt prefill 反而变慢，短上下文净亏；必须同时报 prefill。

---

## 6. 会话水合（session-hydration）

| 条目 | 状态 | 结果 / 证据 |
|---|---|---|
| 整序列镜像/重启续聊 | ❌ 未做 | 未做长会话冷启动 → 水合对比；未测 TTFT 恢复、命中 token、重算 token |
| 引擎现成能力确认 | ✅ 已确认存在 | 引擎有 prompt-cache/会话目录/`--prompt-cache-*`；未用未测 |
| SSD 每 token KV | ❌ 未做 | skill 的带宽账已判不可行，不做 |

**踩过的坑**：未踩（未实施）；注意该 skill 只影响 **TTFT/冷启动**，不改稳态 decode，单流 decode 调优里优先级低。

---

## 7. 引擎级其它项目（不属于上述 skill 但属于引擎优化）

| 条目 | 状态 | 结果 / 证据 |
|---|---|---|
| 从源码构建本机专用引擎 | ✅ 做过 | sm_89-only，q4_lite geometry；构建文件/工具链问题见坑 |
| CPU Q4_K 多 token 点积 NT 特化 | ✅ 源码保留、默认关闭 | `STRATA_KQ256=1` 时：nt=1 −9%、nt=3 −15% 微基准；引擎内 +4.6%（KQ256 配置）；但默认 KQ256 路径比默认 per-token 路径慢 1.5% → 不默认启用 |
| dense Q8_0 rows=1 / packed Q8 / 16B 共享 staging | ✅ 做过 | 全部无收益或更慢（带宽顶），未保留 |
| 块头向量读 | ✅ 保留 | 见 §2 |
| host/dispatch 微基准差（engine base vs TU base） | ✅ 测过 | all-proj +1.6%、down-only +3.2%（host 侧）；生产 host 等 GPU，被掩盖，不构成端到端收益 |
| 采样 vs greedy（WebUI 默认） | ✅ 测过 | 见 §3 |
| 服务端验收 | ✅ 做过 | WebUI 重启、`/health`、OpenAI API 请求、`/proc` env 检查、启动日志确认（`engine 0.1.82`、`STRATA_UBTREE=1 active`、MINB env）；引擎 cmdline 确认 `--prefill 8192 --suffix-draft 0`；128-token greedy API 请求完成（101.6 tok/s，expert cache 79.2% hit） |

**踩过的坑（工程类）**：
- 工具链：pip 的 nvcc 缺 libcudacxx `nv/target`（手补/下载补齐）、cublas 头/库需从别的 venv 合并；`/mnt/soft/kvmem` 与 `/tmp/_probe_venv` 被清后需重建合并 CUDA root 才能重编 `strata_kernels`。
- 探针构建路径、libcudart rpath、`/usr/bin/time` 缺失等小坑。
- 二进制必须 `patchelf --set-rpath '$ORIGIN'` 并配 CUDA 库 symlink，否则加载失败（rc=127）。
- 环境变量是否生效要查 `/proc/<pid>/environ` 和启动日志，不能只看 config 文件。
- `--tokens` 传 32K+ 长 prompt 会触发 `Argument list too long`，需用 `--tokens-file`（且引擎 cwd 不同，要用绝对路径）。

---

## 8. 本轮保留 / 未保留清单

**保留（生效）**
1. serve 路径 T≤8 UBTree（greedy 生效）：代码 +8.7% CLI / +6.4% serve 中位 / +5.7% 受控
2. K-quant 块头 16B 向量读 + `__ldg`：探针 −10~13%，引擎专家阶段 −1.5%，逐位一致
3. down 核 `MINB=2`：探针 all-proj −1.9%，引擎 A/B +1.36%/+1.13%（`STRATA_BENCH_MINB=2`）
4. LNT8 entry>4 正确性修复（只修正确性；默认 LNT4 不受影响）
5. CPU q4k_dot NT 特化（源码保留，`STRATA_KQ256=1` 才启用）
6. `--prefill 8192`：长 prompt prefill +8~14%（16K/32K），专家槽不变，4K 持平
7. `--suffix-draft 0`：重复/编辑类 prompt +2.6~3.3%，prose 持平
8. 基础配置：DFlash2 spec 6 / conf 0.35 / block-input；kv int8 + kv-resident 32768；expert-cache auto；prefill 8192；suffix-draft 0；max-context 262144；vram-reserve 512

**未保留（测过，无收益/有损/不可用）**
- LNT 2/8、LNT8+MINB2、RB 32/128、NT256（等效但无叠加）、GU 预取、隐藏等待开关、draft-conf 0.1/0.2/0.5、spec 4/8、`STRATA_SPEC_COST=1`、长上下文 spec2/3/4、`--suffix-draft 6`、`--lookup-chain 2`
- CPU pool workers 12/15、pool-tasks 20、no-host-worker、host-core last、aux-cpus auto、pool-affinity p-cores、adapt-min-gain 1.0/2.0/3.0、`--adapt-every 0/1/4`、`--adapt-async 1`、`STRATA_ADAPT_FETCH=0`、固定 cache 4096
- kv-resident 20480、kv-grow、vram-reserve 256/128、kv q4_0
- dense Q8_0 rows=1/packed/shared staging、Q4S 路径改动
- UBTREE modes 2/3/4（prose 上不更优）
- PLE `--ple-io mmap`、`--ple-inflight 1024`、`--ple-row-cache 4M`
- `--spec-long-ctx`（MTP only，DFlash2 不生效）

**未做（见各节）**
- 自动候选生成/931 级搜索、其它内核家族系统化网格、真实线上路由抓取
- 全宽并发验证、lossy verify、coupled draft、spec-min-p（MTP 参数）
- resident-experts/ram-keep、PLE-io `ram`（RAM 不足）
- rk4v4 精确实现与完整质量门、会话水合
- 大样本质量门（PPL/NIAH/任务题；UBTREE 目前只有 11 题小门）
- 并发/多流（明确不在范围）

---

## 9. 结论

- **本机 UD-Q4_K_XL 的端到端收益**：UBTree（greedy，代码 +6~9%，prose 略负）、down 核 MINB=2（约 +1.2%）、块头向量读（专家阶段 −1.5%）、`--prefill 8192`（长 prompt TTFT +8~14%）、`--suffix-draft 0`（编辑/重复类 +2.6~3.3%）。
- **内核组合空间已穷尽**：72 组合网格全部逐位一致，唯一赢家 MINB=2；LNT、RB、NT、预取均无更多空间。
- **host/CPU/池/采样策略/Wait 隐藏** 均无超出噪声的收益；本机 round 是 GPU-bound，host 等 GPU；自适应 tier 默认已最优（关闭会掉 34%）。
- **未采用的有损项**：`--kv q4_0`（缺完整质量门、长 prompt prefill 变慢），`--kv int8` 保持默认。
- **测试基础设施已就绪**：kernel-iter 探针/网格、`scripts/bench_arms.py`（CLI 交错臂/采样）、`scripts/bench_engine_ab.py`（引擎级 ABBA）、`scripts/quality_gate_ubtree.py`、以及完整的 `TUNING-REPORT.md` 与本报告。

---

## 10. 附：生产启动参数（当前生效）

以下取自当前运行进程（serve 父进程与引擎子进程的 `/proc/<pid>/cmdline`、`/proc/<pid>/environ`）与生效配置 `strata-qwen4.json`。

### 10.1 启动入口

包装脚本 `/mnt/soft/strata/start-webui.fish`（fish 函数 `st` 调用），日志 `/tmp/strata-webui.log`，serve 实际命令行：

```
/home/chen/.local/share/strata/terminal/0.1.77/python/bin/python3.12 -m serve.server \
  --engine strata \
  --config /mnt/soft/strata/.q4lite/strata-qwen4.json \
  --tokenizer /mnt/soft/strata/.q4lite/pack-ud-q4kxl/tokenizer \
  --port 8080
```

- OpenAI 端点：`http://127.0.0.1:8080/v1`，模型名 `qwen4-35b-a3b`
- 启动脚本要求空闲显存 ≥ 12000 MiB；首次加载约 60–90 秒

### 10.2 引擎实际命令行

```
/mnt/data/strata-tuning/engine-0.1.82-local/strata --serve --draft dflash2 \
  --pack /mnt/soft/strata/.q4lite/pack-ud-q4kxl \
  --native /mnt/soft/strata/models/trunk40-ud-q4kxl.gguf \
  --native-dense-gguf /mnt/soft/strata/models/trunk40-ud-q4kxl.gguf \
  --ple-gguf /mnt/soft/AI_MODULE/UD-Q4_K_XL/Qwen4-35B-A3B-UD-Q4_K_XL-00002-of-00002.gguf \
  --expert-profile /mnt/soft/strata/.q4lite/pack-ud-q4kxl/expert-profile-40x256.bin \
  --expert-cache auto \
  --prefill 8192 \
  --max-context 262144 \
  --kv int8 \
  --vram-reserve-mib 512 \
  --gpu 0 \
  --vision \
  --draft-model /mnt/soft/strata/dflash2/qwen4-35b-a3b-dflash2.q4_0-selq4.pack \
  --draft-fallback none \
  --draft-tap block-input \
  --mtp-draft-vocab /mnt/soft/strata/dflash2/draft_vocab.bin \
  --spec 6 \
  --draft-conf 0.35 \
  --suffix-draft 0 \
  --kv-resident 32768
```

- `parallel: 1`（单流），因此引擎命令行不带 `--batch`
- 视觉服务为独立子进程：`.../engine/0.1.77-linux-x86_64-cuda-cuda13/strata-vision --mmproj /mnt/soft/AI_MODULE/UD-Q4_K_XL/mmproj-BF16.gguf --model /mnt/soft/AI_MODULE/UD-Q4_K_XL/Qwen4-35B-A3B-UD-Q4_K_XL-00001-of-00002.gguf --max-tokens 300`

### 10.3 环境变量（`/proc/<engine pid>/environ`）

| 变量 | 值 | 作用 |
|---|---|---|
| `STRATA_UBTREE` | `1` | serve 路径 T≤8 UBTree（greedy 生效），见 §2 |
| `STRATA_BENCH_MINB` | `2` | down 核 `MINB=2`，见 §2 |
| `STRATA_ROUTE_TAIL_SKIP` | `0` | serve 运行时注入的默认值 |

### 10.4 配置侧参数（`strata-qwen4.json`）

| 项 | 值 |
|---|---|
| `parallel` | 1（单流单任务） |
| 采样 | `temperature 0.7 / top_p 0.8 / top_k 20` |
| `reasoning_budget_tokens` | 0 |
| `fit_max_tokens` | true |
| 视觉 | `mmproj` + `strata-vision`；`vision.gpu=false`（视觉编码在 CPU 上跑） |
| 引擎 | `/mnt/data/strata-tuning/engine-0.1.82-local/strata` |

> 复现命令：`st`（启动）/ `st status` / `st info`；完整参数改动清单与依据见 §0、§8。
