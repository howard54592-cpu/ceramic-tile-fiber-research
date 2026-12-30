

# 卫星绝热材料研究记录 — 2026-12-29 晚间场（v1.292）

> **场次**：2026-12-29 20:00 CST（晚间场）· satellite-insulation-research v1.292
> **覆盖窗口**：2026-12-28 20:00 → 2026-12-29 20:00（含 12-28 晚间场 v1.291 的崩溃恢复）


## 检索概要

- **检索渠道**：Semantic Scholar bulk（5 组）· OpenAlex（8 组）· OSTI.gov（8 组）· arXiv listing+abs（4 分类 + 1 无效分类探针）· NASA wp-json（www→science 换域）· NTRS（2 组 + 3 替代端点）· 专利（6 端点探针）
- **关键词族**：本场 21 组（5 S2 / 8 OA / 8 OSTI）与 12-28 晚（v1.291）、12-28 早（v1.290）、12-27 晚（v1.289）、12-27 早（v1.288）**四套全部正交**（精确重叠 0 组，最大 Jaccard **0.500**）
- **正交性断言**：抓取前跑通 → PASS（首轮因 `atomic oxygen erosion surface degradation` 与前序 J=0.667 被断言拦下，改写为 `hyperthermal oxygen atom collision material lifetime` 后 J=0.200 通过）
- **词族设计**：5 组 S2 中 **4 组为现象/失效模式词族**（脱粘分层 / 磨蚀碎屑 / 热循环裂纹 / 蠕变长期变形），1 组工程化（固化工艺孔隙率）——按 v1.288 铁律⑤主动调控年代纵深轴
- **耗时**：约 25 min（语料 8.5 s + 差集匹配器 ~13 min）

## 本场最重要结论

**1. ⭐⭐⭐⭐⭐ 崩溃场零重抓恢复第三次实证 —— 且本场同时是「12-28 全天 + 12-29 晚间」双场合并**
12-28 晚间场（v1.291）cron 被「空闲超时 600 s」杀掉（`jobs.json` last_status=error，last_error=TimeoutError），但 **S2 627 / OA 351 / OSTI 200 / arXiv 113 / NASA 23 五批 raw 快照全部落盘**，差集与交付全部未完成。
→ 本场**零重抓**，把这些快照按 v1.263 铁律①「合并而非替换」并入候选池，与本场 v1.292 快照一同交付。
→ ⭐⭐⭐⭐ **v1.282 铁律① 再次生效**：`final_v291.json` 从未落盘 → **不入场次间去重主键池**（否则 12-28 晚成果会被永久吞掉）。主键池只加入已交付的 `final_v290.json`。
→ ⭐⭐⭐⭐⭐ **可推广命题 —— 「分析已完成」与「交付已完成」是两个独立状态**：崩溃场文件保留原名 + 本场补采另存 + 差集阶段合并，是保住「跨日全天覆盖完整性」的唯一动作。

**2. ⭐⭐⭐⭐⭐ 本库烧蚀轴首次同时拥有「在轨验证」层 +「代码 V&V/UQ」层**
- **2019《Radiation and ablation studies for in-flight validation》**（`10.70675/b12f91bczcb5fz4d49zaaeaz7722a363140d`）→ ⭐⭐⭐⭐ 本库首次独立收录「**烧蚀模型的在轨验证**」这一层 → 验收条款必须写明模型是否有在轨验证证据，不能只给地面试验标定。
- **2021 SPARC 高超声速再入分析的并发 V&V/UQ 与代码能力建设**（`10.2172/1877813`）→ ⭐⭐⭐⭐ 本库首次收录「**再入分析代码的验证与确认（V&V/UQ）流程**」层 → 验收条款必须写明所用代码的 V&V 等级（与 v1.258「模型物理等级 Type 1/2/3」互补：那是**物理保真度**，这是**软件可信度**）。
→ ⭐⭐⭐⭐⭐ **可推广命题 —— TPS 模型可信度是二维的**：`物理等级（Type 1/2/3）× 软件可信度（V&V/UQ 流程）`，缺任一维则结论不可外推。

**3. ⭐⭐⭐⭐⭐ 气凝胶力学路线补上「石墨化碳系」第五条 —— 强度与疲劳可同时给**
**2019 Superelastic Hard Carbon Nanofiber Aerogels**（`10.1002/adma.201900651`）→ 原文归因于 sp3-C 诱导的湍层（turbostratic）结构，**硬碳气凝胶同时具备强度与疲劳抗性**，而软碳气凝胶虽耐疲劳但强度极低。
→ ⭐⭐⭐⭐ 选型条款必须新增一维「**软碳 vs 硬碳路线**」（本库此前六条力学路线均为聚合物/全陶瓷/仿生拓扑，未含石墨化碳系）。

---

## 关键发现

### A 桶（航天热防护核心 + 可引用数据）—— 17 条

| # | 条目 | 工程价值 |
|---|---|---|
| 1 | **2007 MESSENGER 遗产：内太阳系航天器高温技术**（`10.2514/6.2007-6188`） | 本库首次收录「水星轨道器级热防护总纲」→ 验收须写**整星级热防护集成**而非单材料 |
| 2 | **1972 Pioneer F/SNAP 19 热源烧蚀研究**（`10.2172/4263875`） | **本库烧蚀轴最老条目** → 飞行器级烧蚀研究可回溯到 1972 |
| 3 | **2008 纤维材料烧蚀在 Knudsen 区的建模** | ⭐⭐⭐⭐ 稀薄/过渡区烧蚀建模（孔隙材料低压下传热机制切换） |
| 4 | **2019 烧蚀期间边界层物种热力学分析** | 烧蚀边界层组分与热力学耦合（热解气入边界层） |
| 5 | **2013《Modern Advances in Ablative TPS》** | 烧蚀 TPS 方法学综述 → 综述位补齐 |
| 6 | **2021 SPARC 再入分析并发 V&V/UQ**（`10.2172/1877813`） | ⭐⭐⭐⭐ 代码 V&V/UQ 层（见结论 2） |
| 7 | **2019 辐射与烧蚀的在轨验证**（`10.70675/…`） | ⭐⭐⭐⭐ 烧蚀模型在轨验证层（见结论 2） |
| 8 | **2015 NASA Langley 气动热实验室高超声速试验能力**（`10.2514/6.2015-1337`） | 设施能力边界的一手声明 |
| 9 | **2013 高能量大气再入试验气动热力学分析**（`10.2514/1.a32407`） | 地面高焓→再入剖面换算方法学 |
| 10 | **2009 Apollo 形再入舱高空气动有限速率化学效应**（`10.2514/6.2009-7306`） | 真实气体 + 有限速率化学的高空影响量化 |
| 11 | **1996 COMET 再入舱气动热力学分析**（`10.2514/6.1996-316`） | 再入舱缩比验证老文献 |
| 12 | **2003 再入飞行器控制面密封研究**（`10.2514/2.3979`） | ⭐⭐⭐ 密封/活动构件是再入热环境下的**独立失效源**（不只是热屏本体） |
| 13 | **2017 石墨喷管喉衬裂纹成因分析**（`10.1016/j.actaastro.2017.04.016`） | 喉衬失效模式须分「**裂纹起源 vs 纯侵蚀**」两条独立路径 |
| 14 | **2018 热流密度计量传感器与计量装备**（`10.1088/1742-6596/998/1/012008`） | 热流测量学：热流计标定链 + 计量溯源 |
| 15 | **2020 多层复合 2D 排气管（红外特征抑制）**（`10.1016/j.rinp.2020.103395`） | 发射率抑制与结构复合一体化 |
| 16 | **2006《Composites in Aerospace Industry》**（`10.4028/…ast.50.153`） | 选型须写「预浸料/铺层/固化工艺族」 |
| 17 | **2019 硬碳纳米纤维气凝胶超弹性**（`10.1002/adma.201900651`） | ⭐⭐⭐⭐ 气凝胶力学第五路线（见结论 3） |

### B 桶（工程相关）—— 12 条
碎片防护与在轨风险：**1994 斜入射角碎片盾设计**（BLE 族「入射角」维度老文献）· **2010 ConeXpress 微流星体/碎片撞击风险评估**（ESABASE2/Debris）· **2014 卫星碎片脆弱性改进三维风险评估** · **2004 LEO 卫星碎片撞击代价** · **2009 地球轨道航天器复合材料抗超高速撞击韧性**（复合结构韧性 ≠ 面板/壁板）。
再入可靠性：**2008 再入许可区间分析** · **1995 OREX 轨道再入试验高空压强测量** · **2011 碰撞诱发的再入飞行器失效时序**（失效传播时序）· **2019 轨道翻滚物体再入起始段阻力分析** · **2019 大星座再入处置风险** · **2024 再入相关危害综述** · **2008 IXV 构型再入气动加热试验**（可展开/再入构型）。

### C 桶（背景/方法学）—— 9 条
ESD 轴：**1999《Spacecraft charging interactive handbook》**（工具书层）· **2019 GEM 挑战赛航天器表面充电环境基准**（⭐⭐ 充电模型是否对标过公开基准）· **1976 ATS-6 充电发生与暖等离子体遭遇关联**（ESD 轴年代纵深回溯到 1976）· **2015 介质电导模型全景**（充电模型本体层）。
Blackout 轴：**2026 再入等离子体流脉冲电场致电子密度耗尽**（⭐⭐⭐⭐ 主动缓解「改等离子体 vs 改信号」两轴的新条目）· **2019 再入等离子体鞘下 BER 与信道容量** · **2019 再入通信自适应分类喷泉码**。
热控：**1995 卫星温控热开关** · **2014 载人航天器 SEAR 热存储**。

### 专利
**⛔ 未检索（连续第 22 场）** — 6 端点响应体 md5 互不相同（uspto API 401 / ppubs 200 但 1,164 B SPA 外壳 / WIPO 403 / CNIPA 412 / Espacenet 403 / PatentsView 000），md5 去重断言 **PASS（0 组同壳）**。免费端点已穷尽 → **需 EPO OPS / Lens 正式 key**。

### 行业动态
NASA `www` wp-json **429** → 换域 `science.nasa.gov` **200 = 10 条**（「换域优先于改参数」第六次兑现）；栏目级 STEM 判据剔除 0 条（该域无 STEM 污染）；本场无直接 TPS 头条硬料。

---

## 渠道有效性

| 渠道 | 状态 | 备注 |
|------|------|------|
| proxy 8001 / 7897 | ⛔ | **整场 refused（连续第 22 场）** — TCP refused + 真实 HTTPS 隧道探针 000 → 全场直连 |
| OpenAlex | ✅ | **8/8 = 338 条**；1 组 `200 + count:0 + db_ms=68` = **语义收窄信号**（非端点故障） |
| OSTI.gov | ✅ | **8/8 = 175 条**（连续第 14 场有效）；1 组 **HTTP 200 但 JSON 截断**（见改进点②） |
| arXiv | ✅ | listing **160 ID**（`physics.space-ph` 16 / cond-mat 50 / app-ph 50 / flu-dyn 50；无效分类 `physics.heat-ph` 探针 **400 ✓**）→ abs **160/160 = 100 %（历史最高）** |
| NASA wp-json | ✅（换域） | `www` **429** → `science.nasa.gov` **200 = 10 条** |
| S2 bulk | ⚠️ | **5 组仅 1 组 200 = 12 条**；4 组 429 退避耗尽 → **连续第 3 场产能瓶颈**；且该 12 条**全为摩擦学/润滑文献，航天相关性 0** |
| NTRS | ⛔ 未检索 | **403 × 2**（连续第 22 场）→ 替代端点 OAI 403 / TRAC 000 / IP 000 → **换域策略已穷尽，下一场改零 NTRS 预算** |
| 专利 | ⛔ 未检索 | 连续第 22 场（见上） |

## 质量评估

- **七重自检全绿**：负控制 **201/201**（含 v1.290 已交付 38 条真实主键）· 阳性 **41/41**（18 条新增措辞已先验在语料中计数非零，v1.286 铁律③）· 唯一题名率 **1254/1270 = 0.9874** · 探针 **400/400 零泄漏** · 报告号 **88/88 零泄漏** · 前缀剥离回归 **PASS (15/15)** · 判定表 **38/38 全命中、0 未命中**
- **判据健康度**：T3-fuzzy 2,651 / T2-title 570 / **T1-doi 95 + T1-id 236 = 331** → 按联合判断铁律**判据未退化**
- **语料**：增量补齐 8.5 s → **23,710,093 B**，三库 340/263/276 文件，**48/48 覆盖断言 PASS**，degraded=False，**新鲜度 PASS（缓存 20:07 > 早间场产出 08:52）**
- **候选**：41,164（补充材料 DOI 过滤后 40,811）→ 跨渠道去重 **231** → **40,580** → 门控 kept **4,822** / dropped **35,758** → never **1,270 → 1,266**（场次间去重 **4 条**，与历场 4–6 条吻合）
- **入册**：**38 条真新**（A 17 / B 12 / C 9），年代跨 **1972–2026**，**pre-1990 = 2 条（5 %）**
- ⭐⭐⭐⭐ **pre-1990 仅 5 % 的归因（不修判据）**：本场词族虽已配 4 组现象词族，但 **S2 这个最擅长捞老文献的通道本场 4/5 组 429 耗尽**；现代 OA/OSTI 条目主导候选池 → 年代纵深塌陷的根因是**渠道失效**而非词族或判据退化。
- **可复现性**：高-中（全部 raw 快照 + 判定表 + final 落盘；**GitHub 推送未完成 → 交付链断在最后一步**）

## 改进点

1. ⭐⭐⭐⭐⭐ **「VER 常量改了、硬编码路径没改」= 又一个静默失败点（与「恒真条件」同族）**
   `sessdedup_v292.py` 由 v290 版复制后只改了 `VER` 常量，但第 151/152 行仍硬编码 `diff_out_v290.json` / `diff_out_v290_dedup.json` → 首次运行**把 v292 的场次间去重结果写进了 v290 的产物文件**（静默、退出码 0、不报错）。
   → ⭐⭐⭐⭐ **可推广命题 —— 「复制脚本改版本号」必须同时改「版本号出现过的所有位置」**：常量、文件名、字典键、日志串一个都不能漏。建议断言：脚本内出现的所有 `v\d+` 字符串必须等于目标版本。
   → 本场已修复（sed 改为 v292）并重跑，结果正确：never 1,270 → 1,266。

2. ⭐⭐⭐⭐⭐ **OSTI 出现新失败态：`HTTP 200 + JSON 截断`** — `coating delamination cyclic spallation report` 返回 200 但响应体在 char 18379 处截断（`Unterminated string starting at: line 12 column 3703`），解析异常被 catch 后记为 **n=0**。这是 v1.259「bulk-200-but-31B-invalid-token」的同族新形态。
   → ⭐⭐⭐⭐ **处置**：JSONDecodeError **不等于零产出**，必须判为「**未检索（响应截断）**」并重试一次；当前实现把网络层失败错记成了语义层零命中。
   → **记账铁律再增一列**：429 限流 / 403 拒绝 / 000 网络 / 200-截断 —— 四类必须分开。

3. ⭐⭐⭐⭐ **正交性断言会「推着措辞偏离自然检索表达」** — 为把 Jaccard 从 0.667 压到阈值下，`atomic oxygen erosion surface degradation` 被改写为 `hyperthermal oxygen atom collision material lifetime`（J=0.200 ✅），但该自然度低的措辞在 OpenAlex 上直接触发 **200 + count:0 + db_ms=68**（语义收窄），该组 0 条。
   → ⭐⭐⭐⭐ **可推广命题 —— 「正交性」与「可检索性」是两个约束，改写时必须同时验**；当自然表达与前序高度重叠时，正确解不是极限改写，而是**换技术轴**（现象↔材料↔制度层），或保留自然表达并接受 J=0.6+（由人工复核组间重叠是否真为冗余）。

4. ⭐⭐⭐⭐ **现象词族不加航天锚点会被该学科的最大非航天市场灌满** — `abrasion wear debris generation sliding contact` 恢复 200 后拿到 12 条，**全部为摩擦学/润滑/髋关节假体/磁记录头**（UHMWPE 滑动接触、MoS₂ 自润滑、磨粒磨损、边界润滑），航天热防护相关性 **0/12**。与 v1.286「材料词族天花板 = 该材料在航天之外的最大应用市场」同构，**现象词族同样适用**：热循环裂纹、蠕变、磨蚀这些词在机械/土木/生物医学领域的体量远大于航天。
   → ⭐⭐⭐⭐ **修正规则**：现象词族也必须带航天限定语或由后置门控兜底（本场该组 12 条全部未进 never）。

5. ⭐⭐⭐⭐ **S2 连续 3 场是产能瓶颈（12 / 11 / 12 条 vs OA+OSTI+arXiv 486–673 条）**，且本场 S2 有效条目质量为 0 → **建议把 S2 预算正式转投 OSTI**（连续 14 场 100 % 有效、每组 25 条、不限流），S2 仅保留 ≤2 组做端点活性探针。

## 下一步（按序）

1. **烧蚀「模型输入声明」五维续接**：动力学格式 × 热力学数据库 × 组分级热解数据 × 反应焓/物种 × **软件 V&V/UQ 等级**（本场已补第五维）
2. **烧蚀在轨验证轴续接**（本场首次立轴，需补验证方法学 + 数据链）
3. **密封/活动构件失效轴续接**（本场仅得控制面密封一条 → 须覆盖 MLI 接缝、粘接区、热控阀、活动铰链）
4. **喉衬失效双路径**（裂纹起源 vs 纯侵蚀）对照表
5. **BLE 三维对照表续接**：壁板构型 × 弹丸参数（形状/姿态/速度）× **入射角**（本场已得 1994 斜入射角条目）
6. **气凝胶力学第五路线续接**：石墨化碳系（软碳 vs 硬碳）定量对照（强度/疲劳/热稳定性/氧化）
7. **blackout 两轴续接**：主动缓解「改等离子体」侧（本场得脉冲电场电子密度耗尽）+ 编码侧（喷泉码、调制）
8. **ESD 基准算例层续接**：GEM 挑战赛基准 + 介质电导模型全景 + 充电手册
9. **现象词族补年代纵深**：本场 pre-1990 仅 5 %，根因为 S2 失效 → 下一场改由 OSTI 走**报告号精确编号轴**捞老文献
10. **渠道侧**：NTRS 连续 22 场 403 + 3 替代端点全灭 → **下一场零 NTRS 预算**；专利连续 22 场未检索 → 申请 **EPO OPS / Lens 正式 key**；proxy 维持「不可自动修复」（修法 = 换订阅源，非换节点）

---

**来源**：OpenAlex · OSTI.gov · arXiv · S2 bulk · NASA wp-json | **编译**：AeroFlux · satellite-insulation-research v1.292（2026-12-29 晚间场）


## 入册条目明细

> 本场 A 桶 17 条 / B 桶 12 条 / C 桶 9 条，合计 **38 条**；年代跨 1972–2026，pre-1990 条目 **2 条（5%）**。


### A 桶（航天热防护核心 + 可引用数据） —— 17 条

### 1. MESSENGER Heritage: High-temperature Technologies for Inner Solar System Spacecraft
**年代** 2007 · **DOI** `10.2514/6.2007-6188` · **来源** S2 · **检索词** `Mercury orbiter thermal protection` · **分级** A 桶

**入册理由**：2007 MESSENGER 遗产：内太阳系航天器高温技术总纲（Mercury orbiter TPS + 高温材料 + 热控整星视角）→ 本库首次收录「水星轨道器级热防护总纲」→ 验收条款须写明「整星级热防护集成」而非单材料

### 2. Composites in Aerospace Industry
**年代** 2006 · **DOI** `10.4028/www.scientific.net/ast.50.153` · **来源** S2 · **检索词** `rocket nozzle thermal protection` · **分级** A 桶

**入册理由**：2006《Composites in Aerospace Industry》→ 复合材料在航空航天中的工艺/性能对照总纲 → 选型条款须写明「预浸料/铺层/固化工艺族」

### 3. Superelastic Hard Carbon Nanofiber Aerogels
**年代** 2019 · **DOI** `10.1002/adma.201900651` · **来源** S2 · **检索词** `aerogel fatigue cycling` · **分级** A 桶

> Superelastic carbon aerogels have been widely explored by graphitic carbons and soft carbons. These soft aerogels usually have delicate microstructures with good fatigue resistance but ultralow strength. Hard carbon aerogels show great advantages in mechanical strength and structural stability due to the sp3‐C‐induced turbostratic “house‐of‐cards” structure. However, it is still a challenge to fabricate superelastic hard carbon‐based aerogels. Through rational nanofibrous structural design, the traditional rigid phenolic resin can be converted into superelastic hard carbon aerogels. The hard carbon nanofibers and abundant welded junctions endow the hard carbon aerogels with robust and stable mechanical performance, including superelasticity, high strength, extremely fast recovery speed (860 mm s−1), low energy‐loss coefficient (<0.16), long cycle lifespan, and heat/cold‐endurance. These emerging hard carbon nanofiber aerogels hold a great promise in the application of piezoresistive stress sensors with high stability and wide detection range (50 kPa), as well as stretchable or bendable conductors.

**入册理由**：2019 硬碳纳米纤维气凝胶超弹性（sp3-C 湍层结构 → 强度与疲劳兼具）→ 气凝胶力学路线第五条：石墨化碳系可同时给强度与疲劳抗性 → 选型条款须写「软碳 vs 硬碳」

### 4. Pioneer F/SNAP 19 heat source ablation studies
**年代** 1972 · **DOI** `10.2172/4263875` · **来源** S2 · **检索词** `mechanical erosion ablation` · **分级** A 桶

**入册理由**：1972 Pioneer F/SNAP 19 热源烧蚀研究（本库年代纵深新条目，NASA 报告）→ 本库烧蚀轴起点前推至 1972 年飞行器级烧蚀研究

### 5. Crack cause analysis of a graphite nozzle throat insert
**年代** 2017 · **DOI** `10.1016/j.actaastro.2017.04.016` · **来源** OpenAlex · **检索词** `nozzle throat erosion flow` · **分级** A 桶

**入册理由**：2017 石墨喷管喉衬裂纹成因分析 → 喷管喉衬失效模式清单须含「裂纹起源 vs 纯侵蚀」两条独立路径

### 6. Finite Rate C hemi stry Effects on the High Altitude Aerodynamics of an Apollo -Shaped Reentry C apsule
**年代** 2009 · **DOI** `10.2514/6.2009-7306` · **来源** S2 · **检索词** `finite rate chemistry` · **分级** A 桶

**入册理由**：2009 Apollo 形再入舱高空气动的有限速率化学效应 → 真实气体 + 化学有限速率对高空再入的影响量化

### 7. Aerothermodynamic Analysis of Commercial Experiment Transporter (COMET) Reentry Capsule
**年代** 1996 · **DOI** `10.2514/6.1996-316` · **来源** S2 · **检索词** `finite rate chemistry` · **分级** A 桶

**入册理由**：1996 COMET 商业实验运输器再入舱气动热力学分析 → 再入舱型缩比验证研究的老文献

### 8. High-Energy Atmospheric Reentry Test Aerothermodynamic Analysis
**年代** 2013 · **DOI** `10.2514/1.a32407` · **来源** S2 · **检索词** `inflatable decelerator` · **分级** A 桶

**入册理由**：2013 高能量大气再入试验的气动热力学分析 → 地面高焓试验到再入剖面的换算方法学

### 9. NASA Langley Aerothermodynamics Laboratory: Hypersonic Testing Capabilities
**年代** 2015 · **DOI** `10.2514/6.2015-1337` · **来源** S2 · **检索词** `inflatable decelerator` · **分级** A 桶

**入册理由**：2015 NASA Langley 气动热实验室高超声速试验能力总纲 → 设施轴（弧射/激波/气动热）能力边界的一手声明

### 10. Investigations of a Control Surface Seal for Reentry Vehicles
**年代** 2003 · **DOI** `10.2514/2.3979` · **来源** S2 · **检索词** `flight test reentry surface temperature` · **分级** A 桶

**入册理由**：2003 再入飞行器控制面密封研究 → 密封/活动构件是再入热环境下的独立失效源（不只是热屏本体）

### 11. SENSORS FOR METERING HEAT FLUX AREA DENSITY AND METROLOGICAL EQUIPMENT FOR THE HEAT FLUX DENSITY MEASUREMENT
**年代** 2018 · **DOI** `10.1088/1742-6596/998/1/012008` · **来源** S2 · **检索词** `thermocouple calibration heat flux gauge` · **分级** A 桶

> The demand in measuring and studies of heat conduction of various media is very urgent now. This article considers the problem of heat conduction monitoring and measurement in various media and materials in any industries and branches of science as well as metrological support of the heat flux measurement equipment. The main study objects are both the sensors manufactured and facilities onto which these sensors will be installed: different cladding structures of the buildings, awnings, rocket fairings, boiler units, internal combustion engines. The Company develops and manufactures different types of heat flux sensors: thermocouple, thin-film, heterogeneous gradient as well as metrological equipment for the gauging calibration of the heat flux density measurement. The calibration shall be performed using both referencing method in the unit and by fixed setting of the heat flux in the unit. To manufacture heterogeneous heat flux gradient sensors (HHFGS) the Company developed and designed a number of units: diffusion welding unit, HHFGS cutting unit. Rather good quality HHFGS prototypes were obtained. At this stage the factory tests on the equipment for the heat flux density measurement equipment are planned. A high-sensitivity heat flux sensor was produced, now it is tested at the Construction Physics Research Institute (Moscow). It became possible to create thin-film heat flux 

**入册理由**：2018 热流密度计量的传感器与计量装备 → 热流测量学轴（热流计标定链 + 计量溯源）

### 12. Radiation and ablation studies for in-flight validation
**年代** 2019 · **DOI** `10.70675/b12f91bczcb5fz4d49zaaeaz7722a363140d` · **来源** OpenAlex · **检索词** `sublimation ablation recession` · **分级** A 桶

**入册理由**：2019 辐射与烧蚀的在轨验证研究 → ⭐⭐⭐⭐「烧蚀模型的在轨验证」这一层本库首次独立收录 → 验收条款须写明模型是否有在轨验证证据

### 13. Concurrent V&V/UQ and Code Capability Development: Hypersonic Reentry Analysis with SPARC.
**年代** 2021 · **DOI** `10.2172/1877813` · **来源** OpenAlex · **检索词** `reentry trajectory heat flux uncertainty repor` · **分级** A 桶

> Abstract not provided.

**入册理由**：2021 SPARC 高超声速再入分析的并发 V&V/UQ 与代码能力建设 → ⭐⭐⭐⭐「再入分析代码的验证与确认（V&V/UQ）流程」层 → 验收条款须写明所用代码的 V&V 等级

### 14. 2D exhaust nozzle with multiple composite layers for IR signature suppression
**年代** 2020 · **DOI** `10.1016/j.rinp.2020.103395` · **来源** OpenAlex · **检索词** `engine exhaust plume erosion` · **分级** A 桶

**入册理由**：2020 多层复合 2D 排气管用于红外特征抑制 → ⭐⭐⭐⭐ 发射率抑制与结构复合一体化（红外隐身型喷管复合层）

### 15. Modern Advances in Ablative TPS
**年代** 2013 · **来源** S2 · **检索词** `inflatable decelerator` · **分级** A 桶

**入册理由**：2013《Modern Advances in Ablative TPS》→ 烧蚀 TPS 方法学综述 → 可作综述性框架引用（本库烧蚀轴综述位补齐）

### 16. Modeling of the Ablation of Fibrous Materials in the Knudsen Regime
**年代** 2008 · **来源** S2 · **检索词** `porosity evolution ablation recession` · **分级** A 桶

**入册理由**：2008 纤维材料烧蚀在 Knudsen 区的建模 → ⭐⭐⭐⭐ 稀薄/过渡区烧蚀建模（孔隙材料在低压下的传热机制切换）

### 17. Thermodynamic Analysis of Boundary Layer Species During Ablation
**年代** 2019 · **来源** OpenAlex · **检索词** `ablation thermodynamic database species` · **分级** A 桶

**入册理由**：2019 烧蚀期间边界层物种的热力学分析 → 烧蚀边界层组分与热力学耦合（热解气入边界层）


### B 桶（工程相关但非直接热防护数据） —— 12 条

### 1. Micro-meteoroids and space debris impact risk assessment for the ConeXpress satellite using ESABASE2/Debris
**年代** 2010 · **DOI** `10.1016/j.asr.2009.10.020` · **来源** S2 · **检索词** `orbital debris impact shield spacecraft` · **分级** B 桶

**入册理由**：2010 ConeXpress 卫星微流星体/空间碎片撞击风险评估（ESABASE2/Debris）→ 碎片防护风险评估工具链条目

### 2. Satellite vulnerability to space debris – an improved 3D risk assessment methodology
**年代** 2014 · **DOI** `10.1016/j.actaastro.2014.02.006` · **来源** S2 · **检索词** `orbital debris impact shield spacecraft` · **分级** B 桶

**入册理由**：2014 卫星对空间碎片脆弱性的改进三维风险评估方法 → 碎片防护「壁板构型」三维评估方法学

### 3. Cost of Space Debris Impacts on a LEO Satellite
**年代** 2004 · **DOI** `10.2514/6.2004-5922` · **来源** S2 · **检索词** `orbital debris impact shield spacecraft` · **分级** B 桶

**入册理由**：2004 LEO 卫星空间碎片撞击的代价评估 → 碎片风险的经济性侧维度（撞击成本 ≠ 材料失效）

### 4. Assessing the Resiliency of Composite Structural Systems and Materials Used in Earth-Orbiting Spacecraft to Hypervelocity Projectile Impact
**年代** 2009 · **DOI** `10.1007/978-1-4419-0727-1_21` · **来源** OpenAlex · **检索词** `ballistic limit wall configuration` · **分级** B 桶

**入册理由**：2009 地球轨道航天器复合材料结构与材料抗超高速撞击韧性评估 → 复合结构抗撞击韧性（区别于面板/壁板）

### 5. Reentry Flight Clearance Using Interval Analysis
**年代** 2008 · **DOI** `10.2514/1.34091` · **来源** OpenAlex · **检索词** `reentry flight test verification` · **分级** B 桶

**入册理由**：2008 再入飞行许可的区间分析 → 离散度/区间分析作为再入放行判据的方法学

### 6. The High Altitude Pressure Measurement in the Orbital Reentry Experiment(OREX).
**年代** 1995 · **DOI** `10.3131/jvsj.38.1` · **来源** OpenAlex · **检索词** `reentry flight test verification` · **分级** B 桶

**入册理由**：1995 OREX 轨道再入试验的高空压强测量 → 在轨/飞行再入环境参数实测条目

### 7. Collision provoked failure sequencing in space reentry vehicles
**年代** 2011 · **DOI** `10.1016/j.compstruc.2011.01.021` · **来源** OpenAlex · **检索词** `reentry flight test verification` · **分级** B 桶

**入册理由**：2011 碰撞诱发的再入飞行器失效时序 → 失效传播时序（不是单一失效模式）

### 8. Drag analysis of an orbiting tumbling body at the onset of reentry
**年代** 2019 · **DOI** `10.1063/1.5119601` · **来源** OpenAlex · **检索词** `orbital decay reentry breakup` · **分级** B 桶

**入册理由**：2019 轨道翻滚物体在再入起始段的阻力分析 → 失控再入的翻滚构型动力学

### 9. Hazards of reentry disposal of satellites from large constellations
**年代** 2019 · **DOI** `10.1016/j.jsse.2019.06.005` · **来源** OpenAlex · **检索词** `reentry flight test verification` · **分级** B 桶

**入册理由**：2019 大星座再入处置的风险 → 星座规模再入的群体性风险

### 10. Hazards associated with reentry
**年代** 2024 · **DOI** `10.1016/j.actaastro.2024.10.040` · **来源** OpenAlex · **检索词** `orbital decay reentry breakup` · **分级** B 桶

**入册理由**：2024 再入相关危害综述 → 再入危害清单的近期权威综述

### 11. Design of orbital debris shields for oblique hypervelocity impact
**年代** 1994 · **来源** OpenAlex · **检索词** `hypervelocity impact shielding` · **分级** B 桶

**入册理由**：1994 斜撞入射角下轨道碎片盾设计 → BLE 族「入射角」维度的老文献（v1.290 待办① BLE 三维对照表）

### 12. An Experimental Study on Aerothermal Heating of the IXV Configuration During Reentry
**年代** 2008 · **来源** S2 · **检索词** `flight test reentry surface temperature` · **分级** B 桶

**入册理由**：2008 IXV 构型再入气动加热试验 → 可展开/再入构型气动加热实测


### C 桶（背景 / 方法学） —— 9 条

### 1. Spacecraft charging interactive handbook
**年代** 1999 · **DOI** `10.2514/6.1999-378` · **来源** S2 · **检索词** `dielectric charging spacecraft material proper` · **分级** C 桶

**入册理由**：1999《Spacecraft charging interactive handbook》→ 航天器充电交互式手册（ESD 轴「工具书」层）

### 2. Initial Results From the GEM Challenge on the Spacecraft Surface Charging Environment
**年代** 2019 · **DOI** `10.1029/2018sw002031` · **来源** OpenAlex · **检索词** `spacecraft anomaly charging orbit` · **分级** C 桶

**入册理由**：2019 GEM 挑战赛：航天器表面充电环境基准结果 → ESD 轴「基准算例/挑战赛」层 → 验收条款须写明「充电模型是否对标过公开基准」

### 3. Relationship between ATS-6 Spacecraft-Charging Occurrences and Warm Plasma Encounters
**年代** 1976 · **DOI** `10.2514/5.9781600865213.0089.0101` · **来源** OpenAlex · **检索词** `spacecraft anomaly charging orbit` · **分级** C 桶

**入册理由**：1976 ATS-6 航天器充电发生与暖等离子体遭遇的关联 → ESD 轴年代纵深条目（本库 ESD 轴可回溯到 1976）

### 4. A Panorama of Electrical Conduction Models in Dielectrics, With Application to Spacecraft Charging
**年代** 2015 · **DOI** `10.1109/tps.2015.2461625` · **来源** OpenAlex · **检索词** `dielectric charging spacecraft` · **分级** C 桶

**入册理由**：2015《A Panorama of Electrical Conduction Models in Dielectrics, With Application to Spacecraft Charging》→ 介质电导模型全景（ESD 充电模型本体层）

### 5. Electron density depletion in reentry plasma flows using pulsed electric fields
**年代** 2026 · **DOI** `10.1063/5.0318297` · **来源** OpenAlex · **检索词** `plasma sheath blackout telemetry` · **分级** C 桶

**入册理由**：2026 再入等离子体流中脉冲电场导致的电子密度耗尽 → ⭐⭐⭐⭐ blackout 轴「主动缓解手段属于哪一轴」（改信号 vs 改等离子体）的新条目

### 6. Bit Error Rate and Channel Capacity Performance of Telemetry Modulation Methods Under Typical Reentry Plasma Sheath Channel
**年代** 2019 · **DOI** `10.1109/tps.2019.2942606` · **来源** OpenAlex · **检索词** `plasma sheath blackout telemetry` · **分级** C 桶

**入册理由**：2019 再入等离子体鞘下遥测调制方法的误码率与信道容量 → blackout 轴「调制编码侧」定量条目

### 7. Adaptive Classification Fountain Codes for Reentry Communication
**年代** 2019 · **DOI** `10.1109/access.2019.2915926` · **来源** OpenAlex · **检索词** `plasma sheath blackout telemetry` · **分级** C 桶

**入册理由**：2019 再入通信自适应分类喷泉码 → 编码侧缓解手段的第二个条目

### 8. Thermal Switch for Satellite Temperature Control
**年代** 1995 · **来源** S2 · **检索词** `high reflectance solar coating` · **分级** C 桶

**入册理由**：1995 卫星温控热开关 → 热控元件（热开关）的老文献条目

### 9. Space Evaporator Absorber Radiator (SEAR) for Thermal Storage on Manned Spacecraft
**年代** 2014 · **来源** S2 · **检索词** `phase change material thermal control spacecra` · **分级** C 桶

**入册理由**：2014 载人航天器 SEAR 热存储 → 蒸发器/吸收器式热控（主动热控）
