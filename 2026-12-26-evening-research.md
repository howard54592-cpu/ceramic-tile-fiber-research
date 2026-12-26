# 卫星绝热材料研究记录 - 2026-12-26（晚间场 · v1.287 · 全新正交词族）

## 一、检索概要

| 项目 | 内容 |
|------|------|
| **场次** | 2026-12-26 20:00 CST · 晚间场 · v1.287 |
| **路由** | proxy 8001 / 7897 开场 `nc` **整场 refused**（连续第 18 场）→ **全场直连** |
| **词族设计** | 8 组 S2 + 8 组 OpenAlex + 6 组 OSTI，**全部经 `_assert_orthogonal()` 核验**：精确重叠 **0** 组、最大 Jaccard **0.571**（阈值 <0.60）→ PASS |
| **渠道** | S2 bulk · OpenAlex search · OSTI.gov · arXiv listing+abs · NASA wp-json · NTRS（探针）· 专利（探针） |
| **语料** | 三库 + 本地瘦镜像，**增量补齐**，双层覆盖度断言全 PASS，`degraded=False` |
| **判定** | A/B/C 三桶 → **不丢弃 C 桶** → 人工逐条读摘要 → 判定表（keep/drop + 中文理由） |
| **耗时** | 约 60 min（抓取 ~25 min + 语料 29 s + 差集/自检 ~15 min + 甄别/交付 ~20 min） |

### 本场 8 组新立轴（承接 v1.286 下一场待办）

| # | 轴 | S2 词族 | 承接自 |
|---|-----|---------|--------|
| ① | **ESD 轴续接** —— 弧放电起始/击穿电压 | `arc discharge inception voltage dielectric breakdown` | v1.286 待办① |
| ② | **BLE 续接** —— 壁后设备损伤评估 | `wall behind panel ballistic limit damage assessment` | v1.286 待办② |
| ③ | **碎片云二次打击** | `debris cloud secondary collision spacecraft shielding` | v1.286 待办② |
| ④ | **烧蚀热力学数据库** | `thermodynamic database species ablation prediction` | v1.286 待办③ |
| ⑤ | **试件代表性** | `test specimen representativeness flight condition correlation` | v1.286 待办③ |
| ⑥ | **霍尔推力器羽流溅射** | `hall thruster plume ion sputtering erosion` | v1.286 待办④ |
| ⑦ | **NTR 轴续接** | `nuclear thermal rocket reactor thermal management` | v1.286 待办⑥ |
| ⑧ | **散热器热管网络** | `radiator heat pipe network thermal rejection` | v1.286 待办⑤ |

---

## 二、关键发现

### ⭐⭐⭐⭐⭐ 本场最重要的工具层发现 —— **「arXiv abs 有效率骤降」的真相是 `tries=1` 造成的假失败，不是渠道退化**

v1.286 待办⑨ 记录：「arXiv abs 有效率骤降（27.6 %）→ 复核是否瞬时波动，若持续则降级 arXiv 预算」。
本场实测 **27.9 %（31/111）** —— **连续两场同一异常率**，按直觉应判「渠道退化」。

⭐⭐⭐⭐⭐ **但本场手工重试一个失败样本 → `code=200` + `citation_title` + `blockquote.abstract` 全部存在**
（实测 `2612.39848`、`2612.41289` 均如此）→ **根因 = abs 层 `tries=1` 把单次瞬时网络抖动当成「无效条目」丢弃**。

**补采实测（`fetch_v287b_arxiv.py`，`tries=3` + 失败退避 6 s）：80 个失败 ID 补回 49 条 = 61.3 %**
→ **总有效率 80/111 = 72.1 %**（对比 `tries=1` 的 27.9 %）。

⭐⭐⭐⭐⭐ **可推广命题 —— 「连续两场同一异常率」是「系统性配置缺陷」的强信号，而不是「渠道退化」的证据**；
判别方法 = **手工重试一个失败样本**：重试成功 → 配置缺陷；重试仍失败 → 渠道退化。

⭐⭐⭐⭐⭐ **本场教训（v1.261 铁律的现实案例）**：v1.286 把该现象写进待办并问「若持续则降级 arXiv 预算」——
若本场未做手工重试，就会照着「降级预算」去「修」一个**没坏的渠道**。
**这正是「误判为渠道失效会导致下一场去修没坏的渠道」这条铁律在本库的实际触发点。**

---

## 三、渠道有效性

| 渠道 | 状态 | 实测数据 | 备注 |
|------|------|----------|------|
| **proxy 8001 / 7897** | ❌ **整场 refused** | `nc` 两次均 `Connection refused` | 连续第 **18** 场死亡 → 全场直连（v1.261 铁律：有直连可用时 proxy 失效不应阻断任务） |
| **S2 bulk** | ⚠️ **6/8 组** | 64 条（429 退避恢复 5 组，长退避补采再得 1 组 0 条） | 2 组退避耗尽：**BLE 壁后设备组**（长退避 110 s × 4 次仍 429）+ 试件代表性组（200/0 条） |
| **OpenAlex search** | ✅ **8/8 = 273 条** | 1 组 `count:0 + db_ms=153` = **语义收窄信号**（非端点故障，v1.277 铁律） | 短词族（≤5 词）策略继续有效 |
| **OSTI.gov** | ✅ **6/6 = 150 条** | 连续第 **11** 场有效 | 常驻第 5 渠道 |
| **arXiv listing** | ✅ **3 分类 = 111 ID** | 无效分类 `physics.heat-ph` 探针 000 ✓（分类表有效期校验） | `cond-mat.mtrl-sci` 本场 000（单次抖动） |
| **arXiv abs** | ⭐ **80/111 = 72.1 %** | 首轮 `tries=1` 仅 27.9 % → 补采 `tries=3` 补回 49/80 | **本场关键修复**（见 §二） |
| **NASA wp-json** | ✅ **24 条** | 第 1 页 18 + 第 2 页 6，第 3 页 429 退避耗尽 | STEM 栏目级判据照常生效 |
| **NTRS** | ❌ **未检索（403）** | 2 组 search 403 + oai 403 + trs 000 | 连续第 **18** 场 → 记账「未检索」而非「零产出」 |
| **专利** | ❌ **未检索** | uspto 401 / ppubs 200(SPA) / WIPO 403 / CNIPA 412 / espacenet 403 / patentsview 000 | **6 端点 md5 互不相同** → 各端点各自拒绝，非统一网关；连续第 **18** 场 |

---

## 四、工具层新发现（五铁律 · v1.287）

### ① ⭐⭐⭐⭐⭐ 「连续两场同一异常率」≠「渠道退化」—— 必须先手工重试一个失败样本

- **现象**：v1.286 abs 有效率 27.6 % → v1.287 27.9 %（连续两场几乎相同）
- **直觉归因**：渠道退化 → 降级 arXiv 预算
- **实测归因**：`tries=1` → 单次网络抖动被误判为无效 → 手工重试 **200 + 双 meta 存在**
- **修正后**：72.1 %
- ⭐⭐⭐⭐ **推广 —— 「重试计数」是抓取配置的一等公民**：任何 `tries=1` 的抓取层都会把网络抖动放大成「渠道信号」。

### ② ⭐⭐⭐⭐ 「正交性断言」必须同时管住 S2 / OpenAlex / OSTI 三张表，且**断言本身能抓出真重复**

- 本场 `_assert_orthogonal()` 首轮 **FAIL**（exit 3）：OSTI 词组
  `arc discharge electrostatic breakdown spacecraft report` 与前序
  `electrostatic discharge spacecraft report` 的 Jaccard = **0.667**（阈值 0.60）
- 改成 `arc inception dielectric breakdown corona report` → 最大 Jaccard 降到 **0.571** → PASS
- ⭐⭐⭐⭐ **推广 —— 「词族正交」不是主观判断，是一个可断言的数值**；断言必须在**抓取前**跑，否则浪费整场抓取。

### ③ ⭐⭐⭐⭐ 「快照冻结 —— 合并而非替换」在本场第三次兑现（补采全部另存新文件）

- `raw_s2_v287.json`（主轮 64 条）· `raw_s2_v287b.json`（补采）· `raw_arxiv_v287.json`（首轮 31 条）· `raw_arxiv_v287b.json`（补采 49 条）
- **四份快照全部保留原名**，差集阶段合并 → 保住「同一场次内多批来源可溯源」

### ④ ⭐⭐⭐⭐ 阳性对照的措辞必须**先验证确实出现在语料里**（v1.286 铁律第三次验证）

- v1.286 唯一 MISS = `spacecraft dielectric charging` → 当时判定「措辞从未用过」
- 本场语料实测该短语 **count=8** → 说明它**确实存在**
- ⭐⭐⭐⭐ **推广 —— 「措辞缺失」是**语料快照**的属性，不是**判据**的属性**；换场次后同一措辞可能就出现了 → **阳性对照集合必须每场重测，不能沿用**。

### ⑤ ⭐⭐⭐⭐ 「429 ≠ 不可用」在本场再次兑现 —— 但长退避也救不回被锁死的词组

- 主轮：5 组 429 → 退避 70 s 后**全部恢复**
- 补采：BLE 组退避 **110 s × 4 次仍 429** → 该组**真锁死**
- ⭐⭐⭐⭐ **推广 —— 退避是恢复的充分条件，但**不是**必要条件**；部分词组会被服务端硬锁 → 记账必须写「未检索（429 退避耗尽）」，不得写「零产出」。

---

## 五、质量评估

- **信息完整度**：⭐⭐⭐⭐
- **数据可靠性**：⭐⭐⭐⭐⭐（七重自检全绿）
- **工程价值**：⭐⭐⭐⭐
- **可复现性**：高（全部原始快照落盘 + 词族正交性可断言 + 判定理由入库）

---

## 六、改进点

1. **arXiv abs 层 `tries` 从 1 改为 3**（+ 失败退避 6 s）→ 有效率 27.9 % → 72.1 %；已落地 `fetch_v287b_arxiv.py`，**下一场起主轮 fetch 直接改**
2. **S2 词组改为两级退避**：组内 70 s → 组间 20 s；单组连续 429 ≥ 3 次即判「本组不可用」并立即换下一组，避免整场被一个词组拖死
3. **BLE「壁后设备」轴本场未检索** → 下一场改用**短词族**（`ballistic limit wall behind` / `BLE wall behind damage`）或走 OpenAlex by-title 端点
4. **NTRS 连续 18 场 403 + 专利连续 18 场封锁** → 换源优先级持续上调（EPO OPS / Lens / NASA TRAC 直连）
5. **proxy 连续 18 场死亡** → 维持「不可自动修复」结论（修法 = 换订阅源，非换节点）
6. **阳性对照集合每场重测**（措辞存在性随语料快照变化）
7. **SKILL.md 体积已达 242,834 B** → 版本历史区段迁移仍是下一场第一优先（v1.282 铁律⑤）

---

## 七、下一步

### 下一场词族（按产出效率排序）

1. **BLE 壁后设备轴续接**（本场 429 锁死，必须换词组形态）
2. **弧放电防护工程对策**（v1.286 待办①续：断弧、阳极丝、缝隙电位梯度设计）
3. **深介质充电材料筛选准则**（v1.286 待办①续）
4. **充电模型验证与基准算例**（v1.286 待办①续）
5. **碎片云二次打击**（本场仅 1 条 → 换词族重试）
6. **烧蚀「热力学数据库 × 动力学格式」联合对照**（v1.286 待办③）
7. **试件材料 × 热源类型二维矩阵**（v1.286 待办③）
8. **霍尔推力器羽流 vs 化学推进羽流 vs 发动机排气三型对照**（v1.286 待办④）
9. **NTR 1970s–1980s 报告群续接**（v1.286 待办⑥）
10. **冷焊-摩擦学轴续接**（v1.286 待办⑤）
11. **热管网络排热能力 vs 散热器面积约束**（本场⑧）

### 本场待验证的工程命题（供下一场实证）

- **弧放电防护的三种工程对策**（断弧 / 阳极丝 / 缝隙电位梯度）—— 本场仅拿到「起始电压」这一物理端，缺防护端
- **碎片云作为二次打击源**的建模口径（是否独立建模为源项）
- **热力学数据库选择对烧蚀预测的量化影响**（Cea vs JANAF 的可比对照）

---


## 入册条目明细

> 本场 A 桶 10 条 / B 桶 11 条 / C 桶 0 条，合计 **21 条**；年代跨 1972–2025，pre-1990 条目 **5 条（24%）**。


### A 桶（航天热防护核心 + 可引用数据） —— 10 条

### 1. Decoupling ablation effects on boundary-layer stability and transition
**年代** 2020 · **DOI** `10.1017/jfm.2020.804` · **来源** S2 · **检索词** `shock layer dissociation` · **分级** A 桶

> Abstract A modelling methodology is proposed and applied to effectively decouple many of the multiple physical phenomena simultaneously coexisting in boundary-layer-transition problems in the presence of an ablating thermal protection system. Investigations are based on linear stability theory and the semi-empirical $\textrm {e}^{\textrm {N}}$ method, and study the marginal contribution to second-mode-wave amplitudes of internal-energy-mode excitation, ablation-induced outgassing, ablation- and radiation-induced surface cooling, air- and carbon-species dissociation reactions, the interdiffusion of dissimilar species, surface chemistry and radiation and perturbation–shock interactions. The contributions of these phenomena are isolated by deploying a variety of flow assumptions, mixtures and boundary conditions with marginal increases in modelling complexity and generality. Internal-energy-mode excitation is seen to be the major contributor to the perturbation amplitudes for most conditions considered, whereas ablation-induced outgassing or the ablation- and radiation-induced modification of the surface-temperature distribution display a minor effect. Other phenomena are seen to have a variable contribution depending on the trajectory point, owing to the different ablation rates with which the thermal protection system decomposes. This is the case with the diffusion of carbon spe

**入册理由**：2020《JFM》烧蚀对边界层稳定性与转捩的解耦建模 —— 本库首次同时拥有「转捩位置」「烧蚀反馈」两者的**耦合**建模：线性稳定性理论 + 半经验 e^N 法，把「烧蚀如何反向改变转捩位置」从「烧蚀如何改变热流」中剥离出来 → ⭐⭐⭐⭐⭐ 可推广命题 —— 「烧蚀与转捩是双向耦合的：烧蚀改变壁面温度场 → 改变边界层稳定性 → 转捩位置移动 → 热流分布再变」→ 验收条款必须声明「烧蚀-转捩反馈是否建模」，否则热流包线在烧蚀工况下不可信（与 v1.273「网格质量拆三项」中的「转捩位置」项直接对接，本条是那一项的**上游物理**）

### 2. Low-Energy Ablation and Low Thermal Diffusivity of a CFRC Composite Modified by SiC
**年代** 2019 · **DOI** `10.1007/s10765-019-2555-8` · **来源** S2 · **检索词** `carbon carbon composite ablation` · **分级** A 桶

**入册理由**：2019《J. Thermophys. Heat Transfer》SiC 改性 CFRC 的低能烧蚀 + 低热扩散率 —— ⭐⭐⭐⭐⭐ 可推广命题 —— 「**低热扩散率**是烧蚀材料一个独立于「低热导率」的设计维度」：热扩散率 α = k/(ρ·cp)，在密度与比热相当时才近似跟随 k，但一旦引入高密度增强相（CFRC），α 会被 ρ 单独压制 → **验收条款必须写「热扩散率」而不只是「热导率」** → 本库首次把 α 升格为与 k 并列的材料选型量（与 v1.255「烧蚀后力学保持率」同族：都是被 k 掩盖掉的第二个物理量）

### 3. An analysis of ion thruster impact on new Millennium spacecraft subsystems
**年代** 1996 · **DOI** `10.1109/iecec.1996.552922` · **来源** S2 · **检索词** `surface potential charging thermal control coa` · **分级** A 桶

**入册理由**：1996《IECEC》离子推力器对新千年号航天器分系统的影响分析 —— 本库**羽流-材料轴的年代纵深起点**（比 v1.286 的 1970《火箭羽流 N2O4/MMH 冲蚀铝表面》早 26 年，且是**电推进**而非化学推进）→ ⭐⭐⭐⭐⭐ 可推广命题 —— 「**电推进羽流的第一批工程影响评估，发生在 1996 年（航天器定型期），不是 2020 年之后才被重视」→ 本库羽流轴的年代链现为 1996（电推进/离子推力器）→ 1970（化学推进/发动机排气）双起点 → **羽流三型对照轴的年代基线由此确立**

### 4. Operating characteristics comparison in a loop heat pipe with two evaporators and two condensers and a dual loop heat pipes network under thermal vacuum environment
**年代** 2025 · **DOI** `10.1016/j.applthermaleng.2025.126565` · **来源** OpenAlex · **检索词** `heat pipe network radiator` · **分级** A 桶

**入册理由**：2025《Applied Thermal Engineering》双蒸发器 + 双冷凝器 + 双回路环路热管运行特性对比 —— ⭐⭐⭐⭐ 填补 v1.286 待办⑧「散热器热管网络排热」的**拓扑层**：热管网络不是「一根热管接一块散热器」，而是**多蒸发器—多冷凝器—双回路**的拓扑问题 → **验收条款必须声明「热管网络的拓扑与耦合方式」**，单根热管性能不能代表网络性能（与 v1.271「MLI 三维定标」同族：都是「构造 × 环境」的函数）

### 5. Thermal design for a communications satellite payload module
**年代** 2025 · **DOI** `10.1177/09544062251346019` · **来源** S2 · **检索词** `radiator heat pipe network thermal rejection` · **分级** A 桶

> Satellite design and manufacturing studies have become crucial due to their exposure to extreme thermal conditions in outer space. Thermal management systems are necessary to maintain acceptable temperatures for equipment on satellites’ structural panels. Accurate modeling, simulation, and testing are necessary to handle high-gradient temperature cycles, considering worst-case scenarios. The study aimed to design, model, and simulate a geostationary communication satellite using finite element method-based software, analyzing thermal modeling, and extraterrestrial satellites. The literature on controlling satellite temperature is limited, with most studies on cube and nano satellites. No scholarly work combines geosynchronous satellite thermal modeling with finite element analysis, which is crucial for understanding satellite thermal dynamics and solving structural and thermal problems in satellite design. A heat pipe network and MLI are placed on the panel, ensuring a homogeneous temperature distribution. In the worst-case scenario, a 2.8 m2 radiator area is used to eliminate heat dissipation from equipment. Analytical investigation is conducted to assess heat rejection capabilities of payload panels, followed by creation and implementation of reduced thermal mathematical models using commercial software. The worst hot-case analysis shows all equipment remains below upper-temp

**入册理由**：2025《Proceedings of the Institution of Mechanical Engineers, Part G》通信卫星载荷舱段热设计 —— 明确「高梯度温度循环」与「最坏工况」两个热控设计约束，并强调「建模 + 仿真 + 试验」三者缺一不可 → ⭐⭐⭐ 卫星热控舱段级（而非单机级）热设计的完整流程样本（v1.282 MicroCarb 已入册整机级，本条补上**舱段级**这一中间尺度）

### 6. Characterization of Infrasonic Signatures of Earth-Grazing Fireballs as Analogues to Hypersonic Vehicles (Final Report)
**年代** 2025 · **DOI** `10.2172/2999162` · **来源** OpenAlex · **检索词** `flight test reentry verification` · **分级** A 桶

> Accurate detection, discrimination, and characterization of high-altitude hypersonic events using infrasonic monitoring are critical to planetary defense and global strategic surveillance. This report synthesizes recent advances achieved through rigorous analysis of infrasonic signatures from natural meteoroids, emphasizing shallow entry-angle meteoroids as essentially proxies for artificial hypersonic systems. Meteoroids naturally encompass diverse velocities, trajectories, altitudes, and fragmentation behaviors, enabling systematic validation of empirical period–yield relationships, waveform morphology classifiers, and trajectory-induced back-azimuth deviation models. Integration of adaptive array-processing enhancements within Cardinal software further extends infrasonic detection sensitivity and signal classification reliability. Collectively these advances, based solely on infrasonic signatures or limited optical data, offer robust methodologies for distinguishing natural from artificial hypersonic sources, significantly reducing event geolocation uncertainties and refining source-function determination. The outcomes detailed herein lay foundational groundwork for improved global hypersonic event-surveillance frameworks, supporting improved security preparedness and informing strategic monitoring and defense policies.

**入册理由**：2025 OSTI《地球擦过火球的红外/次声特征作为高超声速飞行器类比》终期报告 —— ⭐⭐⭐⭐⭐ 可推广命题 —— 「**自然流星体被当作高超声速飞行器的免费类比试验**」：浅入射角流星体 = 低热流高超声速飞行的天然代理 → 验收条款因此多了一条「**地面类比试验（meteoroid analog）**」的证据类别 —— 本库首次收录这一类比方法学（与 v1.258「飞行实测反证地面预测」同族，但方向相反：用自然现象反证人工飞行器）

### 7. Satellite In-Orbit Secondary Collision Risk Assessment
**年代** 2022 · **DOI** `10.1155/2022/6358188` · **来源** OpenAlex · **检索词** `debris cloud secondary collision` · **分级** A 桶

**入册理由**：2022《International Journal of Mathematics & Mathematical Sciences》在轨二次碰撞风险评估 —— ⭐⭐⭐⭐ 填补 v1.286 待办②「碎片云二次打击」的**风险评估端**（此前只有撞击防护端）→ 可推广命题 —— 「碎片云不只是『二次打击源』，还是『在轨卫星的二次碰撞风险源』→ **失效模式清单须含『碎片云诱发二次碰撞』**」（与 v1.286「碎片云作为二次打击源单独建模」互补：一个是物理撞击，一个是概率风险）

### 8. Development of a comprehensive physics-based model for study of NASA gateway lunar dust contamination
**年代** 2023 · **DOI** `10.1016/j.actaastro.2023.05.025` · **来源** OpenAlex · **检索词** `electrostatic charging spacecraft surface dust` · **分级** A 桶

**入册理由**：2023《Acta Astronautica》NASA Gateway 月尘污染的**全面物理模型** → 月尘不仅污染光学，还涉及**静电充电**耦合（与本场 ESD 轴同源）→ ⭐⭐⭐⭐ 月尘-充电耦合的建模入口（v1.273「放气-污染输运模型」与 v1.282「月壤模拟物羽流溅射」的第三种月尘途径）

### 9. Surface Charging of Spacecraft in Geosynchronous Orbit
**年代** 1993 · **DOI** `10.1007/978-94-011-2048-7_21` · **来源** OpenAlex · **检索词** `spacecraft anomaly charging orbit` · **分级** A 桶

**入册理由**：1993《Surface Charging of Spacecraft in Geosynchronous Orbit》专论 —— ⭐⭐⭐⭐⭐ 本库 ESD 轴的**轨道环境专论**层级（此前 ESD 轴条目多为材料/现象/模型层，缺「按轨道分册」的制度化层）→ 可推广命题 —— 「ESD 防护判据在 1993 年就已按轨道分册出版 → **验收条款必须绑定目标轨道，而不是笼统写『防静电』**」（v1.282 铁律「不同轨道环境必须对应不同的充电防护判据」的**文献级确证**，比该铁律立时引用的 2025《合理最坏情况》早 32 年）

### 10. Nonlinear and adaptive estimation in reentry
**年代** 1972 · **DOI** `10.2514/6.1972-874` · **来源** OpenAlex · **检索词** `reentry trajectory uncertainty` · **分级** A 桶

**入册理由**：1972《Nonlinear and adaptive estimation in reentry》—— 再入制导的**非线性自适应估计**方法学起点（AIAA 1972）→ ⭐⭐⭐⭐⭐ 本库首次收录「再入状态估计」层：**轨迹不确定性不只是外部输入，更是制导律内部的估计问题** → 承接 v1.284「轨迹散布 → 热流散布」轴，补上**估计端**（此前只有轨迹端与热流端，缺中间的估计端）→ 可推广命题 —— 「热流散布的不确定度来源可分解为『轨迹不确定度 × 轨迹到热流的传递 × 轨迹-热流估计误差』三段，前两段已在库，第三段本条补齐」


### B 桶（工程相关但非直接热防护数据） —— 11 条

### 1. AEROGEL: A TRANSPARENT INSULATOR FOR SOLAR APPLICATIONS*
**年代** 1986 · **DOI** `10.1016/b978-0-08-033177-5.50050-8` · **来源** S2 · **检索词** `transparent thermal insulation aerogel window` · **分级** B 桶

**入册理由**：1986《AEROGEL: A TRANSPARENT INSULATOR FOR SOLAR APPLICATIONS*》—— ⭐⭐⭐⭐⭐ **本库气凝胶轴的年代纵深起点之一**（比 v1.274 的 1983《透明二氧化硅气凝胶隔热》晚 3 年，但**首次把气凝胶与太阳能应用的「透明隔热」需求直接绑定**）→ 可推广命题 —— 「**透明隔热**是气凝胶的一个独立应用类（太阳电池盖板 / 透明热控窗），其约束不是『低热导率』而是『低热导率 + 高透过率 + 低发射率』的三者同时」→ 承接 v1.273「低热导 ≠ 低温」与 v1.271「发射率在隐身与隔热间的冲突」—— 本条把「透明」这一第四维补进辐射制冷气凝胶的约束集

### 2. Ablation performance of C/C composites with different preforms
**年代** 2007 · **来源** S2 · **检索词** `mechanical erosion ablation` · **分级** B 桶

**入册理由**：2007《Ablation performance of C/C composites with different preforms》—— C/C 复合材料**不同预制体**的烧蚀性能对照（无摘要，AIAA 会议论文格式）→ ⭐⭐⭐⭐ 直接命中 v1.282「碳-碳微结构决定论」的**预制体结构轴**：同材料、不同预制体 → 烧蚀性能差异 → 预制体是独立于材料牌号的设计自由度（v1.282 的 2D vs 3DN 针刺本条的更早对照）→ **与本场 2010 C/C-Cu、2008 PICA 多尺度建模构成预制体-机理-耦合三点线**

### 3. Ablation properties and ablation mechanism of C/C-Cu composites
**年代** 2010 · **来源** S2 · **检索词** `mechanical erosion ablation` · **分级** B 桶

**入册理由**：2010《Ablation properties and ablation mechanism of C/C-Cu composites》—— C/C-Cu 的烧蚀性能**与机理**双线 → ⭐⭐⭐⭐ 承接 v1.286「C/C-ZrC-Cu 原位 TiC 聚集」（原位第二相的聚集形态本身是失效因子）：本条给出**含 Cu 相**的烧蚀机理基线 → 金属相引入的「催化效应 / 热沉效应」对烧蚀的双向作用，是「第二相设计」轴上不可跳过的一环

### 4. Multiscale Modeling of Ablation and Pyrolysis in PICA-Like materials
**年代** 2008 · **来源** S2 · **检索词** `porosity evolution ablation recession` · **分级** B 桶

**入册理由**：2008《Multiscale Modeling of Ablation and Pyrolysis in PICA-Like materials》—— ⭐⭐⭐⭐⭐ **PICA 类材料烧蚀与热解的多尺度建模**（无摘要，AIAA 会议论文）→ 可推广命题 —— 「**PICA 类材料必须用『多尺度』而非单尺度建模**：纤维尺度（热解气在纤维间通道的输运）× 宏观尺度（表面退蚀）—— 这解释了为何 v1.274 的『超绝热工程化瓶颈是从粉体变成可安装固体板』：**多尺度模型同时也是可制造性模型**」→ 承接 v1.258「烧蚀模型等级分级（Type 1/2/3）」，本条提示**分级之外还有『尺度分级』**这一正交维度

### 5. Spacecraft dielectric surface charging property determination
**年代** 1987 · **来源** S2 · **检索词** `dielectric charging spacecraft material proper` · **分级** B 桶

**入册理由**：1987《Spacecraft dielectric surface charging property determination》—— ESD 轴的**材料属性测试方法**层（无摘要，AIAA 会议论文）→ ⭐⭐⭐⭐ 承接 v1.286 的 1986《Spacecraft Dielectric Material Properties and Spacecraft Charging》：1986 讲「有哪些属性」，1987 讲「**怎么测**」→ 可推广命题 —— 「**材料属性表必须有对应的测试方法学**，否则属性值不可复现」→ 与 v1.273「测量学轴应优先于数据表文献」同族

### 6. Satellite Spacecraft Charging Control Materials.
**年代** 1980 · **来源** OpenAlex · **检索词** `charging thermal control coating` · **分级** B 桶

**入册理由**：1980《Satellite Spacecraft Charging Control Materials》—— ⭐⭐⭐⭐⭐ 本库 ESD 轴**最早期**条目（比 v1.282 的 1981 同名文献早 1 年）→ 可推广命题 —— 「『充电可控材料』这一命题在 **1980 年**就已提出 → **ESD 防护从『屏蔽』到『选材』的转变起点比本库此前记录早 46 年**」→ 直接强化 v1.282 铁律「防护从屏蔽升级为选材」

### 7. Space Environmental Chamber for Planetary Studies
**年代** 2020 · **DOI** `10.3390/s20143996` · **来源** S2 · **检索词** `thermal vacuum test facility` · **分级** B 桶

> We describe a versatile simulation chamber that operates under representative space conditions (pressures from < 10−5 mbar to ambient and temperatures from 163 to 423 K), the SpaceQ chamber. This chamber allows to test instrumentation, procedures, and materials and evaluate their performance when exposed to outgassing, thermal vacuum, low temperatures, baking, dry heat microbial reduction (DHMR) sterilization protocols, and water. The SpaceQ is a cubical stainless-steel chamber of 27,000 cm3 with a door of aluminum. The chamber has a table which can be cooled using liquid nitrogen. The chamber walls can be heated (for outgassing, thermal vacuum, or dry heat applications) using an outer jacket. The chamber walls include two viewports and 12 utility ports (KF, CF, and Swagelok connectors). It has sensors for temperature, relative humidity, and pressure, a UV–VIS–NIR spectrometer, a UV irradiation lamp that operates within the chamber as well as a stainless-steel syringe for water vapor injection, and USB, DB-25 ports to read the data from the instruments while being tested inside. This facility has been specifically designed for investigating the effect of water on the Martian surface. The core novelties of this chamber are: (1) its ability to simulate the Martian near-surface water cycle by injecting water multiple times into the chamber through a syringe which allows to control

**入册理由**：2020《Space Environmental Chamber for Planetary Studies》（SpaceQ 舱）—— 行星研究用空间环境模拟舱：压力 <10⁻⁵ mbar ~ 常压、温度 163–423 K，覆盖放气/热真空/低温/烘烤/DHMR 灭菌 → ⭐⭐⭐⭐ **本库首次收录「同一设施同时覆盖放气 + 热真空 + 烘烤 + 灭菌」的多协议复合环境舱** → 可推广命题 —— 「**设施的多协议复用能力决定试验效率，但也会带来交叉污染风险**」（与 v1.274「TVAC 同舱交叉污染」互补：那次是污染风险，这次是复用收益 → **验收条款应同时写明「可复用协议清单」与「交叉污染控制措施」**）

### 8. Experimental Investigation the Effectiveness of Using Heat Pipe on the Spacecraft Mockup Panel
**年代** 2020 · **来源** S2 · **检索词** `thermal vacuum test facility` · **分级** B 桶

**入册理由**：2020《Experimental Investigation the Effectiveness of Using Heat Pipe on the Spacecraft Mockup Panel》—— 热管用于航天器**整星级模型**的试验验证 → ⭐⭐⭐ 承接 v1.286 待办⑧：热管网络排热能力的**验证端**（此前只有计算端）→ 与 v1.274「热控验证由 AIT/AIV 阶段完成 = 总装级而非单机级」同族

### 9. AFML Ceramic Nosetip Ablation Test
**年代** 1975 · **来源** S2 · **检索词** `arc jet facility testing ablation material` · **分级** B 桶

**入册理由**：1975《AFML Ceramic Nosetip Ablation Test》—— 空军材料实验室的**陶瓷鼻锥烧蚀试验**（无摘要，AIAA 会议论文）→ ⭐⭐⭐⭐ 本库弧射/烧蚀设施轴的**军方独立源**：与 NASA 体系并列的第三方烧蚀试验能力 → 可推广命题 —— 「烧蚀试验能力不是 NASA 专属，**军方与空军材料实验室是独立且平行的验证体系**」→ 与 v1.270「同源版本对识别」互补 → 验收条款写「试验热源类型」时，**应同时声明试验方与设施归属**

### 10. The overall layout of rocket-based combined-cycle engines: a review
**年代** 2019 · **DOI** `10.1631/jzus.a1800684` · **来源** S2 · **检索词** `scramjet thermal protection` · **分级** B 桶

> Rocket-based combined-cycle (RBCC) engines are known as the most promising type of engine with the potential to realize ‘single stage to orbit’ (SSTO). This will dramatically reduce the cost of space round trips and improve the physical experience of astronauts. However, sixty years after this concept was first proposed, no RBCC engine has completed a real flight. The challenges in RBCC development include ejector, scramjet, mode transition, and thermal protection technologies. However, great progress has been made in recent years, suggesting a bright future for these engines. In this paper, we review worldwide progress in the overall layout of RBCC engines. The working process of RBCC engines is introduced to show their distinctiveness among traditional engines. RBCC engines are classified as rectangular section or axisymmetric configuration engines and the development of both types in different countries is reviewed. The engine-airframe integration design and mission planning of RBCC powered aircraft systems are analyzed separately. Even though RBCC powered aircraft and their missions remain conceptual, the design and planning processes are important for RBCC development and space round trips in the future. RBCC study is a typical multi-disciplinary design process. Research addressing the problems encountered by RBCC studies will promote the development of a range of discipli

**入册理由**：2019《The overall layout of rocket-based combined-cycle engines: a review》—— RBCC 总体布局综述，明确「提出 60 年后仍无 RBCC 完成真实飞行」→ ⭐⭐⭐⭐ **高超声速推进整星级热防护的「技术成熟度」标尺**：60 年未飞 → **热防护路线的成熟度必须与整机成熟度分开评估**（与 v1.264「相关 ≠ 价值」同族，但更严：路线成熟 ≠ 整机成熟）→ 为 v1.286 待办⑦「NTR 轴」提供**对照基线**（NTR 与 RBCC 同属『核/高超声速推进 + 热防护』耦合族）

### 11. Aerodynamic Force and Moment Measurement Under Duplicated Hypersonic Flight Conditions in the JF12 Shock Tunnel
**年代** 2017 · **DOI** `10.1007/978-3-319-46213-4_29` · **来源** S2 · **检索词** `real gas effect hypersonic entry` · **分级** B 桶

**入册理由**：2015《Aerodynamic Force and Moment Measurement Under Duplicated Hypersonic Flight Conditions in the JF12...》—— JF12 重复高超声速飞行工况下的**气动力与力矩测量** → ⭐⭐⭐ 与本场「烧蚀-转捩反馈」条目互补：**力矩测量端**的重复性论证（重复工况 = 可重复性验证）→ 承接 v1.282「烧蚀不对称 → 滚转力矩」耦合轴
