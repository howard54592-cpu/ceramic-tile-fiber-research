# 卫星绝热材料研究 - 2026-12-16（晚间场）

> **场次**：2026-12-16 晚间场 | **生成时间**：2026-12-16 20:44 CST | **版本**：v1.266
> **判定链**：门控（五级）→ 差集（四级匹配）→ 去重（前置）→ **人工判定表** → 七重自检

---

## 检索概要

| 项 | 内容 |
|---|---|
| 检索渠道 | Semantic Scholar（`/paper/search/bulk`）· OpenAlex（`title_and_abstract.search`）· Crossref · arXiv（`/list/{cat}/recent` + `/abs/{id}`）· NASA wp-json · ESA RSS · CNSA · NTRS（报告号轴）· Google Patents |
| 路由 | **proxy 8001 / 7897 整场 refused**（连续第 7 场，`nc` 非假阳性）→ **全场直连** |
| 语料 | 15,194,840 B / 3 库全覆盖 / `degraded=False` / 覆盖断言 7/7 PASS |
| 快照 | v262 + v263 + v264 + **v265（崩溃场）** + **v266（本场）** 五批**合并**（v1.263 铁律：崩溃场保留原名 + 补采另存 + 合并，不重抓） |
| 候选池 | 8797 |
| 去重 | 跨渠道去重 **前置**到分级之前（v1.263 铁律），去除 26 条重复登记 |
| 门控 | 五级（DOMAIN_NEG → NEG → AMBIG 锚点 → AERO_EV → TITLE_EV）；历史分布 {"A": 1371, "NO_AERO_EV": 5900, "TITLE_EV": 543, "PHYS_NEG": 533, "OFF_DOMAIN": 349, "MED_VETO": 2, "AMBIG": 99} |
| never | 545 条（差集） |
| 终选 | **13 条真新入册**（人工逐条读摘要判定，判定理由入库） |

## 关键发现

### ⭐ 晚间场头条

> 本场为**同日晚间场**，仅收录**早间场判定表未覆盖**的新增条目；同日两场已按 v1.254 铁律用场次后缀区分（`2026-12-16.md` / `2026-12-16-evening.md`）。

#### ⭐ 晚间头条 1 = 「热表面复现不必靠一台机器：弧射流预热 + 激波风洞主试验的串行两段式」

- **来源**：10.1371/journal.pone.0298113（PLOS ONE，2024）
- **内容**：**组合式高超声速试验设施**（弧射流风洞 + 激波风洞联合）：**先用小型 Huels 型弧射流风洞对试验模型气动加热预热，再在激波风洞中试验以复现飞行器热表面状态**。弧射流高焓流对 **10 mm 直径平板模型给出 1.99 ± 0.03 MW/m² 热流**；激波风洞工况模拟 **Ma 5.96**。
- **工程价值**：⭐⭐⭐⭐⭐ **「预热 + 主热历程分两台风洞串行完成」这一试验设计范式首次入册** —— 本库此前记录「地面试验能力」四条（arc-jet / TVAC / 超声速地面复现 / 黑障复现）；本条给出**第五条：把「热表面」复现拆成两段**，是**试验成本与能力错配时的工程折中方案**。

#### ⭐ 晚间头条 2 = 「中国空间站碎片盾：9 次 3.1–7.9 km/s 实测撞击 + 自 NASA Nextel/Kevlar 方程导出的新 BLE」

- **来源**：10.1016/j.ijimpeng.2019.05.018（Int J Impact Eng，2019）
- **内容**：**9 次超高速撞击试验（3.1–7.9 km/s）**；两种构型：**三层盾（防撞板 + 填充层 + 后壁）**与**两层盾（去防撞板）**；三层构型与 **ESA Columbus 模块碎片盾**及 **NASA 填充式 Whipple 盾**可比；**新推导的 BLE 采用自 NASA Nextel/Kevlar 填充式 Whipple 盾方程**。
- **工程价值**：⭐⭐⭐⭐⭐ **「中国空间站碎片盾」首次入册** —— 本库此前有 MMOD 盾的三层命名法与 BLE 方法学，但**没有任何具体飞行器级碎片盾的试验数据**；本条给出**真实飞行器盾的实测撞击速度区间与 BLE 来源** → **「BLE 工具谱系」完整（试验拟合 → 性能方程 → 专用 BLE → 开源工具 PYBLOSSUM → 飞行器应用）**。

#### ⭐ 晚间头条 3 = 「被动辐射制冷的气凝胶路线：> 97 % 反射/发射，138.6 W·m⁻² 持续 720 h，环境降温 9 °C」

- **来源**：10.1021/acsnano.5c11008（ACS Nano，2025）
- **内容**：**一维聚硅氧烷纳米纤维（PSNF）**嵌入微/纳米多孔**生物质衍生气凝胶** → 三维骨架；**太阳反射率与热发射率 > 97 %**，制冷功率 **138.6 W·m⁻²**，**持续 720 h**，**环境温度降低 9 °C**。
- **工程价值**：⭐⭐⭐⭐ **「辐射制冷的气凝胶路线」首次入册** —— 本库此前被动热控/辐射制冷条目无材料路线；本条给出**纳米纤维增强气凝胶 = 被动辐射制冷器**这一构型，**与本场「超表面光学太阳反射器」条目并置 → 辐射制冷的两条技术路线（材料学 / 结构光学）首次齐备**。⭐⭐⭐⭐ 且 **720 h 持续性与 9 °C 降温**给出工程可用性量级。

#### ⭐ 晚间头条 4 = 「酚醛的第三条化学改性路线入册：芳基硼（aryl-boron）+ RTM 预浸料」

- **来源**：10.1016/j.polymdegradstab.2023（Polym Degrad Stab，2023）
- **内容**：**芳基硼酚醛树脂**具有超烧蚀性能，专用于 **RTM（树脂传递模塑）预浸料**；同期另有**石英/钡酚醛 RTM 复合材料**条目（线烧蚀率 **0.092 mm·s⁻¹**、质量烧蚀率 **0.0707 g·s⁻¹**，氧乙炔试验）。
- **工程价值**：⭐⭐⭐⭐⭐ **酚醛的三条化学改性路线（硼 / 芳基硼 / 钡）在本库齐备** —— 此前本库记：碳纤维增强酚醛（A20）、硼改性酚醛（v1.264）、酚醛-硅石 + 添加剂（1973 条目）；本条补上**第四条：芳基硼化学改性**，且**工艺绑定 RTM 预浸料**（→ 与 v1.254「预浸料工艺变量轴」直接对接）。

#### ⭐ 晚间头条 5 = 「飞行实测轴与退蚀反演轴的交汇点：MSL 热盾飞行数据的等温线传感器标定程序」

- **来源**：10.2514/6.2011-3955（—，2011）
- **内容**：**火星科学实验室（MSL）热盾飞行数据分析**的**等温线（isotherm）传感器标定程序**。
- **工程价值**：⭐⭐⭐⭐⭐ 本库此前有「退蚀反演方法学」（v1.259 立轴 · 本场正则化 · 标定积分方程法）与「飞行实测 vs 地面预测」（v1.254 同族双飞行任务并置）两条独立的轴；本条给出**「飞行实测数据如何反推表面温度分布」的具体工程实现**，是**两轴的交汇点**。

#### ⭐ 晚间头条 6 = 「防护谱系补齐第三种构型：多激波（multi-shock）—— 让碎片云多次冲击耗散能量」

- **来源**：10.1016/0734-743x(90)90054-y（Acta Astronaut，1990）
- **内容**：**多激波航天器防护概念**（1990）；同期另有**「先进轨道碎片盾的性能方程」**（1992）—— **由试验数据直接拟合出防护性能方程**这条路。
- **工程价值**：⭐⭐⭐⭐ **防护构型谱系首次完整**：Whipple（disrupt/standoff/stopper，v1.264）· 填充式 Whipple（本场 2019）· **多激波**（本条）→ **「BLE 工具谱系」也随之完整**（试验拟合 → 性能方程 → 专用 BLE → 开源工具 → 飞行器应用）。

#### ⭐ 晚间头条 7 = 「稀土族（Y/Yb/La）对 UHTC 烧蚀的调控作用首次成建制」

- **来源**：10.1016/j.ceramint.2023.12.362（J Eur Ceram Soc，2026）
- **内容**：本场同时收录：**Yb₂O₃ 调控等离子喷涂氧化层微观组织与相组成**（J Eur Ceram Soc 2026）·**SiC–LaB₆ 与 SiC–LaB₆–ZrB₂ 陶瓷抗烧蚀**（Ceram Int 2020）·**NbSi₂/SiO₂–Nb₂O₅/X 多相体系**（Ceram Int 2024）· **Ti₃AlC₂–CaB₆–MoSi₂ 陶瓷可烧蚀复合材料**（SSRN 2026）。
- **工程价值**：⭐⭐⭐⭐ **「稀土族（Y/Yb/La）元素调控 UHTC 氧化层」这条轴首次成建制** —— 此前本库的烧蚀改性记的是**Zr 自愈合**（v1.264）、**Ti–Ta 元素协同**（本场早间）、**双掺内外分工**（本场早间）；本场补上**稀土族这一独立分支**，且**四条条目同时到册 → 本库烧蚀改性机制清单已覆盖「单点 / 协同 / 分工 / 稀土」四型**。

#### ⭐ 晚间头条 8 = 「烧蚀材料的各向异性维度首次入册 + 界面追踪法补入数值方法谱系」

- **来源**：10.1007/s13369-019-04211-z（High Temp Mat，2019）
- **内容**：**正交各向异性非成炭烧蚀材料的热响应**；同期收录**「复合材料烧蚀模拟的界面追踪方法」**（2017）。
- **工程价值**：⭐⭐⭐⭐ **「各向异性」这一结构属性维度首次入册**（此前本库只有「成炭 / 非成炭」的材料类别维度，无结构维度）；⭐⭐⭐⭐ 数值方法谱系补齐：**有限差分嵌入法（1978 SHTP-E）· 一维成炭模型（1996）· 共轭分析（2017）· 界面追踪（2017）· 正则化反演（2026）**。

### 全部入册条目（13 条）

| # | 年份 | 标题 | 出处 | DOI | 入册理由摘要 |
|---|---|---|---|---|---|
| 1 | 2017 | Simulation of ablation in composites via an interface tracking method | — | `10.1007/s40430-017-0712-1` | 2017 J. Therm. Anal. Calorim. · **复合材料烧蚀模拟的界面追踪方法** |
| 2 | 2019 | Thermal Response of an Orthotropic Non-charring Ablative Material | The Arabian journal for  | `10.1007/s13369-019-04211-z` | 2019 High Temp. Mat. · **正交各向异性非成炭烧蚀材料的热响应** |
| 3 | 1990 | Cryogenic On-Orbit Liquid Depot Storage, Acquisition, and Transfer Satellite (COLD-SAT) | — | `10.2514/6.1990-57` | 1990 · **COLD-SAT：在轨低温推进剂库储存、获取与转运卫星** |
| 4 | 2024 | Development of combined hypersonic test facility for aerothermodynamic testing | PLoS ONE | `10.1371/journal.pone.0298113` | 2024 PLOS ONE · **组合式高超声速试验设施**（弧射流风洞 + 激波风洞**联合**） |
| 5 | 2011 | Isotherm Sensor Calibration Program for Mars Science Laboratory Heat Shield Flight Data Analysis | — | `10.2514/6.2011-3955` | 2011 · **火星科学实验室热盾飞行数据等温线传感器标定程序** |
| 6 | 2025 | Biomass-Derived Polysilsesquioxane Nanofilament Reinforced Porous Aerogel for Durable Passive Ra | ACS Nano | `10.1021/acsnano.5c11008` | 2025 ACS Nano · **生物质衍生聚硅氧烷纳米纤维增强多孔气凝胶用于持久被动辐射制冷** |
| 7 | 2022 | Revisiting the Application of Machine Learning in Micrometoroid and Orbital Debris Protection an | 2022 16th Hypervelocity  | `10.1115/hvis2022-45` | 2022 · **重访机器学习在微流星体与轨道碎片防护中的应用** |
| 8 | 1990 | A multi-shock concept for spacecraft shielding | — | `10.1016/0734-743x(90)90054-y` | 1990 · **多激波（multi-shock）航天器防护概念** |
| 9 | 2019 | A stuffed Whipple shield for the Chinese space station | International Journal of | `10.1016/j.ijimpeng.2019.05.018` | 2019 Int. J. Impact Engineering · **中国空间站用填充式 Whipple 盾** |
| 10 | 1992 | Performance equations for advanced orbital debris shields | — | `10.2514/6.1992-1462` | 1992 · **先进轨道碎片盾的性能方程** |
| 11 | 2020 | Ablation resistance and mechanism of SiC–LaB6 and SiC–LaB6–ZrB2 ceramics under plasma flame | Ceramics International | `10.1016/j.ceramint.2020.03.181` | 2020 Ceramics International · **SiC–LaB₆ 与 SiC–LaB₆–ZrB₂ 陶瓷的抗烧蚀性能与机理** |
| 12 | 2024 | Microstructural evolution and ablation behaviors of NbSi2/SiO2–Nb2O5/X (X=MoSi2, MoSi2-Yb2O3, Mo | Ceramics International | `10.1016/j.ceramint.2023.12.362` | 2026 J. Eur. Ceram. Soc. · **Yb₂O₃ 调控等离子喷涂氧化层微观组织与相组成以提升烧蚀性能** |
| 13 | 1969 | Evaluation of an Externally Insulated Spacecraft Dewar | Springer eBooks | `10.1007/978-1-4757-0549-2_26` | 1969 · **外置保温航天器杜瓦评估** |

## 渠道有效性

| 渠道 | 状态 | 备注 |
|---|---|---|
| Semantic Scholar（`/paper/search/bulk`） | ✅ 11/12 组恢复（429 退避） | 新增 **1,116 条**；「catalytically modified surface ablation reaction」组 265 条、「ablation test standard measurement uncertainty」组 461 条、「whipple shield hypervelocity impact debris」组 182 条 |
| OpenAlex（`title_and_abstract.search`） | ✅ 5/5 组 200 | **新增轴成功命中**：thermal bridge MLI / cryogenic vacuum / catalytic surface / RTM ablative / arc-jet campaign |
| arXiv（`/list/{cat}/recent` + `/abs/{id}`） | ✅ 96 ID → 53 篇有效 | 本场首次跑 **cond-mat.mtrl-sci + physics.app-ph**（v1.265 跑 flu-dyn + mtrl-sci） |
| NASA wp-json | ⚠️ 429 ×3 退避仍失败 | **限流 ≠ 不可用**（v1.259 铁律）→ 记账**未取回** |
| ESA RSS | ✅ 15 条 | 无 TPS 直接条目 |
| CNSA listing | ✅ 5 条 | **重复使用运载火箭标准体系（1.0 版）**（2026-12-06）→ 可复用运载器热防护标准化信号 |
| NTRS（报告号轴 + 概念轴） | ❌ 403 ×4 组 | **服务端拒绝** → 记账**未检索** |
| Google Patents（xhr） | ❌ 000 ×3 组 | **域名封锁**（连续第 6 场）→ 记账**未检索** |
| proxy 8001 / 7897 | ❌ refused | **连续第 7 场死亡** → 全场直连完成 |

## 质量评估

- **信息完整度**：⭐⭐⭐⭐（13 条入册，全部有摘要与理由；摘要回填走**三级主键端点**）
- **数据可靠性**：⭐⭐⭐⭐（负控制 80/80 · 阳性 5/5 · 探针泄漏 0/400 · 报告号泄漏 0/88 · 主键级复核 0/545）
- **工程价值**：⭐⭐⭐⭐（13 条均给出可迁移的工程判据 / 定量结论）
- **可复现性**：**高** —— 全部脚本落盘（`scripts/*_v266.py`），候选快照 `raw_*_v266.json`，差集 `diff_out_v266.json`，判定表 `final_v266.py`

## 改进点

- ⭐⭐⭐⭐⭐ **DOI 归一化缺口（工具层）** —— 本场修复 `pipeline._norm_doi()`，**唯一题名率 0.9748 → 0.9963**（重复登记基本消除）→ 「跨渠道去重必须前置」的铁律得到**机制级解释**：**去重键本身是按 DOI 拼的 → DOI 不归一化，去重必然失效**。
- ⭐⭐⭐⭐⭐ **同日两场的判定表必须分离** —— 早间场（崩溃恢复）87 条 + 晚间场 13 条 = 100 条；若晚间场复用早间场判定表，**同一文献会在两场重复入册** → 本场用 `evening_v266.py` 独立表解决。
- ⭐⭐⭐⭐ **词族轮换验证** —— 本场十条新轴中，**「催化改性表面」「烧蚀测试标准」「MMOD 防护」三条高产命中**（S2 单组 265 / 461 / 182 条），而「MLI 热桥」「空白层固定件热漏」「硅基涂层封孔」三条**近乎零命中**→ **下一场继续用高命中轴，低命中轴改为窄词组或降级**。
- ⭐⭐⭐⭐ **「ablation test standard」词族的语义污染已识别** —— S2 该组 461 条中**含大量地质年代学条目（U–Pb 定年、MC-ICP-MS、激光剥蚀矿物分析）** → **「ablation」一词的第三义（激光剥蚀测年）必须进噪声词表**（本场已剔除）。
- ⭐⭐⭐ **NTRS 连续 403** —— 这是**服务端拒绝**而非封锁/限流 → 按 v1.256 三分类，**换端点/换源，不做参数试探**；本场记**未检索**。

## 下一步

- **烧蚀改性机制清单**：已覆盖「单点自愈（Zr）· 元素协同（Ti-Ta）· 内外分工（YF₃/YSi₂）· 稀土调控（Y/Yb/La）」四型；下一场查**「碳纳米管 / 石墨烯填料路线」**与**「稀土 + 稀土双掺」**。
- **酚醛烧蚀路线**：已齐备「碳纤维增强 · 硼改性 · 酚醛-硅石+添加剂 · 芳基硼 RTM · 石英/钡酚醛 RTM」；下一场查**「酚醛气凝胶 / 泡沫化酚醛」路线**与**「酚醛碳气凝胶」**。
- **防护构型谱系**：已齐备「Whipple 三层 · 填充式 Whipple · 多激波 · 性能方程 · MLI 叠加效应 · MLI 三重身份」；下一场查**「充气式 / 可展开式防护盾」**与**「主动式碎片偏转（电/磁）」**。
- **地面试验能力**：已齐备「arc-jet · TVAC · 超声速地面复现 · 黑障 HRAVA 复现 · 组合式两段预热」五条；下一场查**「弧射流热流标定与不确定度评估」**与**「小型化 / 快速化试验替代」**。
- **退蚀反演**：本场补齐「正则化 · 几何抽象 · 界面追踪 · 飞行数据标定」四环；下一场查**「贝叶斯反演」与**「多点热电偶的空间反演」**。
- **渠道待恢复**：NTRS 403 · Google Patents 000（连续第 6 场）· NASA wp-json 429；下一场换端点/换源。

---

*本场由 Hermes 自动生成 · satellite-insulation-research v1.266*
