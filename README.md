<div align="center">

# GluTransFormer Downstream Study

**基于转录组深度学习的 6 类下游任务：统一数据字典 + 任务示例 + 真实结果**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)]()
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-orange.svg)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)]()

</div>

---

## GluTransFormer 是什么

**GluTransFormer** 是一个基于**转录组表达谱**的深度学习模型。它先在大规模公开 RNA-seq 数据上预训练，学会"理解基因表达的模式"；之后只需接上不同的任务头，就能解决多种下游生物学问题。

**基于它，我们可以：**

| 能干什么 | 一句话说明 |
| :--- | :--- |
| 🏷️ 疾病标注 | 给定一个样本的表达谱，判断它属于哪类疾病/癌症（如 BRCA、LUAD） |
| ⏳ 生存预后 | 给定表达谱 + 临床信息，预测患者的生存状态（存活/死亡） |
| 💊 药物敏感性预测 | 给定细胞系 + 药物，预测其药效（IC50 值） |
| 🔬 药物扰动表达预测 | 给定对照表达 + 药物，预测药物扰动后的基因表达变化 |
| 🧩 表达插补 | 遮住一部分基因或补全缺失值，还原完整表达谱 |
| 🎯 基因必需性预测 | 预测每个基因对细胞存活的重要性（CRISPR 必需性评分） |

> 所有任务共享**同一套最小的输入数据单元**——这就是下面的"统一数据字典"。

---

## 统一数据字典（最小单元表）

> 所有下游任务的输入，最终都能拆到下面的最小单元。这是整个项目的数据契约。

| 序号 | 元素 | 解释 | 示例 | 类型 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | ProjectID | 数据来源编号/项目 | GEO / TCGA / DiSignAtlas | 字符型 |
| 2 | ensg_id | Ensembl 基因 ID（去版本） | ENSG00000004059 | 字符型 |
| 3 | sample | 样本编号 | TCGA-OR-A5J1-01 / GSM6998321 | 字符型 |
| 4 | count | 原始 read/fragment 计数 | 12 / 3 / 0 | 数值型(整数) |
| 5 | tpm | 每百万转录本中该基因转录本数 | 675831.4 / 4144.2 / 0.076 | 数值型(浮点) |
| 6 | gene_length | 基因长度（bp，外显子合并总长） | 1825 / 3585 / 3101 | 数值型(整数) |
| 7 | ensp_id | Ensembl 蛋白 ID | ENSP00000000233 | 字符型 |
| 8 | Sequence | 蛋白/转录本氨基酸序列 | MGLTVSALFSRIFGKKQMRILMVGLDAAGKTTI... | 字符型 |
| 9 | protein_length | 蛋白长度（氨基酸数） | 180 / 277 / 423 | 数值型(整数) |
| 10 | samples_instrument_model | 测序仪器型号 | Illumina HiSeq 2500 / Illumina NovaSeq 6000 | 字符型 |
| 11 | samples_molecule_ch1 | 文库分子类型 | polyA RNA / total RNA | 字符型 |
| 12 | gene1-gene2-correlation | 两基因表达相关系数 | ENSG00000000003-ENSG00000102362-0.7599 | 字符型(三元组) |
| 13 | disease name | 每样本疾病/类别标注 | BRCA / LUAD / ACC / COVID-19 | 字符型 |
| 14 | Time | 生存/随访时间（须标注单位） | 1355.0（天） | 数值型 |
| 15 | State | 生存状态标签 | 0（存活）/ 1（死亡） | 数值型(0/1) |
| 16 | Cell Line Name | 细胞系展示名 | OVCAR-3 / A549 | 字符型 |
| 17 | Compound Name | 药物名 | 5-Fluorouracil / AGI-5198 | 字符型 |
| 18 | smiles | 药物 SMILES（canonical） | C1=C(C(=O)NC(=O)N1)F | 字符型 |
| 19 | IC50 | 半数抑制浓度标签 | 6.4066（µM） | 数值型 |
| 20 | dose | 药物剂量 | 10.0（µM） | 数值型 |
| 21 | pert_time | 扰动时间 | 24（h） | 数值型 |
| 22 | pert_type | 扰动类型 | trt_cp（化合物）/ ctl_vehicle（对照） | 字符型 |
| 23 | 必需性标签 | CRISPR 必需性评分 | -1.677419355 | 数值型 |

---

## 数据来源逐个介绍（含字段详解）

> 下面按"来源数据库"介绍：每个库是干什么的、官方网址、本项目用到了它的哪些字段，以及每个字段的详细例子。

### 1. Ensembl —— 基因/蛋白注释

**Ensembl** 是由 EMBL-EBI 维护的**基因组注释与浏览器数据库**，是基因 ID、基因长度、蛋白序列等注释的权威来源。

- **官网**：https://www.ensembl.org/
- **本项目用到的数据版本**：Ensembl Release 107（BioMart：https://jul2022.archive.ensembl.org/biomart/martview ）
- **用到的字段（均为 gene_info 文件的一列）**：

| 数据字典序号 | 字段 | 详细例子 | 说明 |
| :--- | :--- | :--- | :--- |
| 2 | ensg_id | `ENSG00000004059`（基因 ARF5） | 基因 ID，去版本号，全数据对齐的主键 |
| 6 | gene_length | `1825`（bp） | 基因长度，count→TPM 归一必需 |
| 7 | ensp_id | `ENSP00000000233` | 蛋白 ID |
| 8 | Sequence | `MGLTVSALFSRIFGKKQMRILMVGLDAAGKTTILYKLKLGEIVTTIPTIGFNVETVEYKN...` | 蛋白氨基酸序列（180 个 aa），供蛋白语言模型生成嵌入 |
| 9 | protein_length | `180` | 蛋白长度（氨基酸个数） |


**数据长这样（gene_info 表，真实前 4 行）**：

```text
gene_symbol  ensg_id            gene_type     gene_length  ensp_id           protein_length
ARF5         ENSG00000004059    protein_coding    1825     ENSP00000000233      180
M6PR         ENSG00000003056    protein_coding    3585     ENSP00000000412      277
ESRRA        ENSG00000173153    protein_coding    3101     ENSP00000000442      423
FKBP4        ENSG00000004478    protein_coding    5163     ENSP00000001008      459
```

### 2. ARCHS4 —— 表达量

**ARCHS4**（Atlas of RNAseq gene expression，https://archs4.org/ ）：统一整合 GEO/SRA 海量公开 RNA-seq，定量成**基因 × 样本的 count**，是表达量的来源。

| 数据字典序号 | 字段 | 详细例子 | 说明 |
| :--- | :--- | :--- | :--- |
| 1 | ProjectID | `GEO` | 数据来源编号（ARCHS4 源自 GEO/SRA） |
| 3 | sample | `GSM6998321` | 样本编号 |
| 4 | count | `12` / `3` / `0` | 原始 read 计数 |
| 5 | tpm | `4144.2`（TPM） | 每百万转录本数 |
| 10 | samples_instrument_model | `Illumina HiSeq 2500` | 测序仪器型号 |
| 11 | samples_molecule_ch1 | `polyA RNA` / `total RNA` | 文库分子类型 |


**数据长这样（count 表达矩阵，行=基因，列=样本）**：

```text
gene/样本             GSM6998321  GSM6998322  GSM6998323  GSM6998324
ENSG00000004059           12           0           5           8
ENSG00000003056            3           8           0           1
ENSG00000173153            0           0           1           0
ENSG00000004478           22           4           0           6
```

> 另外，ARCHS4 表达数据**自带样本元数据（meta）**，用于批次信息整理（对应数据字典 1/3/10/11）。

**meta 信息长这样（样本元数据）**：

```text
sample         ProjectID   samples_instrument_model   samples_molecule_ch1
GSM6998321     GEO1        Illumina HiSeq 2500        polyA RNA
GSM6998322     GEO1        Illumina HiSeq 2500        polyA RNA
GSM6998323     GEO2        Illumina NovaSeq 6000      total RNA
GSM6998324     GEO2        Illumina NovaSeq 6000      total RNA
```

### 3. GTEx —— 基因共表达图

**GTEx**（Genotype-Tissue Expression，https://gtexportal.org/ ）：人类多组织正常组织表达图谱，用于**计算基因共表达相关性**、构建基因图。

| 数据字典序号 | 字段 | 详细例子 | 说明 |
| :--- | :--- | :--- | :--- |
| 12 | gene1-gene2-correlation | `ENSG00000000003-ENSG00000102362-0.7599` | 两基因共表达相关系数 |

> 说明：GTEx v10 表达值两两基因算相关性，每基因取相关性 **Top 20** 邻居，构成基因图的边权重。


**数据长这样（gTEX_v10_top20.txt，真实前 5 行）**：

```text
gene1            gene2            correlation
ENSG00000000003  ENSG00000000003  1
ENSG00000000003  ENSG00000102362  0.7599
ENSG00000000003  ENSG00000197763  0.751
ENSG00000000003  ENSG00000198561  0.724
ENSG00000000003  ENSG00000130202  0.7205
```

### 4. TCGA —— 癌症分类 + 生存数据 + 表达

**TCGA**（The Cancer Genome Atlas，https://www.cancer.gov/ccg/research/genome-sequencing/tcga ）：癌症基因组图谱。TCGA 同时提供了**三类**我们用到的重要数据：

| 数据类型 | 数据字典序号 | 字段 | 详细例子 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| 癌症分类标注 | 13 | disease name | `BRCA` / `LUAD` / `ACC` / `COAD` / `KIRC` | 33 类癌种的疾病标签 |
| 生存数据 | 14 | Time | `1355.0`（天） | 生存/随访时间，须标单位 |
| 生存数据 | 15 | State | `0`（存活）/ `1`（死亡） | 生存状态标签 |
| 样本 | 3 | sample | `TCGA-OR-A5J1-01` | TCGA barcode（样本编号） |
| **表达（mRNA）** | 4/5 | count / tpm | `12` / `4144.2` | TCGA mRNA 表达数据（我们用到了，见下方说明） |

> **TCGA mRNA 表达**：TCGA 提供每个肿瘤样本的 mRNA 表达谱（RNA-seq count / TPM），我们也用到了——它与 ARCHS4 同源的"表达矩阵"元素（总表 4/5）在此合并，但在 TCGA 语境下这类表达来自 **TCGA RNA-seq**。

**TCGA 数据的获取方式**（三种均可）：

1. **官网下载**：GDC Data Portal（https://portal.gdc.cancer.gov/ ）直接下载表达量、临床等文件；
2. **R 语言下载**：如 `TCGAbiolinks`、`curatedTCGAData`、`TCGA-assembler` 等 R 包一键拉取；
3. **别人整理好的**：公开的 TCGA 整理版（如 `UCSC Xena`、`cBioPortal`、前处理的表达矩阵/生存表）。

**数据长这样（TCGA 疾病/生存/表达）**：

```text
# 疾病分类标签（disease.anno）
sample_id         disease
TCGA-OR-A5J1-01   ACC
TCGA-OR-A5J2-01   ACC
TCGA-XX-A001-01   BRCA

# 临床生存（clinical.anno：Time/State）
sample_id         Time     State
TCGA-OR-A5J1-01   1355.0   1
TCGA-OR-A5J2-01   1677.0   0

# 表达（mRNA count/TPM，行=基因 列=样本）
                TCGA-OR-A5J1-01  TCGA-OR-A5J2-01
ENSG00000004059       12               5
ENSG00000003056        3               8
```

### 5. DiSignAtlas —— 疾病签名图谱

**DiSignAtlas**（http://www.inbirg.com/disignatlas/ ）：基于 bulk 与单细胞转录组的人/小鼠**疾病签名图谱**，提供疾病-样本的签名数据，用于疾病标注。

| 数据字典序号 | 字段 | 详细例子 | 说明 |
| :--- | :--- | :--- | :--- |
| 3 | sample | `GSM6998321` | 样本编号 |
| 13 | disease name | `COVID-19` / `Asthma` | 疾病签名标签 |

### 6. GDSC —— 药物敏感性（含表达数据）

**GDSC**（Genomics of Drug Sensitivity in Cancer，https://www.cancerrxgene.org/ ）：癌细胞系 × 药物的药敏库。GDSC **既有药物敏感性数据，也有细胞系的表达数据**（后者在总表中与通用表达合并，此处单独说明）。

| 数据类型 | 数据字典序号 | 字段 | 详细例子 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| 细胞系 | 16 | Cell Line Name | `OVCAR-3` / `A549` | 细胞系展示名（对应表达谱） |
| 药物 | 17 | Compound Name | `5-Fluorouracil` / `AGI-5198` | 药物名 |
| 药物 | 18 | smiles | `C1=C(C(=O)NC(=O)N1)F` | 药物 SMILES |
| 药敏标签 | 19 | IC50 | `6.4066`（µM） | 半数抑制浓度 |
| **细胞系表达** | 4/5 | count / tpm | （GDSC 细胞系表达谱，总表 4/5 合并） | GDSC 也提供细胞系 mRNA 表达（RNA-seq） |

**数据长这样（drug_response_prediction_IC50，真实前 4 行）**：

```text
Cell Line Name  Drug Name          smiles                 IC50     AUC     Max Conc
OVCAR-3         (5Z)-7-Oxozeaenol  C[C@H]1C/C=C\C(=O)...  1.5297   0.7785   10.0
OVCAR-3         5-Fluorouracil     C1=C(C(=O)NC(=O)N1)F    6.4066   0.9847   32.0
OVCAR-3         AGI-5198           CC1=CC=CC=C1C(C(=O)...  4.0160   0.9568   10.0
A549            PLX-4720           CNC(=O)c1ccc(F)...      2.10     0.82     10.0
```

> GDSC 除了药敏标签，**也提供细胞系的表达数据**（对应数据字典 4/5，总表中与通用表达合并）。

**细胞系表达矩阵长这样**：

```text
                OVCAR-3    A549      MCF7
ENSG00000004059   8.1       3.2       6.0
ENSG00000003056   2.0       7.5       0.5
ENSG00000173153   4.4       9.0       1.2
```

### 7. LINCS —— 药物扰动（含表达数据）

**LINCS**（Library of Integrated Network-based Cellular Signatures，https://lincsproject.org/ ）：细胞扰动签名库（L1000），记录**药物扰动前后的基因表达**。LINCS 的核心就是表达数据（扰动签名），在总表中与通用表达合并，此处单独说明。

| 数据类型 | 数据字典序号 | 字段 | 详细例子 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| 样本 | 3 | sample_id | `CPC016_SKB_24H_X1_B7` | 扰动/对照样本 |
| **扰动表达** | 4/5 | count / tpm | `13.42` / `15.00`（log1p TPM） | 药物扰动后的基因表达（L1000 签名） |
| 药物 | 20 | dose | `10.0`（µM） | 药物剂量 |
| 药物 | 21 | pert_time | `24`（h） | 扰动时间 |
| 药物 | 22 | pert_type | `trt_cp` / `ctl_vehicle` | 扰动类型（化合物/对照） |

**数据长这样（扰动样本 obs + 表达，真实前 4 行）**：

```text
sample_id               SMILES(截断)                dose    pert_iname      cell_type  pert_type  split
DOSBIO002_MCF7_24H_X    C[C@H](NC(=O)C[C@@H]...      10.08   BRD-K40506152   MCF7       trt_cp     train
CPC016_SKB_24H_X1_B7    O=S(=O)(N1CCNCC1)c1c...      10.0    BRD-K72462751   SKB        trt_cp     test
CPC010_VCAP_24H_X5_F    Cc1ccc(CSc2nnc(-c3cc...      10.0    KU-C103898N     VCAP       trt_cp     valid
CPC004_PC3_24H_X4_B4    C[C@@H]1O[C@@H](O[C@...      10.0    ouabain         PC3        trt_cp     train

# 扰动/对照表达（log1p TPM）
                g1     g2     g3     g4
sample1        0.00   0.00   13.42  0.00
control1       0.00   0.00   15.00  0.00
```

### 8. DepMap —— 基因必需性

**DepMap**（Cancer Dependency Map，https://depmap.org/ ）：Broad 的癌细胞系必需性图谱。

**相关字段**

| 数据字典序号 | 字段 | 详细例子 | 说明 |
| :--- | :--- | :--- | :--- |
| 23 | 必需性标签 | `-1.677419355` | CRISPR 必需性评分 |

> 说明：DepMap 本身提供的是**基因必需性数据**（CRISPR 敲除筛选评分），不直接提供表达矩阵；细胞系的表达谱来自 **CCLE**（见 ARCHS4 / 表达数据）。

**标签（基因必需性评分）**：

```text
DepMap_ID     gene              essentiality
ACH-000820    ENSG00000004059   -1.677
ACH-000618    ENSG00000004059   -0.520
ACH-000820    ENSG00000173153    0.310
```


---

## 下游任务一览

| 任务 | 用到的最小单元 | 输出指标 |
| :--- | :--- | :--- |
| disease-anno 疾病标注 | 1,2,3,4/5,13 | 加权 F1 / ROC / UMAP |
| survival 生存预后 | 1,2,3,4/5,13,14,15 | AUROC / AUPRC |
| GDSC 药敏 | 2,3,16,17,18,19 | PCC / SCC |
| LINCS 药物扰动 | 2,3,4/5,17,18,20,21,22 | PCC / SCC + 散点 |
| impute 插补 | 2,3,4/5,10,11 | PCC / MLM Loss / 补全矩阵 |
| DepMap 必需性 | 2,3,23 | PCC / SCC |

---

## 数据形态处理（标准）

```text
count / TPM → ENSG107 canonical → log1p(TPM)
```

- TPM 只 log1p，不二次归一
- 基因顺序 = ESM 嵌入序 = 共表达图序 = 表达矩阵列序，**不可重排**
- 批次校正：`仪器_分子` → batch code（0~53，unknown=53）

---

## 真实结果示例

**1. LINCS 药物扰动（split 全量 15707 扰动样本）**

```text
pcc 0.8095  |  scc 0.8018
```

**2. impute 掩码评估**

| mask 比例 | MLM Loss(MSE) | Pearson r |
| :--- | :--- | :--- |
| 0.10 | 0.1961 | 0.9588 |
| 0.15 | 0.1861 | 0.9598 |
| 0.30 | 0.4376 | 0.9168 |
| 0.60 | 3.8852 | 0.6137 |

---

## 快速开始

```bash
conda env create -f environment.yml
conda activate gtf-study
# 各任务脚本见 scripts/README.md
```

---

## 仓库结构

```text
.
├── README.md              # 本文档
├── LICENSE                # MIT
├── environment.yml
├── docs/data-dictionary.md
├── examples/gene_info_sample.csv
└── scripts/README.md
```

---

## 引用

- ARCHS4, Ensembl, GTEx, TCGA, GDSC, LINCS, DepMap

---

## License

[MIT](LICENSE)
