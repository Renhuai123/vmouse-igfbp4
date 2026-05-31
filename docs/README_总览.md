# IGFBP4 虚拟小鼠数据包 · 总览

> vmouse 基因扰动模拟器生成。全部为真实公开数据库实测数据检索与富集,非预测。2026-05-31。

## IGFBP4 是什么
- Insulin-like Growth Factor Binding Protein 4(胰岛素样生长因子结合蛋白 4)
- Ensembl ENSG00000141753 / 小鼠同源 Igfbp4 / 分泌型蛋白
- 功能:结合 IGF、调控其与受体相互作用(可抑制或刺激 IGF 促生长)
- Open Targets:小分子可成药家族;关联 314 疾病,乳腺癌 score 0.073

## 敲除(KO)四套打分
| 数据套 | 结果 | 证据 |
|---|---|---|
| LINCS CRISPR-KO 转录 | KO 后下调 TNF-NFkB、炎症、凋亡 | 真敲除转录组 |
| DepMap 细胞依赖性 | 非必需(geneEffect 均值 -0.05,1183 系 0 强依赖) | 真 CRISPR 筛 |
| IMPC 真小鼠表型 | 已纳入但未见显著表型 | 真敲除小鼠 |
| STRING 互作网络 | 15 节点邻域(IGF1/IGF1R/PAPPA 等) | 功能互作 |

结论:IGFBP4 不是癌细胞自主存活必需基因,角色在微环境/IGF 轴调节。

## 过表达(OE)
公共数据(GEO)无 IGFBP4 过表达实验,OE 表型无实测可依,已诚实标注。

## 图件说明
- IGFBP4_通路机制图:靶点到 Reactome 有向反应到 LINCS 方向通路(下调红/上调绿)到 IMPC 表型,有向因果链图
- TP53_通路机制图_完整四层示范:TP53 有完整四层(含 5 个真表型),看通路图满配长相
- IGFBP4_互作网络图:STRING 互作邻域(无向)
- IGF轴_CAF_9基因对比:9 基因 DepMap/IMPC/LINCS 实测对比 + 各自小机制图

## 对 TNBC 项目的含义
IGFBP4 / IGF1 / FAP / ACTA2 等微环境基因在 1183 癌细胞系全部非必需,别用单培养看癌细胞死活做读出(DepMap 已证无效),要用共培养/微环境体系;湿实验投 IGFBP4(调节)与 IGF1R(依赖型)互作轴。

## 诚实边界
已测数据检索与富集,非预测未测表型;数据来自泛癌系/真小鼠/人源,非特定 TNBC 模型;关键结论须湿实验。
