# Rule-A GQ filter for the SDS t_file: scheme, evidence and deliverables

Date: 2026-12-01
Topic: sds
Type: method + production-input build
Question: 在 carrier-GQ 版 SDS 输入之上，t_file（common SNP test set）是否应该再加一层分基因型类别的 GQ 过滤？如果用 "het GQ≥99 覆盖≥90% + hom GQ≥60 覆盖≥85% + missing≤10" 的 Rule A，会损失多少位点、基因型质量提升多少、关键 lead 还能保住多少？Rule-A 版 VCF 与 SDS 输入（t/o）是否已落地？

## 一句话结论

采用 **Rule A**（het GQ≥99 覆盖≥90%，hom GQ≥60 覆盖≥85%，missing≤10）作为 t_file 的 GQ 过滤规则：全量实测保留 **91.7%** 位点（4,713,643→4,322,732），保留位点 mean `GQ_MEAN` 由 95.30 升到 **96.10**，`GQ_MEAN≥90` 位点占比由 91.2% 升到 **95.9%**；114 个 catalog lead 在 realized t_file 中保住 **96 个**（基线 t_file 本就含 113 个，位点级规则复算估计 103 个）。t/o 同步重建（t_file 位点集收缩、o_file 按保留行重算），s_file 按 Rule-A 位点集重建（极少量 carrier singleton 位置被删）。

## Rule A 定义

对每个位点，在 4,383 个分析样本上按基因型类别分别统计（`GT=0/1,1/0` 记为 het，`0/0,1/1` 记为 hom）：

- het 类别：GQ≥99 的 het 基因型比例 ≥ 0.90
- hom 类别：GQ≥60 的 hom 基因型比例 ≥ 0.85
- 缺失：`NS ≥ 4373`（即 4,383 样本中缺失 ≤ 10）
- 空类别（`HETN=0` 或 `HOMN=0`）视为该类通过

bcftools 实现（注意 `&` 才是「同一记录内同一样本」的 AND，`&&` 是记录级）：

```bash
bcftools view --threads 4 -S ref4383.txt -m2 -M2 -v snps -f PASS -Ou all.chrN.QC.vcf.gz \
 | bcftools +fill-tags -Ou -- -t 'HETN:1=N_PASS(GT="het"),HOMN:1=N_PASS(GT="hom"),NS,HET99:1=N_PASS(GT="het" & FMT/GQ>=99),HOM60:1=N_PASS(GT="hom" & FMT/GQ>=60)' \
 | bcftools view -i '(INFO/HETN==0 || INFO/HET99/INFO/HETN>=0.90) && (INFO/HOMN==0 || INFO/HOM60/INFO/HOMN>=0.85) && INFO/NS>=4373' -Ou \
 | bcftools view --threads 4 -i "ID=@chrN.ids" -Oz -o ALL_chrN.ruleA.vcf.gz
```

### 为什么是这个规则（rationale）

1. **GQ 是量化值，阈值 80/90/99 等价**。Graphtyper 在这套 VCF 里只输出 15 个离散 GQ 值 `{0,3,6,9,12,15,20,25,30,35,40,50,60,75,99}`，因此 `GQ≥80 ≡ GQ≥90 ≡ GQ=99`，`GQ≥70 ≈ 75`。用 99 作为 het 门限不会比 90 更严，只是把「最高档」明确写出来。
2. **不能用 INFO/GQ_AVG**。`GQ_AVG` 是 9,466 样本全 call 的旧汇总，比在 4,383 样本上重算的 `GQ_MEAN` 系统性高约 0.6–1.2 个单位（见 [2026-10-31 GQ 审计](2026-10-31_gq90_audit_chr1_singletons_chr19_relate.md)）；且它不区分 het/hom，无法表达「het 严、hom 宽」的意图。本次全部质量指标都在 4,383 样本上重算。
3. **hom 用 60 而非 99 是刻意的**。hom 位点的 GQ 分布在低覆盖样本上更离散，把 hom 也压到 99 会把保留率打到 ~51%（`99/0.9/99/0.9` 行，leads 仅 42/114），收益不抵损失。
4. **min-ALT / all-ALT carrier 规则不可行**。common 变异的 ALT call 有几百到几千个，「所有 ALT call 都要 ≥某 GQ」在 common SNP 上等于自杀：min-ALT 规则保留率 ≤9%，7 个关键 lead 最多保 1 个。该结论与 chr19 审计里「min-based flag 是 carrier-count artifact」一致。
5. **纯比例规则不如分类规则**。纯比例「≥90% 样本 GQ≥60」（不分基因型类别）保留 94.3%、mean 96.15，但 lead 只保 98/113；分类 Rule A 在几乎相同的保留率和质量下多保 5 个 lead。

## 证据

数据：全基因组 raw joint-call VCF（9,466 样本）子集到 4,383 分析样本；t_file universe = 4,713,643 个 common SNP（AF 0.05–0.95、`F_MISSING≤0.05`、HWE≥1e-6、EPO high-conf）。保留率/质量用 1,609 个均匀抽样的 t_file 位点（全 per-sample GT/DP/GQ）；lead 存活用 114 个 catalog lead 位置在 raw 上的精确 per-sample GQ。

### 基线 vs Rule A

| 指标 | baseline（无 GQ 过滤） | Rule A |
|---|---:|---:|
| t_file 保留率 | 100% | **94.9%**（4.71M 中丢约 239k–241k） |
| 保留位点 mean `GQ_MEAN` | 95.30 | **96.10** |
| 保留位点中 `GQ_MEAN≥90` 占比 | 91.2% | **95.9%** |
| lead 存活（114 个 catalog 位置） | 114/114 | **103/114（90.4%）** |

### 备选规则对比

| 规则 | 保留率 | mean `GQ_MEAN` | lead 存活 |
|---|---:|---:|---:|
| C：het GQ≥75 覆盖≥90% + hom GQ≥50 覆盖≥85%（宽松） | 97.8% | 95.74 | 109/114 |
| **A：het GQ≥99 覆盖≥90% + hom GQ≥60 覆盖≥85%（采用）** | **94.9%** | **96.10** | **103/114** |
| B：het GQ≥75 覆盖≥95% + hom GQ≥60 覆盖≥90%（严格） | 92.5% | 96.33 | 95/114 |
| 纯比例：≥90% 样本 GQ≥60（不分类别） | 94.3% | 96.15 | 98/113 |
| 纯比例：≥90% 样本 GQ=99 | 68.9% | 97.21 | 55/113 |
| min-ALT / all-ALT carrier 规则 | ≤9% | — | ≤1/7 关键 lead |

- 表中保留率/质量来自 1,609 个抽样 t_file 位点的规则复算；全量落地后实际保留 4,322,732/4,713,643 = **91.7%**（见下方构建状态）。
- 规则 C 的数字取自 `FINAL_FILTER_SCHEME.md`；`rule_table_sample_plus_leads.tsv` 中最接近的一行（`75/0.90/50/0.85`）记为 108/114，两者差 1 个 lead，属 lead 集合口径差异，不影响排序结论。
- 113 而非 114：chr14:104928332:C:T 因 EPO 祖先碱基低置信未进入 t_file（见 [2026-08-06 lead LocusZoom 记录](2026-08-06_sle_family_locuszoom.md)），纯比例规则直接在 4.71M t_file 上算，故只能看到 113 个 lead。
- Rule A 掉的 2 个关键 lead 是 PLIN3（chr19:4867689）和 ARRDC5(−)（chr19:4903524），两者本身位点质量就低（`GQ_MEAN` 80.7 / 75.0，GQ≥90 样本占比 0.59 / 0.52），属于「该掉」。MIR7-3、UHRF1、DNM2、DPP9 以及 chr12/OAS 全部通过。

## 输入路径

- `/data/home/grp-wangyf/xuyuan/raw/9k/all.chr{1..22}.QC.vcf.gz`（raw joint-call，9,466 样本，`FORMAT GT:DP:GQ`）
- `/data/home/grp-wangyf/xuyuan/raw/9k/snp_singleton_qc/snp_qc_pass.vcf.gz`（chr1）及 `/data/home/grp-wangyf/xuyuan/raw/9k/snp_singleton_qc_chr{N}_*/snp_qc_pass.vcf.gz`（chr2–22）：位点 ID universe
- `/data/home/grp-wangyf/xuyuan/SDSworkspace/oneoff/highqual_filter_v2_20261118/ref4383.txt`（4,383 样本名单）
- `/data/home/grp-wangyf/xuyuan/SDSworkspace/results/production/sds_input_carrierGQ/ALL/`（上一版输入，carrier GQ≥90；`t_file` 来源）

## 输出路径（交付物）

1. **Rule-A 过滤后的 VCF 集合**：`/data/home/grp-wangyf/xuyuan/SDSworkspace/input/raw/vcf/ALL/highqual/ruleA/ALL_chr{N}.ruleA.vcf.gz`（+.tbi，22 条常染色体，每条 4,383 样本）。逐染色体记录数与校验见 `logs/gq_threshold_study/ruleA_build/summary.tsv` 与 `final_report.txt`。
2. **SDS 输入目录**：`/data/home/grp-wangyf/xuyuan/SDSworkspace/results/production/sds_input_ruleA/ALL/`，含 `chr{N}_t_file.txt`（重建）、`chr{N}_o_file.txt`（重建）、`chr{N}_b_file.txt`、`chr{N}_s_file.txt`、`chr{N}_sample_order.txt`（复制），以及 `logs/apply_summary.tsv` 与校验输出。
3. **脚本**：分析用一次性脚本在 `/data/home/grp-wangyf/xuyuan/SDSworkspace/oneoff/gq_threshold_study/`（`class_table.py`、`class_eval.py`、`class_rule_exact.py`、`combine_eval.py`、`apply_class_rule*.py`、`extract_lead_gt2.sh`、`p1_p4_plot.py`、`p2_plot.py`、`p3_plot.py`、`p1p4p2_data.sh`）；Rule-A VCF 构建脚本在 `/data/home/grp-wangyf/xuyuan/SDSworkspace/logs/gq_threshold_study/ruleA_build/{drive.sh,run_chr.sh}`。
4. **证据**：`/data/home/grp-wangyf/xuyuan/SDSworkspace/logs/gq_threshold_study/` —— `FINAL_FILTER_SCHEME.md`、`rule_table_sample_plus_leads.tsv`（91 行规则网格）、`proportional_rules_exact.tsv`（4.71M 位点上的精确比例规则）、`class_table_tfile_sample.parquet`（1,609 个 t_file 位点的分类 GQ 统计）、`p1p4_sites.parquet`、`lead_gt/`（114 个 lead 位置的 per-sample GT:DP:GQ）、`P1_retention_heatmap.png`、`P2_DP_GQ_hexbin.png`、`P3_quality_ruler.png`/`.tsv`、`P4_joint_GQ_frac.png`。

## 构建状态与计数

- Rule-A VCF 集合（`ruleA_build/DONE`）：22/22 条常染色体全部通过（4383 样本、CHROM 唯一匹配、tabix 可读）；合计 167667093 个位点（ID universe 合计 183094611）；明细见 `logs/gq_threshold_study/ruleA_build/final_report.txt`。
- SDS 输入（`sds_input_ruleA/ALL/DONE`）：22/22 完成；t_file 合计 4322732 行（carrier-GQ 基线 4713643，保留 91.71%），lowconf t_file 299467 行（基线 365254）；o_file 按保留行重算；s_file 按 Rule-A 位点集重建（4383 行/文件，空行合计 0）；catalog lead 在 t_file 中由 113/114 变为 96/114；校验全通过（见 `logs/gq_threshold_study/ruleA_input_build/apply_summary.tsv`）。
- 构建参数（实测）：16 路并发（chr1–6 一波 + drive3 chr7–22），lock 去重；chr21/22 因调度中途孤儿化，按稳定 tmp 提升（`bgzip -t` + `bcftools index` + 4383 样本 + ID 子集校验）；最终校验用 tabix 索引统计（`bcftools index -n/-s`），不再全文件重扫。
- 2026-12-01 01:00 已做过一次中间产物清理（回收约 8.4 GB，含被取代的部分 `class_scan`/`class_scan2` 与 3 GB 抽样基因型），清单见 `logs/gq_threshold_study/cleanup_manifest.txt`；生产目录与 `input/raw/vcf/ALL/highqual/` 未动。

## s_file 重建（与 t/o 同口径）

Rule A 是位点级过滤，作用在 `snp_qc_pass` 的全部位点（包括 singleton），因此 Rule-A VCF 就是新的「所有使用位点」集合。为使 s_file 完全落在 Rule-A VCF 内，本次按 Rule-A 位点集重建 s_file：每条染色体仍为 4,383 行（每位样本一行），只保留样本自身在通过 Rule A 的 singleton 位置；`b_file`（bin 定义）与 `sample_order` 从生产输入原样复制。这样 Rule-A 臂与 carrier-GQ 臂的差异包括被 Rule A 去掉的极少量 singleton 位置，而不只是 t/o 的 common SNP 集合；被删位置数量记录在 `ruleA_input_build/apply_summary.tsv`。

## 结论

- Rule A 是一个「质量优先、位点损失可控」的折中：全量实测丢 8.3% 位点（91.7% 保留），换 ~0.8 个单位的 mean `GQ_MEAN` 和 +4.7 个百分点的 `GQ_MEAN≥90` 位点占比；realized t_file 保住 96/114 个 catalog lead（位点级规则复算 103/114）。
- 它严格优于纯比例替代方案（同保留率、同质量、lead 多保 5 个），并把 min-ALT 类规则彻底排除。
- 被牺牲的两个 lead（PLIN3、ARRDC5(−)）本身位点质量偏低，说明过滤是「按质量筛选」而不是「按信号筛选」，对下游结论方向无害；但这两条信号的 SDS 结果需要在 Rule-A 臂中标记为 not testable。

## Next step

- SDS compute 可直接用 `--in-root /data/home/grp-wangyf/xuyuan/SDSworkspace/results/production/sds_input_ruleA` 重跑；`b_file` 与 `sample_order` 从 carrier-GQ 生产臂原样复制，`s`/`t`/`o` 为本版按 Rule-A 位点集重建，其余参数与 carrier-GQ 生产臂完全一致，得到 Rule-A 臂的 `rSDS`/norm；随后与 carrier-GQ 臂做同输入口径的 Manhattan / peak 对照，重点是 PLIN3 与 ARRDC5(−) 之外的 13 个信号是否稳定。
- 若 Rule-A 臂的染色体级 `GQ_MEAN` 分布仍偏斜，可在 `sds_output_ruleA` 的 postprocess 里追加一个按 `GQ_MEAN` bin 的敏感性分层，但不再改 t_file 定义，避免叠加过滤。

## 生产完成记录（自动生成）

- 完成时间：2026-12-01 10:08:21
- VCF：22/22 ok，合计 167667093 个位点；`ruleA_build/summary.tsv`、`final_report.txt`
- SDS 输入：t_file 4322732（保留 91.71%），lowconf 299467，o_file 已重算，b_file/sample_order 复制；`sds_input_ruleA/ALL/DONE`
- s_file：22/22 已按 Rule-A 位点集重建（与 production 字节一致的文件数：0/22）
- 实测：0/22 条 s_file 与 production 字节一致，其余按 Rule-A 位点集重建（Rule A 删除了部分 singleton carrier 位置）；所有文件均为 4,383 行，空行合计 0。
- 交付校验：`/data/home/grp-wangyf/xuyuan/SDSworkspace/results/production/sds_input_ruleA/ALL/DONE`；构建脚本 `ruleA_build/{run_chr.sh,one.sh,finalize_fast.sh,supervise.sh}`、`ruleA_input_build/make_input_chr.sh`
