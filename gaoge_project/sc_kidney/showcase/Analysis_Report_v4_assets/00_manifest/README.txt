path_mapping.csv 说明
=====================
old_relative_path : scRNA_pipeline_output_bak 下的相对路径
new_relative_path : scRNA_pipeline_output 下的标准相对路径
stage             : 01_seurat / 02_downstream / 03_extended / 04_reports / external_or_not_generated
exists_in_bak     : 旧结果是否存在该文件
exists_in_new     : 新结果是否存在该文件

status 取值：
  matched                 : 新旧两侧都存在（可用于逐文件比对）
  new_only                : 仅新结果存在（新增产物或 04_reports）
  missing_in_new          : 旧结果存在，但新结果尚未生成（流程未跑完或未执行对应阶段）
  not_in_standard_layout  : 旧目录中不属于标准 50mt 分析链路的文件（cellranger / Report / 人工导出 / 报告包等）

说明：以下历史重复/备份目录不参与比对：
  downstream_analysis_50mt/WT_merge_vs_Tg_merge/{94_*,95_*,96_*}
  downstream_analysis_50mt/TGWT_merge_Extended/96_Trend_GeneClusters_ManualRes_bak

生成命令：
  Rscript manifest/generate_path_mapping.R --bak_root <bak> --new_root <new> --mt_tag 50mt
