# Scripts（下游任务运行入口）

> 说明型占位：示例命令与输入输出，见根 [README](../README.md)「快速开始」。

| 脚本 | 任务 | 关键参数 |
|---|---|---|
| run_lincs.py | LINCS 药物扰动表达预测 | --eval-mode full/split、--api-url、--api-key、--max-samples |
| run_gdsc.py | GDSC IC50 预测 | --pooling-method mean/max、--api-url、--api-key |
| run_disease_anno.py | 疾病标注 | --data-source tcga/disignatlas、--input-type |
| run_survival.py | 生存预后 | --data-source tcga、--input-type |
| run_impute.py | 掩码/补缺失 | --mode mask/impute、--mask-rate、--input-type |
| run_depmap.py | 基因必需性 | --cell-lines ACH-... |

## 统一约定

- 表达输入：count 或 TPM → ENSG107 canonical → log1p(TPM)
- 模型走 API：跑前 GET /health 探测连通
- TPM 只 log1p，不二次归一
- 数据字典见 docs/data-dictionary.md
