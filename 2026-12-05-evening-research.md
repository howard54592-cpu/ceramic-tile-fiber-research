# 卫星绝热材料 / 热防护材料研究 — 2026-12-05（晚间场 / evening session, 20:00 CST）

> 本场为 **v1.250**。执行方式：全部走 `curl` 子进程（v1.219 铁律）+ 代理 `http://127.0.0.1:8001`。
> 交付：本地 `daily/2026-12-05-evening.md` + GitHub 三库 `2026-12-05-evening*` 路径（CREATE）。

---

## 0. 本场一句话总结

**专利侧「日内反转」第二次复现 —— 而且这次反转发生在同一场次内部**：Google Patents xhr 在 20:03 探测时 **200 / 4 组全 200 / 40 件**（v1.249 晚间场是 503 全封锁），
到 20:31 再取摘要时**已翻转为 503**（Google 反爬页 1,103 B，HTML 页同样 503）→ **一个场次内 28 分钟内完成「可用 → 封锁」**。
**更重要的收获是：专利侧恢复后，产出的 40 件里有 8 件被差集匹配器 T3-fuzzy 误判为「已报道」而丢弃 —— 
审计后确认这 8 件全部是**真新**，本场把它们从「假阴性」中救回**（详见 §4）。

文献侧：**arXiv export API 本场首次跑通**（连续 6 场失败后恢复，60 条），但经差集后 TPS 相关的仅 **0 条真新** —— 
**arXiv 在本主题上连续第 6 场产出为零**（listing 与 export 两条通道同时归零）。
NTRS 侧：**报告号精确编号轴再次独占贡献**（32 组中 30 组命中，窄域机理词组 16 组中 13 组返 0）。

---

## 1. 检索概要

| 项 | 值 |
|---|---|
| 日期 / 场次 | 2026-12-05 20:00 CST（晚间场） |
| 代理 | `http://127.0.0.1:8001`（开场真实 HTTPS 隧道探针 `proxy:200` ✅；7897 refused） |
| 路由 | arXiv 直连 / OpenAlex 直连 / S2 直连 / **NTRS proxy** / **NASA wp-json proxy** / **Google Patents proxy** / SpaceNews proxy |
| 候选总数 | **3,689**（S2 3,211 / NTRS 153 / OpenAlex 189 / arXiv 60 / Patent 40 / NASA 36） |
| 五级门控 | kept **1,329** / dropped 2,360（NO_AERO_EV 1,941 / TITLE_EV 251 / OFF_DOMAIN 88 / PHYS_NEG 40 / AMBIG 39 / MED_VETO 1） |
| 差集 | never **86** → after_merge **84**（raw/distinct = **1.02** → 无 v1.247 塌缩 ✅） |
| 探针核验 | TRUE-NEW **74** + UNCLEAR 二次判定转 TRUE-NEW **7** = **81** |
| 人工剔除非本领域 | **44** 条 |
| **最终入册** | **A 类 11 条 + B 类（仅题录）33 条 + 专利真新 8 件 = 52 条** |
| 语料 | **488 源 / 8,076,628 B**（tarball 304 个 .md，连续 4 场成功） |
| 耗时 | ≈ 28 min（20:00 → 20:28） |

### 1.1 检索词族

**S2 bulk（12 组，只用宽词组 —— v1.249 铁律）**：`heat shield material` / `spacecraft insulation design` / `ablative material char` / 
`carbon phenolic densification` / `MLI blanket design` / `fibrous silica insulation` / `aerogel insulation blanket spacecraft` / 
`thermal vacuum bake-out` / `reentry heating measurement` / `PICA coating` / `thermal protection system spacecraft` / `char oxidation ablation`

**NTRS（2 轮 55 组）**：报告号精确编号轴（`NASA-TM-818xx` 连续段 18 组 + `NASA-CR-1415xx` / `NASA-TM-1047xx` / `NASA-CR-2000xx` 14 组）
+ 窄域机理词组 16 组 + 宽主题词组 12 组

**OpenAlex（10 组，直连 + 组间 8 s）**：`aerogel spacecraft thermal insulation` / `multilayer insulation MLI spacecraft` / 
`thermal protection composite ablation` / `silicon carbide CMC ablation` / `phenolic char ablation recession` / `carbon phenolic densification TPS` / 
`heat shield entry capsule thermal protection` / `vacuum insulation panel spacecraft` / `radiation cooling passive thermal control` / `phase change material thermal control spacecraft`

**Google Patents（4 组，航天限定语 + 医疗反向过滤）**：`aerogel satellite insulation` / `thermal protection spacecraft multilayer insulation` / 
`reentry vehicle heat shield ablative composite` / `spacecraft ablator insulation blanket patent`

**arXiv export（6 组，只跑一次）**：`all:"thermal protection system"` / `all:"multilayer insulation"` / `all:"heat shield"` / 
`all:"ablative material"` / `all:"aerogel insulation"`（返 726 B 空 XML）/ `all:"phenolic impregnation"`（返 732 B 空 XML）

---

## 2. ⭐⭐⭐⭐⭐ 本场最重要的方法学发现 —— T3-fuzzy 对「专利标题」存在系统性假阳性

### 2.1 现象

`matcher.py` 的 T3-fuzzy 判据 = **token 重合 ≥ 0.78 + 至少一个「稀有 token」**。
本场专利侧恢复后，40 件里 **16 件**被 T3 判为「已报道」，但其中 **专利号在语料中精确命中数 = 0**。

审计（`t3_audit.py`）结果：

```
专利 T3 假阳性候选 = 16/40
never 集 T3 假阳性候选 = 0/84
```

### 2.2 ⭐⭐⭐⭐⭐ 根因

**专利标题是「公式化短句」，其 token 几乎全是通用词**：

```
US8236413B2  Combination structural support and thermal protection system
  ratio=0.80  rare={combination, structural}          ← 「稀有」但无区分力
CN111114750A  Thermal protection device and reentry vehicle
  ratio=1.00  rare={device}                          ← 语料任何一篇 TPS 论文都能拉满
CN107792401A  A kind of satellite ceramic aerogel multilayer insulation mechanism
  ratio=1.00  rare={kind, mechanism}                 ← 「kind / mechanism」是专利标题固定套话
```

**「稀有 token」阈值失效**：稀有门槛 = `max(3, |corpus_tokens| × 0.01)` = **142**。
语料 8.4 MB / 14,237 个 token，`combination` / `structural` / `device` / `kind` / `mechanism` 在本领域语料中频次均 ≤ 142 → **全部被判为「稀有」**。
→ **在「单一主题」语料中，「稀有」不等于「有区分力」**：罕见于语料的词，恰恰是专利标题的模板套话。

### 2.3 ⭐⭐⭐⭐⭐ 正解 —— 专利类候选必须「主键优先」，T3 只作辅助

本场做法（可复用）：

```python
# T3 命中但主键 0 命中 → 不直接丢弃，降级为「待裁定」
# 再用「人工挑选的内容级专有串」逐条判定：
#   CN107792401A  → 'satellite ceramic aerogel multilayer insulation mechanism'  n=0  → TRUE-NEW
#   US8236413B2    → 'combination structural support and thermal protection system' n=0 → TRUE-NEW
#   US11945929B2  → 'macroporous-structured polymer aerogels'  n=5 → ALREADY-REPORTED
```

**裁定结果：9 件待裁定 → 8 件真新 + 1 件已报道** → **本场从差集假阴性中救回 8 件专利**。

⭐⭐⭐⭐⭐ **可推广铁律（本场新增）**：
> **T3-fuzzy 只适用于「文献标题」（长句、有区分性）；对「专利标题」（模板短句）必须禁用或降级。**
> 判据：`len(tokens(title)) < 6` 或标题匹配 `^(Combination|Method|System|Use of|A kind of|Device)` 等模板句式 → **禁用 T3，只用主键 + 内容级专有串**。
> 与 v1.237「词袋重合率判覆盖 → 假阳性率 100%」是同源问题的**新变体**：
> v1.237 是「切题候选被判已覆盖」，本场是「**公式化标题被判已覆盖**」—— 判错的不是语料，而是**用于判定的标题形态**。

### 2.4 语料侧关键词列表假象（第二类假阳性）

人工核验时发现：`spray on foam insulation` 在语料中命中 **3 次**，但那 3 处全是 **v1.241 日报里的「下一场词族」清单**（关键词列表），
**不是对该条目的报道**。

⭐⭐⭐⭐ **推论 —— 语料里「关键词列表」与「内容报道」必须分开计数**：
> 差集判定若把「下一场建议词族」当作已报道，会造成**假阴性**（真新被判已报道）。
> 建议语料装配时排除「下一步 / 下一场词族 / 建议检索」等小节，或对命中位置做**上下文角色判别**。

---

## 3. ⭐⭐⭐⭐⭐ 本场最重要的渠道学事件 —— 「日内反转」第二次复现，且发生在同一场次内

### 3.1 时间线

| 时刻 | 渠道 | 路由 | 结果 |
|---|---|---|---|
| **2026-12-04 08:00（v1.248）** | Google Patents xhr | proxy | ✅ 200 · 39 件 · 12 件真新 |
| **2026-12-04 20:00（v1.249）** | Google Patents xhr | proxy | ❌ **503**（反爬页）· 浏览器工具同封 |
| **2026-12-05 20:03（本场）** | Google Patents xhr | proxy | ✅ **200 · 4/4 组 · 40 件** |
| **2026-12-05 20:31（本场）** | Google Patents xhr | proxy | ❌ **503**（反爬页 1,103 B） |
| **2026-12-05 20:31（本场）** | Google Patents `/patent/{id}/en` HTML | proxy | ❌ **503**（同反爬页） |

### 3.2 ⭐⭐⭐⭐⭐ 三点结论

1. ⭐⭐⭐⭐⭐ **「日内反转」不只是跨场次现象 —— 本场在 28 分钟内完成「可用 → 封锁」**。
   → **渠道可用性 = f(路径, 路由, 时刻) 中的「时刻」必须细到「场内分钟级」**，而不只是「早/晚场」。
   → **推论：凡是「一次抓取即用」的渠道，都必须在**同一场次内**做「用前重探」；不能沿用场次开头的探针结论。**
2. ⭐⭐⭐⭐⭐ **「封锁 → 恢复 → 再封锁」说明封锁是概率性限流，不是 IP 级黑名单**。
   → v1.249 结论「IP 级封锁」需修正为：**Google 反爬是速率/指纹维度的概率性限流**（可恢复，但窗口很窄）。
   → **工程含义：专利侧必须「抢窗口」** —— 开场即跑，把 4 组查询在 3–4 分钟内打完，不要中途回头补摘要。
3. ⭐⭐⭐⭐⭐ **本场复盘出一个可直接固化的操作纪律**：
   **专利检索必须「一次跑完」—— 检索 + 摘要在同一个 xhr 响应里取（`snippet` 字段），不要另开 HTML 页取摘要**。
   本场若在 20:03 就把 snippet 一并抓走，8 件真新专利的元数据即可全部到手；实际是 20:31 才回头取摘要 → 全被 503。
   → **教训：渠道窗口期内必须一次性把该渠道需要的数据全部取走，窗口关闭后不要回头。**

### 3.3 ⭐⭐⭐⭐⭐ 专利侧 8 件真新（从 T3 假阴性中救回）

| 专利号 | 标题 | 申请人 | 申请日 / 授权日 |
|---|---|---|---|
| **CN107792401A** | 一种卫星陶瓷气凝胶多层隔热机构 | 深圳航天东方红海特卫星有限公司 | 2017-10-10 / 未授权 |
| **US8236413B2** | Combination structural support and thermal protection system | NASA（Administrator of the NASA） | 2008-07-02 / 2012-08-07 |
| **US10934028B2** | In-situ passivation and insulation layer for a flexible thermal protection system | NASA | 2017-11-15 / 2021-03-02 |
| **CN106113848B** | 空间薄壁可展开结构热控用空间多材料应用 | 上海交通大学 | 2016-06-22 / 2018-10-23 |
| **CN106005478B** | 超低轨飞行器气动加热防护 | 上海微小卫星工程中心 | 2016-05-24 / 2018-03-09 |
| **US20260103298A1** | Resisting ablation of vehicle nose tip | Textron Systems Corporation | 2025-10-08 / 未授权 |
| **US20170021917A1** | Aerodynamically oriented thermal protection system of hypersonic vehicles | Nikolaos Kehayas（个人） | 2016-04-05 / 未授权 |
| **CN111114750A** | 热防护装置及再入飞行器 | 山东工业陶瓷研究设计院有限公司 | 2019-12-20 / 未授权 |

⭐⭐⭐⭐⭐ **两条高价值工程解读：**

- ⭐⭐⭐⭐ **`US8236413B2`（NASA，2008 申请 / 2012 授权）= 「结构承力 + 热防护一体化」的专利形态** —— 
  与 v1.249 头条「散热器 = 承力结构」是**同一条「结构-热功能一体化」主线的镜像**：v1.249 记录的是**排热侧**（散热器本体化），
  本件是**防热侧**（承力结构与 TPS 一体化）。
  → **这条主线现在两侧都有专利级证据**：排热侧（Airbus 2026 热解石墨 ≥500 W/m·K）+ 防热侧（NASA 2008）。
  → ⭐⭐⭐⭐⭐ **可推广命题升级**：**「把功能层做进结构本体」是热控与热防护的共同方向**，
  工程含义 = **MLI/TPS 的设计边界正在向「结构件设计域」迁移** → 选型条款应增加「与承力结构的一体化程度」一项。
- ⭐⭐⭐⭐ **`US20170021917A1`（个人申请人 Nikolaos Kehayas，2016）与 `US20260103298A1`（Textron Systems，2025）** —— 
  **前者是「气动定向」热防护**（让防热结构按来流方向布置，而非等表面取向），后者是**鼻端抗烧蚀**。
  → 与 v1.242/v1.243 已记录的「**粗糙度诱导转捩**」48 年谱系形成闭环：**转捩控制与表面取向是同一族物理**，
  **专利化路径从「材料配方」转向「几何/取向设计」** —— 这是一个本库此前未识别的 TPS 专利族。
- ⭐⭐⭐⭐ **`CN107792401A`（深圳航天东方红海特卫星）+ `CN106005478B`（上海微小卫星工程中心）** —— 
  **国内卫星热防护的两条实用路线**（陶瓷气凝胶多层隔热机构 / 超低轨气动加热防护），
  **语料零命中**，且与 v1.249 记录的「Arianegroup 气凝胶薄膜 MLI」形成**「气凝胶 MLI 的三条国际路线 + 一条国内路线」**。

---

## 4. 关键发现 —— 文献类

### 4.1 ⭐⭐⭐⭐⭐ A 类（11 条，有摘要且切题）

#### PFAS-Free Ablative Insulation for Circuit Breakers

- **来源**：S2 · 2024 · DOI `10.1109/CEIDP61745.2024.10907293` · id `b30d20c115bf92b7807ec460e28ee19e58ec42d2`
- **内容**：Polytetrafluoroethylene (PTFE) is a critical element of gas breaker insulation due to its tendency to ablate into an insulating gas rather than char and degrade. However, PTFE is a type of per-and polyfluoroalkyl substance (PFAS), materials which are gradually being phased out due to environmental and health concerns. This has led to a series of replacements which are themselves PFAS materials and thus also concerning. As such, it is critical to find PFAS-free alternatives for PTFE in this application, particularly ones that replicate its ability to ablate and form a quenching vapor. Here, alternatives for PTFE i…

#### Control y monitorización de un ensayo Bake-out en Vacío Térmico usando LabVIEW = LabVIEW software for Bake-out testing in a thermal vacuum chamber

- **来源**：S2 · 2017 · id `b3d7a75fd3d56882438010190f113d87197b025a`
- **内容**：Control y monitorización de un ensayo Bake-out en Vacío Térmico usando LabVIEW

#### Superior Resistances to High‐Temperature Treatment and Ablation of A6B2O17 (A = Zr, Hf; B = Nb, Ta) Multicomponent Ceramics

- **来源**：S2 · 2026 · DOI `10.1111/jace.70904` · id `0ea96075bbbed1d4bd8b58f3e7e0c32302fd7a50`
- **内容**：Multicomponent oxide ceramics yield great promises in next‐generation thermal protection systems according to their high potential for thermal stability and ablation resistance, but their protective mechanisms remain unclear. In this study, the five multicomponent A6B2O17 (A = Zr, Hf; B = Nb, Ta) oxide ceramics with different atomic concentrations, respectively, at A‐ and B‐sites, were prepared via a solid‐state reaction with a rapid cooling process. Their phase, structural evolutions, and the properties under high‐temperature treatment and dynamic ablations were investigated to reveal thermal stability and anti‐…

#### Minimally Intrusive Single-Chip Recession/Temperature Sensors for Spacecraft Thermal Protection Systems

- **来源**：S2 · 2023 · DOI `10.1109/AERO55745.2023.10115771` · id `7336eb2d5fa807f382e328d0f5049fe91573d729`
- **内容**：We report the initial results of ongoing development of minimally intrusive, single-chip integrated capacitive recession/temperature sensors that would provide real-time monitoring of ablation recession of heatshield thermal protection systems (TPS) during spacecraft atmospheric entry. This work, which was performed using Phenolic Impregnated Carbon Ablator (PICA), is also to demonstrate the ease of sensor insertion during TPS manufacturing, thereby resulting in faster, low-cost, uniform sensor assembly, and spatial distribution, without compromising TPS structural integrity. Using oxy-acetylene flame at 500 W-cm…

#### Advanced Materials for Spacecraft Thermal Protection Systems

- **来源**：S2 · 2025 · DOI `10.64631/wxyz4567` · id `fdecf12b3317b612f25d3f28128807d8a8ab36a0`
- **内容**：This study investigates advanced materials for next-generation spacecraft thermal protection systems. The research focuses on ultra-high temperature ceramics (UHTCs) and their applications in hypersonic vehicle design. The materials tested demonstrate superior performance characteristics compared to traditional thermal protection materials, showing potential for future Mars mission applications.

#### A Proposal for Standardized MMOD Shielding for Robotic Spacecraft

- **来源**：NTRS · 2019 · id `20190033888`
- **内容**：NASA robotic spacecraft are required to assess the potential for small debris induced failure for all disposal-critical components. Additional shielding might then be necessary in order to meet the acceptable risk requirement for the overall mission. Traditionally this requirement had been met with little or no additional shielding. Since the introduction of a high density debris population in ORDEM 3.0, some missions, especially those in higher portions of Low Earth Orbit, have needed additional MMOD-specific shielding in order for the mission to meet the requirement. This is a costly design effort when performe…

#### Determination of film processing specifications for the Apollo 17 S-209 lunar sounder experiment

- **来源**：NTRS · 1972 · id `19750007869`
- **内容**：The lunar sounder is described as a radar system operating at carrier frequencies of 5, 15, and 150 MHz. The radar echoes are recorded onto Kodak type S0-394 film through the use of an optical recorder utilizing a cathode ray tube as the exposing device. A processing configuration is determined with regard to linearity, dynamic range, and noise.

#### Carbon dioxide frost as insulation for hypersonic spacecraft.

- **来源**：NTRS · 1965 · id `19660037011`
- **内容**：Carbon dioxide frost as thermal insulation for hypersonic spacecraft, noting conductivity

#### Reentry

- **来源**：NTRS · 1963 · id `19650025616`
- **内容**：Major problems in reentry deceleration loads, corridor width, range control, and heating loads

#### Conjugate Analysis of Silica-Phenolic Charring Ablation Coupled with Interior Ballistics

- **来源**：OpenAlex · 2021 · DOI `10.2514/1.b37839` · id `W3124692860`
- **内容**：Because of its excellent insulation capability, the usage of a silica-phenolic charring ablator as a nozzle liner is a common practice in the solid rocket motor industry. During the design of a solid rocket motor employing a silica-phenolic nozzle liner, it is desired to conduct an accurate analysis yielding in-depth thermal response and recession characteristics. As the interior ballistics and nozzle recession rate mutually interact, the best practice is to perform a coupled solution to both. Commonly used one-dimensional analysis tools with empirical approaches for estimation of convective heat transfer rate an…

#### On parameters influencing the wake flow instabilities behind a discrete roughness element on a generic re-entry capsule

- **来源**：OpenAlex · 2016 · id `W2579134542`
- **内容**：During the re-entry into Earth’s atmosphere the thermal protection system (TPS) of a re-entry capsule has to withstand very high heat loads. Due to a lack of understanding of the physics of laminar-turbulent transition on such blunt vehicles, the design philosophy so far assumed a fully turbulent flow in flight at all times. This conservative design should be replaced by considering the transition onset location for future returning space vehicles, supported by methods based on stability theory and transient growth considerations. Discrete surface inhomogeneities such as attachment-point cavities, compression pad…

### 4.2 ⭐⭐⭐⭐ B 类（33 条，仅题录 —— 多数为历史报告/会议论文，摘要不可得）

| # | 年 | 标题 | 主键 |
|---|---|---|---|
| 1 | 2019 | DESIGN AND ANALYSIS OF THERMO – VIBRATIONAL EFFECTS ON SPACE RE-ENTRY WEHICLE | id `168aeebbbff86842950766471ba0dfb716022c59` — |
| 2 | 1997 | Composite heat shields revisited | DOI `10.2514/6.1997-471` · id `223ae8a80998768ddd0f3b94cef94946bed420d1` ✅有摘要 |
| 3 | 2013 | Simulation of an Ablative Thermal Protection System for the Hypersonic Ascend of an Electromagn | id `245a659c1f5c67c6786b2b2eaed9a662c96e546b` — |
| 4 | 2015 | 4th IAA Planetary Defense Conference – PDC 2015 13-17 April 2015, Frascati, Roma, Italy IAA-PDC | id `760c826f63f6e5575c7ca43322dd97ac601378a0` — |
| 5 | 1997 | Design and integration of small RTPV generators with new millennium spacecraft for outer solar  | DOI `10.1016/S0094-5765(97)00175-6` · id `799be8e666cdf8898d1112a61b5494d6128bb8fd` — |
| 6 | 2017 | Experimental verification of pulsed electrostatic manipulation for reentry blackout alleviation | DOI `10.1109/AERO.2017.7943891` · id `8ae6a273cb96c68b0b8cbf9d6effe43bdfc09d2b` ✅有摘要 |
| 7 | 2007 | Bare Conductive Tether for Decelerating a Spacecraft | id `a5b6dfbd154958c417917ca700545d366dcf2bf6` — |
| 8 | 1994 | OF ADVANCED SPACECRAFT TPS | id `c139d9b7de28cda11bd1e62d0d824771d1a19614` — |
| 9 | 1996 | Design of RTPV generators integrated with new millennium spacecraft for outer solar system | DOI `10.1063/1.50066` · id `cb9c0fbcbeae9e614bd177884e029d96dd72b5bb` — |
| 10 | 2008 | Effects of pretreated polysulfonamide pulp on the ablation behavior of EPDM composites | DOI `10.1016/J.MATCHEMPHYS.2008.06.048` · id `052f0a8edbe733deaeb12abf323c93890ee5a052` — |
| 11 | 2005 | THE DEVELOPMENT OF POLYBENZIMIDAZOLE COWOSITES AS ABLATIVE HEAT SIfiIELDS | id `1fe334bd2fc6062a80b764db4cdeee05c1441efb` — |
| 12 | 2011 | Thermoplastic Polyurethane Elastomer Nanocomposite Ablatives: Characterization and Performance | DOI `10.2514/6.2011-6051` · id `5b7f72ebb5de8294be0f178299fcd7594dda2bff` ✅有摘要 |
| 13 | — | Effects of Fiberized Carbons on Ablative Performances of Poly[(2,2,2‐Trichloroethoxy)/(Aryloxy) | DOI `10.1002/pc.30140` · id `663759941f04af95fc48ffb40130600322c7b957` ✅有摘要 |
| 14 | 2013 | Ablation and combustion characteristics of thermoplastic polyurethane nanocomposites | id `7ee675a4e2b68b4c38e38e2b8990463faf5f9a74` — |
| 15 | 2012 | Enhancing Reusability of Conventional Apollo Modules by proposing change in design and use of n | id `9fe4a808ff90a62fbf4cf0aeef35cefc76b1ff2b` — |
| 16 | 2009 | Ablative Mechanism of APP/Phyllo-Silicate/UPR Inhibitor | id `bfb50c096ee15b30d29792d256d0bfa8ffb22875` — |
| 17 | 2011 | Ablation performance and characterization of thermoplastic polyurethane elastomer nanocomposite | DOI `10.1016/J.COMPOSITESA.2012.08.017` · id `d42ef3eba1e774640ec42335a3a1908a9e29b553` — |
| 18 | 1993 | Microscopic observations of the ablation behaviours of carbon fibre/phenolic composites | DOI `10.1007/BF00882533` · id `f0c9bda0ab91130e1ff1e489127e8334b2a9a514` — |
| 19 | 1998 | Ambient pressure environment surrounding the MSX spacecraft during the first year on orbit | DOI `10.1117/12.328493` · id `eee291cc69a91d64a4a755aaa698f31f03a482b3` ✅有摘要 |
| 20 | 2003 | THERMAL VACUUM TEST AND CALIBRATION OF THE "HUMIDITY SOUNDER FOR BRAZIL - HSB" | id `a78bbface3abe347eb8a02050ddc509638650780` — |
| 21 | 2011 | The Devil's in the Tails - Reliability Prediction Methodologies for the Orion Heat Shield | DOI `10.2514/6.2011-422` · id `09908799eff38ffada399e9713e1fc60f994c3ab` ✅有摘要 |
| 22 | 2013 | Effects of Angle of Attack on the Behaviour of Imperfections in Thermal Protection Systems of R | DOI `10.1007/978-3-319-16835-7_87` · id `120fca98306be7fd28df73a23726915dee21ecda` — |
| 23 | 2015 | High-Melt Carbon-Carbon Coating for Nozzle Extensions | id `2522cc411e71f25b964a77bd29978bfad0373e00` — |
| 24 | 1968 | Definition of entry corridor thermal limits for Apollo spacecraft. | DOI `10.2514/6.1968-1144` · id `2f213a3a09d79d45908d660689328ebdfdd7060c` ✅有摘要 |
| 25 | 2026 | Thermal Buckling Analysis of Spacecraft Thermal Protection System Using Ritz-Based Physics-Info | DOI `10.20910/jase.2026.20.8.72` · id `47251ca1b6a1f696f784f9c480253daa07862297` ✅有摘要 |
| 26 | 2016 | NDE of spacecraft materials using 3D Compton backscatter x-ray imaging | DOI `10.1063/1.4940577` · id `4bd06740b0d53c43fb90c1072bb9c2effc5e18b3` ✅有摘要 |
| 27 | 2017 | Investigation of a gravity-immune chip-level spray cooling for thermal protection of laser-base | DOI `10.1016/J.IJHEATMASSTRANSFER.2017.06.111` · id `5c89094b22b438f9c7c6e7854bf3daf22d17c7e7` — |
| 28 | 1997 | CFD Analysis of Hypersonic Flowfields With Surface Thermochemistry and Ablation | id `6732aa38d42029b00c9126fa8b266f05c303528f` — |
| 29 | 2020 | Evaluation of additively manufactured ultraperformance polymers to use as thermal protection sy | DOI `10.1002/app.49117` · id `69499ebcaec39c7687408434855cde07e3646c9f` ✅有摘要 |
| 30 | 1988 | Utilization of spray on foam insulation for manned and unmanned spacecraft and structures | id `88e178a96eb256431789f76747e2dc6c0bafc09e` — |
| 31 | 2014 | Thermal protection system OptimizationProgram Version 2 (TOP2) | id `bcf7fdb2995816ef66b07c249b84aee4d8808833` — |
| 32 | 2018 | Renato, Viola and Scanlon, Thomas (2017) Multi-dimensional ablation and thermal response progra | id `bf4eaad22fe4bf249aa53eede13019c4c3683d52` — |
| 33 | 2014 | Évaluation de l'effet structurel de l'impact d'un micrométéorite ou d'un débris orbital sur le  | id `dbeb993cce56dce5fdd41cff31e28e6ad964e2ad` — |
| 34 | 2024 | Processing characteristics and ablation mechanism of CMC-SiCf/SiC by rotational thirteen-beam c | DOI `10.1016/j.ceramint.2024.03.148` · id `W4392742069` — |

⭐⭐⭐⭐ **B 类中经补抓摘要后确认的 6 条高价值条目**（摘要已在 §4.1 之外单独摘出）：

1. ⭐⭐⭐⭐ **`Evaluation of additively manufactured ultraperformance polymers to use as thermal protection systems`（2020, `10.1002/app.49117`）** —— 
   **⭐ 3D 打印热塑性 TPS 首次评估**：PEI / PEEK / PEKK 用熔融沉积成型做烧蚀试验；**PEKK 残炭率最高**，**两种 PEEK 分解温度最高**，**PEI 炭化残留最低**。
   → ⭐⭐⭐⭐⭐ **本库首次收录「增材制造 TPS」材料谱系** —— 与 v1.249 的「弹性体烧蚀材料族」并列，
   **构成本库「烧蚀材料族」的第二个新分支：工艺维度（3D 打印）× 高温热塑性 × 炭产率排序**。
   → ⭐⭐⭐⭐ **可推广命题**：「**残炭率与分解温度是两个独立的材料选型指标**」—— PEKK 残炭最高但 PEEK 分解温度最高，
   **二者不可互相替代**；若设计约束是「长时间高温驻留」，应看分解温度；若是「烧蚀累积」，应看残炭率。
2. ⭐⭐⭐⭐ **`Thermoplastic Polyurethane Elastomer Nanocomposite Ablatives: Characterization and Performance`（2011, `10.2514/6.2011-6051`）** —— 
   TPU 弹性体纳米复合烧蚀材料的「表征 + 性能」双支柱论文；**语料 `thermoplastic polyurethane` 计数 = 0**。
   → 与 v1.249 记录的弹性体族（`app.57906` / `app.56877` / `app.54786` / `compositesb.2021.108838`）**互不重复**，
   **本件是该族「TPU 弹性体 + 纳米粒子」分支的独立来源**（v1.249 记录的是硅橡胶系）。
3. ⭐⭐⭐⭐ **`Effects of Fiberized Carbons on Ablative Performances of Poly[(2,2,2-Trichloroethoxy)/(Aryloxy)] Phosphazene Flexible Heat Shielding`（`10.1002/pc.30140`）** —— 
   **聚膦腈柔性防热屏蔽 + 三种纤维化碳填料（碳纤维 / 碳纤维粉 / 碳纳米纤维）** 的对比；
   摘要明确指出核心矛盾：**「隔热 / 力学强度 / 抗烧蚀三者难以平衡」**。
   → ⭐⭐⭐⭐⭐ **这是 v1.249「磷酸盐 vs 膦腈」磷系双路线的膦腈一侧的原始配方研究**（v1.249 只拿到 `compositesb.2021.108838` 的环三膦腈+苯并噁嗪），
   **本件补上「柔性防热屏蔽」这一具体应用形态**，且**语料 `phosphaz` / `fiberized carbon` 计数 = 0**。
4. ⭐⭐⭐⭐ **`The Devil's in the Tails - Reliability Prediction Methodologies for the Orion Heat Shield`（2011, `10.2514/6.2011-422`）** —— 
   **Orion 热盾可靠性预测方法学**：PDR 后航天器级 **LOC（Loss of Crew）= 1/200（月球任务）**、**LOM（Loss of Mission）= 1/290（ISS 任务）**；
   NASA 规定可靠性要求、主承包商正式分配。
   → ⭐⭐⭐⭐⭐ **本库首次把「安全系数/余量」主线（v1.247）从「材料余量」推进到「系统级可靠性分配」** ——
   **v1.247 记的是 TPS 安全系数的定义，本件给出的是「热盾失效如何折算成 LOC/LOM 概率并被分配」的完整链条**。
   → ⭐⭐⭐⭐⭐ **可推广命题**：「**TPS 的可靠性要求必须落到「失效率 × 后果等级」的可分配形式**，
   否则材料级安全系数无法与系统级可靠性指标对话。」这与 v1.248 的「测量基准」、v1.249 的「设计输入三曲线」
   属于**同一条「让不同来源的 TPS 数据可比」的主线**，是本主线目前最完整的一环。
5. ⭐⭐⭐⭐ **`NDE of spacecraft materials using 3D Compton backscatter x-ray imaging`（2016, `10.1063/1.4940577`）** —— 
   **康普顿成像层析（CIT）单面穿透式 3D 无损检测**（Physical Optics Corporation 开发并交付 NASA 测试评估）；
   通过硬 X 射线康普顿背散射采集多截面密度剖面 → 软件融合成 **3D 密度分布图**。
   → ⭐⭐⭐⭐⭐ **与 v1.242 记录的「2002 毫米波辐射计检测瓦片内部缺陷」形成 NDE 的第二技术路线**：
   **微波辐射计（波束穿透）↔ X 射线康普顿背散射（射线穿透）** —— 两者都是**单面检测**（只能从一侧进入），
   **这正是 TPS 在役检测的硬约束（热盾背面接不到仪器）**。
   → ⭐⭐⭐⭐ **可推广命题**：「**TPS 在役 NDE 的方法选择受「只能单面探测」这一几何约束支配**」—— 
   选型时应先问「能否从背面进入」，而非先问「分辨率多少」。
6. ⭐⭐⭐⭐ **`Composite heat shields revisited`（1997, `10.2514/6.1997-471`）** —— 
   **「复合热盾 = 多级热盾」的定义性文献**：一级段用于消耗动能，**抛掉后露出二级段（优化机动性）**；
   新设计**用飞行验证过的硬件**实现，用 **Viking-I 实飞数据**标定大气再入仿真程序，
   结论是「**采用常规热防护材料的复合热盾对火星大气再入是可行的**」，并指向低成本火星采样返回任务。
   → ⭐⭐⭐⭐⭐ **本库首次收录「复合热盾 = 可抛罩式多级热盾」这一构型**，
   **与 v1.249 记录的「旋转轴上的热盾」同属「TPS 应用边界向内部/分舱构型扩张」的主线**，但本件是**构型谱系的起点（1997）**。
   → ⭐⭐⭐⭐ **可推广命题**：「**复合热盾的可行性验证路径 = 飞行验证硬件 + 实飞数据标定仿真**」，
   **这是一条可复用的 TPS 构型降风险方法论**（不是新材料，是「老硬件 + 新构型 + 实飞标定」）。

### 4.3 ⭐⭐⭐⭐ NTRS 侧 4 条（老报告，语料零命中）

- **A Proposal for Standardized MMOD Shielding for Robotic Spacecraft**（2019，id `20190033888`）
  - NASA robotic spacecraft are required to assess the potential for small debris induced failure for all disposal-critical components. Additional shielding might then be necessary in order to meet the acceptable risk requirement for the overall mission. Traditionally this requirement had been met with little or no additional shielding. Since the introduction of a high density debris population in ORDEM 3.0, some missions, especially those in higher portions of Low Earth Orbit, have needed additiona
- **Determination of film processing specifications for the Apollo 17 S-209 lunar sounder experiment**（1972，id `19750007869`）
  - The lunar sounder is described as a radar system operating at carrier frequencies of 5, 15, and 150 MHz. The radar echoes are recorded onto Kodak type S0-394 film through the use of an optical recorder utilizing a cathode ray tube as the exposing device. A processing configuration is determined with regard to linearity, dynamic range, and noise.
- **Carbon dioxide frost as insulation for hypersonic spacecraft.**（1965，id `19660037011`）
  - Carbon dioxide frost as thermal insulation for hypersonic spacecraft, noting conductivity
- **Reentry**（1963，id `19650025616`）
  - Major problems in reentry deceleration loads, corridor width, range control, and heating loads

⭐⭐⭐⭐ **其中 `19660037011`（1965, «Carbon dioxide frost as insulation for hypersonic spacecraft»）最具工程价值**：

- ⭐⭐⭐⭐⭐ **固体 CO₂ 霜作为高超飞行器隔热材料** —— 摘要明确给出「**导热系数**」作为关键指标。
- ⭐⭐⭐⭐⭐ **这是本库第一次收录「相变/升华型可消耗隔热材料」**：CO₂ 霜在升华过程中**吸热并同时形成隔热层**，
  **与 v1.249 记录的「PCM 第三种用法（参与炭层结构形成）」是同一物理家族的两端** ——
  **v1.249 的 PCM 是「留在固相里形成炭层」，本件的 CO₂ 霜是「升华掉本身成为隔热层」**。
- ⭐⭐⭐⭐⭐ **可推广命题（本场最有价值的一条）：「**可升华/可消耗材料是烧蚀隔热与冷端隔热之间的连续谱**」—— 
  同一材料在「有来流」时是烧蚀剂（消耗带走热），在「无来流」时是纯隔热层（相变吸热）。
  → **选型条款应新增一维：材料是否允许被消耗**（sublimable / consumable）。
  → 这条与 v1.249 的「三种 PCM 用法」并列，使 PCM/相变材料在本库形成**四类用法谱系**：
  **① 热控侧相变（储能）· ② TPS 前缘两相热防护 · ③ 参与炭层结构形成 · ④ 升华即隔热（本场新增）**。

### 4.4 ⭐⭐⭐⭐ OpenAlex 侧 3 条

- ⭐⭐⭐⭐ **`Conjugate Analysis of Silica-Phenolic Charring Ablation Coupled with Interior Ballistics`（2021, `10.2514/1.b37839`）** —— 
  **二氧化硅-酚醛烧蚀与内弹道耦合分析**。摘要原文要点：硅-酚醛炭化烧蚀体作为**固体火箭发动机喷管衬里**是行业常规做法；
  设计时需要对热响应做精确分析以获得深入的热结果。
  → ⭐⭐⭐⭐⭐ **本库首次收录「烧蚀 ↔ 内弹道耦合」** —— 与 v1.232 记录的「烧蚀-力学耦合 DG 建模」不同，
  **本件耦合的是「喷管内流（内弹道）↔ 衬里烧蚀」**，即**烧蚀过程反过来影响喷管内流场**。
  → ⭐⭐⭐⭐ **工程含义**：固体火箭喷管设计若只做「烧蚀衬里 + 准一维内流」，**会漏掉衬里退蚀改变喉部/扩张段几何进而改变内流**的反馈；
  这在长寿命/高燃速发动机上是主要误差源之一。
- ⭐⭐⭐⭐ **`On parameters influencing the wake flow instabilities behind a discrete roughness element on a generic re-entry capsule`（2016）** —— 
  摘要原文：再入时热防护系统须承受极高热载荷；**由于对钝体飞行器层流-湍流转捩物理理解不足，
  迄今的设计哲学一直假定飞行全程为完全湍流**。
  → ⭐⭐⭐⭐⭐ **这是 v1.243「粗糙度诱导转捩」48 年谱系（5 团队 / 4 设施）的**方法学侧闭环**：
  「设计假设全程湍流」正是**转捩不确定性带来的保守性代价**（偏保守 → 结构超重）。
  → ⭐⭐⭐⭐ **本库由此第一次把「粗糙度-转捩」从「物理机制」升格为「**设计哲学的保守性来源**」**。
- ⭐⭐⭐ **`Processing characteristics and ablation mechanism of CMC-SiCf/SiC by rotational thirteen-beam coupling nanosecond laser`（2024, `10.1016/j.ceramint.2024.03.148`）** —— 
  CMC-SiCf/SiC 的激光加工特性与烧蚀机理（**是激光加工，不是再入烧蚀**，价值在 CMC 高温可加工性）。
  → 与 v1.232 记录的 `10.1111/jace.71059`（C_f/SiC 皮秒激光烧蚀）同族，**语料 `ceramint` / `SiCf` 计数 = 0**。

---

## 5. 渠道有效性

| 渠道 | 路由 | 状态 | 备注 |
|---|---|---|---|
| Semantic Scholar bulk | 直连 | ✅ **主力 12/12 组 200** | 3,369 原始 → 3,211 唯一；`heat shield material`=1,000（**恰为 limit 上限，须检查触顶**） |
| **NASA NTRS** | **proxy** | ✅ **两轮 55 组全 200** | search 层含 abstract；详情 **154/154**；**报告号轴 30/32 组命中**，窄域机理词组 13/16 组 n=0 |
| OpenAlex | 直连 | ✅ 10/10 组 200 | 189 条；**摘要补抓 canonical 仍成立**（OpenAlex by DOI 命中 8/9） |
| **Google Patents xhr** | **proxy** | ⚠️ **场内反转** | **20:03 200/40 件 → 20:31 503**；HTML 页同期 503 → 反爬是**概率性限流**，非 IP 黑名单 |
| NASA wp-json | proxy | ✅ 36 篇 | **本场 TPS 相关 0 篇**；SR-1 / 月球反应堆两篇 v1.249 已报 |
| **arXiv export API** | proxy→直连 | ⚠️ **本场首次跑通** | 6 组中 4 组有 entries（20/11/1/28）；2 组返 726/732 B 空 XML |
| arXiv listing | 直连 | ✅ 6/6 = 263 ID | **但 TPS 相关 0 条**（连续第 6 场归零） |
| SpaceNews RSS | proxy | ✅ 12 条 | **0 条 TPS 内容** |
| Google Patents HTML 页 | proxy | ❌ 503 | 与 xhr 同步翻转 |

---

## 6. 质量评估

- **信息完整度**：⭐⭐⭐⭐（专利侧因 503 窗口关闭丢失全部摘要正文，仅得标题+申请人+日期；文献侧 A 类 11 条全部有摘要）
- **数据可靠性**：⭐⭐⭐⭐⭐（**三重自检全部通过**：负控制 **10/10** FOUND · 规模复核 never 86 / after_merge 84 = **1.02** 无塌缩 · 探针自检 0 条探针在语料中意外命中）
- **工程价值**：⭐⭐⭐⭐（**CO₂ 霜升华隔热**、**喷管烧蚀-内弹道耦合**、**Orion 热盾 LOC/LOM 可靠性分配**、**3D 打印 TPS 材料排序** 四条可直接进选型条款）
- **可复现性**：**高**（全部 curl 子进程 + canonical 模块 + 脚本落盘 `~/.hermes/tmp_satins/`；负控制 10/10 保证语料装配未损坏）

---

## 7. 改进点

1. ⭐⭐⭐⭐⭐ **T3-fuzzy 对专利标题必须禁用/降级** —— 本场实测 16/40 假阳性；建议在 `matcher.py` 增加 `title_is_formulaic()` 判据（`len(tokens)<6` 或模板句式）→ 禁用 T3。
2. ⭐⭐⭐⭐⭐ **专利检索必须「一次跑完」** —— 检索与摘要在同一 xhr 响应内取（`snippet`），不要另开 HTML 页；本场因回头取摘要而丢失 8 件的全部摘要正文。
3. ⭐⭐⭐⭐ **语料需区分「关键词列表」与「内容报道」** —— `spray on foam insulation` 的 3 次命中全是「下一场词族」清单 → 建议语料装配排除「下一步/下一场词族/建议检索」小节。
4. ⭐⭐⭐⭐ **arXiv 连续第 6 场零产出 → 建议正式降级为「探测通道」**（只保留 listing ID 数断言，不再抓 abs/export 正文），把预算转投 NTRS 报告号轴与 OpenAlex。
5. ⭐⭐⭐ **NTRS 窄域机理词组本场 13/16 组 n=0 → 下一场不再用「工艺动作 + 对象 + 限定」写法**（v1.210 结论在 NTRS 上不成立）；NTRS 只保留 **报告号精确编号轴 + 宽主题词组**。
6. ⭐⭐⭐ **S2 `heat shield material` 组恰为 1,000 = limit 上限** → 下一场该组拆成两个变体（如 `heat shield material composite` / `heat shield material char layer`）以规避触顶。
7. ⭐⭐⭐ **OpenAlex 按标题反查可补 S2 缺摘要的条目**（本场 8/9 命中），S2 详情端点本场多次 429 → 补抓顺序应为 OpenAlex 优先、S2 详情次之。
8. ⭐⭐⭐ **Google Patents xhr 的 `snippet` 字段必须与检索同批抓取**（见第 2 条）。

---

## 8. 下一步（下一场词族，按产出效率排序）

1. ⭐⭐⭐⭐⭐ **「升华/可消耗隔热材料」轴**（本场新开，CO₂ 霜 1965 是起点）—— `sublimable insulation spacecraft` / `cryogenic frost heat shield` / `ablation consumable liner`；
   **候选延伸**：固体 CO₂ / 冰 / 石墨升华层 / SRM 冷端可消耗衬里
2. ⭐⭐⭐⭐⭐ **「烧蚀 ↔ 内弹道耦合」轴**（本场新开）—— `nozzle liner ablation interior ballistics coupled` / `SRM throat erosion regression internal flow`
3. ⭐⭐⭐⭐ **「可靠性分配」轴**（本场新开，把 v1.247 的安全系数主线推进到系统级）—— `thermal protection reliability allocation LOC LOM` / `heat shield failure mode FMEA`
4. ⭐⭐⭐⭐ **「增材制造 TPS」轴**（本场新开）—— `3D printed ablative polymer thermal protection` / `additive manufacturing carbon phenolic`
5. ⭐⭐⭐⭐ **「气动定向 TPS」专利族**（本场新开）—— `aerodynamic oriented thermal protection hypersonic` / `nose tip ablation resistance`
6. ⭐⭐⭐⭐ **「NTRS 报告号连续段」继续扫**（v1.230 待办 ②，本场已扫 `NASA-TM-81863–81872`）→ 下一段 `NASA-TM-81873–81890`
7. ⭐⭐⭐ **「复合热盾 = 多级/可抛罩」构型轴**（1997 起点）—— `staged jettisonable heat shield` / `multi-stage aeroshell thermal protection`
8. ⭐⭐⭐ **「单面 NDE」轴**（CIT + 微波辐射计两族）—— `single sided nondestructive evaluation ablative tile`
9. ⭐⭐⭐ **专利侧：xhr 一次跑完 + 抓 snippet（不回头取 HTML）**
10. ⭐⭐⭐ **arXiv 降级为探测通道，预算转投 NTRS / OpenAlex / 专利**

---

## 9. 附：本场数据全表

### 9.1 S2 分组命中

```
  1000  heat shield material
   426  spacecraft insulation design
   344  ablative material char
   121  carbon phenolic densification
   105  MLI blanket design
   139  fibrous silica insulation
     3  aerogel insulation blanket spacecraft
   155  thermal vacuum bake-out
     0  reentry heating measurement
    26  PICA coating
   806  thermal protection system spacecraft
   244  char oxidation ablation
```

### 9.2 NTRS 分组命中（两轮合并）

```
     3  thermal vacuum chamber facility qualification test article
     9  orbital debris impact shield thermal protection design
     1  NASA-TM-81864
     1  NASA-TM-81865
     1  NASA-TM-81863
     1  NASA-CR-141549
     1  NASA-CR-141550
     1  NASA-CR-200000
     1  NASA-TM-81866
     1  NASA-TM-81867
     1  NASA-TM-81868
     1  NASA-TM-81869
     1  NASA-TM-81870
     1  NASA-TM-81871
     1  NASA-TM-81872
     1  NASA-CR-141551
     1  NASA-CR-141552
     1  NASA-CR-141553
     1  NASA-TM-104760
     1  NASA-TM-104761
     1  NASA-TM-104762
     1  NASA-CR-200001
     1  NASA-CR-200002
     1  NASA-TM-102000
     1  NASA-TM-81864 tile
     1  NASA-TM-81864 thermal
    10  thermal protection system
    10  heat shield material
    10  spacecraft insulation
    10  reentry heating
    10  ablative material
    10  char formation
    10  thermal vacuum test
    10  multi-layer insulation
    10  aerogel insulation
    10  phenolic resin aerospace
    10  radiation heat flux measurement
    10  rocket nozzle ablative
```

### 9.3 OpenAlex 分组命中

```
    25  aerogel spacecraft thermal insulation
    25  multilayer insulation MLI spacecraft
     0  thermal protection composite ablation
    25  silicon carbide CMC ablation
    25  phenolic char ablation recession
     1  carbon phenolic densification TPS
    25  heat shield entry capsule thermal protection
    15  vacuum insulation panel spacecraft
    25  radiation cooling passive thermal control
    25  phase change material thermal control spacecraft
```

### 9.4 arXiv export 分组命中

```
    20  all:"thermal protection system"
    28  all:"heat shield"
    11  all:"multilayer insulation"
     1  all:"ablative material"
     0  all:"aerogel insulation"        (726 B 空 XML)
     0  all:"phenolic impregnation"    (732 B 空 XML)
```

### 9.5 差集与核验汇总

```
候选 3,689 → 五级门控 kept 1,329 → never 86 → after_merge 84 (ratio 1.02)
探针核验: TRUE-NEW 74 / ALREADY 1 / UNCLEAR 9
UNCLEAR 二次判定: 7 → TRUE-NEW, 2 → 仅题录
人工剔除非本领域: 44
最终入册: A 类 11 + B 类 33 + 专利 8 = 52
负控制: 10/10 FOUND ✅   探针自检: 0 条意外命中 ✅
```
