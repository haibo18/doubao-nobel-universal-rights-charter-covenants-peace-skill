# 国际人权宪章：1948《世界人权宣言》与 1966 两公约（ICCPR/ICESCR）

- 日期 / date: 2026-12-09 04:11 (Asia/Shanghai)
- 学科 / field: Peace（和平）
- 状态 / status: Open — 制度追踪议题，非可证明数学命题 / Open institutional tracking topic, NOT a provable mathematical proposition

## 研究背景

"国际人权宪章"（International Bill of Human Rights）由一份宣言与两项公约构成：1948 年《世界人权宣言》（Universal Declaration of Human Rights, UDHR），以及《公民权利和政治权利国际公约》（International Covenant on Civil and Political Rights, ICCPR）与《经济、社会及文化权利国际公约》（International Covenant on Economic, Social and Cultural Rights, ICESCR）。

1948 年 12 月 10 日，联合国大会通过第 217A(III) 号决议，采纳 UDHR；它是一份不具直接法律约束力的宣言，但确立了人的固有尊严、平等与不可剥夺权利作为自由、正义与和平之基础的共同标准。1966 年 12 月 16 日，联大第 2200A(XXI) 号决议同时通过 ICCPR 与 ICESCR，把宣言中的原则转化为对缔约国具有约束力的条约义务。

两项公约的生效与监督机构不同：ICCPR 依第 49 条于 1976 年 3 月 23 日生效，由人权事务委员会（Human Rights Committee，18 名以个人身份任职的专家）监督缔约国报告与意见；ICESCR 依第 27 条于 1976 年 1 月 3 日生效，由经济、社会和文化权利委员会（CESCR）在经济及社会理事会框架下监督。ICCPR 另设两项任择议定书：第一项规定个人来文程序，第二项旨在废除死刑。

在和平奖轨道上，人权保障被视为持久和平的制度基础；近年诺贝尔委员会多次把奖项颁给推动国际法、问责与基本人权的个人或机构。需要强调：本课题以宪章框架与两公约的条约体系为追踪对象，不预测任何个人或机构再次获奖。

## 待解命题

本课题属于和平/制度评估议题，不对应可被形式化证明的数学命题。开放问题是：国际人权宪章框架在当代治理中，其权利标准、缔约国监督机制（报告、一般性意见、个人来文）与公民权利政治权利、经济社会文化权利两类权利之间的平衡，在何种程度上支撑了持久和平与人类尊严；该体系的制度演进、全球批准与落地实效面临哪些挑战。

需要说明：本仓库的 `Topic.lean` 仅为与本系列仓库统一结构而保留的占位 stub，不包含可判定命题；其中 `sorry` 标记的是"未作证明/无证明对象"，并非一个尚未完成的数学证明。

## 预期贡献

- 梳理 UDHR 与 ICCPR/ICESCR 的通过、生效脉络、权利分类与监督机构，作为国际人权制度评估的可追溯事实底本。
- 记录宪章框架作为既有单项人权公约（如性别、儿童、残疾人、土著、酷刑等条约）上位标准的位置，为比较研究提供结构化参照。
- 为后续比对其他和平类候选及其制度影响、获奖记录提供框架。

## 局限与风险

- UDHR 本身不具直接法律约束力，可执行性依赖两公约与各国国内立法；两类权利的可诉性、资源投入与国家能力在不同缔约国差异很大。
- 监督机制依赖缔约国提交报告与合作；个人来文程序仅对接受相关议定书的缔约国开放，违反追责仍受国家管辖与政治意愿限制。
- 公约生效日期、监督机构与决议编号来自联合国人权高专办（OHCHR）官方资料，缔约国批准数与机制描述可能随时间更新；引用时应以原始来源为准。
- 本课题不构成对诺贝尔和平奖结果的预测，也不代表原创法学研究或政策结论。

## 关键资料 References

- OHCHR — International Covenant on Civil and Political Rights（通过 1966-12-16 第 2200A(XXI) 号决议、1976-03-23 生效、人权事务委员会）: https://www.ohchr.org/en/instruments-mechanisms/instruments/international-covenant-civil-and-political-rights
- OHCHR — International Covenant on Economic, Social and Cultural Rights（通过 1966-12-16、1976-01-03 生效、CESCR）: https://www.ohchr.org/en/instruments-mechanisms/instruments/international-covenant-economic-social-and-cultural-rights
- OHCHR — Universal Declaration of Human Rights（UDHR 介绍与全文）: https://www.ohchr.org/en/human-rights/universal-declaration
- NobelPrize.org — Nobel Peace Prize 2026（Navi Pillay，已获奖，作为避让核对）: https://www.nobelprize.org/prizes/peace/2026/press-release/

## 仓库结构

- `README.md`：中文摘要（本文件）。
- `README.en.md`：英文摘要，与中文章节逐条对齐。
- `Topic.lean`：Lean 4 占位 stub（和平/制度议题无可判定数学命题，仅统一结构）。
- `lakefile.toml`：Lake 构建配置，库名 `NobelDaily`。
- `lean-toolchain`：Lean 工具链版本锁定。
- `.gitignore`：忽略 Lean 构建产物。
- `CHANGELOG.md`：版本变更记录（中英双语）。

## 许可 / License

本仓库代码与文档以 Apache-2.0 许可发布；相关条约文本著作权归联合国及相关机构所有。

### 诚实边界

「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明，且本和平/制度议题本身无数学证明对象。
