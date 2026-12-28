# 数据字典（完整版）

> GluTransFormer 下游任务统一数据契约：把每个输入文件拆到最小单元。

## 一、统一最小单元表（23 个元素）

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

## 二、标准格式说明

| 元素 | 标准格式 / 来源 / 规则 |
| :--- | :--- |
| ProjectID | 数据来源标识：GEO 系列号（GSExxx）、TCGA 项目、DiSignAtlas 等 |
| ensg_id | Ensembl 107，去版本号，20023 canonical 编码蛋白基因 |
| sample | 表达矩阵列名，与批次信息 Sample 完全一致 |
| count | kallisto 原始 count，非负整数；count→TPM→log1p 后才进模型 |
| tpm | TPM = count/(长度kb) → 逐样本求和(0→1e-6) → ×1e6；进模型前 log1p |
| gene_length | Ensembl107，bp 整数；count→TPM 长度归一必需 |
| ensp_id | Ensembl 蛋白 ID，蛋白特征索引 |
| Sequence | Ensembl 氨基酸序列，供 ESM-2 生成蛋白嵌入（模型侧） |
| protein_length | 蛋白氨基酸数，整数 |
| samples_instrument_model | 来自 SRA/GEO 元数据；与 samples_molecule_ch1 拼接 |
| samples_molecule_ch1 | 来自 SRA/GEO 元数据；`仪器_分子` 查表得 batch code（0~53，unknown=53） |
| gene1-gene2-correlation | GTEx v10 算两两相关性，每基因 Top20000 邻居，构成基因图边权重 |
| disease name | TCGA 用缩写（BRCA/LUAD/COAD/ACC…）；建议对齐 DO/MeSH |
| Time | 生存/随访时间，必须显式标注单位（天/月/年） |
| State | 0=存活，1=死亡 |
| Cell Line Name | CCLE 展示名（A549/OVCAR-3），跨库对齐用 ACH ID / COSMIC ID |
| Compound Name | 药物名（GDSC/LINCS） |
| smiles | RDKit canonical（isomeric）SMILES；→ FCFP4 × log10(dose+1) |
| IC50 | 半数抑制浓度（µM），值越小药效越强 |
| dose | 药物剂量（µM），指纹按 log10(dose+1) 加权 |
| pert_time | 扰动时间（h），如 24 |
| pert_type | trt_cp（化合物处理）/ ctl_vehicle（溶剂对照） |
| 必需性标签 | DepMap CRISPR 必需性评分（DepMapID 维度） |

## 三、元素 → 任务映射

| 任务 | 用到的最小单元 |
| :--- | :--- |
| disease-anno | 1,2,3,4/5,13 |
| survival | 1,2,3,4/5,13,14,15 |
| GDSC | 2,3,16,17,18,19 |
| LINCS | 2,3,4/5,17,18,20,21,22 |
| impute | 2,3,4/5,10,11 |
| DepMap | 2,3,23 |
