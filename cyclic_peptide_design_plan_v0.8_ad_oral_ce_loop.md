# CD33 环肽计算设计计划书（AD 口服 · 纯干实验 + CADD 设计说明）

**项目代号：CD33-CP-AD-2026A**  
**版本：v0.8（适应症：阿尔茨海默病；给药：口服；纯 in silico + CADD 设计说明；新增 CE-loop 结构定位与参考肽面板）**  
**日期：2026-12-10**  
**依据：** `report.md` ＋ `cd33_patents.md` ＋ `cd33-cyclic-peptide.md` ＋ **`cd33_ce_loop_analysis.md`（5J06/7AW6 CE-loop 计算）** ＋ `CD33-cyclic-peptide-design-report.md §4`（参考肽专章）＋ `kg/` 环肽知识库 ＋ **CPDB（Cyclic Peptide DataBank，清华大学）** ＋ AD/CD33 文献（P22、CD33M/m、CD33–CLU、AL003）＋ `cyclic-peptide-design` 技能规范  
**边界：** **不做湿实验**；所有“验证”均为计算验证；透膜/BBB/口服结果为**预测值**；CADD 设计说明中的结合/功能判断为**计算假设**，必须与置信度、适用域和局限性一起交付。

---

## 0. 一页纸摘要

| 项目 | v0.8 内容 |
|---|---|
| **适应症 / 给药** | **阿尔茨海默病（AD）** / **口服（oral）**；目标是脑内微胶质 CD33 靶向、疾病修饰 |
| **项目性质** | **纯干实验（in silico only）**：不做合成、不做 SPR/细胞/动物实验；交付可被后续实验检验的序列、结构、预测与方法 |
| **靶点 / 机制** | CD33 / Siglec-3（P20138）微胶质抑制性受体；唾液酸结合（R119 为核心）；P22 小分子结合唾液酸口袋可促进 Aβ42 吞噬；CD33M 抑制、CD33m 促进吞噬；CD33–CLU、CD33–CD45 为 AD 相关通路；AL003 抗 CD33 抗体曾进 AD Phase 1、2022 年终止 |
| **交付物** | ① 环肽序列（含拓扑/化学/非天然修饰）；② 预测 3D 结构（apo + CD33 复合物）；③ **CADD 设计说明**（结合位点/作用方式/计算依据/方案比较/多工具一致性/相互作用/构象稳定性/关键残基）；④ **AD 口服/BBB 预测表**；⑤ 方法文档；⑥ 局限性/置信度报告；⑦ Top picks/Pareto 报告；⑧ **CE-loop 自源序列与参考肽面板**（`cd33_ce_loop_candidates.csv`、`reference_peptides.csv`） |
| **目标产品画像（TPP）** | **AD-ORAL（主）**：口服 F% + BBB Kp,uu + 微胶质 CD33 engagement 假设；**AD-BBB（备）**：非口服 BBB 穿透；**AD-ORAL-STAGE（分阶段）**：先口服外周暴露，再追脑暴露；不同阶段不同预测阈值 |
| **轨道** | **AD-1（主）** V-set 10C8/P22-overlap 表位（N20/F21/F44/P46–P48/Y49/Y50）；**AD-2（机制备份）** 唾液酸正构位点 R119/K126/Y127/S128/K130；**AD-3（探索，v0.8 重定义）** CE 模块 I176–G188 二聚界面（CE-2b 主 / CE-6 备选 / CE-1 对照）；**AD-4（骨架）** β-hairpin/cyclotide；IgC1 膜近端降级为 AD 非优先 |
| **结构依据** | **9VL2**（CD33 + Fab 10C8，3.18 Å）V-set 非唾液酸表位；**6D49/7AW6/5J06** P22/唾液酸位点；**5IHB** apo；Dodd 2026 CD33M 2:2 与 CD33–CLU |
| **参考肽面板（v0.8）** | 直接 CD33（10C8 CDR-H3 `SRFIGSYSHMDY`、ITIM 磷酸肽）；Siglec 家族（Sig9-PET `CARLSLSWRGLTLC`、Siglec-7 8c `SWCRPATVNC`）；AD 同轴（TREM2-6 `CRPAIAHIRTC`）；口服/BBB 基准（cyclosporine A、icotrokinra 等）；阴性（SigE、cp33） |
| **化学空间** | HT、SS、lactam、thioether、staple、TBMB、triazole、perfluoroaryl、oxime/hydrazone、β-hairpin/DST、cyclotide/knottin、DDMP；双环/多环/任意拓扑 |
| **非天然修饰** | D-AA、N-甲基、HYP、Pen、β/γ-AA、stapled AA、clickable AA、Sar/Aib/Nle/Orn/Dab/Dap；Agent 自主选择；**AD 口服优先 N-甲基/D-AA/Sar/Aib/小环** |
| **AI 主干** | 六骨架通道 ＋ **APCyc** → CyclicMPNN/LigandMPNN/PartiDesign → Protenix v2 + Boltz-2 + Mol-1 + OpenDDE 四臂共折叠 ＋ HADDOCK3；非标桥 Tier 2 物理轨 |
| **透膜/BBB/口服预测** | 2D 描述符（HBD/HBA/TPSA/NRotB/芳香/N-甲基/电荷）＋ 3D 构象集合（IMHB/3D-PSA/EPSA/chameleon）＋ ML 预测器（PerMM/PAMPA/Caco-2/MDCK/BBB score/B3DB/efflux）＋ 聚集（AP/SASA/CpHMD）；**AD-ORAL 需同时满足肠道吸收 + BBB + 低 efflux** |
| **CPDB** | 清华大学 **Cyclic Peptide DataBank**：二硫键环肽 3D 结构、序列、SS 连接、来源；用于骨架/结构基准与 SS 几何；**不含透膜/BBB/口服标签** |
| **计算周期/算力** | 约 10–14 周；**2600–5000 A100-hours** ＋ MD/物理 CPU |
| **首要风险/局限** | **口服+BBB 双重屏障**；AD 口服环肽成功率极低；AL003 Phase 1 后终止提示转化风险；CD33 功能复杂（激动/拮抗/价态）；微胶质毒性；预测器域移；CPDB 无 PK；无湿实验；结合/功能判断是计算假设；**CE 模块在二聚体中被埋藏、CE 序列为计算衍生、CD33–CLU 界面未解析** |
| **需要拍板** | ① AD-1 vs AD-2 优先级；② AD-ORAL vs AD-BBB 分阶段策略；③ 首轮化学臂；④ 口服+BBB 预测门槛与 CADD 证据等级；⑤ **AD-3 是否启动、CE-2b vs CE-6、二聚界面 stabilize vs disrupt** |

### v0.6 → v0.7 主要更新（AD 口服）

1. **适应症明确为 AD、给药明确为口服**：TPP 从通用 P1/P2/P3 改为 **AD-ORAL**（主）、**AD-BBB**（备）、**AD-ORAL-STAGE**（分阶段）；所有预测指标围绕“口服吸收 + BBB + 微胶质 engagement”。
2. **AD 机制与临床先例**：P22 结合唾液酸口袋促进 Aβ42 吞噬（Miles 2019）；CD33M 抑制/CD33m 促进吞噬；CD33–CLU、CD33–CD45 通路；AL003 抗 CD33 抗体 AD Phase 1、2022 年终止（提示转化风险）。
3. **轨道重排**：AD-1 V-set 10C8/P22-overlap（主）；AD-2 唾液酸正构位点（机制备份）；AD-3 CE-loop/CD33–CLU（探索）；AD-4 β-sheet 骨架；IgC1 膜近端降级（非 AD 功能优先）。
4. **AD 口服化学策略**：8–12 aa、2–4 N-甲基、1–3 D-AA、Sar/Aib/HYP、低 TPSA/HBD、IMHB、低 P-gp/BCRP、抗聚集；双环/订书优先于大骨架。
5. **AD 功能预测**：P22/3′-SL 竞争、10C8 竞争、CLU 竞争、二聚调控、Aβ 吞噬（仅假设）；功能证据等级 C/D 为主。
6. **新增 AD-ORAL 预测表**：口服 F% + BBB Kp,uu + efflux + 聚集 + 溶解度 + 蛋白酶稳定性；分阶段阈值。
7. **YAML 增加**：`indication: AD`、`route: oral`、`tpp: AD_ORAL`、`ad_context`、`bbb_goal: true`、`oral_goal: true`。
8. **风险增加**：口服+BBB 双重屏障、AL003 终止、CD33 功能双向性（block vs cluster）、微胶质毒性、AD 生物标志物不可预测。
9. **参考文献增加**：AL003/Alzforum、Miles 2019、CD33M/m、CD33–CLU、CD33–CD45、口服环肽先例。

### v0.7 → v0.8 主要更新（CE-loop 定位 + 参考肽面板）

1. **CE-loop 从“待定 170–190”升级为残基级定义**：5J06/7AW6/9VL2 结构 + PDB SHEET + Siglec-9 AF 叠合 → CE-loop 本体 A182–A184（`AAP`），可嫁接模块 I176–G188（`IFSWLSAAPTSLG`），扩展模块 P174–T192。
2. **关键机制修正**：CE 模块是 CD33 IgC1 βC–βC 二聚界面（I176–G188 埋藏 ≈547 Å²；P174–T192 ≈724 Å²；热点 I176/S178/L180/L187/R190），不是自由表面环。AD-3 的机制定位改为**二聚化调控**，不再按“CE-loop 直接结合 CLU”作为默认假设。
3. **新增自源环肽序列**：CE-1 `CAAPC`（loop-only 对照）、CE-2 `WLCAAPCSL`、CE-2b `IFSWLCAAPCSL`（AD-3 首选）、CE-3 `CPIFSWLSAAPTSLGPRTC`、CE-4/CE-5 骨架嫁接、CE-6 `CARLSLSWLSAAPC`（Sig9 骨架嵌合）。
4. **新增参考肽面板**：直接 CD33（10C8 CDR、ITIM、线性肽）、同家族 Siglec（Sig9-PET、Siglec-7 8c 等）、AD 同轴（TREM2-6/12）、口服/BBB 基准、竞争/阴性对照；明确“参考肽分四层，不可混为 CD33 阳性对照”。
5. **AD-3 campaign 重排**：AD3-CE1/CE2/CE2b/CE3/CE6；长度 5–19 aa；CE-1 为 loop-only 对照；CE-2b 为主，CE-6 为骨架嫁接备选。
6. **风险新增**：CE 模块在二聚体中被埋藏；无 CD33–CLU 复合物结构；CE 序列为计算衍生；二聚界面“稳定 vs 竞争”方向不确定。
7. **决策新增**：AD-3 是否启动、主序列 CE-2b vs CE-6、机制方向（stabilize vs disrupt）、参考肽面板是否纳入 Stage 0。

---

## 1. 交付物定义（本计划的核心）

### 1.1 序列交付

**文件：** `cd33_cyclic_peptide_sequences.csv`（UTF-8）

| 列 | 说明 |
|---|---|
| `candidate_id` | 唯一 ID（如 `CD33-AD1-BCY-001`） |
| `track` | A/B/D/E/F |
| `epitope` | A1/A2/B1/B2/B3/**D1a/D1b/D1c**/E1 |
| `sequence` | 天然氨基酸一字母；非天然残基用 `[HYP]`/`[NLE]`/`[D-ALA]` 等标注 |
| `sequence_smiles` | 含非天然/桥的完整 SMILES（可选；用于化学信息学） |
| `length` | 肽长 |
| `topology` | ht/sidechain_sidechain/head_sidechain/sidechain_tail/bicyclic/polycyclic/scaffold |
| `rings` | 环数、环大小、每条键的残基/原子 |
| `chemistry` | HT/SS/lactam/thioether/staple/TBMB/triazole/perfluoroaryl/oxime/... |
| `noncanonical` | 非天然残基/位置/N-甲基/D-AA |
| `tier` | 0/1/2 |
| `tpp_stage` | AD-ORAL / AD-BBB / AD-ORAL-STAGE |
| `ad_mechanism` | block / partial block / allosteric / cluster / **dimer_stabilize / dimer_disrupt**（计算假设） |
| `p22_competition_pred` | yes / no / partial（计算预测） |
| `design_method` | RFpeptides/BoltzGen/PartiDesign/APCyc/... |
| `root_backbone_id` | 骨架溯源 |
| `parent_region` | AD-3 自源肽的亲本残基（如 176–188）；非 AD-3 留空 |
| `reference_peptide` | 对照参考肽 ID（见 `reference_peptides.csv`） |
| `seq_score` | MPNN 分数 |
| `synthesis_feasibility` | 1–5（干实验评估，非实测） |
| `fto_flag` | 表位/化学 FTO 风险 |
| `notes` | 设计备注 |

**交付格式：** CSV + FASTA（天然序列）+ JSON（拓扑/环/修饰的机器可读结构）。

### 1.2 结构交付

**文件：** `structures/<candidate_id>/`

| 文件 | 内容 |
|---|---|
| `peptide_apo.cif` | 预测的游离环肽结构（最优/代表构象） |
| `complex_ptx.cif` | Protenix v2 预测的 CD33–肽复合物 |
| `complex_boltz.cif` | Boltz-2 预测 |
| `complex_mol1.cif` | Mol-1 预测 |
| `complex_opendde.cif` | OpenDDE 预测 |
| `complex_best.cif` | 四臂一致的最优复合物 |
| `ensemble/` | MD/构象集合（可选；透膜/BBB 用） |
| `metrics.json` | ipSAE、sc_DockQ、pLDDT、PAE、环/桥几何、hotspot recovery、buried area、clash |

**结构交付要求：**
- 每条候选至少 1 个 apo + 1 个复合物；Top 候选给四臂全部结构；
- 必须标注：成环键/桥的残基与原子、环闭合距离、`ring_closure_tier`、手性、`ring_spear`、`clash`；
- 非标桥/非天然残基用 `proxy_chemistry` 时，必须同时给“代理结构”和“真实化学映射说明”；
- 所有结构附置信度（pLDDT/PAE/ipSAE/sc_DockQ）与模型版本。

### 1.3 透膜 / BBB / 口服预测交付

**文件：** `cd33_cyclic_peptide_predictions.csv`

| 列 | 说明 |
|---|---|
| `candidate_id` | 唯一 ID |
| `tpp` | AD-ORAL / AD-BBB / AD-ORAL-STAGE |
| `tpp_stage` | AD-ORAL / AD-BBB / AD-ORAL-STAGE |
| `dual_barrier_met` | yes/no（口服+BBB 双达标；no 不等于失败，按分阶段） |
| `ad_mechanism` | block / partial block / allosteric / cluster / **dimer_stabilize / dimer_disrupt**（计算假设） |
| `permeability_model` | PerMM/PAMPA/Caco-2/MDCK/RRCK/... |
| `papp_pampa_cm_s` | 预测 PAMPA Papp（cm/s） |
| `papp_caco2_cm_s` | 预测 Caco-2 Papp |
| `papp_mdck_cm_s` | 预测 MDCK Papp |
| `efflux_ratio_pgp` | 预测 P-gp ER |
| `efflux_ratio_bcrp` | 预测 BCRP ER |
| `bbb_score` | BBB 预测分/概率 |
| `kp_uu_pred` | 预测脑/血浆游离浓度比 |
| `oral_f_pred` | 预测口服生物利用度（%） |
| `aggregation_ap` | 聚集倾向 |
| `solubility_pred_uM` | 预测溶解度 |
| `protease_stability_pred` | 蛋白酶稳定性预测 |
| `confidence` | high/medium/low（适用域/模型一致性） |
| `uncertainty` | 预测区间/标准差 |
| `method_version` | 预测器版本/训练集 |
| `notes` | 局限性/外推说明 |

**预测结果示例（占位，非真实数据；仅示格式）：**

| candidate_id | TPP | PAMPA Papp (cm/s) | Caco-2 Papp (cm/s) | ER | BBB score | Kp,uu | F% | AP | confidence |
|---|---|---|---|---|---|---|---|---|---|
| CD33-AD1-BCY-001 | AD-ORAL | 2.1×10⁻⁶ | 6.5×10⁻⁶ | 1.8 | 0.42 | 0.08 | 2.3 | 0.31 | medium |
| CD33-AD1-NMETH-007 | AD-ORAL | 1.4×10⁻⁶ | 3.2×10⁻⁶ | 2.6 | 0.61 | 0.14 | 0.8 | 0.44 | low |
| CD33-AD2-SS-012 | AD-BBB | 3.8×10⁻⁶ | 9.1×10⁻⁶ | 1.4 | 0.35 | 0.06 | 4.5 | 0.28 | medium |

> 所有数值必须标注预测器版本、适用域、置信度；不得把占位/预测值写成实验值。

**交付要求：**
- 每个预测值必须带**适用域**和**置信度**；不得只给一个数；
- 至少 2 个独立方法/模型共识（如 PerMM + 2D 规则；BBB score + B3DB 模型）；
- 对超出适用域的候选标 `extrapolation=true`；
- 口服 F% 只作**排序信号**，不作绝对承诺。

### 1.4 方法文档

**文件：** `methods/README.md` + `methods/commands.sh` + `methods/versions.json`

必须包含：
- 输入结构/编号/链/构建体；
- MSA 来源（公共/内部）与缓存路径；
- 每个 AI 模型的版本/checkpoint/参数/随机种子；
- 共折叠配置（covalent_bonds/cyclic/constraints/msa）；
- 环/桥几何计算脚本与阈值；
- 透膜/BBB/口服预测器的版本/训练集/特征/适用域；
- MD/构象集合参数（力场/水模型/温度/时长/采样）；
- 打分/排序公式与权重；
- 失败/排除标准。

### 1.5 局限性与置信度

**文件：** `limitations.md`

必须明确：
- 透膜/BBB/口服预测器主要在 small molecule/线性肽上训练，**环肽适用域有限**；
- CPDB 提供结构/SS 信息，但**不含透膜/BBB/口服标签**；
- 无湿实验验证；所有预测是**假设**，不是结论；
- AI 共折叠可能产生“AlphaFold 偏好”假阳性；
- 口服 F% / Kp,uu 的绝对误差可能很大，只能作排序；
- 非天然残基/非标桥的共折叠多用代理化学，真实几何需物理轨/实验复核；
- 数据集偏倚（PDB/CPDB 偏向可结晶、二硫键丰富、天然产物）；
- 模型版本/训练集变化会改变预测；
- **AD-3 的 CE 模块在 CD33 二聚体中被埋藏**（I176–S181 rASA≈0）；CE-1–CE-6 是计算衍生序列，无实验亲和力/功能数据；
- **10C8 CDR 衍生肽**来自 9VL2 paratope 提取，不是已验证的游离结合肽；
- **CD33–CLU 界面未解析**，不能把 CE 肽的 CLU 阻断作为既定机制。

### 1.6 报告

**文件：** `cd33_cyclic_peptide_report_v0.8.md`

内容：
- Top picks（按 TPP 分类）；
- Pareto 前沿（亲和力 vs 透膜 vs BBB vs 口服 vs 聚集 vs 合成可行性）；
- 失败模式/排除原因；
- 方法/局限性摘要；
- 后续实验建议（仅建议，不做）。

### 1.7 CADD 设计说明（交付必需）

**目的：** 解释“为什么设计这些序列、为什么它们可能结合、结合在哪里、证据强度如何、不同设计方案如何比较与筛选”。它是交付主文档，不是附表。

#### 1.7.1 结构预测与展示

- 每条 Top 候选：apo 结构 + CD33 复合物（四臂最优/代表构象）；Top 20 给四臂全部结构。
- 展示：整体复合物、界面放大、表位表面、环/桥/订书几何、四臂叠合。
- 置信度：pLDDT、PAE、ipSAE、sc_DockQ、seed 一致性。
- 所有图注写清模型版本、链、残基编号、代理化学。

#### 1.7.2 结合位点与作用方式

- **位点：** 表位 ID（A1/A2/B1/B2/B3/D1/E1）、关键残基、埋藏面积、肽的朝向（N/C 端、环平面、侧链插入）。
- **作用方式假设（必须写“假设”）：**
  - **AD-1（10C8 表位）**：V-set 非唾液酸表位；可能阻断 HBsAg/CLU 或调控 V-set 构象；与 P22 部分重叠 → 可能部分竞争唾液酸配体，也可能非竞争。
  - **IgC1 216–228（AD 低优先级）**：膜近端；可能利于效应细胞衔接、覆盖 CD33ΔE2；但不直接对应 AD 功能。
  - **AD-3（CE-loop/CLU）**：可能结合 CD33 伙伴/调控构象；探索性。
  - **AD-4（β-sheet）**：平坦 PPI 界面；可能模拟天然 β-sheet 结合面；AD 低优先级。
- **竞争/变构判断：** 计算上与 P22、10C8、HIM3-4、CLU 的表位重叠；重叠→竞争假设，不重叠→变构/非竞争假设；均需标注不确定性。
- **功能预测边界：** 结合≠功能；功能预测只给“可能机制”，不给“药效结论”。

**结合模式分类（计算假设）：**

| 模式 | 定义 | CD33 对应 | 计算证据 |
|---|---|---|---|
| **正构（orthosteric）** | 结合天然配体位点 | 唾液酸位点（AD-2/S1） | 与 P22/3′-SL 重叠；R119/K126/Y127 |
| **非正构/变构** | 结合其他表面，改变构象/功能 | 10C8 表位、IgV 铰链、CE-loop | 与 P22 部分/不重叠；MD/构象变化 |
| **PPI/界面** | 阻断蛋白–蛋白/配体界面 | IgC1 膜近端、β-sheet | 埋藏面积/表位重叠 |
| **二聚界面** | 结合/稳定/破坏 IgC1 二聚 | L180/L187/G188/P189/R190 | 与二聚界面重叠 |
| **竞争 vs 非竞争** | 与已知配体竞争 | P22/10C8/CLU | 表位重叠/竞争模拟；需实验确认 |

**功能预测的可预测性边界：**

| 功能 | 可预测性 | 计算依据 | 置信度 |
|---|---|---|---|
| 唾液酸配体竞争（P22/3′-SL） | 中 | 表位重叠/竞争模拟 | B/C |
| 抗体竞争（10C8/HIM3-4） | 中 | 表位重叠 | B/C |
| CLU 竞争 | 低 | CLU 表位未完全解析，需建模 | C/D |
| IgC1 二聚调控 | 低–中 | 二聚界面重叠/MD | C/D |
| 内吞 | 低 | 需细胞模型；结构预测不足 | D |
| 效应细胞衔接 | 不适用 | 依赖双特异/PDC 格式与细胞 | — |

> 功能预测最多到 C/D 级；交付中写“可能机制 + 依据 + 反证 + 需实验验证”，不写药效结论。

#### 1.7.3 预测结合/功能的计算依据

| 证据层 | 指标 | 用途 |
|---|---|---|
| **共折叠** | ipSAE_min、sc_DockQ、pLDDT、PAE | 结合可能性/界面质量 |
| **界面** | hotspot recovery、contact pairs、buried area、shape complementarity、静电互补 | 界面合理性 |
| **物理** | HADDOCK3 Evdw/Eelec/Edesolv；Tier 2 MM-GBSA | 相互作用强度 |
| **保守性/已知表位** | CD33 vs Siglec 家族、10C8/P22/HIM3-4 重叠 | 特异性/机制 |
| **一致性** | 多工具/多 seed 的 iRMSD/LRMSD/contact Jaccard | 预测可信度 |
| **动力学** | MD RMSD/RMSF/Rg/H-bond occupancy | 构象稳定性 |
| **关键残基** | 接触频率、MM-GBSA 分解、in silico Ala 扫描 | 结合决定因素 |

**写法：** 先给结论（“预测结合/可能竞争”），再给 3–5 条证据，再给反证/不确定性；不要把打分堆砌成结论。

#### 1.7.4 多工具结构一致性

- 工具：Protenix v2、Boltz-2、Mol-1、OpenDDE；HADDOCK3；可选 AF3/Chai-1。
- 指标：
  - 界面 RMSD（iRMSD）、配体 RMSD（LRMSD）；
  - 接触残基 Jaccard 重叠；
  - 表位 hotspot 重叠；
  - 姿态聚类（pose cluster）；
  - 分数秩相关（Spearman）。
- 一致性分级：
  - **high**：≥3/4 工具在 iRMSD ≤2.5 Å、contact Jaccard ≥0.6、同一表位；
  - **medium**：2/4 工具一致，或 3/4 但 iRMSD 2.5–4 Å；
  - **low**：<2/4 一致，或姿态分散。
- **不一致时：** 不取平均；报告分歧、给代表构象、降置信度；Top 候选标 `consistency=low`。

#### 1.7.5 短程相互作用与关键结合残基

- **相互作用类型：** H-bond、盐桥、疏水、π–π、cation–π、CH–π、卤键、水介导 H-bond、二硫键/订书桥、主链 H-bond。
- **工具：** PLIP/ProLIF（静态结构）、MD 接触频率（动态）、PyMOL/ChimeraX 可视化。
- **指标：** 每残基接触频率、H-bond occupancy、盐桥 occupancy、疏水接触数、π 堆积几何。
- **关键残基：**
  - 接触频率 ≥50% 的残基；
  - MM-GBSA per-residue decomposition（ΔG_residue）；
  - in silico alanine scanning（计算 ΔΔG，非实验）；
  - 保守性/ hotspot 交叉验证。
- **输出：** `interaction_fingerprint.csv`、`key_residues.csv`、2D interaction map、per-residue heatmap。

#### 1.7.6 构象稳定性

- **MD：** RMSD、RMSF（界面/非界面）、Rg、SASA、DSSP 二级结构、H-bond occupancy、PCA/FEL、聚类 population。
- **环/桥：** HT/SS 闭环距离、二硫键 χ3、酰胺平面度、staple/TBMB 几何、ring strain（Tier 2）。
- **多 seed/多力场：** 至少 2–3 个独立 seed；报告 mean±SD；避免单轨迹结论。
- **稳定性分级：** stable / moderately stable / unstable（基于 RMSD/RMSF/二级结构保持/界面接触保持）。
- **注意：** MD 力场/采样限制；不把“MD 稳定”当“实验稳定”。

#### 1.7.7 不同设计方案的比较与筛选逻辑

**方案级比较（不是单候选比较）：**

| 方案 | 表位 | 拓扑/化学 | 长度 | 预测亲和力 | 界面质量 | 一致性 | 口服/BBB | 稳定性 | 合成 | FTO | 置信度 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| AD1-HT | B1 | HT | 8–12 | 中 | 中 | 中 | 低–中 | 中 | 1 | 中 | 中 |
| AD1-SS | B1 | SS | 8–12 | 中 | 中 | 中 | 低–中 | 中 | 1 | 中 | 中 |
| AD1-BCY | B1 | HT+SS | 8–12 | 中–高 | 高 | 高 | 低–中 | 高 | 2 | 中 | 中–高 |
| AD1-STAPLE | B1 | staple | 8–12 | 中–高 | 高 | 中 | 中（透膜↑） | 高 | 3 | 中 | 中 |
| AD1-NMETH | B1 | N-甲基/D-AA/Sar | 8–12 | 中 | 中 | 中 | 高（口服/BBB↑） | 中 | 2 | 中 | 中 |
| AD2-HT | S1 | HT | 8–14 | 中 | 中 | 中 | 低（极性/带电） | 中 | 1 | 低–中 | 中 |
| AD2-SS | S1 | SS | 8–14 | 中 | 中 | 中 | 低 | 中 | 1 | 低–中 | 中 |
| AD2-GLYCO | S1 | 糖肽/aglycon | 8–14 | 中–高 | 高 | 中 | 低（糖肽） | 中 | 4 | 低–中 | 中 |
| AD2-NMETH | S1 | N-甲基/D-AA/Sar | 8–12 | 中 | 中 | 中 | 中（仍难） | 中 | 2 | 低–中 | 低–中 |
| AD3-CE2b/CE6 | D1b | SS（CE-2b 主 / CE-6 嵌合） | 12/14 | 低–中 | 中 | 低–中 | 中 | 中 | 1–2 | 中 | 低–中 |
| AD3-CE1 | D1a | SS（loop-only 对照） | 5 | 低 | 低 | 低 | 中 | 中 | 1 | 低 | 低 |
| AD4-SCAFFOLD | E1 | β-sheet | 30–40 | 低–中 | 中 | 低 | 低（大骨架） | 高 | 5 | 中–高 | 低 |
| AD-ORAL-BBB | B1/S1 | 口服+BBB-first | 8–12 | 中 | 中 | 中 | 高（目标） | 中 | 2 | 中 | 低–中 |
| AD-ORAL-STAGE | B1/S1 | 口服外周-first | 8–12 | 中 | 中 | 中 | 高（口服） | 中 | 2 | 中 | 中 |

> 表中的“低/中/高”是**相对等级**，不是绝对预测值；必须以实际 `predictions.csv` 和 `metrics.json` 为准。**AD-ORAL-BBB 的“高（目标）”表示设计目标，不代表预测已达标。**

**筛选漏斗：**

```
N generated (per track/chemistry)
  → geometry/chemistry pass (ring/bridge/clash/chirality)
  → interface pass (hotspot/contact/buried area)
  → multi-tool consistency pass (≥2/4, iRMSD/contact Jaccard)
  → permeability/BBB/oral pass (TPP-specific, predicted)
  → stability pass (MD/ring strain)
  → synthesis/FTO pass (dry assessment)
  → Top N + Pareto
```

**筛选逻辑：**
- 先硬底线（几何/闭环/手性/碰撞/靶点回折）；
- 再多工具一致性（低一致性不进入 Top）；
- 再 AD TPP 相关（AD-ORAL：F%+Kp,uu；AD-BBB：Kp,uu；AD-ORAL-STAGE：F%）；
- 最后合成/FTO/多样性；
- 每个被淘汰方案写 `reject_reason`；每个保留方案写 `advance_reason`。

#### 1.7.8 图表清单（CADD 报告）

1. 靶点/表位/结构（5IHB/9VL2/6D49）。
2. 设计流程与筛选漏斗。
3. 代表复合物整体+界面放大。
4. 2D 相互作用图/per-residue heatmap。
5. 多工具姿态叠合/iRMSD 矩阵。
6. MD RMSD/RMSF/接触保持。
7. 方案比较热图/Pareto。
8. 透膜/BBB/口服预测分布。
9. 关键残基/丙氨酸扫描。

#### 1.7.9 CADD 报告必须标注的局限

- 结合/功能是**计算假设**，不是实验结论；
- 多工具一致≠真实；四臂可能共享偏倚；
- MD 力场/采样限制；短轨迹可能未采到构象转变；
- 非天然/非标桥多用代理化学，真实几何需物理轨/实验；
- 功能预测（竞争/变构/内吞）尤其不确定；
- 无湿实验验证。

### 1.8 AD 适应症、机制与临床先例

#### 1.8.1 为什么是 CD33 × AD

- CD33（Siglec-3）是微胶质表面的**抑制性**唾液酸结合受体；CD33 信号抑制微胶质对 Aβ 的吞噬。
- **P22**（CD33 选择性唾液酸模拟物）结合 V-set 唾液酸口袋后，可**促进微胶质对 Aβ42 的吞噬**（[Miles et al., 2019](https://pmc.ncbi.nlm.nih.gov/articles/PMC6669322/)；PubMed 31369984）。这是“CD33 唾液酸位点 blockade → 促吞噬”的直接功能先例。
- **CD33M vs CD33m**：常见长亚型 CD33M 抑制微胶质吞噬/迁移/增殖；AD 保护相关短亚型 CD33m 相对促进吞噬（Cambridge repository: https://www.repository.cam.ac.uk/items/9758d649-9fee-4676-bb64-1e197358a582）。
- **CD33–CLU**：clusterin 是 AD 风险基因，CLU 与 CD33 结合（Dodd 2026, *Nat Commun* 17:8983），提供新的 AD 机制/表位线索。
- **CD33–CD45**：2025 bioRxiv 预印本提示 CD33–CD45 互作与 AD 易感性相关（https://www.biorxiv.org/content/10.1101/2025.07.28.667311v1）；可作为探索性机制。
- **遗传学**：CD33 是晚发型 AD 的风险位点之一；rs3865444、rs12459419（D2 剪接）等变异影响 CD33 表达/亚型，具体方向与人群依赖，交付中只作背景，不作个体化预测。

#### 1.8.2 临床先例与教训：AL003

- **AL003** 是 Alector/AbbVie 的抗 CD33 单克隆抗体，设计用于阻断 CD33 抑制性信号、促进微胶质清除 Aβ；完成 **AD Phase 1**（健康志愿者 + AD 患者），2021 CTAD 报告总体耐受。
- **2022 年 6 月 AbbVie 终止合作**，AL003 从管线移除；公开层面未给出明确原因（Alzforum: https://www.alzforum.org/therapeutics/al003）。
- **教训：**
  1. 靶点 engagement 不等于临床获益；脑暴露、功能方向（block vs cluster）、患者分层、安全性都可能是失败点；
  2. 抗体类 AD 项目终止不等于 CD33 机制无效；小分子/环肽可能有不同组织分布/价态/功能；
  3. AD 项目必须尽早定义**功能假设 + 生物标志物 + 脑暴露**，不能只看结合亲和力。

#### 1.8.3 AD 功能方向：block vs cluster

CD33 是抑制性受体，配体结合/受体聚集都可能影响信号。对环肽设计，必须明确假设：

| 假设 | 设计 | 预期功能 | 风险 |
|---|---|---|---|
| **Block（拮抗）** | 单价、竞争唾液酸位点/10C8 表位 | 阻断 CD33 抑制信号 → 促吞噬 | 需要足够亲和力/脑暴露；可能不足以阻断 cis 唾液酸 |
| **Cluster（激动/聚集）** | 二价/多价、膜近端/二聚界面 | 增强 CD33 抑制信号 → 可能不利 AD | 方向可能相反；需明确 |
| **Allosteric（变构）** | 非正构 10C8/CE-loop | 改变构象/配体结合 | 机制不确定；功能证据弱 |
| **AD-1 默认** | 单价、V-set 10C8/P22-overlap | 假设 block/部分 block | 需 P22/10C8 竞争与功能实验验证 |

> **本计划默认 AD-1 走“单价 block/部分 block”假设**；二价/多价只作为格式备选，不默认认为“价态越高越好”。

#### 1.8.4 AD 口服 TPP（分阶段）

| 阶段 | TPP | 关键预测 | 现实性 |
|---|---|---|---|
| **AD-ORAL-STAGE** | 口服、外周暴露、可测 | 口服 F%、蛋白酶稳定性、聚集、溶解度 | 相对可行；但脑暴露未知 |
| **AD-BBB** | 非口服、BBB 穿透 | Kp,uu、efflux、脑内稳定性 | 中等难度；可作为口服失败后的备份 |
| **AD-ORAL** | 口服 + BBB + 微胶质 engagement | 口服 F% + Kp,uu + efflux + 功能假设 | **极高难度**；环肽同时满足者极少 |

**必须诚实：** 口服 + BBB 是“双重屏障”；本计划交付的是**预测排序与可检验假设**，不是“已实现口服脑穿透”的承诺。

#### 1.8.5 竞争/差异化

- 抗 CD33 抗体（AL003）已终止；小分子 P22 仅工具分子；尚无 CD33 环肽 AD 临床项目。
- 差异化机会：**小分子量、可口服、可调价态、可化学修饰、可穿透 BBB**；但每一层都高风险。
- 竞争格局需持续跟踪：抗 CD33 抗体/小分子、TREM2 激动剂、抗 Aβ/抗 tau、微胶质调节剂。

---

## 2. 靶点、表位与结构

### 2.1 结构资源

| PDB | 分辨率 | 内容 | 用途 |
|---|---|---|---|
| **5IHB** | 2.24 Å | CD33 apo（IgV+IgC1） | AD-1/AD-2 通用模板 |
| **5J06** | 2.66 Å | CD33 + 3′-唾液酸乳糖 | 唾液酸位点 |
| **5J0B** | 2.48 Å | CD33 + 6′-唾液酸乳糖 | 糖识别对照 |
| **6D48** | 1.78 Å | V-set apo | 高分辨 V-set |
| **6D49** | 1.80 Å | V-set + P22 | P22 结合模式 |
| **6D4A** | 1.75 Å | V-set + P22 | 另一结合模式 |
| **7AW6** | 1.95 Å | ECD + P22 | 完整 ECD |
| **9VL2** | 3.18 Å | CD33 + Fab 10C8 | **AD-1 10C8 表位** |
| **8W70** | 2.5 Å | Gemtuzumab Fab（无 CD33） | 竞争参照 |
| **9BET** | NMR | CD33 TM | 跨膜 |
| **6TL8** | 2.80 Å | CD33–SALM3 嵌合 | 非纯 CD33 |
| **Dodd 2026** | — | CD33M ECD 2:2；CD33–CLU | AD 机制 |

> **v0.8 新增：** 5J06/7AW6/9VL2 的 CE-loop 定位、SASA 和环化几何见 `_work_cd33/cd33_ce_loop_analysis.md`。结论：CE-loop 本体 A182–A184，模块 I176–G188 是二聚界面，不是自由表面环。

### 2.2 表位

| ID | 表位 | 关键残基 | 依据 | AD 优先级 |
|---|---|---|---|---|
| **B1** | V-set 10C8 / P22-overlap | N20、F21、F44、P46–P48、Y49、Y50；H45/K52/T125 边缘 | 9VL2；与 P22 在 F21/Y50 重叠 | **AD-1 主** |
| **S1** | 唾液酸正构位点 | E18、F21、H45、R119、K126、Y127、S128、K130 | 6D49/7AW6/5J06；P22 | **AD-2 机制备份** |
| **D1a** | CE-loop 本体（βC–βE 转角） | A182–A184（`AAP`）；两侧 βC I176–S181、βE T185–T191 | 5J06/7AW6 PDB SHEET；Siglec-9 叠合 | AD-3 对照（loop-only，弱） |
| **D1b** | CE 模块（βC–loop–βE） | I176–G188（`IFSWLSAAPTSLG`）；热点 I176/S178/L180/L187/R190 | 5J06/7AW6/9VL2 SASA；二聚界面 547–724 Å² | **AD-3 主（二聚化调控）** |
| **D1c** | CE 扩展模块 | P174–T192；P174C/T192C 大环可行 | 5J06/7AW6 CB–CB 4.2 Å | AD-3 工具/结构验证 |
| **E1** | β-sheet/骨架 | 由骨架/对接确定 | DST/cyclotide | AD-4 低 |
| **A1** | IgC1 膜近端 | 216–228（FAGAGVTTERTIQ） | 5IHB/5J06；Fred Hutch | AD 低（非功能优先） |
| **A2** | IgC1 下叶 | 190–205（RTTHSSVLIITPRPQD） | 5IHB/5J06 | AD 低 |
| **B2** | IgV–IgC1 铰链 | 130–150（KSPQLSVHVTDLTHRPKILIP） | 5IHB/5J06；Siglec-7 8c | AD 低–中 |
| **B3** | IgV 侧翼 | 55–80 / 85–100 | 5IHB/5J06 | AD 低 |

**AD 优先级逻辑：**
- **AD-1（B1）**：10C8 表位与 P22 在 F21/Y50 部分重叠，可能部分阻断唾液酸结合；表位更“可成药”（芳香/脯氨酸富集、非正构深槽），更适合 8–12 aa 口服/BBB 环肽。
- **AD-2（S1）**：直接打 R119 正构位点，机制最明确（P22 先例），但位点浅、极性/带电强，口服+BBB 最难；作为机制备份/非口服 BBB 分支。
- **AD-3（D1a/D1b/D1c）**：CE-loop 本体重定义为 A182–A184（`AAP`），可嫁接模块 I176–G188；该模块是 IgC1 βC–βC **二聚界面**（埋藏 547–724 Å²；热点 I176/S178/L180/L187/R190），不是自由表面环。**机制改为“二聚化调控”（stabilize vs disrupt 两向），不再默认“CE-loop 直接结合 CLU”**；CLU 界面仍需 Dodd 2026 结构验证。只作探索，预算 ≤10%。
- **IgC1（A1/A2）**：膜近端表位对非 AD 适应症（如 AML 效应衔接）有价值，但不直接对应 AD 的唾液酸/吞噬功能，降级。

### 2.3 糖基化、cis 掩蔽、天然二硫键

- N-糖基化：N100、N113、N160、N209、N230；N209/N230 近 IgC1 膜近端。
- cis 唾液酸：Siglec-7 CMAS-KO；HIM3-4 C2-set 表位唾液酸酶增强。
- 天然二硫键：C41–C101、C36–C170、C164–C213；计算/建模保留氧化态。

**AD 方向说明：** CD33 是微胶质抑制性受体；P22 结合促进 Aβ 吞噬；CD33–CLU 与 AD 风险相关（Dodd 2026）。**AD-BBB/AD-ORAL 需要 BBB 穿透 + 微胶质 engagement**；本轮只做计算预测（BBB/Kp,uu/结构），不承诺体内暴露或药效。

### 2.4 CE-loop 结构定位与自源环肽（v0.8）

**结构事实（5J06 2.66 Å / 7AW6 1.95 Å / 9VL2 3.18 Å）：**

| 项 | 结果 |
|---|---|
| CE-loop 本体 | **A182–A184（`AAP`）**，仅 3 aa |
| βC | I176–S181；**与另一条 CD33 的 βC 配对，形成 βC–βC 二聚界面** |
| βE | T185–T191 |
| 可嫁接模块 | **I176–G188 `IFSWLSAAPTSLG`（13 aa）** |
| 扩展模块 | P174–T192 `PPIFSWLSAAPTSLGPRTT`（19 aa） |
| 二聚界面埋藏 | I176–G188 ≈547 Å²；P174–T192 ≈724 Å²；局部界面 ≈770–808 Å² |
| 热点 | **R190（111.5 Å²）、L187（105.1 Å²）、I176（92.6 Å²）、L180（62.2 Å²）、S178（50.3 Å²）、T185（48.8 Å²）** |
| CE-loop 本体贡献 | A182 41.4 / A183 0 / A184 27.2 Å² → **只做 loop 的肽大概率弱** |
| 与 AD-1/AD-2 距离 | R119–CE 36.6–56.0 Å；P22–CE ≈37 Å；10C8 Fab–CE ≈47 Å |
| 环化几何 | S181–T185 CB–CB 4.8 Å（最佳）；P174–T192 4.2 Å（大环）；I176–G188 15.5 Å（不可直接闭合） |

**自源环肽序列（详见 `cd33_ce_loop_analysis.md`）：**

| ID | 序列 | 环化 | 长度 | AD-3 角色 |
|---|---|---|---:|---|
| **CE-1** | `CAAPC` | S181C/T185C SS | 5 | loop-only 阴性/最小对照 |
| **CE-2** | `WLCAAPCSL` | S181C/T185C SS | 9 | 先导；保留 W179/L180/L187 |
| **CE-2b** | `IFSWLCAAPCSL` | S181C/T185C SS | 12 | **首选**；含 βC 链 I176–S178 与 L180/L187 |
| **CE-3** | `CPIFSWLSAAPTSLGPRTC` | P174C/T192C SS | 19 | 全模块工具/结构验证 |
| **CE-4** | `IFSWLSAAPTSLG` 嫁接 DST/cyclotide/DDMP | 骨架约束 | 13（嫁接） | AD-4 β-发夹展示 |
| **CE-5** | `IFSWLS` 嫁接 β-发夹骨架 | 骨架约束 | 6（嫁接） | 二聚界面工具 |
| **CE-6** | `CARLSLSWLSAAPC` | C1–C14 SS | 14 | Sig9 骨架嵌合备选 |

**AD-3 设计规则：**
- **机制假设：** CE 模块是二聚界面，AD-3 的首选机制是**二聚化调控**（竞争/解离或稳定），不是“CE-loop 直接结合 CLU”；stabilize 与 disrupt 必须分别建模。
- **CE-1 必须作为对照**：它只含 A182–A184，界面贡献小，用于检验“loop-only 是否足够”。
- **口服优化：** 只在 A182、A183、P184、S186、G188 引入 N-甲基/D-AA/Sar；**不要**突变 I176、F177、W179、L180、L187、R190。
- **CE-3/CE-6 不进入 AD-ORAL 主线**：长度 14/19 aa，归入 AD-BBB/AD-4 或工具分子。

### 2.5 参考肽面板（v0.8）

> 参考肽分四层，**不可混为 CD33 阳性对照**。完整表见 `CD33-cyclic-peptide-design-report.md §4`。

| 层 | 代表分子 | 序列/说明 | 用途 |
|---|---|---|---|
| **直接 CD33** | 10C8 CDR-H3（9VL2 提取） | `SRFIGSYSHMDY` | AD-1 表位拟态 motif；非验证游离肽 |
| **直接 CD33** | CD33 ITIM 磷酸肽 | `ELHYASL(pY)`、`TEYSEV(pY)` | SHP-1/2 信号 assay 工具 |
| **直接 CD33** | CD33 线性肽（BMC 2025） | `AKAKLAL-NH₂`、`KKKKIII-NH₂` | 方法学/反面教材；机制未确证 |
| **同家族 Siglec** | Sig9-PET | `CARLSLSWRGLTLC` | 二硫环化骨架 + 临床 PET 先例 |
| **同家族 Siglec** | Siglec-7 8c | `SWCRPATVNC` | 双环优化 + 变构位点范式 |
| **同家族 Siglec** | SigE 阴性 | `CWSWDNLTLC` | 家族选择性阴性对照 |
| **AD 同轴** | TREM2-6 / TREM2-12 | `CRPAIAHIRTC` / `CRKWAQNTE(Abu)C` | 小胶质环肽先例；渗透性警示 |
| **口服/BBB 基准** | cyclosporine A、voclosporin、icotrokinra、enlicitide、desmopressin | 不结合 CD33 | 只校准 TPP，不作为结合参考 |
| **竞争/阴性** | P22、3′-SL、9-N-唾液酸、cp33、CPLDIDFYC、AA13 | 非肽/命名陷阱 | 竞争 ELISA/SPR 与反筛 |

**最小面板（Stage 0 对照表）：**
- 阳性/骨架：`CARLSLSWRGLTLC`、`SWCRPATVNC`、`SRFIGSYSHMDY`
- AD 同轴：`CRPAIAHIRTC`
- 自源：`IFSWLCAAPCSL`（AD-3）、`CAAPC`（AD-3 对照）
- 阴性：`CWSWDNLTLC`、scrambled 10C8 CDR-H3、`cp33`
- 竞争：P22、3′-SL

---

## 3. 化学与拓扑设计空间

### 3.1 拓扑菜单

| 拓扑 | 定义 | 典型化学 | 适用 |
|---|---|---|---|
| **HT** | N 端 ↔ C 端 | 酰胺、NCL/STL/KAHA、oxime/hydrazone | 通用；合成最简 |
| **侧链–侧链** | 两个侧链 ↔ 侧链 | SS、lactam、thioether、staple、triazole、perfluoroaryl | 构象预组织、抗酶解 |
| **头–侧链** | N 端 ↔ 侧链 | 酰胺、lactam、oxime、thioether | 保留 C 端偶联 |
| **侧链–尾** | 侧链 ↔ C 端 | 酰胺、lactam、thioether | 保留 N 端偶联 |
| **双环** | 2 个独立环 | HT+SS、2×SS、TBMB、2×staple | 高刚性/亲和力 |
| **多环** | ≥3 环 | HT+2SS、4SS（DST）、cyclotide、DDMP | β-sheet/天然骨架 |
| **骨架型** | 预组织骨架 + 可变 loop | DST、cyclotide、knottin、DDMP | 平坦 PPI |

**原则：** 不预设单一拓扑；每个轨道枚举 3–5 个，按表位几何、可计算性、可合成性（干评估）、FTO、透膜/BBB/口服目标筛选。

### 3.2 化学菜单（干实验可计算性）

| 化学 | 拓扑 | 干实验支持 | Tier | 主要局限 |
|---|---|---|---|---|
| HT 酰胺 | HT | MPNN/BoltzGen/RFpeptides | 0 | 接缝无侧链 |
| NCL/STL/KAHA | HT 长肽 | 结构可建模；连接位点约束 | 0/1 | Cys/Ser/Thr/50 ℃；合成知识 |
| 二硫键 | SS | 四臂共折叠/物理轨 | 0 | 还原环境；异构体 |
| Lactam | SS | PartiDesign/代理 + Tier 2 | 2 | 桥几何/电荷 |
| Thioether | SS | PartiDesign/代理 + Tier 2 | 2 | 区域选择性 |
| Hydrocarbon/WHL staple | SS | PartiDesign/CCD + Tier 2 | 2 | 疏水/聚集 |
| TBMB 双环 | 双环 | PartiDesign/macrocyclize + Tier 2 | 2 | regioisomer/代理 |
| Triazole | SS | PartiDesign/CCD + Tier 2 | 2 | Cu 残留（合成） |
| Perfluoroaryl | SS | PartiDesign/代理 + Tier 2 | 2 | 选择性/疏水 |
| Oxime/hydrazone/ketoxime | HT/SS | PartiDesign/代理 + Tier 2 | 2 | E/Z；水解 |
| Imine（Baran/CyClick/Brik） | HT/SS | PartiDesign/代理 + Tier 2 | 2 | 水解；预装醛/炔 |
| β-hairpin/DST | 多环 4SS | RFdiffusion/BoltzGen/PartiDesign + Tier 2 | 2 | 43 aa 超限；折叠 |
| Cyclotide/knottin | 多环 3SS+HT | 骨架嫁接 + Tier 2 | 2 | 折叠/嫁接 |
| DDMP | 多环 2–4SS | 骨架嫁接 + Tier 2 | 2 | 折叠异构体 |

### 3.3 非天然修饰菜单

| 修饰 | 目的 | AI 表示 | Tier | 局限 |
|---|---|---|---|---|
| D-AA | 抗蛋白酶/构象 | PartiDesign/CCD `D-XXX` | 2 | 手性/界面慎用 |
| N-甲基 | 透膜/抗酶解 | `NME`/`SAR`/PartiDesign | 2 | 溶解性/多构象 |
| HYP | 构象微调 | CCD `HYP` | 1 | Pro 类似 |
| Pen | 正交 SS | CCD/PartiDesign | 2 | 位阻 |
| β/γ-AA | 主链修饰 | PartiDesign | 2 | 共折叠支持有限 |
| Stapled AA | 螺旋/透膜 | CCD/PartiDesign | 2 | 疏水/FTO |
| Clickable AA | 环化/偶联 | CCD | 2 | Cu 残留（合成） |
| Sar/Aib/Nle/Orn/Dab/Dap | 稳定/构象/桥锚 | CCD | 2 | 合成/表征 |
| PEG/lipid | 半衰期/透膜 | 偶联（不在序列） | 2/3 | 不是残基 |

**自主权：** Agent 可在 Checkpoint 1 自主组合拓扑/化学/修饰；仅桥/修饰位点为硬门（§4.3）。

### 3.4 骨架菜单

| 骨架 | 优势 | 局限 | 本轮定位 |
|---|---|---|---|
| HT/SS 单体 | 8–18 aa；AI 支持最好 | 亲和力/稳定性有限 | A/B/D 基座 |
| 双环 HT+SS/2SS | 刚性/亲和力 | 合成/异构体 | A/B/D 升级 |
| TBMB | 高亲和 | regioisomer/代理 | A/B 高配 |
| 订书肽 | 螺旋/透膜 | 疏水/合成 | B 螺旋表位 |
| DST-β-hairpin | 平坦 PPI/β-sheet | 43 aa 超限；免疫原性 | E（30–40 aa 简化） |
| Cyclotide/knottin | 天然高稳定 | 折叠/嫁接/IP | E 备选 |
| DDMP | 定向折叠/序列容忍 | 折叠异构体 | E 备选 |

> **DST 边界：** 原型 43 aa > 40 aa 硬上限；只能做 30–40 aa 简化 β-hairpin 或外部合作；否则 `NOT_APPLICABLE`。

### 3.5 TPP × 化学臂矩阵

| TPP | 需求 | 首选化学 | 透膜/BBB/口服策略 |
|---|---|---|---|
| **AD-ORAL（主）** | 口服 F% + BBB Kp,uu + 微胶质 engagement | 8–12 aa；N-甲基/D-AA/Sar/Aib；HT/SS/双环；1–2 芳香；低 TPSA/HBD | Caco-2/MDCK + BBB score/Kp,uu + P-gp/BCRP；IMHB；抗聚集；SNAC 兼容 |
| **AD-BBB（备）** | BBB 穿透、脑暴露 | N-甲基/D-AA/Sar；小环 8–12 aa；可选 RMT shuttle | TPSA/HBD、efflux、Kp,uu；非口服 |
| **AD-ORAL-STAGE** | 口服外周暴露 | N-甲基/D-AA/Sar；HT/SS/双环 | Caco-2/MDCK、蛋白酶稳定、聚集、溶解度 |
| **AD-1（10C8 表位）** | 部分阻断唾液酸/变构 | 芳香/脯氨酸富集；N-甲基/D-AA 在非界面；8–12 aa | 低 TPSA/HBD；首选口服/BBB |
| **AD-2（S1 正构）** | 直接 P22/R119 竞争 | 极性/带电残基；aglycon 或糖肽；8–14 aa | 口服/BBB 难；作为机制备份/非口服 BBB |

### 3.6 Tier 路由

| 化学 | Tier | L0/L1 | L2 |
|---|---|---|---|
| HT/SS 全天然 | 0 | 六通道 + 四臂 + HADDOCK3 | 默认不跑薛定谔 |
| HT/SS + HYP | 1 | AI + 母体代理 | LigPrep + prime_mmgbsa |
| 非标桥/多环/D-AA/N-甲基/β-AA | 2 | PartiDesign/代理 + 四臂 | Prime-MCS + MacroDock + MM-GBSA |
| β-hairpin/DST/cyclotide | 2 | 骨架 + 四臂 + 折叠几何 | 完整物理轨 |

### 3.7 合成可行性（干评估，不做湿实验）

- 评分 1–5：1 常规 SPPS；2 非天然单体/正交保护；3 多环/订书；4 TBMB/复杂连接；5 骨架折叠/表达。
- 依据：已知化学文献、vendor catalog、反应可行性；**不代表实测产率**。
- 评分 ≥4 的候选在交付表标注 `synthesis_risk=high`，但**不因合成风险排除**（用户可自行决定后续实验）。

### 3.8 化学 FTO（简版）

- TBMB（Heinis/EPFL）、hydrocarbon stapling（Verdine/Baker）、perfluoroaryl（Derda）、N-aryl hydrazide/ketoxime（Proulx）、DST/DDMP（Wu/Baker）、cyclotide/knottin。
- 交付时标注 `fto_flag`；不替代法律意见。

---

## 4. AI 设计流程（纯计算）

### 4.1 Stage 0：输入契约

| 输入 | 推荐 |
|---|---|
| 靶点/表位 | CD33 P20138；**AD-1 B1 10C8/P22-overlap**；**AD-2 S1 唾液酸正构**；**AD-3 D1a/D1b/D1c CE 模块二聚界面（必须用 CD33 二聚体：5J06 A:D / 7AW6 A:B / 9VL2 A:D）**；AD-4 E1 β-sheet |
| 长度 | AD-1/AD-2 **8–12 aa**；AD-3 **5–19 aa**（CE-1 5 / CE-2 9 / CE-2b 12 / CE-3 19 / CE-6 14）；AD-4 30–40（骨架嫁接 6–13 aa） |
| 拓扑/化学 | 每个轨道 3–5 个；Wave 1 HT/SS/双环；Wave 2 N-甲基/D-AA/Sar/staple/糖肽；Wave 3 骨架 |
| 非天然修饰 | N-甲基/D-AA/Sar/Aib/HYP/Pen 等，Agent 自主；AD 口服优先 N-甲基/D-AA/Sar |
| TPP | **AD-ORAL / AD-BBB / AD-ORAL-STAGE**；决定口服/BBB 预测目标 |
| 已知肽 | AD-1/AD-2 无；AD-3 **CE-1/CE-2/CE-2b/CE-3/CE-6**（§2.4）；AD-4 CE-4/CE-5 骨架嫁接 |

### 4.2 Campaign 矩阵

| Campaign | 表位 | 拓扑/化学 | 长度 | Tier | 波次 |
|---|---|---|---|---|---|
| **AD1-HT** | B1（10C8/P22-overlap） | HT | 8–12 | 0 | 1 |
| **AD1-SS** | B1 | SS | 8–12 | 0 | 1 |
| **AD1-BCY** | B1 | HT+SS | 8–12 | 0 | 1 |
| **AD1-STAPLE** | B1 | Hydrocarbon/WHL | 8–12 | 2 | 2 |
| **AD1-NMETH** | B1 | N-甲基/D-AA/Sar/Aib 扫描 | 8–12 | 2 | 2 |
| **AD2-HT** | S1（唾液酸正构） | HT | 8–14 | 0 | 1 |
| **AD2-SS** | S1 | SS | 8–14 | 0 | 1 |
| **AD2-GLYCO** | S1 | 糖肽/aglycon + SS/HT | 8–14 | 2 | 2 |
| **AD2-NMETH** | S1 | N-甲基/D-AA/Sar 扫描 | 8–12 | 2 | 2 |
| **AD3-CE1** | D1a（loop-only） | SS（S181C/T185C） | 5 | 0 | 2 |
| **AD3-CE2** | D1b（CE module） | SS（S181C/T185C） | 9 | 0 | 2 |
| **AD3-CE2b** | D1b（CE module + βC） | SS（S181C/T185C） | 12 | 0 | 2 |
| **AD3-CE3** | D1c（extended CE） | SS（P174C/T192C） | 19 | 0 | 2 |
| **AD3-CE6** | D1b（Sig9 scaffold chimera） | SS（C1–C14） | 14 | 0/1 | 2 |
| **AD3-BCY** | D1b | HT+SS | 9–14 | 0 | 2 |
| **AD4-SCAFFOLD** | E1（β-sheet） | DST/cyclotide/DDMP | 30–40 | 2 | 3 |
| **AD-ORAL-BBB** | B1/S1 | 口服+BBB 优先（N-甲基/D-AA/Sar/小环/低 TPSA） | 8–12 | 1/2 | 2 |
| **AD-ORAL-STAGE** | B1/S1 | 口服外周暴露优先 | 8–12 | 1/2 | 2 |

**说明：**
- **AD1/AD2 的 HT/SS/BCY 是核心**；AD1-NMETH/AD2-NMETH/AD-ORAL-BBB 是口服+BBB 优化臂；AD2-GLYCO 是正构机制备份；AD3/AD4 探索。
- **AD3 是二聚界面调控轨**：CE-1 为 loop-only 阴性/最小对照；CE-2b 为主；CE-6 为 Sig9 骨架嵌合备选；CE-3 为全模块工具；不以“CE-loop 直接结合 CLU”为前提。
- **AD-ORAL-BBB** 不是独立表位，而是对 AD1/AD2 Top 序列做“口服+BBB 双目标”再设计/筛选。
- 每个 campaign 必须带 TPP 标签；AD-ORAL-BBB 的候选同时进入 `predictions/oral.csv` 与 `predictions/bbb.csv`。
- **AD2-GLYCO** 依赖糖基氨基酸/糖肽化学；若当前 AI/共折叠工具不支持，标记 `NOT_APPLICABLE` 或外部合作，不作为主线。

### 4.3 硬门（必须确认）

1. SS Cys 位置/配对；`|p−q| ≥ 3`。
2. Lactam/thioether 锚点。
3. Staple 位置（i,i+4/i,i+7）。
4. TBMB 3 Cys 与 regioisomer 方案。
5. β-hairpin 4 对 SS + Gly-Pro 转角。
6. N-甲基/D-AA/β-AA 位置。
7. 非天然残基（HYP/Pen/Nle/Orn/Dab/Dap/Aib/Sar）位置。
8. Oxime/hydrazone E/Z 方案。

> 硬门未确认不得进入 Stage 3/5；`autonomous` 不覆盖硬门。

### 4.4 Stage 1：靶点档案

- 结构准备：5IHB/9VL2/6D49/7AW6；去 HETATM/Fab/水/His₆；保留天然 SS。
- **AD 机制档案**：P22/Aβ42 吞噬（Miles 2019）、CD33M/m、CD33–CLU（Dodd 2026）、CD33–CD45、AL003 临床先例；明确 **block vs cluster** 功能假设。
- **AD 表位**：B1 10C8/P22-overlap（N20/F21/F44/P46–P48/Y49/Y50）；S1 唾液酸正构（E18/F21/H45/R119/K126/Y127/S128/K130）；与 P22/3′-SL/10C8 重叠分析。
- 表位四筛：SASA、膜距、糖屏蔽、Siglec 保守性、二聚界面。
- 对照：10C8、Gemtuzumab Fab、HIM3-4、P22、3′-SL、Siglec-7 8c、Siglec-9 CE-loop、DST ICOS、TREM2-6。
- MSA：靶点 ON；设计肽永不检索；dummy a3m/`msa: empty`。
- **AD 数据**：CPDB 结构/SS、AD 文献、口服/BBB 公开数据集；不把结构数据当 AD 功能证据。
- 化学/骨架可行性：干评估（不合成）。

### 4.5 Stage 2：骨架/拓扑生成

- HT/SS：RFpeptides、BoltzGen、RFD3、RFD4、PartiDesign、BindCraft2。
- 双环 HT+SS：BoltzGen/RFD4/PartiDesign；RFpeptides 转换。
- TBMB：PartiDesign/macrocyclize；3 Cys 骨架（AD 口服不优先，因体积/疏水）。
- Staple：PartiDesign/CCD/RFD4。
- **AD-1（B1）**：9VL2 去 Fab 为模板；hotspot N20/F21/F44/P46–P48/Y49/Y50；8–12 aa；HT/SS/BCY 优先。
- **AD-2（S1）**：6D49/7AW6/5J06 为模板；hotspot E18/F21/H45/R119/K126/Y127/S128/K130；8–14 aa；HT/SS；可选糖肽/aglycon。
- **AD-ORAL-BBB**：8–12 aa；N-甲基/D-AA/Sar/Aib；低 TPSA/HBD；避免大骨架。
- β-hairpin/DST：RFdiffusion/BoltzGen/PartiDesign + SS 约束；30–40 aa；AD-4 低优先。
- Cyclotide/knottin/DDMP：骨架嫁接；AD-4 低优先。
- APCyc：自动拓扑；amide/SS/isopeptide；200–500 designs。
- 配额：核心 ≥100 骨架/轨；探索 ≥50；每骨架 ≥20 序列。

### 4.6 Stage 3：序列设计

- CyclicMPNN/LigandMPNN/PartiDesign；固定桥/SS/骨架；设计界面/边缘。
- **AD-1（B1）界面**：保留芳香/脯氨酸富集特征；非界面做 N-甲基/D-AA/Sar；避免破坏 F21/Y50 与 P22 的重叠。
- **AD-2（S1）界面**：R119 盐桥/K126/Y127/S128/K130 极性网络；可保留 Arg/Lys/Asp/Glu；但注意口服/BBB 不利，作为机制备份。
- 非天然：母体代理/CCD；N-甲基/D-AA 位置扫描（2–6 个/候选）。
- **AD 口服偏置**：
  - 8–12 aa；2–4 个 N-甲基；1–3 个 D-AA；Sar/Aib/HYP 在 loop/末端；
  - 减少 HBD/HBA、控制 TPSA ≤90–120 Å²；增加 IMHB；1–2 个芳香残基；
  - 避免连续疏水/芳香（抗聚集）；避免多 Arg/Lys、PEG、糖肽（除非 AD-2 机制备份）。
- **block vs cluster**：默认单价 block；二价/多价 cluster 单独建模，不与单价混排。
- 记录 `seq_score`、`topology`、`modifications`、`synthesis_score`、`tpp_stage`、`ad_mechanism`。

### 4.7 Stage 4：预筛

- 环/桥几何：HT/SS/lactam/thioether/staple/TBMB/triazole/perfluoroaryl/oxime/β-hairpin。
- 删除红线：clash>0、非预期手性>0、ring spear>0。
- Liability：脱酰胺/氧化/异构化/蛋白酶位点/游离 Cys/连续疏水。
- 干透膜/BBB/口服预筛（详见 §5）。
- 输出：每轨/化学臂 200–500 条（探索 100–200）进入 Stage 5。

### 4.8 Stage 5：四臂共折叠 + HADDOCK3

- Protenix v2 + Boltz-2 + Mol-1 + OpenDDE；HT/SS/双环/多键；CCD/代理化学。
- **AD-3 特殊要求：** 目标必须是 **CD33 二聚体**（5J06 A:D / 7AW6 A:B / 9VL2 A:D），不能用 5IHB 单体 chain A 作为界面判据；单体模型只用于检查 CE 模块可及性。需同时报告 CE 肽结合前后的 A:D 界面 BSA、界面氢键/盐桥、界面 RMSD，以及“稳定 vs 竞争”两种假设。
- 指标：ipSAE_min、sc_DockQ、ring_closure、bridge_geometry、hotspot_recovery、contact_pairs、buried_area、clash。
- L0：1-seed；L1：Top 30–50 + HADDOCK3；FINAL：Top 20–30 × 5-seed。
- Tier 2：Checkpoint 2 后 Top ≤8–10 物理轨。

### 4.9 Stage 6：计算验证与 Checkpoint 2

- 靶点回折 ≤2.0 Å；环/桥闭环；手性；热点回收；埋藏面积；四臂一致性。
- 阳性对照：10C8/Siglec-7 8c/Siglec-9 CE-loop/DST ICOS/TREM2-6。
- 透膜/BBB/口服预测：至少 2 个方法共识；适用域/置信度。
- Go/No-Go：每主轨 ≥20 条过硬底线，≥5 条 ≥3 臂前 25%。
- 化学臂去留：低于基线 20% 且合成/FTO 高风险 → 暂停。

### 4.10 Stage 7：迭代优化

- Predict-then-redesign；固定桥/骨架；优化界面/边缘。
- 透膜/BBB/口服优化：N-甲基/D-AA/Sar/Aib、staple、电荷/芳香、IMHB；抗聚集。
- Partial diffusion 处理环/桥张力；物理轨处理非标桥。
- 2 轮；提升 <5% 停止。

### 4.11 Stage 8：多样性与 Pareto

- 覆盖 **AD-1/AD-2/AD-3/AD-4/AD-ORAL**；拓扑/化学；环大小；修饰；表位子斑块。
- Pareto：亲和力 vs 透膜 vs BBB vs 口服 vs 聚集 vs 合成可行性。
- 选型：**AD-ORAL 双目标**；**AD-BBB 脑暴露**；**AD-ORAL-STAGE 口服外周**；综合均衡；易合成；表位/化学备份。

### 4.12 Stage 9：交付

- 序列 CSV/FASTA/JSON；结构 CIF/PDB；预测 CSV；方法文档；局限性；报告。
- 置信度分级：high/medium/low。
- 不交付“实验结论”，只交付“计算预测 + 可检验假设”。

---

## 5. 透膜 / BBB / 口服预测（纯计算）

### 5.1 TPP 与预测阈值（均为预测目标，不是实验承诺）

| TPP | 关键预测指标 | 建议“计算关注线” | 说明 |
|---|---|---|---|
| **AD-ORAL（主）** | **预测** Caco-2/MDCK Papp、efflux、口服 F%、BBB score、Kp,uu、TPSA/HBD、聚集、溶解度、蛋白酶稳定性 | 预测 Caco-2 Papp ≥5×10⁻⁶ cm/s；ER <2–3；F% ≥1–5%；Kp,uu ≥0.1–0.3；TPSA ≤90–120 Å²；HBD ≤3 | **双重屏障**；极少环肽同时满足；只作排序/分层 |
| **AD-BBB（备）** | **预测** BBB score、Kp,uu、P-gp/BCRP、脑内稳定性（以公开 hCMEC/D3/iPSC-BBB 数据为参照） | 预测 Kp,uu ≥0.1–0.3；ER <2–3；TPSA ≤90–120 Å² | 非口服；口服失败后的备份 |
| **AD-ORAL-STAGE** | **预测** 口服 F%、蛋白酶稳定性、聚集、溶解度 | 预测 Caco-2 Papp ≥5×10⁻⁶ cm/s；F% ≥1–5%；AP 低 | 先解决口服，再追脑暴露 |

> **原则：** 这些是“计算关注线”，用于排序和分层，不是淘汰硬门；最终以 TPP、置信度和 Pareto 综合判断。
>
> **AD-ORAL 现实性：** 口服 + BBB 是双重屏障；若预测显示无法同时满足，按 **AD-ORAL-STAGE → AD-BBB** 分阶段，不强行推荐“双达标”候选。交付中必须写明每个候选是“口服优先”“BBB 优先”还是“双目标但未达标”。

### 5.2 透膜预测

#### （1）2D/序列描述符
- MW、HBD、HBA、TPSA、cLogP、NRotB、芳香环数、净电荷、N-甲基数、D-AA 数、非天然比例；
- 连续疏水/芳香段、Arg/Lys 密度、游离 Cys、糖基化 sequon；
- 规则：bRo5/“分子量—极性—刚性”三角；TPSA >130 Å² 通常不利被动扩散；HBD 越少越好。

#### （2）3D/构象描述符（关键）
- **IMHB（分子内氢键）**：在膜 mimetic（环己烷/水）MD 中统计；IMHB 越多，极性暴露越少，被动透膜越有利；
- **3D-PSA / EPSA**：基于构象集合的暴露极性表面积；比 2D TPSA 更贴近“chameleon”行为；
- **chameleon 构象分析**：水相 vs 膜相构象集合的 PSA/半径/疏水暴露差异；用 MD/metadynamics 采样；
- **构象多样性**：聚类数、主导构象比例、熵；过于刚性可能透膜差，过于柔性可能亲和力/选择性差。

#### （3）ML/经验预测器
- **PerMM**（macrocycle permeability）：适合环肽/大环的被动透膜预测；
- **PAMPA/Caco-2/MDCK/RRCK 预测模型**：**不运行实验**；只用公开数据集训练/迁移，对环肽做适用域评估；
- **P-gp/BCRP 底物/抑制预测**：分类器/对接；高 ER 直接降级；
- **主动转运/转运体**：SLC/胆汁酸转运体/肽转运体（PEPT1）匹配；仅作假设。

#### （4）输出
- `papp_pampa`、`papp_caco2`、`papp_mdck`、`efflux_ratio_pgp`、`efflux_ratio_bcrp`、`permeability_class`（高/中/低）、`confidence`、`applicability_domain`。

### 5.3 BBB 预测

#### （1）规则/描述符
- MW ≤600–700；TPSA ≤90–120 Å²；HBD ≤3；cLogP 2–4；净电荷低；芳香环适中；
- 低 P-gp/BCRP efflux；低血浆蛋白结合（自由 fraction 高）；代谢稳定；
- 避免强碱性胺/多阳离子（除非走 RMT/CPP）。

#### （2）预测模型（均为 in silico；不运行 hCMEC/D3/iPSC-BBB 实验，只用其公开数据训练/校准）
- **BBB score**、**B3DB** 训练模型、公开 BBB 分类/回归模型；
- **Kp,uu 预测**：脑细胞外游离浓度/血浆游离浓度；比 Kp 更能反映 CNS 暴露；若只有 Kp 预测，需用血浆蛋白结合/脑组织结合校正；数据稀疏，置信度低；
- **P-gp/BCRP**：底物概率/ER；BBB 失败常见原因；
- **RMT shuttle 备选**：TfR1、LRP1、CD98hc、胰岛素受体；设计双功能肽（CD33 binder + shuttle）或用转铁蛋白融合；本轮仅作备选，不主攻。

#### （3）输出
- `bbb_score`、`bbb_class`、`kp_uu_pred`、`pgp_substrate_prob`、`bcrp_substrate_prob`、`confidence`、`notes`。

### 5.4 口服预测

#### （1）规则/描述符
- MW ≤1000–1200；N-甲基化；IMHB；HBD/HBA 低；TPSA 适中；cLogP 2–4；净电荷低；
- 蛋白酶稳定性（KR/FV/LF 位点、D-AA/N-甲基）；酸稳定（胃 pH）；
- 溶解度/聚集：高 AP/低溶解度不利；SNAC/肠溶/脂质制剂兼容性；
- 首过代谢/转运体：CYP、P-gp、BCRP、OATP。

#### （2）预测模型
- 口服 F% 回归/分类模型（公开数据集；环肽数据少，置信度低）；**明确预测层次**：F% = Fa（吸收分数）× Fg（肠壁代谢）× Fh（肝首过）× …；多数模型只估 Fa/表观渗透，不能直接当 F%；
- 蛋白酶稳定性预测（序列 motif + ML）；血浆稳定性预测；
- 溶解度/聚集预测（见 §5.5）；
- 制剂兼容性：SNAC、肠溶、脂质纳米颗粒；仅作定性。

#### （3）参考先例
- **Semaglutide + SNAC（Rybelsus）**：口服 GLP-1，SNAC 促吸收；
- **Cyclosporine A**、**Voclosporin**：天然环肽，口服；
- **Icotrokinra**、**Enlicitide**：近期口服环肽/大环肽代表（按公开资料）；
- 这些说明“口服环肽可行但稀少”，不能外推为通用规律。

#### （4）输出
- `oral_f_pred`、`oral_class`、`protease_stability_pred`、`solubility_pred`、`aggregation_ap`、`formulation_note`、`confidence`。

### 5.5 自聚集预测

- **序列**：TANGO/AGGRESCAN/WALTZ/AMYLPRED；连续疏水/芳香、β-sheet 倾向、电荷平衡；
- **结构**：SASA、疏水斑块、分子间接触、氢键网络；
- **MD**：多肽浓度下的聚集模拟；AP（aggregation propensity）、SASA、H-bond、interpeptide contacts；
- **CpHMD**：pH 依赖质子化/聚集（参考司美格鲁肽/利拉鲁肽研究）；
- **输出**：`aggregation_ap`、`aggregation_class`、`confidence`；
- **设计对策**：降低连续疏水/芳香、增加极性/电荷、Sar/N-甲基打断 β-sheet 边缘、PEG（但 PEG 降低透膜）。

### 5.6 构象集合与“chameleon”分析

- **MD**：GROMACS/OpenMM；水相 + 环己烷/膜 mimetic；2–10 μs 级（按算力）；
- **metadynamics/增强采样**：跨膜/构象转变自由能；可选；
- **分析**：聚类、IMHB、3D-PSA、EPSA、半径/疏水暴露、构象熵；
- **输出**：`conformer_count`、`dominant_conformer_frac`、`imhb_mean`、`3d_psa_mean`、`epsa_mean`、`chameleon_score`；
- **用途**：透膜/BBB 预测的 3D 特征；不是实验结论。

### 5.7 预测输出与置信度

| 字段 | 说明 |
|---|---|
| `prediction` | 数值/类别 |
| `method` | 模型/规则/版本 |
| `confidence` | high/medium/low |
| `applicability_domain` | in-domain / extrapolation |
| `uncertainty` | 标准差/区间（如可用） |
| `consensus` | 2+ 方法是否一致 |
| `caveat` | 外推/数据稀疏/化学不支持 |

**规则：**
- 每个预测至少 2 个独立方法/模型；不一致时降置信度；
- **不确定度**：bootstrap/ensemble/conformal prediction；报告 95% 区间（如可用）；
- **适用域**：Tanimoto 相似度/leverage/PCA 距离/描述符范围；超出标 `extrapolation=true`；
- 口服 F% / Kp,uu 只作排序，不作绝对承诺；
- 所有预测写入 `predictions.csv` + `methods/README.md`。

### 5.8 预测器验证/校准（干实验）

- **内部交叉验证**：公开数据集（PAMPA/Caco-2/MDCK/BBB/口服）上做 scaffold split / temporal split；
- **外部测试集**：CPDB 结构 + 文献透膜数据（若有）；环肽特异性测试集；
- **校准**：可靠性图、Brier score、RMSE/MAE；不确定度估计；
- **基线**：2D 规则/随机/线性模型；ML 必须优于基线；
- **注意**：不能把 CPDB 的结构标签当透膜标签；CPDB 只用于结构/SS 基准。

### 5.9 透膜/BBB/口服预测的局限性（必须写进交付）

1. **训练域不匹配**：多数预测器训练于 small molecule/线性肽；环肽的构象柔性/IMHB/chameleon 行为不同；
2. **数据稀疏**：环肽透膜/BBB/口服数据少；CPDB 无 PK 标签；
3. **BBB 预测最不可靠**：体外 BBB 模型与体内 Kp,uu 相关性有限；efflux/血浆蛋白结合影响大；
4. **口服 F% 预测最不可靠**：受制剂/SNAC/胃肠道/首过代谢影响；只能排序；
5. **构象采样不足**：MD 时长/力场限制；chameleon 构象可能未采到；
6. **非天然残基/非标桥**：预测器多不支持；用代理/近似，误差更大；
7. **无湿实验验证**：所有结果是假设，不是结论。

### 5.10 AD 口服 + BBB 联合设计规则

| 维度 | 建议 | 理由 |
|---|---|---|
| 长度 | **8–12 aa** | 小尺寸利于被动扩散；>14 aa 难度陡增 |
| N-甲基 | **2–4 个**，战略性位置 | 降低 HBD/HBA、形成 IMHB、抗酶解；过多导致溶解性/多构象 |
| D-AA | **1–3 个**，非界面 | 抗蛋白酶；界面关键位点慎用 |
| Sar/Aib/HYP | 1–3 个，loop/末端 | 构象/稳定性；避免破坏界面 |
| 芳香残基 | 1–2 个 | 利于膜分配；过多增加聚集 |
| 电荷 | 净电荷 0 ~ +1 | 过低/过高都不利被动扩散；避免多阳离子 |
| TPSA/HBD | TPSA ≤90–120 Å²；HBD ≤3 | BBB/口服的共同瓶颈 |
| IMHB | 尽量多（膜 mimetic MD） | “chameleon”透膜关键 |
| Efflux | P-gp/BCRP ER <2–3 | BBB/口服失败的常见原因 |
| 聚集 | AP 低；无长疏水段 | 聚集降低可吸收单体/脑暴露 |
| 骨架 | HT/SS/双环优先；避免大骨架 | 小环更易口服/BBB |
| 避免 | PEG（降低被动透膜）、多 Arg/Lys、糖肽（除非 AD-2 机制备份） | 口服/BBB 不利 |

**联合优化原则：**
- 口服与 BBB 常“同向但不同阈值”：N-甲基/IMHB/低 TPSA 对两者都有利；过度疏水对 BBB 有利但损害溶解度/聚集。
- 用 **Pareto** 保留“口服-脑暴露-亲和力-聚集”均衡；不追求单一指标。
- 若 AD-ORAL 无法双达标，按 **AD-ORAL-STAGE → AD-BBB** 分阶段；交付中明确标注阶段。
- 红 flag：TPSA >120、HBD >3、MW >1200、ER >3、AP 高、>4 个 N-甲基、>3 个 Arg/Lys。

---

## 6. CPDB 与外部数据资源

### 6.1 CPDB（Cyclic Peptide DataBank，清华大学）

**URL：** https://www.frcbs.tsinghua.edu.cn/cpdb/index.html

**内容（按网站公开信息）：**
- 聚焦**含二硫键的环肽 3D 结构**；整合 PDB 与文献；
- 条目含序列、二硫键连接、来源物种、分辨率、实验方法；
- 以 X-ray 为主；支持搜索、下载、3D 可视化；
- 提供长度分布、来源物种、分辨率分布等统计。

**本计划用途：**
1. **结构/SS 基准**：验证二硫键配对、环几何、SS 网络；
2. **骨架/拓扑多样性**：cyclotide/knottin/DDMP 类骨架参考；
3. **对照集**：已知二硫键环肽作为结构预测/共折叠的阳性对照；
4. **适用域分析**：比较设计肽与 CPDB 的长度/SS 数/拓扑分布；
5. **训练/验证**：SS 几何/环闭合预测器的结构标签（**不是**透膜/BBB/口服标签）。

**局限：**
- 主要是二硫键环肽，**不覆盖** lactam/thioether/staple/TBMB/非天然修饰；
- **不含透膜/BBB/口服/PK 数据**；
- 结构偏倚：可结晶、天然产物、二硫键丰富；
- 不能把 CPDB 条目当“可透膜/可口服”的证据。
- **AD 边界：** CPDB 可用于寻找二硫键稳定的骨架/SS 几何，但**不能**提供 AD 脑暴露、口服、微胶质 engagement 或 Aβ 吞噬数据；不要把 CPDB 结构当 AD 功能证据。

### 6.2 结构/序列资源
- **RCSB PDB**：5IHB/5J06/5J0B/6D48/6D49/6D4A/7AW6/9VL2/8W70/9BET/6TL8；
- **AlphaFold DB**：CD33 全长/域模型；
- **UniProt P20138**：编号/结构域/糖基化；
- **PDB CCD**：HYP/NLE/ORN/DAB/DAP/AIB/SAR 等非天然残基。

### 6.3 透膜数据/模型
- **PerMM**：macrocycle permeability 预测；
- **PAMPA/Caco-2/MDCK/RRCK** 公开数据集与预测模型；
- 环肽透膜文献：Lokey/Kihlberg/Taevernier 等（按公开资料检索）；
- **EPSA/3D-PSA/IMHB** 方法与“chameleon”文献（Craik/Wang 等）。

### 6.4 BBB 数据/模型
- **B3DB**：BBB 渗透性数据库；
- **BBB score**、公开 BBB 分类/回归模型；
- **P-gp/BCRP** 底物数据库/预测器；
- RMT shuttle：TfR1/LRP1/CD98hc/INSR（文献/专利）。

### 6.5 口服数据/先例
- **Semaglutide + SNAC**（Rybelsus）；
- **Cyclosporine A**、**Voclosporin**；
- **Icotrokinra**、**Enlicitide**（按公开资料）；
- 口服多肽/环肽综述与 bRo5 规则。

### 6.6 聚集/稳定性
- **TANGO/AGGRESCAN/WALTZ/AMYLPRED**；
- **CpHMD**（GROMACS constant-pH）；
- 血浆/蛋白酶稳定性预测（序列 motif + ML）。

### 6.7 对接/MD
- **CABS-dock/PepATTRACT**：盲对接；
- **HADDOCK3/FlexPepDock**：局部精修；
- **AD CrankPep**：长肽折叠+对接；
- **GROMACS/OpenMM**：MD/CpHMD；
- **AF3/Boltz-2/四臂**：结构交叉验证。

### 6.8 数据治理
- 只用公开数据；记录版本/下载日期；
- 不把 CPDB/PDB 结构标签当功能/PK 标签；
- 引用原文/数据库；交付中列明数据来源与许可。

---

## 7. 计算验证与打分

### 7.1 结构/界面验证

- 四臂共折叠：Protenix v2 + Boltz-2 + Mol-1 + OpenDDE；ipSAE_min、sc_DockQ、pLDDT/PAE；
- HADDOCK3：`emscoring`/独立对接/`cyclicpept` 闭环；
- Tier 2 物理轨：Prime-MCS + MacroDock + MM-GBSA（Top ≤8–10）；
- 环/桥几何：HT/SS/lactam/thioether/staple/TBMB/triazole/perfluoroaryl/oxime/β-hairpin；
- 阳性对照：10C8、Siglec-7 8c、Siglec-9 CE-loop、DST ICOS、TREM2-6；
- **AD-3：** 二聚体模型（5J06 A:D / 7AW6 A:B / 9VL2 A:D）；报告界面 BSA、氢键/盐桥、界面 RMSD 与单体对照；不以 5IHB 单体模型判定 CE 界面可及性；
- 阴性/方法对照：线性肽、scrambled、cp33/SigE。

### 7.2 透膜/BBB/口服预测验证

- 内部交叉验证/外部测试集（公开数据）；
- 2+ 方法共识；适用域/置信度；
- 校准（可靠性图/Brier/RMSE）；
- 与 CPDB 结构分布对比（长度/SS/拓扑），判断设计是否落在可信域；
- 不做湿实验验证；交付中明确“预测”。

### 7.3 打分与 Pareto

**结构/亲和力分：**
\[
\text{final\_score}=\frac{2 ipSAE_{ptx}+scDockQ_{ptx}+2 ipSAE_{boltz}+scDockQ_{boltz}+2 ipSAE_{mol1}+scDockQ_{mol1}+2 ipSAE_{opendde}+scDockQ_{opendde}}{12}
\]

**多目标 Pareto：**
- 亲和力：`final_score`/`ipSAE_min`/`sc_DockQ`；
- 透膜：`papp_caco2`/`permeability_class`；
- BBB：`bbb_score`/`kp_uu_pred`；
- 口服：`oral_f_pred`/`protease_stability`；
- 聚集：`aggregation_ap`；
- 合成可行性：`synthesis_score`；
- FTO：`fto_flag`。

**选型规则：**
- 先过硬底线（闭环/桥/手性/靶点回折/四臂一致）；
- 再按 TPP 选 Pareto 前沿；
- 不因透膜/口服牺牲亲和力/选择性；
- 对低置信度预测降级，不做“预测值最好但不可信”的推荐。

### 7.4 Checkpoint 2（计算 Go/No-Go）

- **AD-1/AD-2 各 ≥20 条**过硬底线；≥5 条 ≥3 臂前 25%；
- 透膜/BBB/口服预测至少 2 方法共识；适用域内；
- **AD 功能假设**：至少一个 P22/10C8/CLU 竞争代理阳性；Aβ 吞噬只作 D 级；
- 化学臂：低于基线 20% 且合成/FTO 高风险 → 暂停；
- 输出 `checkpoint2.md`：候选池、Pareto、置信度、风险、AD TPP 阶段。

### 7.5 多工具结构一致性

**输入：** 四臂共折叠结构（Protenix v2 / Boltz-2 / Mol-1 / OpenDDE）＋ HADDOCK3 ＋ 可选 AF3/Chai-1。

**预处理：**
- 以靶点口袋最近 20 个残基做 Kabsch 叠合；
- 提取肽链；统一残基编号；
- 去除代理化学差异（只比较主链/共同原子）。

**指标：**

| 指标 | 定义 | 用途 |
|---|---|---|
| **iRMSD** | 界面残基（靶点 ≤5 Å）Cα RMSD | 界面姿态一致性 |
| **LRMSD** | 肽链 Cα RMSD（口袋叠合后） | 肽姿态一致性 |
| **contact Jaccard** | \(J=|C_1∩C_2|/|C_1∪C_2|\)，4.5 Å 重原子接触 | 接触残基一致性 |
| **hotspot overlap** | Top hotspot 残基 Jaccard | 表位一致性 |
| **pose cluster** | iRMSD ≤2.5 Å 聚类 | 姿态簇 |
| **score rank correlation** | ipSAE/sc_DockQ 的 Spearman ρ | 打分一致性 |

**一致性分级：**
- **high**：≥3/4 工具同一表位、iRMSD ≤2.5 Å、contact Jaccard ≥0.6；
- **medium**：2/4 一致，或 3/4 但 iRMSD 2.5–4 Å；
- **low**：<2/4 一致或姿态分散。

> 以上 iRMSD/Jaccard 为**建议阈值**，可按体系/阳性对照校准；校准结果写入 `methods/thresholds.yaml`。

**输出：** `consistency_matrix.csv`（候选 × 工具 × iRMSD/LRMSD/Jaccard/cluster）、`consistency_summary.csv`、姿态叠合图。

**原则：** 不一致不取平均；报告分歧、选代表构象、降置信度；低一致性候选不进 Top。

### 7.6 短程相互作用指纹

**工具：** PLIP/ProLIF（静态结构）、MD 接触频率（动态）、PyMOL/ChimeraX 可视化。

**几何判据（示例，按工具默认可调）：**

| 相互作用 | 判据 |
|---|---|
| H-bond | 供体–受体 ≤3.5 Å；角度 ≥120° |
| 盐桥 | 正/负电荷基团 ≤4.0 Å |
| 疏水 | C–C ≤4.0 Å，≥2 对接触 |
| π–π | 芳环质心 ≤5.5 Å；夹角/偏移 |
| cation–π | 阳离子–芳环质心 ≤5.5 Å |
| CH–π | C–芳环 ≤4.5 Å |
| 卤键 | C–X···O/N ≤4.0 Å |
| 水介导 H-bond | 水桥 ≤3.5 Å + 角度 |
| 二硫键/订书桥 | SG–SG/桥几何；χ3/平面度 |

**输出：**
- `interaction_fingerprint.csv`：残基、伙伴、类型、距离/角度、occupancy、frequency；
- 2D interaction map；
- per-residue heatmap（接触频率/能量）。

### 7.7 MD 与构象稳定性

**体系：**
- 肽–CD33 复合物；TIP3P/OPC 水；离子中和；AMBER/CHARMM 力场；
- 非天然残基用 GAFF/OpenFF 参数或代理参数；标注 `parameter_quality`。

**流程：**
- 能量最小化 → NVT/NPT 平衡 → 生产 MD；
- 100–500 ns × 2–3 seeds；300 K；PME；2 fs；记录轨迹。

**指标：**
- RMSD（主链/界面）、RMSF（界面/非界面）、Rg、SASA、DSSP 二级结构；
- H-bond occupancy、接触 map、PCA/FEL、聚类 population；
- 环/桥：闭环距离、二面角、SB χ3、酰胺平面度、staple/TBMB 几何、ring strain（Tier 2）。

**稳定性分级：**
- **stable**：界面 RMSD <2.0 Å、关键接触保持 >70%、二级结构保持；
- **moderately stable**：界面 RMSD 2–3.5 Å、接触保持 50–70%；
- **unstable**：界面 RMSD >3.5 Å 或关键接触丢失 >50%。

**输出：** `md_stability.csv`、RMSD/RMSF 图、接触保持热图。

### 7.8 关键结合残基与丙氨酸扫描

**关键残基判定（建议阈值，可按体系校准）：**
1. 接触频率 ≥50%（MD/多结构）；
2. MM-GBSA per-residue decomposition（Tier 2）或 HADDOCK3 per-residue；
3. in silico alanine scanning：突变 Ala → 四臂/HADDOCK/MM-GBSA 复评；\(\Delta\Delta G=\Delta G_{mut}-\Delta G_{wt}\)；
4. 保守性/Siglec 家族对比；
5. 与已知表位（10C8/P22/HIM3-4）重叠。

**输出：**
- `key_residues.csv`：残基、类型、occupancy、ΔΔG（计算）、角色（anchor/specificity/steric）；
- 关键残基热图；
- 丙氨酸扫描条形图。

**注意：** in silico Ala 扫描是计算预测，不是实验；ΔΔG 绝对值误差大，只看排序/分组。

### 7.9 结合/功能预测的证据等级

| 等级 | 证据 | 表述 |
|---|---|---|
| **A** | ≥3/4 工具一致 + 物理轨/MM-GBSA 支持 + MD 稳定 + 关键残基合理 | “预测结合，证据较强” |
| **B** | 2–3 工具一致 + 界面指标合理 + MD 中等稳定 | “预测结合，证据中等” |
| **C** | 单一工具/低一致性/仅打分 | “可能结合，证据弱” |
| **D** | 仅序列/结构合理性，无界面证据 | “假设，需验证” |

**功能预测（竞争/变构/内吞/效应衔接）：**
- 只能到 C/D 级，除非有明确的表位重叠/机制证据；
- 必须写“假设 + 依据 + 反证 + 需实验验证”；
- 不把结合预测写成功能结论；
- **AD-3 CE/二聚界面：** 最多 C/D 级；“stabilize vs disrupt”在没有 MD/实验前不能区分，必须分别报告两种假设。

### 7.10 方案比较与筛选逻辑

**方案级聚合：**
- 每个方案（A-HT/A-SS/A-BCY/A-TBMB/B-HT/B-SS/B-STAPLE/D-SS/D-BCY/E-SCAFFOLD）计算：
  - 候选数、过几何数、过界面数、过多工具一致数、过 TPP 预测数；
  - 中位 `final_score`、中位 `ipSAE`、中位 `buried_area`；
  - 一致性 high/medium/low 比例；
  - 透膜/BBB/口服预测分布；
  - 合成可行性/FTO 分布。

**筛选漏斗：**
```
N generated
 → geometry/chemistry pass
 → interface pass
 → multi-tool consistency pass
 → TPP prediction pass
 → MD stability pass
 → synthesis/FTO pass
 → Top N + Pareto
```

**决策树：**
1. 硬底线不过 → reject（`reject_reason`）；
2. 一致性 low → 降级/不进 Top；
3. TPP 不匹配 → 归入其他 TPP 或 reject；
4. 合成/FTO 高风险 → 降级/替换；
5. 通过 → Pareto + 多样性保留。

**输出：** `scheme_comparison.csv`、漏斗图、Pareto 图、`advance_reason`/`reject_reason`。

### 7.11 AD 功能预测（Aβ 吞噬 / 微胶质）

| 功能 | 计算代理 | 证据 | 等级 |
|---|---|---|---|
| 唾液酸结合阻断 | 与 P22/3′-SL 表位重叠、竞争模拟 | 9VL2/6D49/7AW6 | B/C |
| 10C8 表位竞争 | 与 10C8 接触残基重叠 | 9VL2 | B/C |
| CD33–CLU 阻断 | CLU 界面建模/竞争 | Dodd 2026 | C/D |
| **CE 模块/二聚界面调控** | CE 模块 I176–G188；热点 I176/S178/L180/L187/R190；CE-2b 竞争或稳定模拟 | 5J06/7AW6/9VL2（SASA/MD）；CE-loop 分析 | C/D |
| **Aβ42 吞噬** | 无直接计算代理；只能由“CD33 结合 + 唾液酸阻断”推断 | P22 文献（Miles 2019） | **D** |
| 脑内微胶质 engagement | 无；需 Kp,uu + 细胞/体内 | — | **D** |
| 临床转化 | 不可预测；AL003 终止提示风险 | AL003/Alzforum | — |

> **AD 功能预测最多 D 级**：交付中写“可能机制 + 依据 + 反证 + 需实验验证”，不写“促吞噬/改善认知”的结论。

---

## 8. 交付格式与验收标准

### 8.1 文件树

```
cd33_cp_delivery/
├─ README.md
├─ sequences.csv
├─ sequences.fasta
├─ topologies.json
├─ predictions.csv
├─ reference_peptides.csv
├─ ce_loop_candidates.csv
├─ structures/
│  ├─ CD33-AD1-BCY-001/
│  │  ├─ peptide_apo.cif
│  │  ├─ complex_ptx.cif
│  │  ├─ complex_boltz.cif
│  │  ├─ complex_mol1.cif
│  │  ├─ complex_opendde.cif
│  │  ├─ complex_best.cif
│  │  └─ metrics.json
│  └─ ...
├─ ensemble/
│  └─ <candidate_id>/ (可选；MD/构象集合)
├─ predictions/
│  ├─ permeability.csv
│  ├─ bbb.csv
│  ├─ oral.csv
│  ├─ aggregation.csv
│  └─ ad_oral_summary.csv
├─ methods/
│  ├─ README.md
│  ├─ commands.sh
│  ├─ versions.json
│  ├─ thresholds.yaml
│  └─ cd33_ce_loop_analysis.md
├─ cadd/
│  ├─ cadd_report.md
│  ├─ ad_tpp_report.md
│  ├─ scheme_comparison.csv
│  ├─ screening_funnel.csv
│  ├─ consistency_matrix.csv
│  ├─ consistency_summary.csv
│  ├─ interaction_fingerprint.csv
│  ├─ key_residues.csv
│  ├─ md_stability.csv
│  └─ figures/
│     ├─ fig1_target_epitope.png
│     ├─ fig2_workflow_funnel.png
│     ├─ fig3_complex_interface.png
│     ├─ fig4_interaction_map.png
│     ├─ fig5_consistency.png
│     ├─ fig6_md_stability.png
│     ├─ fig7_scheme_pareto.png
│     └─ fig8_predictions.png
├─ limitations.md
├─ report.md
└─ checkpoint2.md
```

### 8.2 序列表（`sequences.csv`）

必填列：`candidate_id, track, epitope, sequence, length, topology, rings, chemistry, noncanonical, tier, tpp_stage, ad_mechanism, p22_competition_pred, design_method, root_backbone_id, parent_region, reference_peptide, seq_score, synthesis_feasibility, fto_flag, notes`。

### 8.3 结构表（`metrics.json`）

必填：`ipSAE_min, sc_DockQ, plddt, pae, ring_closure_dist, ring_closure_tier, bridge_geometry_pass, chiral_inversion_count, ring_spear_count, clash_count, hotspot_recovery, contact_pairs, buried_area, seed_count, model_version`。

### 8.4 预测表

- `predictions/permeability.csv`：PAMPA/Caco-2/MDCK、ER、class、confidence、applicability。
- `predictions/bbb.csv`：BBB score、Kp,uu、P-gp/BCRP、confidence。
- `predictions/oral.csv`：F%、protease stability、solubility、formulation note、confidence。
- `predictions/aggregation.csv`：AP、SASA、H-bond、class、confidence。
- `predictions/ad_oral_summary.csv`：每候选一行，汇总 `tpp_stage`（AD-ORAL/AD-BBB/AD-ORAL-STAGE）、口服 F%、Kp,uu、ER、TPSA、AP、置信度、是否双达标、备注。

### 8.5 方法文档

- 每个模型的版本/checkpoint/参数/种子；
- MSA 来源/缓存；
- 共折叠配置；
- 几何/桥计算脚本；
- 预测器训练集/特征/适用域；
- MD 参数；
- 打分/排序权重；
- 失败/排除标准。

### 8.6 局限性文档

- 预测器适用域/数据偏倚；
- CPDB 仅结构、无 PK；
- 无湿实验；
- AI 假阳性；
- 非天然/非标桥代理误差；
- 口服/BBB 预测最不可靠；
- 结论措辞：`predicted`、`putative`、`hypothesis`，不写 `validated`。

### 8.7 验收标准（纯计算）

| 项 | 标准 |
|---|---|
| 序列 | Top 50–80 条；每条有拓扑/化学/修饰/溯源 |
| 结构 | 每条至少 apo + 1 复合物；Top 20 四臂齐全 |
| 几何 | 闭环/桥/手性/碰撞通过；异常标注 |
| 预测 | 每候选至少 2 方法/模型；置信度/适用域 |
| **AD TPP** | 每候选标注 `AD-ORAL` / `AD-BBB` / `AD-ORAL-STAGE`；口服+BBB 双达标不作硬性要求；分阶段报告 |
| **AD 功能假设** | 每条 Top 候选写 P22/10C8/CLU 竞争假设与证据等级；Aβ 吞噬只作 D 级假设 |
| **CADD 报告** | 每条 Top 候选有结合位点/作用方式/证据等级（A–D）；方案比较与筛选漏斗；多工具一致性；相互作用/关键残基；MD 稳定性；图表齐全 |
| **一致性** | ≥2/4 工具一致；低一致性标 `consistency=low`；Top 候选不得为 low |
| **相互作用/关键残基** | `interaction_fingerprint.csv` + `key_residues.csv`；Top 候选有关键残基/ΔΔG（计算） |
| **MD** | Top 20 至少 2 seeds；报告 RMSD/RMSF/接触保持/稳定性分级 |
| 方法 | 可复现；命令/版本/种子齐全 |
| 局限 | 明确写出；不夸大 |
| 报告 | Top picks/Pareto/失败模式；`advance_reason`/`reject_reason` |

---

## 9. 时间表与算力（纯计算）

### 9.1 时间表

| 周 | 工作 | 里程碑 |
|---|---|---|
| W0 | Kickoff、**AD TPP**、AD-1/AD-2 优先级、拓扑/化学枚举、Cys/桥硬门、数据资源确认 | Checkpoint 1 |
| W1–W2 | Stage 1 靶点档案、**AD 机制/表位**、MSA、CPDB/数据准备 | hotspot/化学臂固化 |
| W2–W4 | Stage 2 骨架/拓扑生成 + Stage 3 序列设计 + Stage 4 预筛 | ≥100 骨架/轨、≥2000 序列/轨 |
| W5 | Stage 5 L0 四臂共折叠 | 初筛排名 |
| W6 | L1 + HADDOCK3 + Stage 6 验证 | Checkpoint 2 |
| W7 | Tier 2 物理轨（Top ≤8–10）+ 迭代 | 物理排序 |
| W8 | 5-seed FINAL + Stage 8 Pareto | 候选池 |
| W9–W10 | **AD 口服/BBB 预测**（2D/3D/ML/MD）+ MD/构象稳定性 | 预测表 + MD 表 |
| W11 | 多工具一致性、相互作用指纹、关键残基/丙氨酸扫描、**AD 功能假设**、方案比较 | 一致性/相互作用/关键残基表 |
| W12 | **AD CADD 报告**/图表/筛选漏斗/Pareto | `cadd_report.md` + `ad_tpp_report.md` |
| W13 | 交付/验收：序列/结构/预测/方法/局限/CADD | Checkpoint 3 |

### 9.2 算力

| 阶段 | 估算 |
|---|---|
| Stage 2 骨架/拓扑（含 APCyc/骨架） | 700–1400 GPU-hours |
| Stage 3 MPNN/PartiDesign | 50–100 GPU-hours |
| Stage 5 四臂 L0 | 400–800 GPU-hours |
| FINAL 5-seed | 150–300 GPU-hours |
| Stage 7 迭代 | 250–500 GPU-hours |
| MD/构象集合（AD 口服/BBB + 复合物稳定性） | 500–900 GPU-hours |
| Tier 2 物理轨（CPU） | 1000–3000 CPU-core-hours |
| 多工具一致性/相互作用/丙氨酸扫描/方案比较 | 300–600 CPU-core-hours |
| AD 口服/BBB 预测/校准 | 100–300 CPU-core-hours |
| **合计** | **约 2600–5000 A100-hours + 物理 CPU** |

> **AD-3 预算：** CE-1–CE-6 为小 campaign（5–19 aa，1 个二硫键），Stage 2/3/5 额外开销 ≤10%（约 260–500 A100-hours + 100–300 CPU-core-hours）；若 AD-3 不启动，释放该预算给 AD-1/AD-2 的 N-甲基/D-AA 优化臂。

### 9.3 角色

| 角色 | 职责 |
|---|---|
| 计算负责人（1） | 流程、四臂、APCyc、打分、交付 |
| 结构生物学家（0.5） | 结构准备、表位、HADDOCK3、物理轨判读 |
| 化学信息学/预测（0.5–1） | 透膜/BBB/口服预测、描述符、ML、校准 |
| 数据/ML 工程（0.5） | 数据资源、CPDB、训练/验证、可复现 |
| AD 生物学顾问（0.2） | CD33 微胶质机制、P22/Aβ 吞噬、AL003/临床背景、TPP 功能假设 |
| 项目负责人（0.3） | TPP、决策、里程碑 |

---

## 10. 风险与局限性（纯计算）

| 风险/局限 | 触发 | 应对 |
|---|---|---|
| 预测器域移 | 环肽/非天然/非标桥超出训练域 | 多方法共识、适用域、置信度降级、保守表述 |
| CPDB 偏倚 | 二硫键/可结晶/天然产物为主 | 只用于结构/SS 基准；不把结构当 PK |
| AI 假阳性 | 四臂不一致/低 pLDDT | ≥3 臂一致；物理轨；HADDOCK3；不迷信单一分数 |
| **多工具一致≠真实** | 四臂共享训练偏倚/同源模型 | 一致性只作支持证据；加 HADDOCK3/物理轨/MD；交付中写明 |
| **功能预测不确定** | 结合≠功能 | 只写“可能机制”；证据等级 C/D；需实验验证 |
| 构象采样不足 | MD 时长/力场限制 | 增强采样、多个起始构象、报告不确定性 |
| 非标桥代理误差 | CCD 不支持 | 物理轨/PartiDesign；标注 `proxy_chemistry` |
| 透膜预测不可靠 | 环肽数据少 | 2D+3D+ML 共识；只作排序 |
| BBB 预测不可靠 | 体外/体内相关性差 | Kp,uu 只作假设；RMT 备选；降置信度 |
| 口服 F% 不可靠 | 制剂/胃肠/首过 | 只作排序；不承诺 |
| 数据泄漏/过拟合 | 训练/测试同源 | scaffold/temporal split；外部测试 |
| **AD 口服+BBB 双重屏障** | 环肽同时满足 F% 与 Kp,uu 概率极低 | 分阶段 AD-ORAL-STAGE → AD-BBB；不承诺双达标 |
| **AL003 转化风险** | 抗 CD33 抗体 Phase 1 后终止（2022） | 明确功能假设/生物标志物/脑暴露；不把靶点验证当疗效验证 |
| **CD33 功能双向性** | block vs cluster 可能相反 | 默认单价 block；二价/多价单独评估；功能预测 D 级 |
| **CE 模块在二聚体中被埋藏** | I176–S181 rASA≈0；CE 肽可能只能结合单体/界面 | 先做 MD/共折叠 + 二聚界面竞争；AD-3 只作探索，不占主线预算 |
| **CE 序列为计算衍生** | CE-1–CE-6 无实验数据 | 只作假设；Stage 2/5 后必须 MD/SPR/细胞闭环；交付标注“计算衍生” |
| **CD33–CLU 界面未解析** | Dodd 2026 无本地复合物结构 | 用模型/对接；不把 CLU 阻断作为主机制 |
| **二聚界面方向不确定** | stabilize vs disrupt 可能相反 | 分别建模；功能预测 D 级；单价/二价分开评估 |
| **10C8 CDR 衍生肽非验证结合肽** | 从 9VL2 提取，未经游离肽验证 | 只作 AD-1 motif；需 paratope 核对与环化设计 |
| **微胶质毒性/过度吞噬** | CD33 抑制可能过度激活 | 选择性/价态/暴露控制；安全窗口假设 |
| **AD 终点不可预测** | 认知/生物标志物 | 只做计算代理；不预测临床终点 |
| FTO | 表位/化学/制剂专利 | `fto_flag`；正式 FTO 建议 |
| 过度优化 | 追求单一指标 | Pareto；TPP 分层；保留多样性 |

---

## 11. 待确认决策（Kickoff）

| # | 决策 | 选项 | 推荐 |
|---|---|---|---|
| 1 | AD 机制轨 | AD-1 10C8/P22-overlap（主）；AD-2 正构 S1（机制备份）；双轨并行 | **AD-1 主 + AD-2 备份，双轨并行** |
| 2 | 给药/TPP | AD-ORAL 主；AD-ORAL-STAGE 先；AD-BBB 备；三阶段 | **AD-ORAL-STAGE → AD-ORAL / AD-BBB 分阶段** |
| 3 | 化学臂 | 8–12 aa；N-甲基/D-AA/Sar/Aib；HT/SS/BCY；是否启动 AD2-GLYCO | **HT/SS/BCY + N-甲基/D-AA；AD2-GLYCO 作为机制备份** |
| 4 | 口服+BBB 门槛 | F% 1–5%；Kp,uu 0.1–0.3；ER <2–3；是否接受分阶段 | **接受分阶段；双达标只作 stretch** |
| 5 | CADD 证据门槛 | ≥2/4 工具一致 + 关键残基/相互作用 + MD 2 seeds；B 以上 | **推荐：B 以上；low consistency 不进 Top** |
| 6 | 功能假设 | 单价 block；二价 cluster；两者都做 | **默认单价 block；二价/多价单独评估，不默认“价态越高越好”** |
| 7 | AD-3 是否启动 | 不启动 / 只做 CE-1 对照 / CE-2b+CE-6 并行 / 全 CE-1–CE-6 | **CE-2b 主 + CE-6 备选 + CE-1 对照；预算 ≤10%** |
| 8 | AD-3 机制方向 | 稳定二聚体 / 竞争二聚界面 / 两者都做 | **两者都做计算，但默认“竞争/解离”作为 AD 方向假设** |
| 9 | 参考肽面板 | 仅 Siglec / 加 TREM2 / 加口服基准 / 全面板 | **全面板纳入 Stage 0 对照表，但不作为 CD33 阳性对照** |

---

## 附录 A：Stage 0 输入契约（v0.8 AD 口服 + CE-loop）

```yaml
campaign_id: "CD33-CP-AD-2026A-v0.8-ad-oral-ce-loop"
start:
  mode: "de_novo"                 # AD-1/AD-2；AD-3 known_peptide；AD-4 scaffold
  decision_mode: "interactive"    # 化学臂/修饰可授权 autonomous；桥位点为硬门
  known_peptide: null             # AD-1/AD-2 无；AD-3 见 known_peptide_candidates
  known_peptide_candidates:
    - {id: "CE-1", sequence: "CAAPC", topology: "disulfide", disulfide: "C1-C5", role: "loop-only control"}
    - {id: "CE-2", sequence: "WLCAAPCSL", topology: "disulfide", disulfide: "C3-C7", role: "AD-3 lead"}
    - {id: "CE-2b", sequence: "IFSWLCAAPCSL", topology: "disulfide", disulfide: "C6-C10", role: "AD-3 primary"}
    - {id: "CE-3", sequence: "CPIFSWLSAAPTSLGPRTC", topology: "disulfide", disulfide: "C1-C19", role: "full-module tool"}
    - {id: "CE-6", sequence: "CARLSLSWLSAAPC", topology: "disulfide", disulfide: "C1-C14", role: "Sig9-scaffold chimera"}
reference_peptides:
  direct_cd33:
    - {name: "10C8 CDR-H3", sequence: "SRFIGSYSHMDY", note: "paratope-derived from 9VL2; not a validated free peptide"}
    - {name: "CD33 G-G' loop", sequence: "TKYSYKSPQ", note: "self motif; sialic-acid-site selectivity"}
    - {name: "CD33 ITIM Y340", sequence: "ELHYASL(pY)", note: "signaling tool only"}
    - {name: "CD33 ITIM-like Y358", sequence: "TEYSEV(pY)", note: "signaling tool only"}
  siglec_family:
    - {name: "Sig9-PET", sequence: "CARLSLSWRGLTLC", target: "AOC3", note: "disulfide scaffold; clinical PET precedent"}
    - {name: "Siglec-7 8c", sequence: "SWCRPATVNC", target: "Siglec-7", note: "bicyclic optimization benchmark"}
    - {name: "SigE negative", sequence: "CWSWDNLTLC", note: "family selectivity negative control"}
  ad_axis:
    - {name: "TREM2-6", sequence: "CRPAIAHIRTC", note: "microglial cyclic peptide benchmark"}
    - {name: "TREM2-12", sequence: "CRKWAQNTE(Abu)C", note: "microglial cyclic peptide benchmark"}
  competitors:
    - {name: "P22", type: "small molecule", note: "CD33 sialic-acid mimetic"}
    - {name: "3'-sialyllactose", type: "glycan", note: "CD33 ligand"}
  negative_controls:
    - {name: "cp33", sequence: "AQVNSCLLLPNLLGC", note: "FcγRI, not CD33"}
target:
  name: "CD33 / Siglec-3"
  uniprot_accession: "P20138"
  organism: "Homo sapiens"
  oligomeric_state: "dimer (IgC1 betaC-betaC interface)"
  target_class: "cell-surface Siglec lectin"
reference_structure:
  pdb_id: "5IHB"
  chains: ["A"]
  resolution: 2.24
  alternatives:
    - {pdb_id: "9VL2", note: "CD33 + Fab 10C8, 3.18 A; AD-1"}
    - {pdb_id: "6D49", note: "V-set + P22, 1.80 A"}
    - {pdb_id: "7AW6", note: "ECD + P22, 1.95 A"}
    - {pdb_id: "5J06", note: "ECD + 3'-SL, 2.66 A"}
    - {pdb_id: "5J0B", note: "ECD + 6'-SL, 2.48 A"}
    - {pdb_id: "6D48", note: "V-set apo, 1.78 A"}
    - {pdb_id: "8W70", note: "Gemtuzumab Fab only; no CD33"}
  ad3_dimer:
    - {pdb_id: "5J06", chains: ["A","D"], note: "CD33 ECD dimer; betaC-betaC interface; 2.66 A"}
    - {pdb_id: "7AW6", chains: ["A","B"], note: "CD33 ECD dimer + P22; 1.95 A"}
    - {pdb_id: "9VL2", chains: ["A","D"], note: "CD33 dimer + Fab 10C8; 3.18 A"}
assay_construct:
  residue_range: "18-259"
  tags: "C-terminal His6 (remove for design)"
  fusion: null
  native_disulfides: ["C41-C101", "C36-C170", "C164-C213"]
peptide:
  length_range: [8, 12]           # AD 口服优先；AD-2 可 8-14；AD-4 30-40
  cyclization_type: "mixed"
  n_disulfides: 0
  anchors: null
  terminal_capping: "Ac_NH2"
  noncanonical_residues: []
  n_methylations: []              # AD 口服建议 2-4 个
  d_residues: []                  # AD 口服建议 1-3 个
  synthesis_route: "SPPS"
cyclization:
  topology: "bicyclic"
  rings:
    - {type: "head_to_tail", bond: {res1: 1, atom1: "N", res2: 18, atom2: "C"}}
    - {type: "disulfide", bond: {res1: 3, atom1: "SG", res2: 14, atom2: "SG"}}
  scaffolds: []
  staples: []
  capping: "Ac_NH2"
hotspots:
  residues: []                    # AD-1: N20/F21/F44/P46-P48/Y49/Y50; AD-2: R119/K126/Y127/S128/K130; AD-3: I176/S178/L180/L187/R190
  charge_aware: true
  required_across_protomers: true
tpp:
  indication: "Alzheimer's disease"
  route: "oral"
  profile: "AD_ORAL"              # AD_ORAL | AD_BBB | AD_ORAL_STAGE
  staged: true
  permeability_goal: true
  bbb_goal: true
  oral_goal: true
  dual_barrier: true
  permeability_targets:
    pampa: "report"
    caco2: "report"
    mdck: "report"
    efflux_pgp: "report"
    efflux_bcrp: "report"
  bbb_targets:
    bbb_score: "report"
    kp_uu: "report"
    efflux: "report"
  oral_targets:
    f_percent: "report"
    protease_stability: "report"
    aggregation: "report"
    solubility: "report"
    snac_compatibility: "report"
  confidence_required: "medium_or_better"
ad_context:
  mechanism_hypothesis: "CD33 sialic acid binding blockade -> promote microglial Aβ phagocytosis"
  functional_direction: "monovalent block; bivalent/cluster evaluated separately"
  clinical_precedent: "AL003 anti-CD33 antibody AD Phase 1; discontinued 2022"
  functional_prediction_grade_max: "D"
  biomarkers_context: ["CSF/plasma p-tau", "Aβ42/Aβ40", "microglial PET"]
data_resources:
  cpdb: "https://www.frcbs.tsinghua.edu.cn/cpdb/index.html"
  pdb: true
  alphafolddb: true
  permm: true
  b3db: true
  bbb_score: true
  tango_aggrescan_waltz: true
  cabs_dock_pepattract: true
  haddock3: true
  gromacs_openmm: true
frozen_thresholds:
  target_recap_rmsd: 2.0
  ring_bond_tolerance: 0.15
  ring_open_ht_max: 2.5
  ht_relax_max: 3.5
  ring_open_ss_max: 3.0
  ss_relax_max: 4.0
  ss_ca_range: [3.5, 8.5]
  ss_cb_range: [2.8, 5.5]
  monomer_plddt_warn: 0.58
  pose_dockq: 0.23
  contact_pairs_min: 4
  buried_area_min_short: 200
  buried_area_min_long: 300
  clash_cutoff: 2.0
  lev_min_short: 3
  lev_min_long: 5
  physics_metric: "mmgbsa_dG"
  hotspot_recovery: 0.80
  hotspot_recovery_short: 0.60
  hotspot_charge_aware: 0.60
  charge_conflict_ratio: 0.30
  gate_b_effect: 0.10
  seed_ring_frac: 0.60
  threshold_source: "heuristic"
campaign:
  design_count: 60
  n_optimization_rounds: 2
  cyclization_diversity_target: 0.60
  fold_diversity_target: 0.10
  counter_target: "Siglec-5/6/7/9/10 ECD"
  positive_control: "10C8 Fab-CD33; P22; 3'-sialyllactose; Siglec-7 8c; Siglec-9 CE-loop; DST ICOS LI-3; TREM2-6"
  ad3_campaigns:
    - {id: "AD3-CE1", epitope: "D1a", sequence: "CAAPC", disulfide: "C1-C5", role: "control"}
    - {id: "AD3-CE2", epitope: "D1b", sequence: "WLCAAPCSL", disulfide: "C3-C7", role: "lead"}
    - {id: "AD3-CE2b", epitope: "D1b", sequence: "IFSWLCAAPCSL", disulfide: "C6-C10", role: "primary"}
    - {id: "AD3-CE3", epitope: "D1c", sequence: "CPIFSWLSAAPTSLGPRTC", disulfide: "C1-C19", role: "tool"}
    - {id: "AD3-CE6", epitope: "D1b", sequence: "CARLSLSWLSAAPC", disulfide: "C1-C14", role: "chimera"}
  novelty_waived: false
  physics_track: "auto"
  screen_seeds: 1
  final_seeds: 5

cadd:
  report_required: true
  binding_mode: "hypothesis"
  consistency:
    tools: ["protenix_v2", "boltz2", "mol1", "opendde"]
    irmsd_cutoff: 2.5
    contact_jaccard_cutoff: 0.6
    min_tools_agree: 2
    low_consistency_top_block: true
  interaction:
    tools: ["PLIP", "ProLIF", "MD"]
    hbond_distance: 3.5
    salt_bridge_distance: 4.0
    hydrophobic_distance: 4.0
    pi_pi_distance: 5.5
    water_mediated: true
  md:
    length_ns: 200
    seeds: 2
    forcefield: "AMBER/CHARMM"
    ring_strain: true
  alanine_scan: true
  scheme_comparison: true
  screening_funnel: true
  evidence_grades: ["A", "B", "C", "D"]
```

### Campaign 覆盖表

| Campaign | 表位 | 拓扑/化学 | 长度 | Tier | 波次 |
|---|---|---|---|---|---|
| AD1-HT | B1 10C8/P22-overlap | HT | 8–12 | 0 | 1 |
| AD1-SS | B1 | SS | 8–12 | 0 | 1 |
| AD1-BCY | B1 | HT+SS | 8–12 | 0 | 1 |
| AD1-STAPLE | B1 | Hydrocarbon/WHL | 8–12 | 2 | 2 |
| AD1-NMETH | B1 | N-甲基/D-AA/Sar | 8–12 | 2 | 2 |
| AD2-HT | S1 唾液酸正构 | HT | 8–14 | 0 | 1 |
| AD2-SS | S1 | SS | 8–14 | 0 | 1 |
| AD2-GLYCO | S1 | 糖肽/aglycon | 8–14 | 2 | 2 |
| AD2-NMETH | S1 | N-甲基/D-AA/Sar | 8–12 | 2 | 2 |
| AD3-CE1 | D1a loop-only | SS | 5 | 0 | 2 |
| AD3-CE2 | D1b CE module | SS | 9 | 0 | 2 |
| AD3-CE2b | D1b CE module + βC | SS | 12 | 0 | 2 |
| AD3-CE3 | D1c extended CE | SS | 19 | 0 | 2 |
| AD3-CE6 | D1b Sig9 chimera | SS | 14 | 0/1 | 2 |
| AD3-BCY | D1b | HT+SS | 9–14 | 0 | 2 |
| AD4-SCAFFOLD | E1 β-sheet | DST/cyclotide/DDMP | 30–40 | 2 | 3 |
| AD-ORAL-BBB | B1/S1 | 口服+BBB 优先 | 8–12 | 1/2 | 2 |
| AD-ORAL-STAGE | B1/S1 | 口服外周优先 | 8–12 | 1/2 | 2 |

---

## 附录 B：结构/残基核对表

| 项 | 值 |
|---|---|
| UniProt | P20138；胞外 18–259；IgV 19–135；IgC1 145–228 |
| N-糖基化 | N100、N113、N160、N209、N230 |
| 天然二硫键 | C41–C101、C36–C170、C164–C213 |
| **AD-1 9VL2 10C8 表位** | ≤4 Å：N20、F21、F44、P46、I47、P48、Y49、Y50；4–5 Å：H45、K52、T125 |
| **AD-2 S1 唾液酸位点** | E18、F21、H45、R119、K126、Y127、S128、K130 |
| 5J06 唾液酸接触 | E18、F21、R119、K126、Y127、S128、K130 |
| 6D49 P22 接触 | D18、N20、F21、Y50、I66、S68、F117、R119、K126、Y127、S128、Y129、K130、Q133 |
| 7AW6 P22 接触 | F21、P46、P48、Y50、S68、F117、R119、K126、Y127、S128、Y129、K130、Q133 |
| **AD-3 CE-loop 定义** | CE-loop 本体 A182–A184（`AAP`）；βC I176–S181；βE T185–T191；可嫁接模块 I176–G188 `IFSWLSAAPTSLG`；扩展 P174–T192 |
| IgC1/CE 二聚界面 | **CE 模块 I176–G188**；热点 I176（92.6 Å²）、S178（50.3）、L180（62.2）、L187（105.1）、R190（111.5）；CE-loop 本体 A182–A184（`AAP`） |
| 结构 | 5IHB 2.24；5J06 2.66；5J0B 2.48；6D48 1.78；6D49 1.80；6D4A 1.75；7AW6 1.95；9VL2 3.18；8W70 2.5；9BET NMR；6TL8 2.80 |

---

## 附录 C：关键判据速查

| 判据 | 值 |
|---|---|
| 肽长 | 6–40 aa |
| 环原子数 | 10–120 |
| HT T1 | 1.18–1.48 Å；T2 1.48–2.50 Å；T3-far >3.50 Å |
| SS | 2.05 Å；T1 3.0 Å；T2 4.0 Å；Cα 3.5–8.5；Cβ 2.8–5.5；`|p−q|≥3` |
| 删除红线 | clash>0；非预期手性>0；ring spear>0 |
| 靶点回折 | ≤2.0 Å |
| 接触对 | ≥ min(20, max(4, ceil(0.7*len))) |
| 埋藏面积 | ≤12 aa ≥200 Å²；>12 aa ≥300 Å² |
| 热点回收 | 0.80 长肽；0.60 短肽 |
| 闭环 seed | ≥0.60 |
| 计分 | 四臂，分母 12 |
| Tier 2 物理 | Top ≤8–10；权重 ≤1/2 |
| 透膜预测 | PAMPA/Caco-2/MDCK + ER；2 方法共识 |
| BBB 预测 | BBB score + Kp,uu + efflux；置信度 |
| 口服预测 | F% + 蛋白酶稳定性 + 聚集；只作排序 |
| **AD-ORAL** | F% 1–5% + Kp,uu 0.1–0.3 + ER <2–3；双达标不强制 |
| **AD-BBB** | Kp,uu 0.1–0.3 + ER <2–3；非口服 |
| **AD-ORAL-STAGE** | F% 1–5% + 蛋白酶稳定 + AP 低 |
| **AD 功能证据** | P22/10C8 竞争 B/C；Aβ 吞噬 D；不写药效 |
| 预测置信度 | high/medium/low + 适用域 |

---

## 附录 D：参考文献与数据资源

**CD33/环肽：**
1. Pirouzbakht et al. *Bioorg Med Chem* 2025;129:118332（CD33 线性肽）
2. Yazdan et al. *JACS* 2026;148(44):48042–48053（Siglec-7 双环肽）
3. Huang, Terasaka, …, Suga. *Peptide Science* 2024;2023:91–94（Siglec-10 RaPID）
4. Johansen-Leete et al. *JACS* 2026;148(10):10321–10328（环糖肽）
5. *ACS Chem Neurosci* 2026;17(16):3082（TREM2 二硫环肽）
6. Miles et al. 2019（CD33 ± P22；6D48/6D49/6D4A）
7. Vu et al. 2025（CD33 结构；PMC12002911）
8. Godwin et al. *Leukemia* 2021;35:2496–2507
9. Freeman et al. *JITC* 2024
10. Lim et al. *Haematologica* 2025;110(5)
11. 9VL2: CD33/Fab-10C8 complex, *J Biomed Sci*（PubMed 42215976）
12. Dodd 2026, *Nat Commun* 17:8983（CD33M ECD；CD33–CLU）
13. Alix et al. *Comput Struct Biotechnol J* 2026;35:0195（Siglec-9/10 CE-loop 肽；PMC13438033）
14. `_work_cd33/cd33_ce_loop_analysis.md`（5J06/7AW6 CE-loop 定位、SASA、环化几何；2026-12-10）
15. `CD33-cyclic-peptide-design-report.md §4`（CD33 参考肽专章；2026-12-10）
13. Alix 2026, *Comput Struct Biotechnol J* 35:0195（Siglec-9/10 CE-loop）
14. TREM2 计算设计（PubMed 41435973；bioRxiv 2025.09.18.676322）
15. 抗 CD33 纳米抗体（PubMed 31906437；KD 4–270 nM）

**结构/数据资源：**
16. **CPDB: Cyclic Peptide DataBank**, Tsinghua University, https://www.frcbs.tsinghua.edu.cn/cpdb/index.html
17. RCSB PDB；AlphaFold DB；UniProt P20138；PDB CCD
18. **PerMM** macrocycle permeability；PAMPA/Caco-2/MDCK/RRCK 公开数据集
19. **B3DB** BBB 数据库；**BBB score**；P-gp/BCRP 数据/模型
20. TANGO/AGGRESCAN/WALTZ/AMYLPRED；CpHMD
21. CABS-dock/PepATTRACT；HADDOCK3/FlexPepDock；AD CrankPep
22. GROMACS/OpenMM

**透膜/BBB/口服方法学（建议检索）：**
23. bRo5/cyclic peptide permeability 综述（Lokey/Kihlberg/Taevernier 等）
24. chameleon 构象/IMHB/3D-PSA/EPSA 文献（Craik/Wang 等）
25. 口服环肽先例：Semaglutide/SNAC（Rybelsus）、Cyclosporine A、Voclosporin、Icotrokinra、Enlicitide
26. RMT shuttle：TfR1/LRP1/CD98hc/INSR 文献/专利
27. 自聚集/口服多肽：司美格鲁肽 vs 利拉鲁肽（RSC Pharmaceutics 2026）

**KG 知识库：**
28. 《Chapter 1 环肽首尾环化：制约环肽发展的连接位点侧链难题》
29. 《arXiv 2026 环肽生成迈向自动成环：APCyc 同时建模序列、结构和连接拓扑》
30. 《多肽/环肽药物研发：结构骨架简介与 β-sheet 约束肽平台 DST-β-hairpin（2026 NC）》
31. 《环肽药物——细胞渗透性设计》
32. 《口服多肽：比膜渗透性更容易被忽视的是自聚集》
33. 《综述｜多肽-蛋白对接计算工具》

**CADD 分析/验证方法：**
34. PLIP/ProLIF：蛋白–配体相互作用指纹（H-bond/盐桥/疏水/π）。
35. MM-GBSA per-residue decomposition（Schrödinger Prime / AMBER MMPBSA）。
36. In silico alanine scanning（计算 ΔΔG；非实验）。
37. GROMACS/OpenMM MD；RMSD/RMSF/Rg/DSSP/PCA-FEL/H-bond occupancy。
38. Shape complementarity（Sc）；界面静电/疏水互补。
39. 多工具结构一致性：iRMSD/LRMSD/contact Jaccard/pose cluster/score rank correlation。
40. 构象集合/ensemble；chameleon 构象分析。

**AD 适应症/机制/临床：**
41. Miles et al. 2019, *iScience*（P22 结合 CD33 唾液酸口袋促进 Aβ42 吞噬；PubMed 31369984 / PMC6669322）。
42. AL003（抗 CD33 抗体，Alector/AbbVie）AD Phase 1；2022 年终止；Alzforum: https://www.alzforum.org/therapeutics/al003。
43. CD33M vs CD33m：CD33M 抑制、CD33m 促进微胶质吞噬/迁移/增殖（Cambridge repository）。
44. Dodd 2026, *Nat Commun* 17:8983（CD33M ECD 2:2；CD33–CLU）。
45. CD33–CD45 interaction（bioRxiv 2025.07.28.667311）。
46. AD 遗传学：CD33 rs3865444、rs12459419（D2 剪接）等；方向/人群依赖，仅作背景。
47. 口服环肽先例：Semaglutide/SNAC（Rybelsus）、Cyclosporine A、Voclosporin、Icotrokinra、Enlicitide。
48. 自聚集/口服多肽：司美格鲁肽 vs 利拉鲁肽（RSC Pharmaceutics 2026）。

---

## 附录 E：CADD 报告模板（`cadd/cadd_report.md`）

1. **执行摘要**：AD TPP（AD-ORAL/AD-BBB/AD-ORAL-STAGE）、Top 方案/候选、关键结论、证据等级、置信度。
2. **靶点与表位**：CD33 微胶质生物学、P22/Aβ 吞噬、CD33M/m、CD33–CLU、AL003 临床先例、结构/残基/糖基化/二聚/D2 异构体。
3. **设计空间与方案**：拓扑/化学/修饰、AD-1/AD-2/AD-3/AD-4、波次、硬门。
4. **结构预测**：apo/复合物、四臂、pLDDT/PAE/ipSAE/sc_DockQ。
5. **结合位点与作用方式**：B1/S1 表位、朝向、block vs cluster、P22/10C8/CLU 竞争假设。
6. **计算证据**：界面指标、HADDOCK3、MM-GBSA、MD。
7. **多工具一致性**：iRMSD/LRMSD/contact Jaccard/pose cluster/分级。
8. **短程相互作用与关键残基**：PLIP/ProLIF、接触频率、ΔΔG、2D 图。
9. **构象稳定性**：RMSD/RMSF/Rg/H-bond/二级结构/ring strain。
10. **方案比较与筛选漏斗**：`scheme_comparison.csv`、`screening_funnel.csv`、`advance_reason`/`reject_reason`。
11. **AD 口服/BBB 预测**：口服 F%、Caco-2/MDCK、BBB score/Kp,uu、efflux、TPSA/HBD、聚集；分阶段；置信度/适用域/外推标注。
12. **AD 功能假设**：P22/3′-SL 竞争、10C8 竞争、CD33–CLU、二聚调控；Aβ 吞噬/脑 engagement 只作 D 级假设；AL003 转化风险。
13. **局限性与不确定性**：预测器域移、无湿实验、AI 假阳性、代理化学、口服+BBB 双重屏障、功能预测边界。
14. **附录**：图/表/命令/版本/随机种子。

---

**计划书 v0.8（AD 口服 · CE-loop + 参考肽面板 · 纯干实验 + CADD 设计说明）结束。交付物：AD 口服环肽序列、结构、CADD 设计说明（结合位点/作用方式/计算依据/方案比较/多工具一致性/相互作用/构象稳定性/关键残基）、口服/BBB/透膜预测、方法、局限性、CE-loop 自源序列与参考肽面板。下一步：确认 §11 的 AD-1 vs AD-2、AD-ORAL 分阶段、化学臂，以及 AD-3 的启动/机制方向，进入 Stage 1。**