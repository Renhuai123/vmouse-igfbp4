# vmouse · 虚拟小鼠 — IGFBP4 基因扰动数据包

> 用真实公开数据库，把"敲掉 / 过表达一个基因后，小鼠和细胞会发生什么"拼成一张有向的机制图。
> 本仓库是 vmouse 工具以 **IGFBP4** 为例跑出的一份完整结果包。全部为已测公开数据的**检索 + 富集**，非预测、非臆造。

**English** — A worked-example output from *vmouse*, a gene-perturbation simulator that retrieves and enriches real public-database evidence (LINCS, DepMap, IMPC, STRING) to describe what happens when a gene is knocked out or overexpressed. This package profiles **IGFBP4**. It is retrieval + enrichment of already-measured data — not prediction.

---

## 项目愿景（理论阶段）

把现实里的小鼠"底层代码"——基因、通路、互作、表型——尽可能从公开数据库里抓出来，放进一个虚拟生态里。设想是：以后做细菌、病毒、基因扰动这类实验，先在虚拟小鼠上跑一遍看方向，减少对真实活体动物的消耗。

**这只是愿景，目前仍处于理论 / 早期探索阶段，能不能真正做成尚不可知。** 本仓库不主张"已实现虚拟动物实验"，只展示"用真实数据把一个基因的已知证据拼成一张有向机制图"这一步当前走到了哪里。

## 这份 IGFBP4 包里有什么

IGFBP4（胰岛素样生长因子结合蛋白 4，Ensembl `ENSG00000141753` / 小鼠 `Igfbp4`），分泌型蛋白，调控 IGF 轴。vmouse 从四套真实数据给它打分：

| 证据层 | 数据来源 | 结论 | 置信度 |
|---|---|---|---|
| 敲除转录后果 | LINCS CRISPR-KO | KO 后下调 TNF–NFκB / 炎症 / 凋亡（↑243 / ↓244 基因） | 实测转录组 |
| 细胞依赖性 | DepMap（1183 系） | 非必需基因（geneEffect 均值 −0.05，0 强依赖） | 实测 CRISPR 筛 |
| 真小鼠表型 | IMPC | 已纳入，未见显著表型 | 实测真小鼠 |
| 互作网络 | STRING | 15 节点邻域（IGF1 / IGF1R / PAPPA…） | 功能互作（无向） |

**一句话结论**：IGFBP4 不是癌细胞自主存活的必需基因，角色在微环境 / IGF 轴调节；常规全身敲除很可能阴性，实验应走条件性 / 共培养体系。

### 图示

IGFBP4 通路机制图（靶点 → Reactome 有向反应 → LINCS 方向通路 → IMPC 表型）：

![IGFBP4 通路机制图](figures/IGFBP4_通路机制图.png)

附 **TP53** 作为"满配长相"示范——它在 IMPC 有 5 个真实表型，四层机制图完整，可对照看 vmouse 的图在数据充足时长什么样：

![TP53 通路机制图 · 完整四层示范](figures/TP53_通路机制图_完整四层示范.png)

## 目录结构

```
vmouse-igfbp4/
├── IGFBP4_敲除数据.json      # 机器可读的完整打分（四层证据 + scorecard + disclaimer）
├── docs/                     # 总览 + 表型覆盖评估（md / pdf）
├── cards/                    # 敲除 / 过表达扰动卡（html / pdf）
└── figures/                  # 通路机制图 / 互作网络 / IGF 轴 9 基因对比 / TP53 示范（png / svg / pdf）
```

## 数据来源与署名

本包结论建立在以下公开资源的检索与富集之上，版权与引用归各原始数据库 / 联盟所有：

- **LINCS L1000** — CRISPR-KO 转录组
- **DepMap** — CRISPR 细胞依赖性筛
- **IMPC** — 国际小鼠表型联盟，真小鼠敲除表型
- **STRING** — 蛋白互作网络
- **Open Targets** · **Reactome** · **GEO** · **Ensembl**

通路富集名词（如 *TNF-alpha Signaling via NF-kB*）来自相应基因集 / 通路库。

## 诚实边界

- **是检索，不是预测**：perturb 为已测公开数据的检索 + 富集，不臆造未测表型；"IMPC 无记录 ≠ 无功能"。
- **OE 弱于 KO**：KO 数据丰富；过表达（OE）公共实验稀少，无则诚实标注，不拿 KO 反推。
- **泛化有限**：数据来自泛癌细胞系 / 标准品系真小鼠 / 人源，**非特定肿瘤模型**；全身表型 ≠ 局部微环境。
- **关键结论须湿实验验证。**

## 许可证

[CC BY 4.0](LICENSE) — 可自由使用 / 修改 / 再分发，须署名。
