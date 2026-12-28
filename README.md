<div align="center">

# GluTransFormer Downstream Study

**基于 Bulk 转录组预训练模型的 6 类下游任务：统一数据字典 + 任务示例 + 真实结果**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)]()
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-orange.svg)]()
[![Data](https://img.shields.io/badge/Data-ARCHS4%2FEnsembl%2FGTEx%2FGDSC%2FLINCS%2FDepMap-important.svg)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)]()

</div>

---

## About

本项目围绕 **GluTransFormer（BulkFormer2）** 这一 bulk 转录组预训练模型，整理了一份**统一的输入数据字典（最小单元表）**，并示范它能支撑的 6 类下游任务：**疾病标注 / 生存预后 / 药敏 / 药物扰动 / 插补 / 基因必需性**。

一句话：**用一张最小单元表统一描述所有任务的数据输入，再分别跑 6 类下游。**

---

## 一、统一数据字典（最小单元表）

> 所有下游任务的输入最终都能拆到下面这些最小单元，这是整个项目的数据契约。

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

### 字段来源速查

| 元素集 | 来源 | 说明 |
| :--- | :--- | :--- |
| ensg_id / gene_length / ensp_id / Sequence / protein_length | Ensembl（BioMart 107） | 基因/蛋白注释 |
| count / tpm / sample / ProjectID / instrument / molecule | ARCHS4 / GTEx / 用户 | 表达量 + 元数据 |
| gene1-gene2-correlation | GTEx v10 | 基因共表达图边权重 |
| disease name / Time / State | TCGA / DiSignAtlas | 表型/临床标注 |
| Cell Line Name / Compound Name / smiles / IC50 | GDSC | 药敏数据 |
| dose / pert_time / pert_type | LINCS | 药物扰动 |
| 必需性标签 | DepMap | CRISPR 必需性 |

---

## 二、下游任务一览（数据字典如何映射到任务）

| 任务 | 用到的最小单元 | 输出指标 |
| :--- | :--- | :--- |
| disease-anno 疾病标注 | 2,3,13（+4,5 表达） | 加权 F1 / ROC / UMAP |
| survival 生存预后 | 2,3,13,14,15 | AUROC / AUPRC |
| GDSC 药敏 | 2,3,16,17,18,19 | PCC / SCC |
| LINCS 药物扰动 | 2,3,4,5,17,18,20,21,22 | PCC / SCC + 散点 |
| impute 插补 | 2,3,4,5,10,11 | PCC / MLM Loss / 补全矩阵 |
| DepMap 必需性 | 2,3,23 | PCC / SCC |

---

## 三、数据形态处理（标准）

```
count / TPM → ENSG107 canonical → log1p(TPM)
```

- TPM 只 log1p，不二次归一
- 基因顺序 = ESM 嵌入序 = 共表达图序 = 表达矩阵列序，**不可重排**
- 批次校正：`仪器_分子` → batch code（0~53，unknown=53）

---

## 四、真实结果示例

**1. LINCS 药物扰动（split 全量 15707 扰动样本）**

```text
pcc 0.8095  |  scc 0.8018
```

**2. impute 掩码评估（不同掩码比例 → 还原能力）**

| mask 比例 | MLM Loss(MSE) | Pearson r |
| :--- | :--- | :--- |
| 0.10 | 0.1961 | 0.9588 |
| 0.15 | 0.1861 | 0.9598 |
| 0.30 | 0.4376 | 0.9168 |
| 0.60 | 3.8852 | 0.6137 |

---

## 快速开始

```bash
# 环境
conda env create -f environment.yml
conda activate gtf-study

# 数据准备（按数据字典）
python examples/prepare.py --gene-info bulkformer_gene_info_ensembl107.csv

# 下游任务（6 选 1）
python scripts/run_lincs.py         --eval-mode split --api-key KEY ...
python scripts/run_disease_anno.py  --data-source tcga ...
python scripts/run_survival.py      --data-source tcga ...
python scripts/run_gdsc.py          --pooling-method mean ...
python scripts/run_impute.py        --mode mask --input-type tpm ...
python scripts/run_depmap.py        --cell-lines ACH-000820 ...
```

---

## 仓库结构

```text
.
├── README.md              # 本文档（Study 主页）
├── LICENSE                # MIT
├── environment.yml        # 运行环境
├── docs/
│   └── data-dictionary.md # 数据字典（完整版）
├── examples/
└── scripts/
```

---

## 引用

- ARCHS4: Lachmann A. et al. *Nature Communications* 2018
- Ensembl: Cunningham F. et al. *NAR* 2022
- GTEx: The GTEx Consortium. *Science* 2020
- GDSC: Yang W. et al. *NAR* 2013
- LINCS L1000; DepMap (Broad); ESM: Lin Z. et al. *Science* 2023

---

## License

[MIT](LICENSE)

---

<div align="center">Made with ❤️ · 2026-12-28</div>
