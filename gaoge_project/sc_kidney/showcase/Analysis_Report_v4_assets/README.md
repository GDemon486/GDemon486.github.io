# Analysis_Report_v4 资源说明

本目录是 `Analysis_Report_v4.html` 的**专用绘图资源副本**，用于让报告脱离原始分析输出目录后仍可独立打开。

## 目录对应关系

| 本目录 | 原始位置 |
|---|---|
| `01_seurat/` | `scRNA_pipeline_output/01_seurat/`（各样本 QC、降维、聚类图与 marker 表） |
| `02_downstream/` | `scRNA_pipeline_output/02_downstream/`（merge 整合、cluster-marker 主注释、单样本/merge metadata、scVI 归档 UMAP） |
| `03_extended/` | `scRNA_pipeline_output/03_extended/`（比例、Merged DotPlot、Trajectory 90、91/92 子聚类、扩展 DEG 与富集、WT vs Tg、96 趋势） |
| `03_extended_scvi_based/` | 同上，scVI 归档版本（报告顶部“归档”切换使用） |
| `00_manifest/README.txt` | 新旧路径映射说明 |
| `cellranger_metrics_combined.csv` | 上级目录 `GaoGe_project/cellranger_metrics_combined.csv` |

内部相对路径与原始输出目录一致，仅复制了 HTML 实际引用的 PDF/CSV/TXT。

## 使用方式

- 打开上一级目录中的 `Analysis_Report_v4.html`；HTML 头部通过 `<base href="Analysis_Report_v4_assets/">` 将全部相对路径解析到本目录。
- 迁移时请把 `Analysis_Report_v4.html` 与本目录**一起**拷贝，保持同级关系。

## 未包含的内容

- `*.rds` 注释对象（`TGWT_merge_annotated.rds` 等，约 760 MB）体积过大，未复制；报告中对应下载链接已移除。
- `notuse/`、`03_extended_new_annotation_20261205_200657/` 等弃用结果不引用、不复制。
- 93 / 94 / 95 手动分辨率结果本轮不展示，未复制。

## 更新方式

结果重跑后，重新同步本目录：按报告引用的相对路径（与 `scRNA_pipeline_output` 相同的结构）覆盖复制对应文件即可；新增/删除的图会自动由报告的可用性判断显示或隐藏。
