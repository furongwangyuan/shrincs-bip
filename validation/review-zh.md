# SHRINCS 五组待审核项目 · 审核与修订报告

2026-12-13（马来西亚时间）　｜　原会话「发布 shrincs 并持续推进验证」

**审核结论为修订后通过，限下表所列测试范围。** 原包中会破坏现有用法的 Makefile 补丁、不能直接导入的并发脚本、兼容性测试中的断言缺口和多处复现路径均已修正。五组待审内容全部有结论。原包、原工作树和 GitHub 均未改动。后续复核请使用修订包。

本次核对原压缩包的 18 个目录、165 份材料及 1 份中文汇总。全部与原工作区逐字节相符。原包 SHA-256 为 `895e2555a58d775a020d01e7bce3e0ec0a430282b021f00a3ef58c5351e05e2e`。下文的样本数按唯一实验统计，复跑同一批数据不会增加样本数。

## 一、五组逐项裁定

| 待审项 | 裁定 | 本轮证据与结论边界 |
| --- | --- | --- |
| 1 · [#156](https://github.com/SHRINCS/shrincs-bip/pull/156) 兼容测试、主线及 [#167](https://github.com/SHRINCS/shrincs-bip/pull/167) 移植 | 修订后通过 | 原版在 macOS 链接阶段跳过 C 测试。修订后在 #156、主线和 #167 分别跑完同一批 76 条 NIST 样本和 16 组 C 对照，均无跳过。#167 的 11 个打包文件与基线逐字节一致。 |
| 1 · OpenSSL 和 Python 3.13 | 通过 | 重新编译 OpenSSL 4.1.1 EVP 适配器，复核 76 条标准样本及 6 条新双向样本。独立重跑 #170 的 56 项、#167 的 59 项默认测试，重建 3 + 2 份 CSV，均与预存指纹相符。 |
| 2 · [BIPs #2407](https://github.com/bitcoin/bips/pull/2407) 跨实现 | 通过 | 重新跑完 Python、C、Rust 的 40 个定向样本及 512 个全长度样本。两份 CSV 与原记录逐字节相同。长度 0–255 各有一份确定性上下文，分别走有状态及无状态路径。覆盖长度域，不穷举所有字节内容。 |
| 3 · FXMSS 宽度与 [#144](https://github.com/SHRINCS/shrincs-bip/pull/144) 桥接 | 通过 | 21 个样本中 19 个有状态、2 个无状态。深度 32→33 时旧格式由 1,047 增至 1,064 字节，新格式由 1,047 增至 1,063 字节。单独桥接时原有 9 个正向中 4 个更新编码，另 5 个可互验。 |
| 3 · 加入 [#170](https://github.com/SHRINCS/shrincs-bip/pull/170) 的本地向量组合 | 修订后通过 | 两种格式各接受 10 条正向，140 行负向对应 137 组不同输入。C 的 131 行到达验签器，另 9 行空公钥被 CLI 拦下。原版 Rust 只作 64 位整套对照。负向记录中 60 行随格式更新。补齐的两份快照分别通过 18 和 21 项单元测试。 |
| 3 · `0xffff` 计数 | 验签样本通过 | 此例默认签名器选 180，测试生成器显式选择 65,535。两版 Python 和原版 Rust 对两条完整签名均接受，对只改计数的对照均拒绝。该浅层样本两种线格式相同。它与 #170 已提交的 30/149 样本分开保存。 |
| 4 · Bitcoin Script 原型 | 本地实验通过 | 从同一份签名交易同时检查区块与内存池，四组共 16 笔均被 regtest 区块接受、均被策略拒绝。四份交易 JSON 都复现到字节。两种格式的 256 个长度值及同一棵 UXMSS 树的 256 个位置全部复核。32 位 ASan/UBSan 两种输出均通过，未开启泄漏检测。 |
| 4 · 上下文成本 | 通过 | 重编译 21Fruits C 计数库并复跑 6 点。32 字节消息、深度 3 时，空上下文为 258 次压缩，`bitcoin/tapscript` 为 259 次。12→13 和 76→77 字节各增加一次。这是指定 C 实现及输入的计数。 |
| 5 · [#108](https://github.com/SHRINCS/shrincs-bip/pull/108) 流式 Merkle 示例 | 通过 | 28 个更新位置、56 次根比较全部通过。候选文案保留逐层折叠、核对旧根、签名前持久化新根的顺序。 |
| 5 · Store-then-Sign | 限定范围通过 | 原 14 次中断包括 12 次签名流程中断和 2 次仅存储上限测试。3.13 复跑与原事件一致。只在 DELETE 模式实测过 `SQLITE_BUSY` 后回滚重试。未验证断电或存储回滚。 |
| 5 · 八客户端预留 | 修订后通过 | 原四轮 32 份验签通过。修订后另跑两轮共 16 份，每轮有状态位置 0–3 各一次，另四份无状态。竞争发生在预留阶段，签名受文件锁串行保护。 |
| 5 · [#59](https://github.com/SHRINCS/shrincs-bip/pull/59) 缓存 | 等价性通过 | 20 个样本在原分支与本地组合中均与冷签名字节一致，4 项上游测试通过。重新模拟与主线合并，仍有 5 处冲突。未把局部组合当作已合并分支。 |
| 5 · [#56](https://github.com/SHRINCS/shrincs-bip/issues/56) WOTS 单测 | 通过 | 新增 4 项，覆盖结构相关公钥、计数及 481 个可达校验和值。独立重算 4 个公钥和计数断言。主线套件 60 项、#167 定向 5 项通过。已将复现步骤与 #170 拆开。 |
| 5 · Makefile 的 Python 路径 | 原补丁退回，修订后通过 | 修订版 9 种解释器调用均通过，包含默认值、含空格和单引号的路径、旧式引号、带参数命令及命令包装器。经含空格路径跑完 56 项，11 个打包文件与 2 个向量指纹不变。 |

## 二、修正了什么

- **避免测试漏检。** 原 NIST 密钥检查只直接比较返回公钥前 16 字节，另一半从私钥字段读取。现在分别核对返回公钥中的完整 32 字节 SLH-DSA 分量及私钥中的对应分量。增加样本数检查，严格复验入口遇到跳过、断言关闭或编译失败会明确失败。已用公钥后半部差异及缺少依赖等对照核验。两个测试参数集仅涉及外部纯签名接口，不能据此声称 SHRINCS 通过 NIST 认证。
- **保留 Makefile 旧用法。** 原补丁把 `python3 -B` 整体当成文件名。新版仅在含多个词的值确实对应可执行文件时整体引用。原命令与自行加引号的路径保持原语义。路径和选项也可分别放在 `PYTHON` 与新增的 `PYTHON_ARGS` 中。
- **修复复现入口。** 并发脚本改用同级 `store-then-sign/`，签名结果回收期限从 30 秒放宽至 240 秒，数据库争用及同步屏障仍为 30 秒。修好跨目录引用，补入缺失的入口探针、依赖准备脚本、单测、类型检查配置和 C 驱动参数检查。重新生成向量时对照生成前的固定记录。
- **区分区块与中继。** 新增 `script-regtest/replay_matrix.py`，每笔先检查策略再送入本地测试区块。12 笔不带 annex 的见证项超过 80 字节，4 笔带 annex 的先遇到禁止 annex 的规则。分类依据为交易实际见证与[固定原型的策略代码](https://github.com/bitcoin-hashcover/bitcoin/blob/f546324fd461e0794273c7cbe0f2c5e1cf1195ce/src/policy/policy.cpp#L320-L350)。两种格式下各有长度 1,064 字节的合法见证项，内容和解释不同。结果只适用于该原型的本地 regtest。
- **验证补丁共存。** 兼容性、WOTS 和 Makefile 三份补丁共同应用于 `9a04e76` 与 `1a77daa`，分别实跑 22、25 项单元测试，规范和参考实现保持原字节。组合下默认发现 60、63 项，未将发现数量计为完整套件通过数。
- **保留核查记录。** 原包 29 份日志中的本机用户路径已在修订包替换为占位符。历史失败与修正后成功的日志分区保留。新包的 `audit-changes.csv` 记录变更前后指纹，`SHA256SUMS` 记录修订文件校验值。

## 三、如何核查修订包

从解压后的顶层目录运行以下命令。第一条只用标准库验证清单和结果之间的一致性。第二条独立重算 WOTS 样本。

```sh
python3 verify_bundle.py
python3 evidence/vectors/wots_hash_reference.py .
```

完整复现实验所需的外部源码、编译器、NIST 数据和节点程序均未附入。兼容测试已用本地固定 Git 对象与校验过的缓存从空目录重建，未重新下载验证在线分支。各目录的历史日志留作对照，修订后的运行记录集中在 `evidence/`。

| 复核内容 | 包内入口 | 主要新记录 |
| --- | --- | --- |
| 兼容性、OpenSSL、Python 3.13 | `compatibility-current-main/README.md` | `evidence/compat/` 与 `evidence/main/pr*-test.log` |
| 全长度和填充边界 | `context-interop/CONTEXT-INTEROP.md`、`all-context-lengths/ALL-CONTEXT-LENGTHS.md` | `evidence/main/full/`、`evidence/main/context-40.csv` |
| 宽度、向量及 C 互验 | `fxmss-width-bridge/`、`vector-integration/`、`c-vector-interop/` | `evidence/vectors/` |
| Script 与压缩计数 | `script-regtest/README.md`、`context-cost/CONTEXT-COST.md` | `evidence/main/checked-regtest/`、`evidence/main/build-checks.log` |
| 状态、并发与缓存 | `streamed-state-proof/`、`store-then-sign/`、`concurrent-reservations/`、`signing-caches/` | `evidence/state/` |
| WOTS 和路径补丁 | `earlier-local-patches/WOTS-REPRODUCTION.md`、`earlier-local-patches/PYTHON-PATH.md` | `evidence/vectors/make-final.log`、`evidence/main/combined-patches.log` |

## 四、上游状态和建议

本次只读查询的主分支为 `9a04e76`，#156 仍是草稿。原监测记录和复核快照在 `upstream-timeline/`。已公开的 [#170](https://github.com/SHRINCS/shrincs-bip/pull/170)、[#167 评语](https://github.com/SHRINCS/shrincs-bip/pull/167#issuecomment-7653170469) 和 [#2407 打包复验](https://github.com/bitcoin/bips/pull/2407#issuecomment-7652324835) 无需重发。[#170 的 GitHub Actions](https://github.com/SHRINCS/shrincs-bip/actions/runs/48984808044) 结论仍为 `action_required`。本地 macOS 运行无法替代托管 Ubuntu CI。

建议优先保留三方全长度互验和 #156 的两处测试层修正供维护者讨论。#56 的校验和事项已勾选，可将新增价值聚焦到结构和计数测试。缓存合并、原型规则及存储实验单独说明范围。按[项目贡献指南](https://github.com/SHRINCS/shrincs-bip/blob/main/CONTRIBUTING.md#use-of-ai)，AI 辅助审查发现需由人复核、归纳和提交。本报告是本地技术审核记录，没有代为发布或批准外部工作流。
