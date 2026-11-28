# Feishu 自动入库评审：2026-11-28

## 结论

- 本次评审 raw 文件：7 个
- 建议进入 distill：6 个
- 仅保留 raw：1 个
- 新建来源卡片：0 个

本报告按 G/S/R 多维路由规则生成；每个路由至少需要两个主题信号。它只做预筛，不代表事实核验，也不自动更新假设 certainty。

## 建议进入 distill

| raw 文件 | 分数 | 主路由 | 交叉路由 | 建议目标 | 命中项 | 来源卡 | 判断 |
|---|---:|---|---|---|---|---|---|
| `03-raw/feishu/2026-11-28 didier Jeff台北午餐纪要.md` | 14 | G2 | G2 | `02-kb/hypotheses/G-需求与周期/G2-storage-growth-and-cycle.md` | CAPEX, CoWoS, DRAM, HBM, LTA, Micron, NAND, SSD, Samsung | `未创建` | 主路由为 G2 存储成长与周期；交叉命中：G2 存储成长与周期，建议进入 distill 人工复核。 |
| `03-raw/feishu/2026-11-28 吴梓豪leslie 阿里云断供失速争议.md` | 10 | G2 | G2, G1, R1, S1 | `02-kb/hypotheses/G-需求与周期/G2-storage-growth-and-cycle.md` | CoWoS, HBM, Samsung, TSMC, 产能, 价格 | `未创建` | 主路由为 G2 存储成长与周期；交叉命中：G2 存储成长与周期, G1 需求与资本开支, R1 上游业绩兑现, S1 芯片与加速器竞争结构，建议进入 distill 人工复核。 |
| `03-raw/feishu/2026-11-28 Leslie Wu 2027全球半导体展望.md` | 13 | G1 | G1, G2, S1, R1, S2 | `02-kb/hypotheses/G-需求与周期/G1-ai-capex-and-capacity.md` | CAPEX, CoWoS, HBM, HBM3E, Samsung, TSMC, 产能, 存储 | `未创建` | 主路由为 G1 需求与资本开支；交叉命中：G1 需求与资本开支, G2 存储成长与周期, S1 芯片与加速器竞争结构, R1 上游业绩兑现, S2 先进制造、封装与国产替代，建议进入 distill 人工复核。 |
| `03-raw/feishu/2026-11-28 硅谷101 英伟达与算力信用市场.md` | 3 | G1 | G1, R1, S1, S3 | `02-kb/hypotheses/G-需求与周期/G1-ai-capex-and-capacity.md` | CAPEX, 价格 | `未创建` | 主路由为 G1 需求与资本开支；交叉命中：G1 需求与资本开支, R1 上游业绩兑现, S1 芯片与加速器竞争结构, S3 应用层价值捕获，建议进入 distill 人工复核。 |
| `03-raw/feishu/2026-11-28 a16z Apple Pay 支付与隐私架构.md` | 2 | S3 | S3 | `02-kb/hypotheses/S-产业结构与价值捕获/S3.1-application-value-capture.md` | 存储 | `未创建` | 主路由为 S3 应用层价值捕获；交叉命中：S3 应用层价值捕获，建议进入 distill 人工复核。 |
| `03-raw/feishu/2026-11-28 硅谷101 光通信产业链与CPO博弈.md` | 8 | G1 | G1, G3, S1, G2, R1, S3 | `02-kb/hypotheses/G-需求与周期/G1-ai-capex-and-capacity.md` | B200, TSMC, 产能, 价格 | `未创建` | 主路由为 G1 需求与资本开支；交叉命中：G1 需求与资本开支, G3 推理需求与规模, S1 芯片与加速器竞争结构, G2 存储成长与周期, R1 上游业绩兑现, S3 应用层价值捕获，建议进入 distill 人工复核。 |

## 仅保留 raw

| raw 文件 | 分数 | 主路由 | 交叉路由 | 建议目标 | 命中项 | 判断 |
|---|---:|---|---|---|---|---|
| `03-raw/feishu/2026-11-28 a16z Ray Dalio 原则与决策算法.md` | 2 | 无 | 无 | 无 | 价格 | 未命中 G/S/R 入库路由，保留在 raw。 |

## 当前入库门槛

- 先判断 G/S/R 主路由，再判断是否存在交叉证据。
- 是否改变主路由对应假设的判断方向或 certainty。
- 是否补强或反驳对应假设、概念框架或公司档案。
- 涉及多个路由时，分别记录证据，不把偶然关键词当作主题归类。
