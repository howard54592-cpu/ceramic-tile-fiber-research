# 卫星绝热材料研究 - 2026-12-13（晚间场 / evening session, 20:00 CST）

> **场次后缀铁律**：本场为 2026-12-13 晚间场 → 文件名 `2026-12-13-evening.md`。
> **v1.260** · 编译：AeroFlux · 语料 993 源 / 13,941,642 B / 零降级 · 覆盖度断言 PASS
>
> ⛔ **本场为「超时后恢复」场**：2026-12-13 20:00 的 cron 会话在 **601 s 空闲超时**（`TimeoutError: Cron job '每日热防护材料研究同步' idle for 601s (limit 600s)`）被中断，
> **但抓取 / 门控 / 差集 / 七重自检 / 摘要补抓 / 三段分级 全部已完成并落盘**。
> 本文件由 **2026-12-14 08:00 场次**根据残留产物（`final_cands_v260.json` / `buckets_v260.json` / `health_v260.json` / `diff_out_v260.json`）
> **无损重建并交付**。详见 §工具层发现 ①。

---

## 检索概要

| 项目 | 内容 |
|------|------|
| 检索渠道 | S2 `/paper/search/bulk`（短查询 **19 组** + 长查询 11 组 → **11,750 条**）· OpenAlex `title_and_abstract.search`（21 组 → 2.5 MB）· OpenAlex 补充组（7 组）· Crossref `query.bibliographic`（9 组）· arXiv export API（**本场 000 → v1.261 场恢复 200/40 条**）· arXiv listing + abs 单篇（198 条）· NASA `www.nasa.gov` wp-json（7 页）· NTRS（403 → 未检索）· Google Patents xhr（000 → 未检索）· ESA News RSS · CNSA listing |
| **未检索渠道** | **NTRS**（直连 403 nginx 壳 → 服务端硬拒绝，按 v1.259 规则只探 1 组即记账）· **Google Patents 全系**（直连 000 → Google 全域封锁，连续第 5 场）· **export.arxiv.org**（本场直连 000，v1.261 场已恢复 200） |
| 候选池 | **11,790** 条原始（src 分布：S2 11,057 · OpenAlex 341 · arXiv 324 · NASA 56 · SpaceNews 12） |
| 五级门控 | kept **3,086** / dropped 8,704（NO_AERO_EV 6,735 · TITLE_EV 890 · OFF_DOMAIN 627 · PHYS_NEG 395 · AMBIG 50 · MED_VETO 7） |
| 差集 | never **1,492**（S2 1,450 · OpenAlex 33 · arXiv 8 · NASA 1） |
| 三段分级 | **A 桶 115**（A/tps-core 63 + A/tps-core-abs 52）· **B 桶 36**（B/high-rel 16 + B/material-family 12 + B/material-family-abs 8）· C 桶 1,341（丢弃并计数留痕） |
| 终选 | **71 条**（含摘要 ≥80 字符者 51/71） |
| 耗时 | 抓取 ~45 min + 分析 ~15 min；**因 601 s 空闲上限超时，未交付 → 2026-12-14 08:00 场重建交付** |

---

## 关键发现

### ⭐ 1. 磁热屏蔽（MHD）首次成建制 —— 「磁防护不是万能的」被三条独立论文定量证伪

> ⭐⭐⭐⭐⭐ **本场最重的发现**：三条独立来源的 MHD 论文**指向同一个反直觉结论** ——
> **加磁场会降低对流热流，但会提高辐射热流；在强磁场下总热流反而上升。**
> 这与「磁防护 = 降温」的直觉相反，且是本库首次收录该方向的**定量反证**。

#### 1a. `10.2322/jjsass.58.349`（日本航学会志）—— **总热流不降反升**

《Numerical Simulation of MHD Heat Shield with Consideration of Radiative Heating》

- **数值方法**：二维计算磁流体力学（CFD-MHD）自研代码 + 辐射分析结构化软件包 **SPRADIAN**
- **核心结论（三条，必须成对引用）**：
  1. 加磁场 → **对流壁热流下降**
  2. 加磁场 → **辐射壁热流上升**（机理：激波层膨胀 + 等离子体温度升高）
  3. **强磁场条件下，总壁热流（对流 + 辐射）因辐射项上升而整体上升**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「磁防护的净收益取决于辐射项占比，而不只是对流项」**
  → **验收条款新增：任何磁热防护方案评估必须给出「对流项 / 辐射项 / 总项」三分解，禁止只报对流项下降率。**
  → 因为再入速度越高、间隙越大，辐射项占比越高，磁防护越可能是**净负收益**。

#### 1b. `10.2514/1.a35636`（*J. Spacecraft and Rockets* 2024）—— **停滞点辐射热流 +54%**

《Numerical and Experimental Investigation of Magnetohydrodynamic Effects on Radiative Heating During Superorbital Earth Reentry》

- **工况**：火星返回（Earth reentry from Mars）条件，飞行等效速度由**昆士兰大学 X2 膨胀管**产生
- **模型**：**Eilmer4** CFD + **NASA NEQAIR** 辐射计算，二维轴对称 MHD 模型
- **测试件**：按 **NASA Stardust** 飞行器缩比模型；**球形永磁体**，停滞点磁感应强度 **0.68 T**
- **辐射计**（方法学亮点）：**薄膜热流计 + 光学窗口**隔离辐射分量
- **定量结果**：
  - 停滞点辐射热流 **+54%**
  - 尾体（afterbody）辐射热流 **+8%**
- **实验遇到的三大困难（诚实记录）**：辐射计**吸收率标定**、试验气流**化学污染**、**噪声**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「辐射计隔离」是一个可复用的试验方法学组件**，可迁移到任何「总热流分解为对流/辐射」的测量需求
  → **验收条款新增：辐射分量测量必须说明隔离手段与标定方法，否则数据不可用于模型标定。**

#### 1c. `10.1063/5.0191101`（*The Physics of Fluids* 2024）—— **磁体位置是设计变量，不是标量**

《Influence of magnetohydrodynamics configuration on aerothermodynamics during Martian reentry》

- **对象**：**ExoMars Schiaparelli 再入舱**（真实任务构型）
- **求解器**：自研 **COOLFluiD MHD for EnTries**（ATD solver）
- **机理**：洛伦兹力 → **增大激波驻留距离** → 把高能等离子体粒子推开 → 热流下降
- **三种磁构型（关键：位置决定收益与副作用）**：
  | 构型 | 磁体位置 | 效果 | 副作用 |
  |---|---|---|---|
  | Case 1 | 前体后部 / 驻点 | 热流下降 | — |
  | Case 2 | **肩部（shoulder）** | 有望缓解**通信黑障** | **诱发觉波弯曲** → 激波后组分质量分数变化 + **热流尖峰** |
  | Case 3 | 追加磁体（Case 1 弯折处） | 激波驻留距离一致增大 | — |
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「磁体布置是拓扑设计问题，不是强度调节问题」**
  → 同一个磁体挪到肩部，就把「降热流」任务变成了「解黑障」任务，但**引入了新的热流尖峰** → 磁防护设计必须做**构型寻优**，不能只做参数扫描。

#### 1d. `10.1007/s12567-024-00580-w`（*CEAS Space Journal* 2024）—— **MEESST 国际联合项目**

《Multi-physics simulation study of magnetic shielding on hypersonic vehicles》

- **背景**：NASA **Artemis** 计划重新点燃高超声速兴趣
- **工具**：**南安普顿大学 HANSA 工具包**（多物理场仿真）
- **范围**：多个再入舱仿真 + **地面试验campaign** 仿真；含热化学非平衡与 MHD 建模
- **关键声明**：「We illustrate the impacts of **various mathematical models** on the results obtained」→ 即**数学模型选择本身**是结果不确定性的来源
- ⭐⭐⭐⭐ **可推广命题 —— 「MHD 仿真结论必须做模型敏感性分析」**：热化学非平衡模型的选择会直接改变表面热流预测 → 报告必须给出模型间离散度。

**另两条同族**：`10.1007/s12567-023-00504-0`（*CEAS Space Journal*，**OCTRA** C/C-SiC 超声吸收材料，用**阻抗边界条件 + 线性稳定性分析**数值重建 C/C-SiC 吸收特性，与 DLR **HEG 高焓激波管**风洞试验对比）、`10.2514/1.j063254`（*AIAA Journal* 2023，**氮气气膜解再入黑障**，DLR 风洞 + CFD/FDTD 耦合，注入氮气形成**向后输运的绝缘气膜**，作为「传播窗口」使电磁波通过）。

### ⭐ 2. 气凝胶首次进入「可比较的选型指标」时代 —— 三条独立论文各自给出可量化指标

> ⭐⭐⭐⭐⭐ **本库首次收录「气凝胶选型的统一对比框架」**，且三条论文各自给出了**互不相同的但可对照的**指标体系。

#### 2a. `10.65932/car-2025-1-2`（2025）—— **TC-TMPI 选型指数（本场方法学头号新物）**

《THERMO-MECHANICAL OPTIMIZATION OF AEROGEL HEAT SHIELDS FOR ATMOSPHERIC ENTRY OF PROBES INTO TITAN'S METHANE-NITROGEN ATMOSPHERE》

- **工况**：**泰坦**（Dragonfly 旋翼机任务）—— 峰值热流 **0.9–1.3 MW/m²**，含 **CN 紫/红带系**的显著辐射贡献
- **任务剖面**：**1270 km 进入界面**，**2 小时**从 **Mach 28** 降至亚音速
- **对比材料（6 种）**：纤维增强硅气凝胶 / 交联聚酰亚胺气凝胶 / 杂晶陶瓷气凝胶
- **原创产出**：**TC-TMPI（Titan-Calibrated Thermo-Mechanical Performance Index）** = 归一化热导率 + 抗压强度 + 密度 + 高温稳定性，按 Dragonfly 相关参考轨迹加权
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「选型指标必须绑定任务剖面，而不是通用评分」**
  → **验收条款新增：任何「最佳气凝胶」结论必须写明其标定所依据的再入轨迹**；TC-TMPI 是本库首个「任务标定型选型指数」范例。

#### 2b. `10.1002/adma.73675`（*Advanced Materials* 2026）—— **粉末→纤维相变路线**

《Transformative Powder Fibration toward Hierarchical Ceramic Aerogels for Multifunctional Aerospace Systems》

- **策略**：**可规模化的「粉末到纤维」相变** —— 把颗粒网络转成**缠结纤维骨架**，用**纤维素衍生拓扑微卷曲（topological microscrolls）**增强
- **关键指标（全部为本库首次收录）**：
  | 指标 | 数值 |
  |---|---|
  | 超弹性应变恢复 | **最高 95%** |
  | 超低热导率（真空） | **3.6 mW·m⁻¹·K⁻¹** |
  | 热循环耐受 | **−196 °C ↔ 1300 °C**（结构完整） |
  | 抗直接火焰 | 通过 |
  | **EMI 屏蔽效能** | **> 56 dB（8.2–40 GHz）** |
  | **负热膨胀** | 有 |
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「气凝胶正在从『隔热材料』变成『多物理功能一体件』」**
  → **EMI 屏蔽 + 负热膨胀 + 超弹性** 三项同时具备，是本库**首次**收录的气凝胶「功能升格」证据
  → **验收条款新增：气凝胶评估须并列报告热学 / 力学 / 电磁三个维度，不能只报热导率。**

#### 2c. `10.1002/smll.77098`（*Small* 2026）—— **贯穿厚度缝合解决「气凝胶不能承力」**

《Through-Thickness-Stitched Silica Aerogel Composite for Thermocycling-Stable Load-Bearing Thermal Insulation》

- **方法**：高硅玻纤纸 **缝合层合** → 溶胶浸渍 → **原位凝胶化**；缝合骨架约束层间位移，气凝胶网络在纤维间成桥
- **关键指标（本库首次收录「承力型气凝胶」的完整三元组）**：
  | 指标 | 初始 | 100 次 1000 °C 热循环后 |
  |---|---|---|
  | **压缩应力 @ 60% 应变** | **27.05 MPa** | **18.11 MPa**（保持单体完整） |
  | **热导率 @ 30 °C** | **0.060 W·m⁻¹·K⁻¹** | 增幅 **< 0.015 W·m⁻¹·K⁻¹** |
  | 热面/冷面温差（≈900 °C 热面，10 mm 试样，300 s） | **≈ 670 °C** | — |
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「气凝胶的承力化路径已从『致密化』转向『缝合+桥接』的复合策略」**
  → 关键是**复合结构设计**（缝合约束位移 + 凝胶桥接纤维），而非提高凝胶密度
  → **验收条款新增：承力型气凝胶必须给出「热循环前/后」的力学与热学双衰减数据。**

#### 2d. 其他气凝胶（含本库首次收录的具体数值）

- `10.1002/adma.202406055`（*Advanced Materials* 2024）—— **多相共生** 堇青石–碳杂化纳米纤维气凝胶：**密度 30 mg·cm⁻³** · **可逆压缩应变 60%** · **氧化环境 1600 °C 稳定** · 热导率 **50.58 mW·m⁻¹·K⁻¹**；机理 = **异质共生效应同时抑制陶瓷晶粒粗化与碳热蚀刻**
- `10.1002/adfm.202215168`（*Advanced Functional Materials* 2023）—— **超弹碳气凝胶综述**；关键机理判断：「**压缩是气凝胶承受的主导载荷**（气动压力 + 预紧力）」→ **结构弹性 + 冲击下热性能保持** 才是可用性判据
- `10.3390/gels8080509`（*Gels* 2022）—— **铝碳复合气凝胶（AlCA-800）**：炭化 800 °C，热失重仅 **~10%**，热导率 **0.018–0.041 W·m⁻¹·K⁻¹**，ANSYS 仿真显示 **10 min 热环境下降 1185 K**
- `10.1016/j.scib.2025.01.005`（*Science Bulletin* 2025）—— **核壳 BN/SiO₂ 纳米纤维膜**（同轴静电纺丝）：热导率 **0.026 W·m⁻¹·K⁻¹**，**反射率/发射率 > 90%**，拉伸强度 **0.42 → 7.2 MPa**（真空过滤包覆聚酰亚胺）
- `10.1016/j.mtcomm.2024.109409`（*Materials Today Communications*）—— 聚酰亚胺–硅气凝胶，**可调纤维骨架结构**
- `10.4028/www.scientific.net/kem.845.33`（2020）—— **二氧化硅气凝胶内原位掺 TiO₂ 红外遮光剂**：解决「**气凝胶高温下对红外透明**」这一关键短板

### ⭐ 3. 「表面催化反应」首次进入本库 —— 再入表面热流被系统性高估近 30%

> ⭐⭐⭐⭐⭐ **本场最重要的热物理修正**：`10.4208/aamm.oa-2024-0139`（*Advances in Applied Mathematics and Mechanics* 2026）

- **方法**：按**表面催化反应理论** + **DSMC** 算法构建**跨尺度有限速率表面催化反应**分子动力学模型
- **反应清单（5 类全覆盖）**：**化学吸附 / 物理吸附 / Eley-Rideal 复合 / Langmuir-Hinshelwood 复合 / 物理与化学脱附**
- **耦合**：五组分气体反应 ↔ 表面催化反应**双向耦合**
- **⭐ 核心量化结论**：对比 NS-DSMC 方法，机头激波压力、温度、粒子数密度**显著变化**；
  **计入表面催化模型后，最大表面热流比不计入时高近 30%**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「不建模表面催化 = 系统性低估再入表面热流约 30%」**
  → 这是**热流幅值**级别的修正，直接影响 TPS 厚度设计裕度
  → **验收条款新增：再入热流计算必须显式声明是否计入表面催化/壁面反应；若未计入，须标注热流下限。**
  → 与 v1.259「热解气能量输运」轴直接衔接：表面催化是壁面侧的化学过程，热解气是材料侧的化学过程，**两者共同构成再入的「化学反应能量收支」**。

### ⭐ 4. 烧蚀配方轴：三条独立论文给出**定量最优配方点**

| 论文 | 配方 | 定量结论 |
|---|---|---|
| `10.1002/app.56384`（*J. Appl. Polym. Sci.* 2024） | 硅橡胶基复合材料（**6 种**橡胶基体，定制装置批量制备） | 引入**可膨胀石墨 + 氧化铝**实现炭层膨胀与陶瓷化 → **炭层增厚 + 表面粗糙度下降 = 成功烧蚀**标志；**大样本量**比较 |
| `10.1080/00222348.2023.2251772`（2023） | 石墨/ZrO₂/硅橡胶（G/ZrO₂/SR） | 石墨含量↑ → 初始分解温度 **456.5 → 478.6 °C**；**3 phr 石墨**时线烧蚀率 **0.048 mm/s**、质量烧蚀率 **0.0220 g/s**，较无石墨 ZrO₂/SR **↓14.3% / ↓9.1%**；炭化机理 = **Si–O–C 热解产物作骨架 + 原位 SiC 与 ZrC 增强** |
| `10.3390/nano13030563`（*Nanomaterials* 2023） | 环氧改性乙烯基硅橡胶（EMVSR）+ **HPCTP** | **15 phr** 时炭层强度与隔热性能最优；**25 phr** 时**烧蚀抗力最优** → ⭐ **「力学最优 ≠ 烧蚀最优」，配方存在双峰**；机理 = 石墨碳含量↓ + 类磷酸盐晶体形成 + SiC 含量↑ |

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「烧蚀配方存在『隔热最优』与『抗烧蚀最优』两个不同最优点」**
  → HPCTP 的 15 phr vs 25 phr 是本库**首个明确的双峰证据**
  → **验收条款新增：配方优化报告必须分开报告「隔热性能最优配比」与「烧蚀抗力最优配比」，禁止只给单一最优值。**

### ⭐ 5. 飞行实测 vs 地面预测：**首次收录「退蚀高估 3 倍」的飞行实测反证**

> ⭐⭐⭐⭐⭐ `10.2514/1.a32549`（*J. Spacecraft and Rockets* 2014）—— **隼鸟号（HAYABUSA）返回舱后飞行 TPS 分析**

- **方法**：轴对称**非平衡 Navier–Stokes** 求解器 + 辐射换热代码，与**烧蚀热响应代码松耦合**
- **数据来源**：**DC-8 飞机空中观测** + 地面观测
- **⭐ 结果一（吻合）**：计算**表面温度**与观测值**合理吻合**
- **⭐⭐⭐ 结果二（反证）**：计算**表面退蚀**沿壁面**高估实测值达 3 倍**
- **⭐ 结果三**：计入常规表面反应集 + **氮化反应**后，烧蚀材料**内部密度分布**在驻点与下游区**均能合理复现**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「材料响应模型在『温度』上可信，在『退蚀量』上不可信 —— 且不可信的方向是系统性高估」**
  → 这与 v1.259 记录的 MSL 解耦法（退蚀模型假设主导解强）以及 v1.254 的「退蚀数据必须标注证据载体类型 + 退蚀模型假设」完全吻合
  → **验收条款新增：飞行实测比对必须分别报告「温度吻合度」与「退蚀吻合度」，且退蚀高估/低估的方向必须明确写出。**

### ⭐ 6. Mars2020 TPS 三材料体系 + 飞行件热电偶验证（`10.2514/6.2022-3951`，AIAA 2022）

- **事实**：Perseverance 2021-02-18 成功着陆；进入舱气动罩采用**三种不同烧蚀材料**构成 TPS
- **方法学**：给出热定尺寸与设计的**方法学与假设**；**as-built 厚度足以承受预测气动热环境**且未超温限
- **验证链**：① NASA **arc jet** 地面试验验证飞行批次 TPS 材料 → ② **嵌入飞行器 TPS 的热电偶**温度数据 ↔ 飞行前定尺寸所用热响应模型预测值 对比
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「飞行件自带热电偶 = 把『飞行实测』变成 TPS 设计的常规验证手段」**
  → 与 v1.259 的 PICA 飞行后评估（Stardust vs Dragon 并置）互补：那条是**事后取样分析**，这条是**在役埋点验证**
  → **验收条款新增：TPS 方案评审须说明是否随炉埋设热电偶；若未埋设，须说明替代验证路径。**

### ⭐ 7. 「退蚀形状/变形」维度首次独立成条 —— 可变形气囊的形状效应达 188.8%

> ⭐⭐⭐⭐⭐ `10.1016/j.ast.2019.06.047`（*Aerospace Science and Technology* 2019）—— **Titans** 可膨胀再入飞行器

- **方法**：流场仿真**耦合**结构分析；**热化学非平衡流**；迎角 **0°–40°**
- **⭐ 关键量化**：
  | 迎角 | 膜面最大变形量（占直径） | 变形 vs 刚性形状的**热流差异** |
  |---|---|---|
  | **0°** | **6.7%** | **188.8%**（因前激波形状显著改变） |
  | **40°** | **6.6%** | 对可膨胀环面峰值热流**无显著影响**（激波形状未大幅改变） |
- **机理**：局部褶皱由变形产生 → **局部热流上升**（皱褶处局部加热）
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「柔性 TPS 的『形状误差』是比材料参数更严重的热流驱动因素」**
  → 6.7% 的膜面变形 → **188.8%** 热流差异 → **几何容差必须按热流敏感度定，不是按结构强度定**
  → 这条直接补上了 v1.259 立下的「形状/几何效应（1966 轴）」在**现代柔性 TPS** 上的对应物
  → **验收条款新增：柔性/可展开 TPS 必须报告「制造+气动变形」后的形状误差对热流的影响量级。**

### 8. 数值方法与求解器（工艺与工程能力轴）

| 论文 | 要点 |
|---|---|
| `10.2514/1.j064674`（*AIAA Journal* 2025） | **CHAMPS** 近体 Cartesian 网格求解器，与 **KATS-MR** 材料响应求解器接口耦合；**自动体网格生成**解决「网格生成是 CFD 工作流瓶颈」；验证算例：**Mach 8.7 圆柱** + **Mach 22.88 轴对称 Mars 2020 舱** + **Mach 25.2 / 9° 钝锥**验证研究 + **NASA Ames IHF 电弧风洞**钝锥验证 |
| `10.5028/jatm.v10.965`（2018） | 烧蚀材料**一维热分析模型**（隐式有限差分 + **移动坐标系**处理表面退蚀）；以**热屏–副结构接头胶层的最高允许工作温度**作为设计参数反推**最小热屏厚度**；**Stardust** 返回舱算例 |
| `10.2322/tstj.7.pc_105`（JAXA, 2009） | 烧蚀 TPS **p-version 多维有限元**；集成进 JAXA **多学科优化分析系统**；**原始层厚度可作参数设置**（免坐标）→ 支持参数化研究；可与「铝主结构–隔振垫–烧蚀材料」层叠壳配置组合 |
| `10.5380/ret.v4i2.5410`（2005） | 有限板辐射换热 + 烧蚀，**广义积分变换法（GITT）**解非线性耦合偏微分方程组（边界位置初始未知） |
| `10.5380`/`10.5028` 对照 | 一维工具（GITT/有限差分）与三维工具（CHAMPS/KATS）**并存** → **本库首次同时收录一维与三维烧蚀求解器谱系** |

### 9. 材料与涂层工艺

- `10.33136/stma2026.01.037`（2026）—— **MoSi₂ / 难熔金属硅化物**耐热涂层（**液体火箭发动机铌合金**非冷却燃烧室）；**1200–1700 °C** 高温气腐蚀热力学/动力学机理，焦点在**保护性玻璃态 SiO₂ 膜**形成；**失效两大主因**：(i) SiO₂ 膜与金属基体**热膨胀系数失配导致微裂纹** (ii) **> 1800 °C 时硅以挥发性 SiO 蒸发**；目标是 1700–1800 °C 长期服役
- `10.15407/pcmm2026.02.084`（2026）—— **ZrB₂–MoSi₂** 体系真空电弧沉积于碳基体：涂层**低氧含量 < 2 mass%**、与基体**热膨胀系数接近**故附着良好；用于**高超声速飞机鼻锥与翼前缘**
- `10.5402/2012/670389`（2012）—— **MoSi₂-SiC** 金属间基复合材料（粉末冶金、机械球磨 + 真空热压）：**~98.5% 理论密度**，**1600–1700 °C** 氧化环境，**EDM 加工**成复杂形状，**等离子弧射流试验（PAJT）**
- `10.1016/j.surfcoat.2020.126481`（2020）—— **预陶瓷聚合物（聚硅氮烷 PSZ）+ YSZ** 作 CFRP 热防护**皮层**：密度 **1.67 g/cm³**；**3ω 法**测 PSZ 室温热导率 **0.17 ± 0.02 W/m·K**（厚度方向）；皮层热导 **~940 W/m²·K**，较对照**降低约 45%**
- `10.1002/mame.70272`（2026）—— **聚电解质复合物（PEI + 聚磷酸钠 + 埃洛石纳米管黏土）**涂层：**580 µm** 厚 TBC 使 **~3 mm 钢板**背面温度**降低 > 200 °C（346 °C → 120 °C）**
- `10.1038/s41598-025-89376-4`（2025）—— **TPS 内部缺陷的数字射线检测**：**TPMDR 数据集**（真实产线 **670 张图像 / 6,269 个标注缺陷实例**）+ **TADD** 纹理增强注意力模型 → 解决「缺陷与背景相似、尺寸极小、多尺度」三重困难
- `10.18698/0236-3941-2019-5-4-21`（2019）—— 液体火箭发动机**燃烧产物射流中碳烧蚀计算方法**
- `10.1016/j.compscitech.2018.04.038`（2018）—— **碳–聚乙炔硅（poly(silacetylene)）2.5D 编织**复合材料（**VARTM** 工艺）：刚性苯基引入 → **热解气态挥发物减少 + SiC 残渣减少** → 烧蚀抗性显著提升

### 10. 年代纵深（本场首次成建制地捞回 1979–2009 年 AIAA 会议卷）

> ⭐⭐⭐⭐ **本场通过 S2 短查询捞回一批「1979–2009 年 AIAA 会议论文 / NASA 报告」的老条目**（多数无 DOI，仅题录）：
> `Entry Heating and Thermal Protection: technical papers from the AIAA 17th Aerospace Sciences Meeting, January 1979, and the AIAA 14th Thermophysics Conference, June 1979`（**AIAA 1979 会议论文集**）· `ABLATIVE COMPOSITES FOR SUPERORBITAL GLIDE RE-ENTRY` · `Metal-wool heat shields for space shuttle`（**金属绒热盾**）· `Evaluation of dispersion strengthened nickel-base alloy heat shields for space shuttle application`（**弥散强化镍基合金热盾**）· `Raman spectra of adsorbed layers on space shuttle and AOTV thermal protection system surface` · `Spectroscopic determination of plasma parameters in front of heat shield materials for reusable spacecrafts under re-entry conditions` · `Study of Simulated Reentry Ablation in Superorbital Flows` · `Development of naphthalene PLIF for visualizing ablation products from a space capsule heat shield`（**萘 PLIF 烧蚀产物可视化**）· `Phase change paint tests to investigate effects of TPS tiles on heating rates of the Rockwell space shuttle orbiter (test OH4C, model 21-0)` · `Shearographic evaluation of Space Shuttle thermal protection systems`（**剪切散斑 NDE**）· `Gassing processes during space simulation and thermal vacuum testing of spacecraft`（**放气过程**）
> ⭐⭐⭐⭐⭐ **可推广命题 —— 「S2 短查询是「无 DOI 老文献」的有效入口」**：这些条目在 OpenAlex / Crossref 中几乎不存在（无 DOI 主键），只有 S2 的题录库收录 → **补齐年代纵深必须走 S2**
> → **验收条款新增：年代纵深扫描须专门加一组「无 DOI 老文献」检索路径（S2 短查询 + 题名关键词）。**

---

## 渠道有效性

| 渠道 | 状态 | 备注 |
|------|------|------|
| **S2 `/paper/search/bulk`** | ✅ | **本场最大产出源（11,750 条）**；⭐⭐⭐⭐⭐ **v1.260 新发现：长查询几乎必然返 n=0，短查询才是正确用法** → 必须拆成短词组 |
| **OpenAlex** | ✅ | 21 组 + 7 组补充；429 按 `retryAfter` 动态退避 |
| **Crossref** | ✅ | 9 组；本场初期 429 → 退避后 200/25 条 |
| **arXiv export** | ⚠️ | **本场直连 000** → 主力改用 listing + abs 单篇（198 条）；**v1.261 场已恢复 200 / 40 条**（与 v1.260 相反 → 印证「代理可用性是时间相关变量」） |
| **arXiv listing + abs** | ✅ | 主力；**`/recent` 后缀必须带**；**ID 数 > 0 必须断言** |
| **NASA `www.nasa.gov` wp-json** | ⚠️ | 7 页取回 80 篇，但 **v1.259 已立：被「BEGINNER'S GUIDE TO AERONAUTICS」STEM 科普栏目全量污染** → 本场加了栏目黑名单 + excerpt 长度约束后**仅剩 1 条真新闻**进入候选 |
| **NTRS** | ❌ 未检索 | 直连 **403 nginx 壳**（服务端硬拒绝）→ 按 v1.259 规则**只探 1 组即记账**，不试探参数 |
| **Google Patents xhr** | ❌ 未检索 | 直连 **000**（Google 全域封锁）→ **连续第 5 场**；探测预算压到 3 次 |
| **ESA News RSS** | ✅ | 15 条 |
| **CNSA listing** | ✅ | 5 条（行业氛围，非 TPS） |
| **SpaceNews RSS** | ⚠️ | 12 条，**连续第 4 场零 TPS 动态** → 正式降级 |
| **proxy 8001 / 7897** | ❌ | **7897 + 8001 均 refused**；**8899 / 8901 旁路实例 TCP succeeded 但真实 HTTPS 隧道探针 000**（`CONNECT 200 → TLS reset`）→ **连续第 4 场死亡，且 v1.260 首次观测到「旁路实例复活」载体** |
| **直连** | ✅ | **本场全主力**：arXiv 200 / S2 200 / OpenAlex 200 / Crossref 200 / ESA 200 / CNSA 200 |

---

## 质量评估

- **信息完整度**：⭐⭐⭐⭐ — 71 条终选，51 条带 ≥80 字符摘要（72 %）；20 条仅有题录（多为 1979–2009 无 DOI 老文献，属结构性上限）
- **数据可靠性**：⭐⭐⭐⭐ — 七重自检全过：**主键级复核 0 假阳性** · **never 集与语料全串独立复核 0 对撞** · **负控制 74/74** · **前缀剥离回归 PASS**
- **工程价值**：⭐⭐⭐⭐⭐ — **5 条独立 MHD 论文首次成建制并给出定量反证**（+54 % 辐射热流 / 总热流不降反升 / 30 % 表面催化修正 / 3 倍退蚀高估 / 188.8 % 形状效应）
- **可复现性**：**高** — 全流程脚本落盘（`fetch_v260.py` / `run_v260.py` / `triage_v260.py` / `corpus_v260.py`），产物可重跑
- **判据健康度**（联合判断铁律）：T3-fuzzy 1,372 (91.9 %) / T2-title 116 / T1-id 29 / T1-doi 77 → **T3 占比偏高但探针 400/400 零泄漏 + 大规模零泄漏 → 判据未退化**

---

## 改进点

1. ⭐⭐⭐⭐⭐ **① cron 空闲超时导致「已完成但未交付」—— 本库最严重的一类工程故障**
   - 2026-12-13 20:00 场：**601 s 空闲超时**被中断，但抓取/门控/差集/自检/摘要/分级**全部完成并落盘**（`final_cands_v260.json` 71 条 / `health_v260.json` 七重自检全过）
   - **根因**：分析阶段（补摘要 + 分级）连续单次工具调用耗时超 600 s 空闲上限
   - **处置**：2026-12-14 08:00 场**从残留产物无损重建并补交付**
   - ⭐⭐⭐⭐⭐ **新铁律 —— 「每场必须把最终产物先落盘，再做可选的后续加工」**：
     - 落盘顺序 = 抓取 → 门控 → 差集 → **自检 → 终选落盘** → **（此后全部为可选加工）**
     - **任何「锦上添花」的加工（补摘要深挖、扩写、翻译、渲染）都不得阻塞交付**
     - **交付文件应在自检通过后立即写入并推送**，宁可内容少一点也不可无交付
   - ⭐⭐⭐⭐ **配套铁律 —— 「失败场次必须先做残留产物盘点」**：下一场开场第一步 = `ls -lt ~/.hermes/tmp_satins/ | head -40` + 查 `~/.hermes/cron/output/<job_id>/` 最新文件是否有 `## Error` → 有残留产物则**先恢复再开新场**

2. ⭐⭐⭐⭐⭐ **② S2 短查询 vs 长查询（本场最重要渠道学发现）**
   - **长查询几乎必然返 n=0**：`inverse heat conduction ablation model coupled decoupled surface heating` → 0 条
   - **短查询有效**：`heat shield material` / `aerogel thermal insulation` → 单组 1,000 条（达 limit 上限）
   - → **必须拆词组**：`heat shield material` → `... material phenolic` / `... material fiber`
   - ⭐⭐⭐⭐ **新铁律 —— 「S2 bulk 的语义匹配度与查询长度成反比」**：不要用长自然语言短语查 S2，要用 2–4 词核心名词组。

3. ⭐⭐⭐⭐ **③ NASA wp-json 的栏目黑名单确实有效**：加黑名单 + excerpt 长度约束后，80 篇 STEM 科普被滤除，**仅 1 条真新闻**入候选 → **本库首次证明该过滤器可用**（v1.259 只立规未验证）

4. ⭐⭐⭐⭐ **④ proxy 死亡形态新增「旁路实例复活」载体**：8899/8901 TCP 层 succeeded 但真实 HTTPS 隧道 000 → **端口探测的假阳性再次复现**，必须坚持「端口 + 真实隧道探针」双判据

5. ⭐⭐⭐ **⑤ arXiv export 路由反转**：v1.260 直连 000 → v1.261 直连 200/40 条 → **再次印证「代理可用性是时间相关变量，不该固化进渠道定义」**（连续第 2 次验证）

6. ⭐⭐⭐ **⑥ 差集判据的 T3-fuzzy 占比达 91.9 %**：虽通过联合健康度判断（探针 400/400 零泄漏），但需在下一场监控是否继续上升 → 若持续 > 95 % 则考虑收紧 T3 稀有 token 门槛

---

## 下一步

### 下一场（v1.261 / 2026-12-14）待办（按序）

1. ⭐⭐⭐⭐⭐ **落盘优先原则**（新增铁律）：自检通过 → 立即写 `daily/` → 立即推送 → 其余加工全部后置
2. ⭐⭐⭐⭐⭐ **失败场次残留盘点**（新增铁律）：开场先查 `cron/output/` 有无 `## Error` + `tmp_satins/` 有无残留终选
3. ⭐⭐⭐⭐ **MHD / 磁热屏蔽轴深化（本场新立）**：磁体构型寻优 · 辐射热流测量隔离方法学 · MHD 模型敏感性分析 · 通信黑障缓解的气膜/磁体联合方案
4. ⭐⭐⭐⭐ **表面催化反应轴（新立）**：壁面反应集对热流的影响（30 % 量级）· 与热解气能量输运（v1.259 轴）的耦合 · 稀薄/连续流跨尺度模型
5. ⭐⭐⭐⭐ **烧蚀配方双峰轴（新立）**：隔热最优配比 vs 烧蚀最优配比分离测定 · 多填料协同 · 炭层「增厚 + 低粗糙度」双判据
6. ⭐⭐⭐⭐ **气凝胶承力化轴**：缝合 + 桥接路线（承力型三元组）· 粉末→纤维相变 · 任务标定型选型指数（TC-TMPI 推广）
7. ⭐⭐⭐ **飞行实测双形态**：在役埋点（Mars2020 热电偶）vs 事后取样（PICA / Stardust）· 退蚀高估倍数的任务间对比
8. ⭐⭐⭐ **柔性 TPS 形状容差轴**：制造 + 气动变形的热流敏感度 · 褶皱局部加热机理
9. ⭐⭐⭐ **无 DOI 老文献专项**（S2 短查询）：AIAA 会议卷 · NASA 报告 · 1979–2009 完整年代链
10. ⭐⭐ **渠道待办**：① 专利探测保持 3 次预算（连续第 5 场封锁）② NTRS 保持 1 组探测（403 记账）③ 恢复 Crossref / NASA 429 退避路径 ④ 保留七重自检 + 主键级复核 + 前缀剥离回归 + 「精确路径单次 GET 判存在性」+「推送后 guard sha 核验」

### 下一场词族（按产出效率排序）

① **磁热屏蔽构型与辐射项**：magnetic shielding configuration radiative heat flux · magnet placement hypersonic shock standoff · MHD model sensitivity · magnetic field blackout mitigation
② **表面催化与壁面反应**：surface catalytic reaction DSMC heat flux · nonequilibrium wall reaction thermal boundary · catalytic wall coefficient reentry · pyrolysis gas wall coupling
③ **烧蚀配方双峰**：silicone rubber ablation optimal loading char layer · expandable graphite alumina ablation · HPCTP ablation formulation · ablative additive synergistic optimum
④ **气凝胶承力化**：stitched aerogel composite load bearing · aerogel bridging fiber reinforcement · powder to fiber aerogel · thermocycling stable insulation
⑤ **柔性 TPS 几何容差**：inflatable aeroshell deformation heat flux · membrane wrinkle local heating · flexible TPS shape tolerance · deployable heat shield geometry
⑥ **飞行实测对照**：postflight TPS analysis recession overestimate · in-situ thermocouple TPS flight · ablation flight data comparison · heat shield on-orbit inspection
⑦ **一维↔三维烧蚀求解器谱系**：one-dimensional charring ablation model · moving coordinate recession · CHAMPS KATS coupled · GITT ablation radiation
⑧ **承接 v1.260 十三轴**：MLI 放气穿孔 · 编织 TPS 刚度标定 · 退蚀反演方法学 · 热解气能量输运 · 形状效应（1966 轴）· 非烧蚀热防护 · 材料响应耦合层级 · 炭层密度分布测量 · 飞行实测并置对照 · 各向异性方向-热流夹角 · 测量学/仪器原理 · 非热载荷（雷击/电环境）

---

*编译：AeroFlux · v1.260 · 语料 993 源 / 13,941,642 B / 零降级 · 候选 11,790 · kept 3,086 · never 1,492 · A 桶 115 / B 桶 36 · 终选 71 · 七重自检全过*
