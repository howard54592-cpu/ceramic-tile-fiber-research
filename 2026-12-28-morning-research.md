# 卫星绝热材料研究记录 — 2026-12-28 早间场（v1.290）

> **场次**：2026-12-28 08:00 CST（早间场）· 编译：AeroFlux · satellite-insulation-research v1.290
> **覆盖窗口**：2026-12-27 08:00 → 2026-12-28 08:00（含 12-27 晚间场 v1.289 的崩溃恢复）

## 检索概要

- **检索渠道**：Semantic Scholar bulk（6 组）· OpenAlex（8 组）· OSTI.gov（7 组）· arXiv listing+abs（4 分类）· NASA wp-json · NTRS（探针）· 专利（6 端点探针）
- **关键词族**：本场 21 组（6 S2 / 8 OA / 7 OSTI）与 12-27 早（v1.288）、12-27 晚（v1.289）**三套全部正交**（精确重叠 0 组，最大 Jaccard 0.571）
- **正交性断言**：前置跑通（抓取前）→ PASS
- **耗时**：约 22 min（含语料增量补齐 9 s + 差集自检 4 min）

## 本场两条最重要结论

1. **⭐⭐⭐⭐⭐ 崩溃场零重抓恢复（v1.263 铁律①「快照冻结 —— 合并而非替换」的唯一现实用途）**
   12-27 晚间场（v1.289）cron 被「空闲超时 601 s」杀掉，但 **S2/OA/OSTI/arXiv/NASA 五批 raw 快照全部落盘**
   （raw_s2_v289 45 条 / raw_oa_v289 228 条 / raw_osti_v289 175 条 / raw_arxiv_v289 75 条 / raw_nasa_v289 7 条）
   → 本场**零重抓**把这些快照合并进候选池 → **v1.289 的分析成果本场一并交付**。
   ⭐⭐⭐⭐ **可推广命题 —— 「重抓不仅浪费工时，更会摧毁可比性」**：差集的前提是同一份可复现的候选池快照；
   崩溃场文件保留原名 + 补采另存新文件 + 差集阶段合并 = 保住「12-27 全天覆盖」完整性。

2. **⭐⭐⭐⭐⭐ 放气轴补上「验收标准文本」层（E1559）**
   本场首次收录 **ASTM E1559《航天器材料污染放气特性试验方法》**（含 E1559 / E1559-03 / E1559-09 / E1559-09R16 四个修订版）
   + 《航天器污染预测与试验技术》+ 《GC/MS 用于航天器污染控制》（2017）
   → 本库放气轴此前 53 年年代链**只有「测量与机理」，没有「标准」**
   → ⭐⭐⭐⭐ **放气验收条款现在可以直接引用方法号**，而不是自述判据。

## 关键发现

### 1. 烧蚀建模输入层：首次收录「组分级（constituent-level）」热解数据
- **2025 T700 碳纤维增强 XNBR 复合材料组分级热解与氧化动力学**（`10.1016/j.carbon.2025.120974`，*Carbon*）
  → 原文自陈定位为「**烧蚀建模的基础**」→ 烧蚀模型的组分质量分数 / 热解焓**不是牌称值，而是逐组分测出来的**
  → ⭐⭐⭐⭐ **验收条款必须写明「材料按组分（含橡胶相 / 纤维相 / 残炭相）分别标定」**
- **autoclave 工艺纳米填充碳-酚醛层板的热化学烧蚀建模 + 实验验证**（`10.5281/zenodo.25194059`）
  → 模型与试验**同场配对**（v1.277 铁律「共享设施与工况」的最强形式），且明确航天器再入用途

### 2. 气凝胶孔结构特征尺度轴（v1.288 待办⑦）：判据级证据到齐
- **2001 由热导率测量反推气凝胶介孔尺寸**（`10.1016/s0022-3093(01)01041-9`）
  → ⭐⭐⭐⭐ **本库首次收录「以热导率反演孔结构」的表征方法学** → 验收须写明「孔结构是用什么方法标定的」
- **2016 双孔径分布粉体二氧化硅气凝胶热导率**（`10.1016/j.ijheatmasstransfer.2016.12.062`）→ 孔结构双峰的传热机理
- **2011 YSZ 多孔陶瓷单向孔道 + 二氧化硅气凝胶浸渍降热导**（`10.1016/j.jeurceramsoc.2011.07.014`）
  → ⭐⭐⭐⭐ **气凝胶首次与热障涂层直接结合**（不是做毡/填料，而是**浸渍进孔道**）
  → 选型条款新增一维「**强化手段是否改变孔道内传热路径**」
- **2025 依赖散射与分形微结构决定气凝胶整体块透明度**（`10.1063/5.0238739`）
  → ⭐⭐⭐⭐ **透明隔热三参数（热导率/透过率/红外发射率）的散射机理侧证据**：
  透明度还取决于「颗粒间空间分布是否小于波长」→ 验收须写明「散射模型是独立散射还是相关散射」
- **2020 耐高温 + 低热导二氧化硅气凝胶**（`10.1016/j.matdes.2020.108640`）· **2018 果胶基超绝热气凝胶热导率/结构相关性**（`10.1016/j.carbpol.2018.05.026`）

### 3. 羽流轴：发动机排气型 + 数值工具层同时到齐
- **2018 液体上面级发动机羽流对 GEO 卫星的分析**（`10.20910/jase.2018.12.5.8`）
  → 羽流三型（电推进 / 化学推进 / **发动机排气**）之第三型的定量条目 → 验收须**绑定目标轨道**
- **2023 月面羽流-表面相互作用（稀薄多相流开源代码 rarefiedMultiphaseFoam）**（`10.3389/fmech.2023.1116330`）
  → ⭐⭐⭐⭐ **羽流轴首次同时拥有「现象 + 工具」**：颗粒搬运与再沉积可建模
- **NATO III 卫星推力器污染预测**（无 DOI）→ 羽流背流污染的几何遮挡实例

### 4. 污染/放气轴：标准 + 方法学 + 组分鉴定 三层同时补齐
- **ASTM E1559 及其 3 个修订版**（`10.1520/e1559` / `-03` / `-09` / `-09r16`）→ **验收标准文本层首次入册**
- **2017 GC/MS 用于航天器污染控制**（`10.1109/icemi.2017.8265881`）
  → ⭐⭐⭐⭐ **放气验收须写明「是否做组分级鉴定而非仅测总质量」**
- **《航天器污染预测与试验技术》**（无 DOI）→ 「预测 + 试验」方法学总纲

### 5. TPS 可维修性（首次成为独立工程维度）
- **2007 航天飞机轨道器「瓦片修理钻孔」再入加热分析**（`10.2514/6.2007-4148`）
  → ⭐⭐⭐⭐ **修理孔本身是气动/热控缺陷源** → 失效模式清单须含「**维修孔与胶接修复区**」

### 6. 热流测量学与转捩方法学（年代纵深补齐）
- **2026 高超声速球体表面热流分布的普适性**（`10.2514/1.j066971`）
  → ⭐⭐⭐⭐ **热流分布从「单条轨迹的剖面」升为「可跨工况复用的普适律」** → 验收须写明热流分布是否依赖来流状态
- **2026 驻点线非平衡气流数值模拟**（`10.2514/1.33144`）· **2026 大直径螺旋歧管方位均匀气膜冷却（含认知不确定度量化）**（`10.5281/zenodo.17808977`）
- **2011 面向航空航天传热的高阶时间导数型深度温度传感器**（`10.1016/j.ijthermalsci.2011.09.018`）
  → ⭐⭐⭐⭐ 「表面温度反推热流」→「导数型直接测热流」的新方法分支
- **超轨道流动中的传热测量**（`10.14264/336031`）· **1994 高超声速流中的激波层与边界层综述**（`10.1016/0376-0421(94)90006-x`）· **1991 高超声速飞行经验**（`10.1098/rsta.1991.0038`）

## 渠道有效性

| 渠道 | 状态 | 备注 |
|------|------|------|
| proxy 8001 / 7897 | ⛔ | **整场 refused（连续第 21 场）** —— 端口 refused + 真实 HTTPS 隧道探针 000 → **全场直连** |
| OpenAlex | ✅ | **8/8 = 236 条**（2 组 `count:0 + db_ms≈25` = 语义收窄信号，非端点故障） |
| OSTI.gov | ✅ | **7/7 = 175 条**（连续第 13 场有效，常驻第 5 渠道） |
| arXiv | ✅ | listing **156 ID**（无效分类 `physics.heat-ph` 探针 **400 ✓**）→ abs **152/156 = 97.4 %** |
| NASA wp-json | ✅（换域） | `www` **429** → 换 `science.nasa.gov` **200 = 7 条**（「换域优先于改参数」第五次兑现） |
| S2 bulk | ⚠️ | **6 组仅 2 组 200 = 12 条**（4 组 429 退避耗尽，退避下限已加到 110 s）→ **S2 仍是产能瓶颈**，下一场继续压组数 |
| NTRS | ⛔ 未检索 | **403 × 2**（连续第 21 场）→ 3 个替代端点（OAI / TRAC / IP 直连）**403 / 000 / 000** |
| 专利 | ⛔ 未检索 | 连续第 21 场：6 端点 md5 **互不相同**（uspto 401 / ppubs 200 外壳 / wipo 403 / cnipa 412 / espacenet 403 / patentsview 000）→ 需 EPO OPS / Lens 正式 key |

## 质量评估

- **七重自检全绿**：负控制 **168/168**（含 v1.288 已交付 22 条真实主键）· 阳性 **35/35** · 唯一题名率 **0.9856** · 探针 **400/400 零泄漏** · 报告号 **88/88 零泄漏** · 前缀剥离回归 **PASS (15/15)** · **判定表 38/38 全命中、0 未命中**
- **判据健康度**：T3-fuzzy 2,631 / T2-title 553 / **T1-doi 98 + T1-id 211 = 309** → 按联合判断铁律**判据未退化**
- **语料**：增量补齐（9 s）→ 三库 339/262/275 文件，双层覆盖度断言全 PASS，degraded=False，**新鲜度 PASS（08:23 > 20:09）**
- **候选**：39,066（跨渠道去重 213）→ 门控 kept 4,814 / dropped 34,252 → never 1,321 → **1,317**（场次间去重 4 条，与历场 4–6 条吻合）
- **入册**：**38 条真新**（A 17 / B 18 / C 3），年代跨 **1963–2026**，**pre-1990 = 4 条（10 %）**
- **可复现性**：中-高（全部 raw 快照 + 判定表 + final 落盘；GitHub 三库推送）

## 改进点

1. ⭐⭐⭐⭐⭐ **S2 连续两场是产能瓶颈**（v1.289 = 11 条 / v1.290 = 12 条，而 OA 236 + OSTI 175 + arXiv 75 = 486 条）
   → 处置：组数压到 ≤6、组间 sleep 25 s、退避下限 110 s（本场已落地）；**下一场考虑把 S2 预算直接转投 OSTI**（连续 13 场 100 % 有效且不限流）。
2. ⭐⭐⭐⭐ **NTRS 连续 21 场 403 且 3 个替代端点全灭** → 换域策略已穷尽，**下一场改为「零 NTRS 预算」**，只在 OSTI 里走报告号轴。
3. ⭐⭐⭐⭐ **专利连续 21 场未检索** → 需 EPO OPS / Lens 正式 key（免费端点已穷尽）。
4. ⭐⭐⭐ **本场修掉一个 `final_vXXX.py` 的真 bug**：标题键全串包含回退写成 `ntf in ntf`（**恒真**）→ 判定表未命中键会误配到 never 池第一条 → 已修为 `ntf in nt or nt in ntf`。
   ⭐⭐⭐⭐ **可推广 —— 「恒真条件」是断言类代码最隐蔽的失败模式**：它不报错，只让断言永远通过。
5. ⭐⭐⭐ **本场修掉 triage 正则的一个尾随 `|` 空分支 bug**：正则末尾的 `|` 产生**空匹配替代项** → 全部候选被判为噪声 → 甄别结果为 0 条。**教训：正则的每个 `|` 交替分支都必须非空。**

## 下一步（按序）

1. **BLE 三维对照表续接**（壁板构型 × 弹丸参数 × 公式族）—— 本场仅得「弹丸速度/形状」侧条目
2. **烧蚀「模型输入声明」四铁律续接**（动力学格式 × 热力学数据库 × **组分级热解数据** × 反应焓/物种）—— 本场已补第三维
3. **放气轴续接**：ASTM E1559 的**比对试验与偏差**（不同试验室 E1559 结果不一致的历史）
4. **深介质充电材料筛选准则**（v1.288 待办③，本场未触及）
5. **冷焊-摩擦学轴**（本场仅得「 dissimilar metal adhesion」词族，未得条目）
6. **现象词族补年代纵深**（本场 pre-1990 仅 10 %，仍低于历场 19–50 %）
7. **羽流三型载荷方向轴**（冲刷 vs 背流定量对照）
8. **透明隔热三参数定量对照**（本场已得散射机理侧，待补定量对照表）
9. **气凝胶孔结构特征尺度轴**（本场已得反演方法学，待补「特征尺度 ↔ 热导率」定量表）

---
**来源**：OpenAlex · OSTI.gov · arXiv · S2 bulk · NASA wp-json | **编译**：AeroFlux · satellite-insulation-research v1.290（2026-12-28 早间场）


## 入册条目明细

> 本场 A 桶 17 条 / B 桶 18 条 / C 桶 3 条，合计 **38 条**；年代跨 1963–2026，pre-1990 条目 **4 条（11%）**。


### A 桶（航天热防护核心 + 可引用数据） —— 17 条

### 1. Constituent-level pyrolysis and oxidation kinetics of T700 carbon fiber-reinforced XNBR composites: A foundation for ablation modeling
**年代** 2025 · **DOI** `10.1016/j.carbon.2025.120974` · **来源** OpenAlex · **检索词** `char oxidation recession pyrolysis` · **分级** A 桶

**入册理由**：2025 T700 碳纤维增强 XNBR 复合材料的「组分级」热解与氧化动力学——明确定位为烧蚀建模的输入基础→本库首次收录「组分级（constituent-level）热解数据」层：烧蚀模型的组分质量分数/热解焓不是标称值，而是逐组分测出来的→验收条款须写明「材料按组分（含橡胶相/纤维相/残炭相）分别标定」

### 2. Thermo-Chemical Ablation Modeling and Experimental Validation of Autoclave-Fabricated Nano-Filled Carbon-Phenolic Laminates for Space Vehicle Re-Entry
**年代** 2026 · **DOI** `10.5281/zenodo.25194059` · **来源** OpenAlex · **检索词** `char oxidation recession pyrolysis` · **分级** A 桶

**入册理由**： autoclave 工艺纳米填充碳-酚醛层板的「热化学烧蚀建模 + 实验验证」成对条目——模型与试验同场配对，且明确是航天器再入用途→补上 v1.274「TPS 工艺轴」的固化工艺（autoclave）侧

### 3. Universality of the Heat-Flux Distribution over a Hypersonic Sphere
**年代** 2026 · **DOI** `10.2514/1.j066971` · **来源** OpenAlex · **检索词** `catalytic recombination flux boundary layer` · **分级** A 桶

**入册理由**：2026《高超声速球体表面热流分布的普适性》——把热流分布从「单条轨迹的剖面」升为「可跨工况复用的普适律」→本库首次收录「热流分布普适性」这一命题→验收条款须写明热流分布是否依赖来流状态而非仅几何

### 4. Numerical Simulation of Stagnation Line Nonequilibrium Airflows for Reentry Applications
**年代** 2008 · **DOI** `10.2514/1.33144` · **来源** OpenAlex · **检索词** `catalytic recombination flux boundary layer` · **分级** A 桶

**入册理由**：驻点线非平衡气流数值模拟（再入应用）——驻点区是催化/解离耦合最强处，与 v1.288「表面催化再结合速率」形成方法学对偶

### 5. Porous YSZ ceramics with unidirectionally aligned pore channel structure: Lowering thermal conductivity by silica aerogels impregnation
**年代** 2011 · **DOI** `10.1016/j.jeurceramsoc.2011.07.014` · **来源** OpenAlex · **检索词** `aerogel pore structure thermal conductivity` · **分级** A 桶

**入册理由**：YSZ 多孔陶瓷单向孔道 + 二氧化硅气凝胶浸渍 → **降低热导率**（热障涂层与气凝胶隔热的首次直接结合）→气凝胶不只做毡/填料，还可作为「孔道内浸渍的降热导相」→选型条款新增「强化手段是否改变孔道内传热路径」一维

### 6. Determination of mesopore size of aerogels from thermal conductivity measurements
**年代** 2002 · **DOI** `10.1016/s0022-3093(01)01041-9` · **来源** OpenAlex · **检索词** `aerogel pore structure thermal conductivity` · **分级** A 桶

**入册理由**：**由热导率测量反推气凝胶介孔尺寸**（2001）——本库首次收录「以热导率反演孔结构的表征方法学」→气凝胶特征尺度轴（v1.288 待办⑦）的判据级证据→验收须写明「孔结构是用什么方法标定的」

### 7. A thermal conductivity study of double-pore distributed powdered silica aerogels
**年代** 2017 · **DOI** `10.1016/j.ijheatmasstransfer.2016.12.062` · **来源** OpenAlex · **检索词** `aerogel pore structure thermal conductivity` · **分级** A 桶

**入册理由**：双孔径分布粉体二氧化硅气凝胶的热导率研究——「孔结构双峰」对热导率的影响机理

### 8. Test Method for Contamination Outgassing Characteristics of Spacecraft Materials
**年代** 2009 · **DOI** `10.1520/e1559-09` · **来源** OpenAlex · **检索词** `outgassing contamination vacuum deposit` · **分级** A 桶

**入册理由**：**ASTM E1559《航天器材料污染放气特性试验方法》**（含 E1559-03 / E1559-09 / E1559-09R16 多个修订版）——本库首次收录**放气轴的「验收标准文本」层**（v1.273 放气轴此前只有测量与机理，无标准）→放气验收条款可直接引用该方法号

### 9. Analysis Study of Liquid Apogee Engine Plume for Geostationary Satellite
**年代** 2018 · **DOI** `10.20910/jase.2018.12.5.8` · **来源** OpenAlex · **检索词** `plume backflow contamination surface` · **分级** A 桶

**入册理由**：液体上面级发动机羽流对地球同步轨道卫星的分析（2018）——羽流三型（电推进/化学推进/发动机排气）之**发动机排气型**的定量条目；GEO 场景 → 验收须绑定目标轨道

### 10. Shock layers and boundary layers in hypersonic flows
**年代** 1994 · **DOI** `10.1016/0376-0421(94)90006-x` · **来源** OpenAlex · **检索词** `reentry transition boundary layer heating` · **分级** A 桶

**入册理由**：《高超声速流中的激波层与边界层》（1994，Prog. Aerospace Sci. 综述）——冲击层/边界层教科书级综述，可作再入热流建模的总纲

### 11. Re-Entry Aeroheating Analysis of Tile-Repair Augers for the Shuttle Orbiter
**年代** 2007 · **DOI** `10.2514/6.2007-4148` · **来源** S2 · **检索词** `surface catalytic wall recombination reaction ` · **分级** A 桶

**入册理由**：**航天飞机轨道器「瓦片修理钻孔」再入加热分析**（2007）——本库首次收录「TPS 可维修性」这一工程维度：修理孔本身是气动/热控缺陷源→失效模式清单须含「维修孔与胶接修复区」

### 12. Dependent scattering and fractal microstructure determine the transparency of aerogel monoliths
**年代** 2025 · **DOI** `10.1063/5.0238739` · **来源** OpenAlex · **检索词** `aerogel new material insulation` · **分级** A 桶

> <p>This study reveals how dependent scattering and microstructure significantly affect electromagnetic wave propagation through aerogel monoliths, contributing to their transparency. Light scattering by particle ensembles is considered “dependent” when the scattering properties rely not only on particle size and optical constants but also on their spatial distribution, typically occurring when the average interparticle distance is small in comparison with the wavelength of incident radiation. Addressing dependent scattering requires solving Maxwell’s equations for complex heterogeneous structures, which is computationally demanding and usually limited to sample thicknesses on the same scale as the wavelength. This study combines computer-generated ambigel microstructures of fractal aggregates of polydisperse nanoparticles and the radiative transfer with reciprocal transaction method to predict the transmittance of thick ambigel slabs. Transmittance measurements of ambiently dried aerogel monoliths (ambigels) with porosities from about 50% to 90% closely matched the predicted values for their digital twins. However, ignoring dependent scattering or particle aggregation led to inaccurate predictions. This study validated the computational framework, and its findings offer insights for designing photonic metamaterials and analyzing their interactions with electromagnetic waves.</p

**入册理由**：**依赖散射与分形微结构决定气凝胶整体块的透明度**（2025）——透明隔热三参数（v1.288 待办⑧）的**散射机理侧**证据：透明度不只取决于孔径，还取决于「颗粒间空间分布是否小于波长」→验收须写明「散射模型是独立散射还是相关散射」

### 13. Lunar plume-surface interactions using rarefiedMultiphaseFoam
**年代** 2023 · **DOI** `10.3389/fmech.2023.1116330` · **来源** S2 · **检索词** `engine plume impingement` · **分级** A 桶

> Understanding plume-surface interactions is essential to the design of lander modules and potential bases on bodies such as the Moon, as it is important to predict erosion patterns on the surface and the transport of the displaced regolith material. Experimentally, it is difficult to replicate the extra-terrestrial conditions (e.g. the effects of reduced gravity). Existing numerical tools have limited accessibility and different levels of sophistication in the modelling of regolith entrainment and subsequent transport. In this work, a fully transient open source code for solving rarefied multiphase flows, rarefiedMultiphaseFoam, is updated with models to account for solid-solid interactions and applied to rocket exhaust plume-lunar regolith interactions. Two different models to account for the solid-solid collisions are considered; at relatively low volume fractions, a stochastic collision model, and at higher volume fractions the higher fidelity multiphase particle-in-cell (MPPIC) method. Both methods are applied to a scaled down version of the Apollo era lunar module descent engine and comparisons are drawn between the transient simulation results. It is found that the transient effects are important for the gas phase, with the shock structure and stand-off height changing as the regolith is eroded by the plume. Both models predict cratering at early times and similar dispers

**入册理由**：**月面羽流-表面相互作用**（稀薄多相流开源代码 rarefiedMultiphaseFoam，2023）——羽流轴的「数值工具层」：羽流冲刷的颗粒搬运与再沉积可建模→羽流-材料轴首次同时拥有「现象 + 工具」

### 14. Spacecraft contamination prediction and testing techniques
**年代** 1981 · **来源** OpenAlex · **检索词** `outgassing contamination vacuum deposit` · **分级** A 桶

**入册理由**：**航天器污染预测与试验技术**（无 DOI 记录）——污染轴的「预测 + 试验」方法学总纲，与 ASTM E1559 构成「标准 + 方法学」对偶

### 15. The application of GC/MS in spacecraft pollution control
**年代** 2017 · **DOI** `10.1109/icemi.2017.8265881` · **来源** OpenAlex · **检索词** `outgassing contamination vacuum deposit` · **分级** A 桶

**入册理由**：**GC/MS 用于航天器污染控制**（2017）——分子污染的组分鉴定手段→放气/污染验收须写明「是否做组分级鉴定而非仅总质量」

### 16. Higher-time derivative of in-depth temperature sensors for aerospace heat transfer
**年代** 2011 · **DOI** `10.1016/j.ijthermalsci.2011.09.018` · **来源** OpenAlex · **检索词** `thermocouple heat flux repeatability` · **分级** A 桶

**入册理由**：面向航空航天传热的**高阶时间导数型深度温度传感器**（2011）——把「表面温度反推热流」升级为「导数型直接测热流」→热流测量学的新方法分支

### 17. Measurement of heat transfer in superorbital flows
**年代** 2000 · **DOI** `10.14264/336031` · **来源** OpenAlex · **检索词** `thermocouple heat flux repeatability` · **分级** A 桶

**入册理由**：超轨道（航天飞机级）流动中的传热测量——本库首次收录**飞行/超轨道工况下的传热实测**条目（地面高焓之外的量级参照）


### B 桶（工程相关但非直接热防护数据） —— 18 条

### 1. VISCOUS AND NONVISCOUS NONEQUILIBRIUM NOZZLE FLOWS
**年代** 1963 · **DOI** `10.2514/3.2096` · **来源** S2 · **检索词** `surface catalytic wall recombination reaction ` · **分级** B 桶

**入册理由**：粘性与非粘性非平衡喷管流（AIAA Journal）——非平衡喷管流的机理层条目，与本库喷管侵蚀轴互补

### 2. Hypersonic flight experience
**年代** 1991 · **DOI** `10.1098/rsta.1991.0038` · **来源** OpenAlex · **检索词** `reentry transition boundary layer heating` · **分级** B 桶

**入册理由**：《高超声速飞行经验》（1991，Phil. Trans. R. Soc.）——真实高超声速飞行的经验总结，属飞行验证层的年代纵深条目

### 3. Skin-Friction Measurements and Flow Establishment Within a Long Duct at Superorbital Speeds
**年代** 2008 · **DOI** `10.2514/1.32668` · **来源** OpenAlex · **检索词** `catalytic recombination flux boundary layer` · **分级** B 桶

**入册理由**：超轨道速度下长管道内的**表面摩擦测量与流动建立**——内部流动的启动/测量问题（对应喷管与通道构型）

### 4. Thermal conductivity/structure correlations in thermal super-insulating pectin aerogels
**年代** 2018 · **DOI** `10.1016/j.carbpol.2018.05.026` · **来源** OpenAlex · **检索词** `aerogel pore structure thermal conductivity` · **分级** B 桶

**入册理由**：**果胶基超绝热气凝胶的热导率/结构相关性**（2018）——「超绝热」级隔热的气凝胶数据，热导率–结构相关式可直接引用

### 5. Preparation of silica aerogels with high temperature resistance and low thermal conductivity by monodispersed silica sol
**年代** 2020 · **DOI** `10.1016/j.matdes.2020.108640` · **来源** OpenAlex · **检索词** `aerogel pore structure thermal conductivity` · **分级** B 桶

**入册理由**：单分散硅溶胶制备**耐高温 + 低热导**二氧化硅气凝胶（2020）——气凝胶「耐温性」与「低热导」同时达标的工艺路线

### 6. Polyacrylonitrile nanofiber reinforced polyimide composite aerogels with fiber-pore interpenetrating structures for sound absorption, air filtration and thermal insulation
**年代** 2023 · **DOI** `10.1016/j.compscitech.2023.110275` · **来源** OpenAlex · **检索词** `aerogel pore structure thermal conductivity` · **分级** B 桶

**入册理由**：**PAN 纳米纤维增强聚酰亚胺复合气凝胶**（纤维-孔互穿结构，2023）——气凝胶力学路线的第五种：纳米纤维与孔结构互穿

### 7. Radiative cooling materials prepared by SiO2 aerogel microspheres@PVDF-HFP nanofilm for building cooling and thermal insulation
**年代** 2024 · **DOI** `10.1016/j.ceramint.2024.09.150` · **来源** OpenAlex · **检索词** `transparent insulation infrared emissivity` · **分级** B 桶

**入册理由**：SiO2 气凝胶微球@PVDF-HFP 纳米膜的**辐射制冷**（2024）——辐射制冷轴的气凝胶载体形态（微球+薄膜）→透明隔热与辐射制冷在「膜形态」上合流

### 8. Customizable Resilient Multifunctional Graphene Aerogels via Blend-spinning assisted Freeze Casting.
**年代** 2023 · **DOI** `10.1021/acsnano.3c02491` · **来源** S2 · **检索词** `aerogel fatigue cycling` · **分级** B 桶

> Graphene aerogels have gained considerable attention due to their unique physical properties, but their poor mechanical properties and lack of functionality have hindered their advanced applications. In this study, we propose a blend-spinning-assisted freeze-casting (BSFC) strategy to incorporate particle-modified carbon fibers into graphene aerogels for mechanical strengthening and functional enhancement. This method offers a great deal of freedom in the creation of customizable multimaterial, multiscale structural graphene aerogels. For example, we fabricated silicon carbide particle modified carbon fiber reinforced graphene (SiC/CF-GA) aerogels. The resulting aerogels display excellent properties such as being ultralightweight and highly resilient and having fatigue compression resistance (1000 cycles at 50% strain). Meanwhile, enhanced resilience inspired the effective strain-sensing capabilities of SiC/CF-GA aerogels with a sensitivity of 13.8 kPa-1. The adjustable dielectric properties due to SiC particle incorporation endow the SiC/CF-GA aerogel with a broad-band (8.0 GHz) effective electromagnetic wave attenuation performance. Besides, different particles could be incorporated into graphene aerogels via the BSFC strategy, allowing for customizable designs. Moreover, multifunctionalities were demonstrated by the modified aerogels, including noise absorption, thermal insu

**入册理由**：**共混纺丝辅助冻铸**制备可定制韧性多功能石墨烯气凝胶（含 SiC 颗粒改性碳纤维）——气凝胶力学路线第 6 条：纺丝工艺自由度

### 9. Blown Composite Films of Low-Density/Linear-Low-Density Polyethylene and Silica Aerogel for Transparent Heat Retention Films and Influence of Silica Aerogel on Biaxial Properties
**年代** 2022 · **DOI** `10.3390/ma15155314` · **来源** S2 · **检索词** `transparent silica aerogel infrared` · **分级** B 桶

> Blown films based on low-density polyethylene (LDPE)/linear low-density polyethylene (LLDPE) and silica aerogel (SA; 0, 0.5, 1, and 1.5 wt.%) were obtained at the pilot scale. Good particle dispersion and distribution were achieved without thermo oxidative degradation. The effects of different SA contents (0.5–1.5 wt.%) were studied to prepare transparent-heat-retention LDPE/LLDPE films with improved material properties, while maintaining the optical performance. The optical characteristics of the composite films were analyzed using methods such as ultraviolet–visible spectroscopy and electron microscopy. Their mechanical characteristics were examined along the machine and transverse directions (MD and TD, respectively). The MD film performance was better, and the 0.5% composition exhibited the highest stress at break. The crystallization kinetics of the LDPE/LLDPE blends and their composites containing different SA loadings were investigated using differential scanning calorimetry, which revealed that the crystallinity of LDPE/LLDPE was increased by 0.5 wt.% of well-dispersed SA acting as a nucleating agent and decreased by agglomerated SA (1–1.5 wt.%). The LDPE/LLDPE/SA (0.5–1.5 wt.%) films exhibited improved infrared retention without compromising the visible light transmission, proving the potential of this method for producing next-generation heat retention films. Moreover

**入册理由**：LDPE/LLDPE + 二氧化硅气凝胶**吹膜透明隔热薄膜**（2022）——透明隔热件的「薄膜形态」工艺数据（0.5–1.5 wt% 填量区间）

### 10. Form-Factor Control of Alginate Aerogels Via Thixotropic Sols: From Monoliths to Fibers to Films.
**年代** 2025 · **DOI** `10.1021/acsami.4c21134` · **来源** S2 · **检索词** `dynamic mechanical analysis aerogel` · **分级** B 桶

> Producing homogeneous alginate aerogel monoliths is challenging due to the uncontrollably fast gelation of sodium alginate (NaALG) solutions, which is typically induced with metal ions. This issue is overcome by decoupling molding from gelation. Aqueous NaALG solutions are first converted into thixotropic liquids via in situ acidification with acetic acid (AcOH) generated gradually through the hydrolysis of acetic anhydride (Ac2O), thus, providing time for casting in molds. The resulting solid-like thixotropic liquids are rigidized into wet gels conforming to the molds by a membraneless dialysis process via nonsolvent-induced phase separation, treatment with strong acids (HCl), or aqueous metal ion solutions (Ca2+, Cu2+, Fe3+, Ni2+, Ag+, Au3+). The thixotropic nature of the NaALG/Ac2O mixtures enables extrusion into fibers or spreading into films, followed by rigidization using the same methods. Wet gels in monolithic, fibrous, or film form were dried into aerogels with supercritical fluid (SCF) CO2. All aerogels were characterized by SEM, N2-sorption porosimetry, IR spectroscopy, solid-state CP MAS 13C NMR, and elemental analysis. Oscillatory rheology tracked the transition of NaALG to thixotropic liquids during Ac2O and AcOH titrations run in parallel. Thixotropic liquids from both titrations were rigidized with the nonsolvent-induced phase separation method and were processe

**入册理由**：海藻酸钠气凝胶的**形貌可控**（整体块→纤维→薄膜，触变溶胶法，2025）——气凝胶「形态自由度」的方法学条目（模具脱耦于凝胶化）

### 11. Ambiently Dried Aerogel-Foam Composites with Gradient Pore Structure for Enhanced Sound Absorption
**年代** 2025 · **DOI** `10.1021/acsami.4c23072` · **来源** OpenAlex · **检索词** `density gradient aerogel insulation` · **分级** B 桶

> Silica-based aerogels are widely regarded as promising sound-absorbing materials due to their low density and high specific surface area. However, their hard surface and small pores hinder sound wave penetration, resulting in a relatively poor sound absorption performance. To overcome this limitation, our study employs melamine foam (MF) as a scaffold to construct a gradient aerogel composite acoustic absorber. This innovative design significantly leads to a low average density (31.3-117.4 mg/cm3) and large density gradient up to 13.7 mg/cm4 (approximately 2.7 times difference compared with the lowest density), and its sound absorption properties are greatly improved, achieving an average absorption coefficient of 87% over the entire frequency band and 95% above 2000 Hz for 30 mm samples. In addition, the best noise reduction coefficient can reach 0.59. For demonstration, simulations further reveal the role of the pore size in enhancing sound absorption. The large pores in the foam skeleton facilitate the coupling of sound waves into the structure, while the small pores in the aerogel effectively block sound wave transmission, providing additional pathways for acoustic energy dissipation. Moreover, the incorporation of aerogel significantly enhances the foam's mechanical properties. In terms of thermal insulation, the presence of aerogel markedly improves the foam's insulating 

**入册理由**：**梯度孔结构的常温干燥气凝胶-泡沫复合体**（密度 31.3–117.4 mg/cm³，梯度 13.7 mg/cm⁴，2025）——「梯度」作为隔热/吸声通用的结构手段（v1.288 梯度族第 4 例）

### 12. Tailoring the Microstructure of Lamellar Ti3C2Tx MXene Aerogel by Compressive Straining
**年代** 2022 · **DOI** `10.1021/acsnano.1c04538` · **来源** S2 · **检索词** `MXene aerogel` · **分级** B 桶

> Aerogels are attracting increasing interest due to their functional properties, such as lightweight and high porosity, which make them promising materials for energy storage and advanced composites. Compressive deformation allows the nano- and microstructure of lamellar freeze-cast aerogels to be tailored toward the aforementioned applications, where a 3D nanostructure of closely spaced, aligned sheets is desired. Quantitatively characterizing their microstructural evolution during compression is needed to allow optimization of manufacturing, understand in-service structural changes, and determine how aerogel structure relates to functional properties. Herein we have developed methods to quantitatively analyze lamellar aerogel domains, sheet spacing, and sheet orientation in 3D and to track their evolution as a function of increasing compression through synchrotron phase contrast X-ray microcomputed tomography (μCT). The as-cast domains are predominantly aligned with the freezing direction with random orientation in the orthogonal plane. Generally the sheets rotate toward flat and their spacing narrows progressively with increasing compression with negligible lateral strain (zero Poisson’s ratio). This is with the exception of sheets close to parallel with the loading direction (Z), which maintain their orientation and sheet spacing until ∼60% compression, beyond which they exh

**入册理由**：压应变**调控层状 Ti3C2Tx MXene 气凝胶微结构**（2022）——「用外载而非化学改性调孔结构」的第三条力学/热学耦合路径

### 13. Visible-infrared dual-band stealth multifunctional fabric based on thermochromic-silica aerogel hollow fibers and ITO coating
**年代** 2026 · **DOI** `10.1016/j.jallcom.2026.189299` · **来源** OpenAlex · **检索词** `transparent insulation infrared emissivity` · **分级** B 桶

**入册理由**：**热变色-二氧化硅气凝胶空心纤维 + ITO 涂层的可见-红外双波段隐身织物**（2026）——Janus/双面异质路线（v1.288「发射率冲突第三条解法」）在**纤维形态**上的延伸

### 14. Azimuthally Uniform Film Cooling via Large Helical Manifolds: A Parametric Exploration with Full Epistemic Uncertainty Quantification for Reusable High-Pressure Methalox Rocket Nozzles
**年代** 2025 · **DOI** `10.5281/zenodo.17808977` · **来源** OpenAlex · **检索词** `nozzle throat liner erosion cooling` · **分级** B 桶

**入册理由**：**大直径螺旋歧管方位均匀气膜冷却**（可复用高压甲烷发动机，含完整认知不确定度量化，2025）——喷管/燃烧室冷却侧的「构型 + 不确定度」成对条目

### 15. SIMAT Application for Aerospace Corrosion Protection and Structural Repair
**年代** 2006 · **DOI** `10.31399/asm.cp.itsc2006p0185` · **来源** S2 · **检索词** `cold spray coating deposition process` · **分级** B 桶

> Supersonically Induced Mechanical Alloy Technology (SIMAT™) also known as gas-dynamic spraying is under development for corrosion protection and material repair for aluminum airframe structures. This technology enables material powder consolidation that is not possible using other spray technologies. Similar to cold spray but based on compact spray head with nozzle powder feed, SIMAT™ is a low temperature process and does not create the high-temperature environment that affects both the substrate (especially thermally non-stable substrates) and the deposited coating. The emerging SIMAT™ technology, now in development, has the potential for coating, repairing, joining and rapid prototyping powder based materials. The SIMAT™ method adds new flexibility to powder material deposition producing thin to very thick deposits of various metals and metal-ceramic mixtures based on a cold spray particle kinetic approach inducing impact fusion. Solid particles in the size range of 10 to 100 microns are accelerated into a supersonic stream (ranging from 300 to 1200 m/s) using compressed air. These high velocity cold particles are projected on to a work piece. There is no heat discharge in the spray device itself, thus the powder material retains original characteristics. This spraying technique can generate a wide range of deposited layers with thickness ranging from tens of microns up to as

**入册理由**：SIMAT（气体动力喷涂）用于**航空航天腐蚀防护与结构修理**（2006）——冷喷涂族的方法学前身条目，说明「低温固相沉积」在航天器上的早期用途

### 16. Analysis of gaseous thermal conductivity models for silica aerogels
**年代** 2012 · **来源** OpenAlex · **检索词** `aerogel pore structure thermal conductivity` · **分级** B 桶

**入册理由**：二氧化硅气凝胶**气相热导率模型**分析——气凝胶热导 = 固相 + 气相 + 辐射三项耦合，本条是「气相项」的建模依据→验收须声明是否计入残余气体热导

### 17. Structure and thermal properties of doped SiO_2 aerogels
**年代** 1999 · **来源** OpenAlex · **检索词** `aerogel pore structure thermal conductivity` · **分级** B 桶

**入册理由**：**掺杂二氧化硅气凝胶的结构与热学性质**——掺杂（改性剂）改变孔结构进而改热导的机理条目

### 18. Heat-Transfer and Flow-Field Tests of the McDonnell Douglas-Martin Marietta Space Shuttle Configurations
**年代** 1973 · **来源** OpenAlex · **检索词** `reentry transition boundary layer heating` · **分级** B 桶

**入册理由**：**航天飞机（MDC）构型的传热与流场试验**——本库首次收录航天飞机全尺寸构型的地面传热试验条目，与本库 TPS 谱系直接衔接


### C 桶（背景 / 方法学） —— 3 条

### 1. Thruster Contamination Predictions for NATO III Satellite.
**年代** 1975 · **来源** OpenAlex · **检索词** `plume backflow contamination surface` · **分级** C 桶

**入册理由**：NATO III 卫星推力器污染预测——羽流背流污染轴的具体卫星案例（几何遮挡效应）

### 2. The MetNet vehicle: a lander to deploy environmental stations for local and global investigations of Mars
**年代** 2016 · **DOI** `10.5194/gi-6-103-2017` · **来源** S2 · **检索词** `inflatable decelerator` · **分级** C 桶

> Abstract. Investigations of global and related local phenomena on Mars such as atmospheric circulation patterns, boundary layer phenomena, water, dust and climatological cycles and investigations of the planetary interior would benefit from simultaneous, distributed in situ measurements. Practically, such an observation network would require low-mass landers, with a high packing density, so a large number of landers could be delivered to Mars with the minimum number of launchers. The Mars Network Lander (MetNet Lander; MNL), a small semi-hard lander/penetrator design with a payload mass fraction of approximately 17 %, has been developed, tested and prototyped. The MNL features an innovative Entry, Descent and Landing System (EDLS) that is based on inflatable structures. The EDLS is capable of decelerating the lander from interplanetary transfer trajectories down to a surface impact speed of 50–70 m s−1 with a deceleration of The EDLS is designed to orient the penetrator for a vertical impact. As the payload bay will be embedded in the surface materials, the bay's temperature excursions will be much less than if it were fully exposed on the Martian surface, allowing a reduction in the amount of thermal insulation and savings on mass. The MNL is well suited for delivering meteorological and atmospheric instruments to the Martian surface. The payload concept also enables the use o

**入册理由**：MetNet 火星着陆器网络（2016）——行星着陆器热/结构设计背景条目

### 3. Selective Sorbent Design: CaS Aerogel for Rapid Remediation of Aqueous Pb (II)
**年代** 2026 · **DOI** `10.1021/acs.chemmater.5c03082` · **来源** OpenAlex · **检索词** `aerogel pore structure report` · **分级** C 桶

> Heavy metals are a persistent environmental problem due to their high toxicity, even at very low concentrations (parts per billion, ppb). The removal of such diluted heavy metals is challenging because of the competition the counterions (Ca<sup>2+</sup>, Na<sup>+</sup>, Mg<sup>2+</sup>, etc.) present in natural water bodies. The design of sorbents capable of removing ions below the action limit (15 ppb for Pb<sup>2+</sup>) requires a strong driving force for selective uptake and rapid removal. In this work, we report the synthesis of porous CaS aerogels (surface area = 143.6 m<sup>2</sup>/g) by oxidative assembly of CaS nanoparticles and describe their use in selective Pb<sup>2+</sup> ion remediation from water. Despite the presence of amorphous CaCO<sub>3</sub> (up to 50 wt %) in the gel network, the gels demonstrated a capacity of 17.1 mmol Pb/g aerogel (3543 mg/g), and this could be augmented to 22.5 mmol Pb/g aerogel (4593 mg/g) by modifying the synthesis to reduce CaCO<sub>3</sub> content to ca. 15 wt %. Moreover, the selectivity of CaS aerogels toward Pb<sup>2+</sup> ions is high, as evidenced by little-to-no change in the distribution constant (K<sub>d</sub> ∼ 10<sup>4</sup>) in the presence of competing ions (1 M) such as Na<sup>+</sup>, Mg<sup>2+</sup>, and Ca<sup>2+</sup>. During remediation with low concentrations (100 ppb) of Pb<sup>2+</sup> with CaS aerogels, the l

**入册理由**：CaS 气凝胶选择性吸附铅离子（2026）——气凝胶作为吸附剂的表征数据，非航天用途，仅作材料族背景
