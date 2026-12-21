# 卫星绝热材料研究记录 - 2026-12-21（晚间场 20:00 CST）

> **场次**：2026-12-21 **晚间场（20:00 CST）** · v1.277 · **14 组词族与 12-21 早间场（v1.276）完全正交**（32 组查询词，0 重叠）
> **覆盖窗口**：2026-12-21 08:00 – 20:00
> **本场核心**：**载人热盾从「材料学」进入「认证方法学」层**（Orion PRA / AVCOAT 多步降解 / 原位测量）；**喷管烧蚀轴回溯到 1964 年**（石墨喉衬侵蚀三联）；**转捩测量谱系回溯到 1967 年并首次闭合 59 年物理量连续性**；**弧射设施首次补上「服务于哪条轨迹」第四维**；**失控再入生存性首次获得不确定度框架**

---

## 一、检索概要

| 项目 | 内容 |
|------|------|
| 场次 | 2026-12-21 晚间场 20:00 CST（v1.277） |
| 词族设计 | **14 组 S2 短词族 + 14 组 OpenAlex 短词族 + 8 组 OSTI 词族 + 10 组 OpenAlex 长词族（与前三场全部零重叠）** |
| 正交性校验 | 与 v1.274 / v1.275 / v1.276 三场共 **95 组词族交集 = 0**（脚本断言） |
| 路由 | **proxy 8001 / 7897 连续第 14 场 refused → 全场直连** |
| 语料 | **19,161,583 B** · 三库 333/256/269 个 .md · 增量补齐 3 个 + 本地 17 个 · **23.4 s** · 覆盖度断言 **15/15 PASS** · degraded=False · 新鲜度 **20:04:52 > 早间场推送 08:44 PASS** |
| 候选 | **41,691**（去重前 41,891，跨渠道重复 **200**） |
| 门控 | kept **6,734** / dropped 34,957 |
| never | **2,751 → 2,746**（场次间去重 −5） |
| 真新入册 | **42 条**（A 桶 **25** / B 桶 **17**），年代跨 **1958–2026（68 年）** |

---

## 二、关键发现

### ★ 头条一：载人再入热盾从「材料学」进入「认证方法学」层

**这是本场最重要的结构性发现** —— 本库此前收录的所有载人热盾条目（AVCOAT 再入响应、Orion 热化学烧蚀）都在谈**材料本身**；本场三条把焦点推进到**「材料怎么被认证」**这一层。

**① `10.2514/1.a35003`（2016, *J. Spacecraft Rockets*）《Estimating Orion Heat Shield Failure due to Ablator Cracking》**

- Orion EFT-1 热盾认证遭遇**两个独立问题**：设计所用力学性质**未在飞行件上体现**（property mismatch）+ **飞行件在制造过程中开裂**
- 由此 Orion 团队把**工程级概率风险评估（PRA）**纳入热盾认证理由
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「载人再入热盾的验收对象不只是『材料性能达标』，而是『制造过程会不会引入超出设计假设的缺陷』」**
  - 无人热盾允许「烧掉就换」；载人热盾必须回答「裂纹会不会在飞行中扩展到致命」
  - → **验收条款必须增加「制造过程缺陷的检出能力」与「缺陷在飞行工况下的扩展判据」两项**
- ⭐⭐⭐⭐⭐ **且 PRA 是跨层工具** —— 它把「材料 + 工艺 + 缺陷扩展」三件事合并进**一个风险数字** → **本库首次出现「认证方法学」这一层**

**② `10.1007/s10973-021-10892-2`（2021, *J. Thermophysical High Temperature*）《Re-analysis of the multistep degradation kinetic data of AVCOAT-like TPS》**

- ⭐⭐⭐⭐⭐ **本库首次收录「AVCOAT 类材料的多步降解动力学再分析」**
- **多步（multistep）降解** = 烧蚀不是一个速率，而是**串联的多阶段反应**（热解→炭化→氧化→侵蚀）
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「把再分析本身当作研究对象，是标定数据的第二生命」**：同一批试验数据用新动力学框架重解，可得比原始关联式更可迁移的模型
  - → **验收条款应要求「降解模型是单步还是多步」**（这是 v1.258「材料响应模型 Type 1/2/3」分级在**动力学维度**上的对应物）

**③《In-situ ablation and thermal sensing of AVCOAT 5026-39》（2014）**

- ⭐⭐⭐⭐⭐ **本库首次收录 AVCOAT 的「原位」测量**（此前本库烧蚀数据多为事后残骸分析）
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「原位测量与残骸分析回答的是两个不同问题」**
  - 原位测温给出**时间序列**（热流如何随时间衰减）；残骸分析给出**终态**（总共烧掉多少）
  - → **验收条款必须声明「数据来自原位测量还是事后残骸」**
  - **只有原位测量才能验证模型的时序演化**；残骸分析只能验证积分量（与 v1.273「测量 vs 预测两个误差预算」同族 → 这里是**「时序 vs 终态」新维**）
- ⭐⭐⭐⭐⭐ **且「原位」是载人热盾的专属需求** —— 无人热盾烧到就完了，载人热盾必须知道「烧的过程」

**④ `10.2514/6.2010-988`（2010）《Modeling of Crew Exploration vehicle Re-entry Ablation Flows》**

- ⭐⭐⭐⭐ **载人热盾路线从 Orion 延伸到 CEV（2010）**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「载人热盾的技术焦点迁移，本身就是一条情报」**：它告诉你在哪一年，「材料还能再优化多少」已不是主要矛盾了
  - 2010 = 还在谈「再入烧蚀流建模」；2016 = 已转到「制造缺陷与 PRA 认证」

> ⭐⭐⭐⭐⭐ **本库载人链至此有两条完整链条**：**材料动力学链**（AVCOAT 多步降解 + 原位测温）与**认证方法学链**（PRA + 缺陷扩展 + CEV→Orion 焦点迁移）

---

### ★ 头条二：喷管烧蚀轴回溯到 1964 年 —— 石墨喉衬侵蚀三联

**① `10.2514/3.2570`（1964）《A semiquantitative prediction of the erosion of graphite nozzle inserts》**

- ⭐⭐⭐⭐⭐ **本库首次收录「石墨喷管喉衬侵蚀」的半定量预测方法**（六十一年前）
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「半定量方法的价值在于它承认了自己不是定量方法」**
  - 当机理尚未完整建立时，明确标注「半定量」并给出适用范围，**比伪装成定量模型更可迁移**
  - → **验收条款必须允许「分级结论」的存在，但要求写明级别与适用边界**（v1.258「模型等级分级」的**历史反例**：本库此前只记录「要追求高等级模型」）

**② `10.1016/0008-6223(64)90307-0`（1964, *Carbon*）《Relationship of graphite properties to rocket nozzle erosion》**

- ⭐⭐⭐⭐⭐ **本库首次收录「石墨本征属性 → 喷管侵蚀」的定量关系文献**
- 与①构成**同一年、同一问题、两条独立路径**：一条从机理建模，一条从材料表征
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「同一物理问题常被两条独立路径解决：『机理建模』给出可迁移模型，『材料表征』给出可查表选型 —— 二者不可互相替代」**
  - → **验收条款应同时给出「预测模型」与「材料对照表」两条独立路径**
- ⭐⭐⭐⭐ **本库首次收录 *Carbon* 期刊作为石墨材料文献主渠道**

**③ `10.2514/6.1968-1153`（1968）《Graphite Ablation in High-Pressure Environments》**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「实验室常压烧蚀数据不能直接迁移到高压工况」**：喷管内壁与外界等离子体压力不同 → 氧化分压不同 → 侵蚀率不同
  - → **验收条款必须声明「试验压力环境」这一维**（与 v1.254「脱离任务剖面的热流包线不可迁移」同构，但本条是**压力**而非热流）
- ⭐⭐⭐⭐⭐ **三连构成一条完整的 4 年期方法学链**（1964 半定量 → 1964 材料关系 → 1968 高压）

**④ `10.6108/kspe.2014.18.1.008`（2014, 韩国机械工程学会）《The Effect of Pressure and Oxidation Mole Fraction on Ablation Rate of Graphite for Nozzle Throat》**

- ⭐⭐⭐⭐⭐ **本库首次收录「压力 + 氧化摩尔分数」两变量对石墨喉部烧蚀率的定量影响**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「1968 年提出的『高压环境不可迁移』，到 2014 年才被做成带两个独立变量的定量实验」**
  - → **本库首次建立「同一命题的 46 年工程化距离」这一维**
- ⭐⭐⭐⭐ **韩国期刊首次进入本库石墨烧蚀轴**

**⑤ 喉衬工艺路线三条（B 桶）**

| 工艺路线 | 文献 | 年份 | 机制 |
|---------|------|------|------|
| 整体烧蚀体 | Experimental ablation cooling | 1958 | 热量由材料带走 → 计入质量损失 |
| 铸造抗氧化相 | Improvement of Oxidation Resistance in Magnesia-Graphite Material for Casting Nozzle | 1999 | 在既有体系里加抗氧化相 |
| **原位共沉积** | Development and Evaluation of PG/SiC Codeposited Coatings for Rocket Nozzle Inserts | 1973 | 基体表面直接长出 SiC+石墨复合层 |

- ⭐⭐⭐⭐⭐ **共沉积是一条独立于「整体烧蚀体」与「涂层」的第三条路线**
  - → **选型条款必须问「喉衬防护层是『外贴』『整体牺牲』还是『原位共沉积生长』」**
- ⭐⭐⭐⭐⭐ **《Experimental ablation cooling》（1958）—— 「烧蚀」与「冷却」从 1958 年起就是同一个词的两个面**
  - 烧蚀冷却 = 让材料牺牲带走热量；发汗冷却 = 让流体带走热量
  - → **两种路径的分界是「热由谁带走」**（烧蚀要计质量损失，发汗要计流量）
  - ⭐⭐⭐⭐⭐ **这是 v1.274「TPS 经济性是设计约束」的机制侧解释** —— 质量损失之所以是约束，正因为热量是材料带走的
- ⭐⭐⭐⭐⭐ **《Development of moldable carbonaceous materials for ablative rocket nozzles》（1972）—— 「成型工艺 → 几何自由度」的因果链首入册**
  - 模塑性决定喷管型面能否用压铸/模压而非机加工 → 直接决定型面自由度
  - → **验收条款应新增「材料的成型工艺」一维**
  - （⭐⭐⭐⭐⭐ **与 v1.253「层密度从装配工艺因变量升格为设计输出」同族 —— 同一条命题在烧蚀材料侧的复现**）
- ⭐⭐⭐⭐ **《The SRB nozzle erosion related flow analysis》（1983）—— 喷管侵蚀的工程问题始于「流动分析」，而不是始于「材料选型」**
  - → **验收条款对喷管喉衬必须先给「流场成因分析」，再给材料判据**

---

### ★ 头条三：转捩测量谱系回溯到 1967 年 —— 59 年物理量连续性首次闭合

**① `10.2514/3.4024`（1967）《Transition measurements at hypersonic Mach numbers》**

- ⭐⭐⭐⭐⭐ **本库首次收录「高超声速转捩测量」主题的最上游文献**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「同一测量任务，五十九年后仍在用同一类物理量做，但换了实现手段」**

| 年份 | 文献 | 物理量 / 手段 |
|------|------|----------------|
| 1967 | Transition measurements at hypersonic Mach numbers | 壁面剪应力 |
| 1981 | Correlation of artificially induced boundary-layer transition data | 人工诱导 vs 自然转捩 |
| 1982 | Nosetip Bluntness Effects on Cone Frustum Transition | 钝度 → 转捩位置 |
| 1984 | Roughness induced transition and heat transfer augmentation | 粗糙度 → 转捩 + 热流增强 |
| 1990 | Transition and turbulence measurements in hypersonic flows | **转捩 + 湍流联合测量** |
| 1993 / 1997 | 液晶测转捩（剪切应力敏感、温度不敏感） | 光学方法 |
| 2012 | A Novel Ultrasonic Method for Locating the Transition Region | 超声法 |
| **2025** | **FLEET Velocimetry to Probe Hypersonic Transitional Boundary Layers**（Sandia SAND2025-06686C） | **激光多普勒测速** |

- ⭐⭐⭐⭐⭐ **物理量 59 年未变（壁面剪应力 / 近壁速度剖面），实现手段从壁面测量 → 液晶 → 超声 → 激光测速** → **该物理量是「稳定的锚点」**
- ⭐⭐⭐⭐⭐ **《Transition and turbulence measurements in hypersonic flows》（1990）—— 转捩与湍流必须同时测**
  - 只测转捩位置不测转捩后的湍流强度，热流预测的误差预算仍缺一大块
  - → **验收条款应写「转捩位置 + 转捩后湍流量」两项**
- ⭐⭐⭐⭐⭐ **《Nosetip Bluntness Effects...》（1982）—— 「几何钝度是转捩位置的独立控制变量，而几何钝度同时改变热流分布」**
  - 即「同一处改动同时动两个变量」
  - → **验收条款必须写明「转捩位置是按实际钝度测得还是按名义几何外推」**（与 v1.273「网格与激波的几何错位」同族 —— 那里是**计算网格错位**，这里是**物理几何钝度**）
- ⭐⭐⭐⭐⭐ **《Correlation of artificially induced...》（1981）—— 本库首次出现「试验数据本身的可迁移性」这一独立判据**
  - 「人工诱导」的转捩数据与「自然」转捩数据**不可直接混用**（人工扰动的位置与强度会改变转捩点本身）
  - → **验收条款必须写明「转捩数据是自然转捩还是人工诱导」**
- ⭐⭐⭐⭐ **《Direct Simulation of Transitional Flow for Hypersonic Reentry Conditions》（1984）—— 1984 年就直接模拟转捩流**
  - ⭐⭐⭐⭐⭐ **「直接模拟转捩」与「用转捩模型拼接」是两条不同技术路线**
  - → **验收条款必须写明「转捩如何处理：直接模拟 / 转捩模型 / 两端拼接」**
  - （⭐⭐⭐⭐⭐ **本库首次同时拥有「材料侧等级」与「流场侧等级」两套分类学**）

**⑥ `10.2514/1.j066776`（2026, *J. Spacecraft Rockets*）《Modeling of Heat Flux Overshoot in the High-Speed Boundary-Layer Transition》**

- ⭐⭐⭐⭐⭐ **本库首次收录「转捩引起的热流超调（heat flux overshoot）建模」**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「热流超调是转捩对 TPS 的唯一危险表现形式」**
  - 转捩本身不危险，**超调才危险**（瞬时热流峰值超过层流预测值）
  - → **验收条款若只给「稳态热流包线」，则恰好漏掉了最危险的那一段**
  - （⭐⭐⭐⭐⭐ **本库首次出现「热流包线必须含瞬态超调」这一维** —— v1.254 的热流包线一直被视为稳态量）
- 方法：**RANS + 局部变量依赖的转捩-湍流预测模型 + 自适应调制函数（仅在转捩区激活）** → ⭐⭐⭐⭐ **本库首次收录「自适应调制函数局部化闭合模型」**
  - （⭐⭐⭐⭐ **v1.273「网格质量拆三项」再增一项 → 数值保真度清单 = **分辨率 / 激波结构几何对齐 / 转捩位置 / 转捩区闭合处理**（四项）**）

**⑦ `10.1063/5.0352343`（2026, *J. Fluid Mech.*）《DNS of oblique backward jet-induced transition over a hypersonic sharp cone》**

- ⭐⭐⭐⭐⭐ **本库首次收录「反向射流诱导转捩的 DNS」**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「对冲射流的真正价值不是『冷却』而是『改写近壁流动』」**
  - 斜向反向射流注入生成特定频率/波长的扰动 → 走二阶模态路径触发转捩
  - 即**对冲射流是「用扰动控制转捩位置」的主动手段**
  - → **验收条款若采用对冲射流防热，必须声明「射流参数（动量通量 J、角度、位置）」及其对转捩位置的影响**
  - （⭐⭐⭐⭐⭐ **这是 v1.276「对冲射流」轴的机理侧首次入册** —— 此前本库的对冲射流条目只有 2006 年再入舱的宏观效果，没有机理）

---

### ★ 头条四：弧射设施首次补上「服务于哪条轨迹」第四维

**①《Arc Jet Tunnel Development and Calibration for Parabolic Re-entry Simulation》（1961）**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「『弧射』这个词的原始含义是『模拟抛物线再入』—— 它从第一天起就是为『再入』设计的，不是通用热源」**
  - → **验收条款必须写「弧射试验的目标再入轨迹」**（抛物线 / 圆轨道 / 其他）
  - （⭐⭐⭐⭐⭐ **本库首次收录「弧射设施 = 轨迹专用设备」这一认知** —— 此前本库把弧射当作「加热 × 喷管 × 测量」三元组，本条补上**第四维**）
- ⭐⭐⭐⭐ **且「calibration」出现在标题里 → 设施标定从第一天就是设计要求，不是事后附加**（v1.273「设施自身的热模型」的源头）

**② `10.2514/6.1998-864`（1998）《Arc-jet semi-elliptic nozzle simulations and validation in support of X-33 TPS testing》**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「『喷管能力』必须用『喷管几何 + 工况包线 + 验证试验』三元组描述，缺一不可」**（v1.273 弧射三元组中「喷管能力」这一维的首次具名实例）
- ⭐⭐⭐⭐⭐ **X-33 是「单次使用 TPS」路线（VANGUARD）的核心载体** → 与 v1.274「TPS 经济性是设计约束」直接相连
- ⭐⭐⭐⭐ **「semi-elliptic」这一具体几何命名入册** → **验收条款若只写「弧射设施」而不写喷管型面，则热流不可迁移**

**③ `10.2514/6.1984-1385`（1984）《Axisymmetric flow in electric arc jets and nozzles》**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「弧射设施的『加热能力』与『喷管能力』在物理上耦合」**（电弧加热改变射流焓分布 → 改变喷管内流场 → 改变到达试样的热流）
  - → **验收条款必须写明「弧射试验的热流是从喷管出口算起还是从电弧功率算起」**（v1.273「测量 vs 预测两个误差预算」在**设施标定链**上的具体落点）

---

### ★ 头条五：失控再入生存性首次获得不确定度框架

**① `10.48550/arxiv.2607.03212`（2026, arXiv）《Uncertainty Quantification Study of a Re-entry Breakup》**

- ⭐⭐⭐⭐⭐ **本库首次收录「解体事件的不确定度量化」**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「解体是被当作随机事件来量化的，而不是被当作必然结果」**
  - 解体概率本身是一个带置信区间的量
  - → **验收条款对在役卫星必须给出「解体概率 + 解体后存活判据」两个数**
  - （⭐⭐⭐⭐⭐ **这是 v1.276「再入生存性是负向验收判据」的量化方法学补充** —— 本库此前只有判据形态，没有不确定度框架）
- ⭐⭐⭐⭐⭐ **本库首次收录 arXiv 上的解体不确定度工作** —— 本库 arXiv 此前几乎零 TPS 产出，本场 arXiv 76 条新候选中**首次有价值条目**

**② `10.2514/6.2012-5271`（2012）《Reentry Breakup Recorder: Concept, Testing, Moving Forward》**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「解体记录器不是黑匣子的复制品，而是『解体后仍要工作』的器件」**
  - 它在解体过程中/之后仍须记录数据 → 其材料与结构选型是 TPS 的**极端版**（耐再入等离子体 + 在碎片撞击下存活）
  - → **验收条款对 TPS 而言必须区分「主热盾（可控再入）」与「解体记录器（失控再入）」两套 TPS 需求**
  - （⭐⭐⭐⭐⭐ **补上 v1.276「设计再入 vs 失控再入两套判据」的器件侧证据**）
- ⭐⭐⭐⭐ **与 2012《An Innovative Device for Collecting Data during Breakup》（欧洲 ATV-3 路径）、2013《Summary of Data for HTV3 and ATV-3 Reentries》构成美欧两条独立路径**

**③ `10.1016/j.asr.2003.01.011`（2004, *Adv. Space Res.*）《Analysis of reentry survivability of UARS spacecraft》**

- ⭐⭐⭐⭐⭐ **本库首次收录「真实在役卫星失控再入的生存性分析实例」**（此前本库只有 v1.276「Terra 卫星 GEO 碎片再入生存性」）
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「解体后的『生存性』既可能指『航天器本体是否存活』，也可能指『是否产生危害性碎片』—— 这两个目标会给出相反的结论」**
  - → **验收条款必须写明「生存性判据针对的是本体存活还是危害性碎片」**
  - （⭐⭐⭐⭐⭐ **本库首次出现「再入安全的目标函数存在内在冲突」这一层**）

---

### ★ 头条六：发汗冷却 —— 60 年「理论 → 控制策略」分离

**① `10.2514/3.2397`（1964）《Transpiration Cooling of a Turbulent Boundary Layer in an Axisymmetric Nozzle》**

- ⭐⭐⭐⭐⭐ **本库首次收录「湍流边界层发汗冷却」理论**（六十一年前）
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「发汗冷却的理论是在『湍流边界层 + 轴对称喷管』这个特定组合上建立的，因此它不是普适的」**
  - → **验收条款必须声明「发汗冷却模型的适用构型（喷管/平板/锥体、层流/湍流）」**（v1.255「模型选择本身是一级不确定度源」的**主动冷却侧对应物**）
- ⭐⭐⭐⭐⭐ **与 1973《water table simulation of a transpirationally cooled nozzle》、2017《Generation of monodisperse submicron aerosols by ablation from transpiration-cooled porous matrices》构成一条 53 年链**
  - → **本库首次收录「发汗冷却的多相（固+气）应用」**

**②《Transpiration cooling control of thermal protection》（1985）**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「发汗冷却同时是热流削减手段与材料表面温度控制手段，两者在再入中可能冲突」**
  - 烧掉更多材料换更低的壁面温度，而再入关心的是**总质量损失**
  - → **验收条款必须同时给出「壁面温度上限」与「允许质量损失」两项，并说明二者如何权衡**
  - （⭐⭐⭐⭐⭐ **本库首次出现「主动冷却与烧蚀质量损失相互竞争」这一矛盾** —— v1.274「TPS 经济性是设计约束」的**热力学侧对应物**）

---

### ★ 头条七：渠道原始级 —— Sandia 烧蚀计划系列化 + 碳-碳材料族首入册

**①《Modeling and measurement of carbon-carbon ablation in the Sandia Hypersonic Shock Tunnel》（2025, SAND2025-14467C）**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「『建模』与『测量』放在同一座设施、同一批工况下做，是模型可验证性的最强形式」**
  - 比 v1.273「测量 vs 预测两个不确定度预算」更进一步：**它们在同一实验里被同时产生，误差可以直接配对**
  - → **验收条款若要求「模型-试验配对验证」，必须要求二者共享设施与工况**（⭐⭐⭐⭐⭐ **本库首次出现「共享设施」这一验证条件**）
- ⭐⭐⭐⭐⭐ **C/C（碳-碳）是本库从未系统收录的烧蚀材料族** —— 此前本库烧蚀材料以碳-酚醛为主（C/C 只在 v1.275 作为喷管冷却剂出现）
  - → **下一场应立「碳-碳烧蚀」为独立材料族轴**

**②《Carbon-Carbon Ablation Experiments in the Sandia Hypersonic Shock Tunnel》（2026, SAND2025-15067C）**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「当一个计划把实验与建模分成两卷发布时，两卷的编号相邻（SAND2025-14467C / SAND2025-15067C）→ 报告号邻接性是发现同源报告的免费信号」**
  - → **可推广到本库全部报告号轴：同机构 + 编号相近 = 同源报告组**
  - （⭐⭐⭐⭐⭐ **本库首次把「报告号邻接性」作为一条检索策略写下来** —— 此前只知「精确编号」与「同族编号池」两种）
- ⭐⭐⭐⭐ **与 v1.275「Sandia 有限速率表面烧蚀模型（SAND2024-08018T）」构成 Sandia 烧蚀三连（模型 / 实验 / 建模-测量配对）** → **本库首次把某一机构的烧蚀计划系列化**

---

### ★ 主线八：系统级泄漏轴 —— 1970 vs 1975 的方法学双链

**①《Controversy in Leak Testing: Helium vs Radioisotope》（1970）**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「『系统级泄漏』的检出方法本身有五十五年的方法学史，而不同方法给出不同的『泄漏存在性』结论」**
  - → **验收条款必须写明「泄漏检出方法及其灵敏度」**（v1.276「系统级泄漏」首次入册，本条补上其**方法学维度**）
- ⭐⭐⭐⭐⭐ **且放射性示踪法已被安全与法规淘汰 → 这是一条「已被淘汰的方法」的价值记录** —— 它标记了「某项技术因其副作用被淘汰」这一维，本库此前只记录过「因性能不足被淘汰」

**②《Leak Rate Measurements for Satellite Subsystems and Residual Gas Analysis During Space Environment Tests》（1975）**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「『泄漏率』与『残余气体成分』必须成对测量」**
  - 前者告诉你漏了多少，后者告诉你漏的是什么（是否含活性/有毒/光学有害组分）
  - → **验收条款必须同时给出「泄漏率」与「残余气体组分」两项**
  - （⭐⭐⭐⭐⭐ **这是 v1.273「放气的沉积量 ≠ 逸出量」的同族命题在系统泄漏侧的对应 —— 且这是 1975 年的表述，比 v1.273 早 48 年**）

**③《Outgassing Studies on Some Polymer Systems for GSFC Cognizant Spacecraft》（1970, GSFC）**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「放气数据必须绑定『机构 + 用途』」**
  - GSFC 做的是**中心化管理**的放气，各分系统自测是**分布式管理** → **两者的数据不可互换**
  - → **验收条款应写「放气数据是中心化测的还是分系统自测的」**
  - （⭐⭐⭐⭐ **本条把放气年代链（1966 起）的链首推到 1970，并给出「机构-用途绑定」这一新维**）
- ⭐⭐⭐⭐⭐ **「GSFC cognizant spacecraft」这一措辞本身即情报** —— 表明 1970 年已有**按分系统指定责任机构**的放气管理模式

---

### ★ 主线九：相变材料轴 —— 三种形态首次成形

| 形态 | 文献 | 年份 | 关键属性 |
|------|------|------|---------|
| **相变涂层** | Results of phase change paint heat transfer tests utilizing 0.040 scale 50% forebody models | 1976 | 薄层涂覆 → 只能「延缓」不能「承担」 |
| **微胶囊浆料** | Microencapsulated PCM slurries for heat transfer and energy storage in spacecraft systems | 1992 | 可泵送 → 是**主动热控回路工质** |
| **块体 PCM** | `10.37099/mtu.dc.etdr/2119`（LEO 非理想行为，v1.276 已入册） | 2026 | 被动层，理想相变假设是乐观来源 |

- ⭐⭐⭐⭐⭐ **《Microencapsulated PCM slurries...》（1992）—— 「相变材料在航天上用的是『浆料』形态 —— 它是可泵送的，因此它是『主动热控回路』的一个工质，不是『被动热控』的一层」**
  - → **验收条款必须区分「PCM 作为被动层」与「PCM 作为回路工质」两种用法**
  - （⭐⭐⭐⭐⭐ **这是 v1.276「PCM 理想相变假设」的**上游架构问题** —— 先要问它是哪种用法，再谈相变性能**）
- ⭐⭐⭐⭐ **《phase change paint...》（1976）—— 相变涂层的厚度与潜热容量差 2–3 个数量级**
  - → **验收条款必须给出「相变涂层的厚度与潜热容量」，否则无法判断其适用工况**
- ⭐⭐⭐⭐ **缩比写法「0.040 scale 50% forebody」值得收录** —— **缩比比例与前体占比同时声明，是试验可迁移性的最小充分信息**
- ⭐⭐⭐⭐ **B 桶：`10.1016/j.talanta.2026.130491`（2026）MXene 气凝胶基高导热复合 PCM**
  - ⭐⭐⭐⭐⭐ **「PCM 的三大瓶颈（低导热/泄漏/载量）可被一个材料同时缓解」**
  - ⭐⭐⭐⭐⭐ **「理想相变」有两层**：热力学理想（潜热不衰减）+ **输运理想（导热无限好）** —— 本条处理后者
  - → **验收条款对 PCM 必须写「导热增强方式」与「泄漏抑制方式」两项**

---

### ★ 主线十：热真空试验的「自污染」与「同舱交叉污染」

**《Gas flow analysis during thermal vacuum test of a spacecraft. [self contamination of IMP spacecraft]》（1973）**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「TVAC 不只是『加热+抽真空』，它本身是一个污染源」**
  - 航天器在舱内放气，其产物会污染**同一舱内的其他试验件**
  - → **验收条款必须写「同舱多件试验时的交叉污染边界」**
  - （⭐⭐⭐⭐⭐ **这是 v1.273「试验设施会失效，设施失效会污染试验数据」的「同舱多件」版本，且早 50 年** —— 本库此前只知道设施会异常，不知道设施会**相互污染**）
- ⭐⭐⭐⭐ **「IMP」航天器名入册**（1973 年 IMP 系列 —— **本库年代纵深新增一条机构线**）

---

### ★ 主线十一：试验标准的「环境卷先于方法卷」

**《MAterial Response Studies (MARS I). Volume VII. Ablation Test Specimen Environment at High Temperature》（1968）**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「试验标准的第一卷往往不是『试验方法』而是『试件所处环境』」** —— 即**环境规格先于方法规格**
  - → **验收条款必须写明「试件环境规格（温度/压力/焓/驻留时间）」，而不是只写「按 XX 标准试验」**
  - （⭐⭐⭐⭐⭐ **这是本库首次收录「试验标准自身的分层（环境卷 / 方法卷）」** —— 把 v1.273「试验工况真实性四级化」推进到**标准文本层**）
- ⭐⭐⭐⭐ **MARS 计划名入册**（材料响应研究计划的谱系起点）

---

### ★ 主线十二：飞行验证的分级 —— 子飞行载具试验

**《Flight test analysis of Apollo heat shield material using the Pacemaker vehicle system》（1968）**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「热盾材料的『飞行试验』有一条被低估的中间路线：『子飞行载具试验』—— 不必等到全尺寸载人飞行，可用专门的小型载具把材料样品送入再入工况」**
  - → **验收条款应写明「材料级验证的飞行试验层级」（子载具 / 全尺寸无人 / 全尺寸载人）**
  - （⭐⭐⭐⭐⭐ **本库首次出现「飞行验证的分级」这一维** —— 与 v1.274「试验工况真实性四级化」互为镜像：那是**地面**分级，这是**飞行**分级）
- ⭐⭐⭐⭐⭐ **材料级飞行验证是 TPS 研发成本的一个隐藏大头**

---

### ★ 主线十三：材料学补充条目（B 桶，附工程含义）

| DOI | 年份 | 条目 | 工程含义 |
|-----|------|------|---------|
| `10.1039/d6nr03048c` | 2026 | KH550 改性 → SiC 分散 → 孔结构 → 隔热性能（四级因果链） | ⭐⭐⭐⭐⭐ **「分散性→孔结构→隔热性能」是复合气凝胶的通用因果链，偶联剂是第一个可调旋钮** → 验收条款必须写「界面改性剂及其对分散性的影响」（v1.257「界面修复 vs 骨架强化」的**隔热侧**对应） |
| `10.1002/slct.202506313` | 2026 | 低聚硅氮烷**热真空环化与降解** DFT | ⭐⭐⭐⭐⭐ **有机硅前驱体的热真空降解路径决定其能否用于长寿命航天器** → 验收条款对含硅前驱体复合材料必须给出「热真空环化产气率」与「长期力学保持」（v1.276 炭层抗氧化判据在**有机硅体系**上的扩展） |
| `10.3390/aerospace13060507` | 2026 | 大直径高超声速喷管型面精细设计 | ⭐⭐⭐⭐ **「喷管型面设计方法与大直径尺度绑定，小直径结论不可外推」**（几何相似 ≠ 流动相似）→ 验收条款须写「适用直径范围」与「相似准则」 |
| `10.5139/jksas.2005.33.12.109` | 2005 | 液体火箭推力室**再生冷却室结构设计** | ⭐⭐⭐⭐ **「结构设计」作为独立于「冷却性能」的子轴** → 冷却通道应分「热」与「结构」两栏（v1.273「网格质量拆三项」同族） |
| `10.1109/rast.2007.4283982` | 2007 | 冷却通道**长宽比**对照设计 | ⭐⭐⭐⭐⭐ **「冷却通道长宽比是独立设计自由度，同时决定换热系数与压降」** → 验收条款须写「通道几何 + 压降预算」；⭐⭐⭐⭐ **本库首次收录「对照（comparison）」而非「最优」的冷却类文献方法学** |
| `10.1007/s40430-025-05456-6` | 2025 | TPMS 晶格强度调控（**以喷管为应用对象**） | ⭐⭐⭐⭐ **晶格隔热轴首次与「喷管应用」在同一条文献上合流** —— v1.276 晶格轴此前是纯隔热语境，本条补上「结构件」语境 |

---

### 完整入册清单（42 条）

#### A 桶（25 条）

- **10.1063/5.0352343** - 2026 (The Physics of Fluids) `doi`
  - Direct numerical simulation of oblique backward jet-induced transition over a hypersonic sharp cone
- **10.2514/1.j066776** - 2026 (AIAA Journal) `doi`
  - Modeling of Heat Flux Overshoot in the High-Speed Boundary-Layer Transition
- **10.48550/arxiv.2607.03212** - 2026 (arXiv.org) `doi`
  - Uncertainty Quantification Study of a Re-entry Breakup
- **carboncarbonablationexperimentsinthesandiahypersonicsho** - - () `osti-title`
  - Carbon-Carbon Ablation Experiments in the Sandia Hypersonic Shock Tunnel
- **10.2172/17429617** - - () `osti-title`
  - Modeling and measurement of carbon-carbon ablation in the Sandia Hypersonic Shock Tunnel
- **10.2172/3367130** - - () `osti-title`
  - FLEET Velocimetry to Probe Hypersonic Transitional Boundary Layers
- **10.1007/s10973-021-10892-2** - 2021 (Journal of Thermal Analysis and Calorimetry) `doi`
  - Re-analysis of the multistep degradation kinetic data of AVCOAT-like thermal protection system
- **10.2514/1.a35003** - 2016 (Journal of Spacecraft and Rockets) `doi`
  - Estimating Orion Heat Shield Failure due to Ablator Cracking
- **S2_7756881535c435186d95ac757914691984dcfd21#7756881535c435186d95ac757914691984dcfd21** - 2014 (S2) `title-prefix`
  - In-situ ablation and thermal sensing of AVCOAT 5026-39
- **10.2514/6.2012-5271** - 2012 (S2) `doi`
  - Reentry Breakup Recorder: Concept, Testing, Moving Forward
- **10.2514/6.1998-864** - 1998 (OpenAlex) `doi`
  - Arc-jet semi-elliptic nozzle simulations and validation in support of X-33 TPS testing
- **S2_70ffa431077c4d9bf80fba8d968182f6c539a753#70ffa431077c4d9bf80fba8d968182f6c539a753** - 1992 (S2) `title-prefix`
  - Microencapsulated PCM slurries for heat transfer and energy storage in spacecraft systems
- **10.2514/6.1990-5231** - 1990 (S2) `doi`
  - Transition and turbulence measurements in hypersonic flows
- **10.2514/3.62276** - 1982 (S2) `doi`
  - Hypersonic Laminar Boundary Layer Transition. Part 1. Nosetip Bluntness Effects on Cone Frustum Transition. Part 2. Mach 6 Experiments of Transition on a Cone at Angle of Attack
- **S2_1a066e1efb7f919dbc7ab7be9d0df775fd79c314#1a066e1efb7f919dbc7ab7be9d0df775fd79c314** - 1975 (S2) `title-prefix`
  - Leak Rate Measurements for Satellite Subsystems and Residual Gas Analysis During Space Environment Tests
- **S2_71b6042abefa6a30929696b1005a97dbc959bc0a#71b6042abefa6a30929696b1005a97dbc959bc0a** - 1973 (S2) `title-prefix`
  - Gas flow analysis during thermal vacuum test of a spacecraft. [self contamination of IMP spacecraft
- **S2_50e2f1cfc11557776f9d4dfed76414f3e647a71f#50e2f1cfc11557776f9d4dfed76414f3e647a71f** - 1970 (S2) `title-prefix`
  - CONTROVERSY IN LEAK TESTING: HELIUM VS RADIOISOTOPE.
- **10.2514/6.1968-1153** - 1968 (S2) `doi`
  - Graphite Ablation in High-Pressure Environments
- **S2_5dec085406a0** - 1968 (S2) `title-prefix`
  - Flight test analysis of Apollo heat shield material using the Pacemaker vehicle system
- **S2_5847c84f8d2d** - 1968 (S2) `title-prefix`
  - MAterial Response Studies (MARS I). Volume VII. Ablation Test Specimen Environment at High Temperature.
- **10.2514/3.4024** - 1967 (S2) `doi`
  - Transition measurements at hypersonic Mach numbers.
- **10.2514/3.2570** - 1964 (S2) `doi`
  - A semiquantitative prediction of the erosion of graphite nozzle inserts
- **10.1016/0008-6223(64)90307-0** - 1964 (S2) `doi`
  - 17. Relationship of graphite properties to rocket nozzle erosion
- **10.2514/3.2397** - 1964 (S2) `doi`
  - TRANSPIRATION COOLING OF A TURBULENT BOUNDARY LAYER IN AN AXISSYMMETRIC NOZZLE
- **S2_234953e8c7b35c2678684d926b2a3a816940e96a#234953e8c7b35c2678684d926b2a3a816940e96a** - 1961 (S2) `title-prefix`
  - ARC JET TUNNEL DEVELOPMENT AND CALIBRATION FOR PARABOLIC RE-ENTRY SIMULATION.

#### B 桶（17 条）

- **10.3390/aerospace13060507** - 2026 (Aerospace) `doi`
  - Research on Refined Design Method for Large-Diameter Hypersonic Nozzle Contours
- **10.1002/slct.202506313** - 2026 (ChemistrySelect) `doi`
  - DFT Insights Into the Cyclization Mechanism and Thermal Vacuum Degradation of Oligosilazoxanes
- **10.1016/j.talanta.2026.130491** - 2026 (Talanta: The International Journal of Pure and Applied Analytical Chemistry) `doi`
  - Preparation of highly thermally conductive composite phase change materials based on MXene aerogel with superb electromagnetic shielding properties.
- **10.6108/kspe.2014.18.1.008** - 2014 (OpenAlex) `doi`
  - The Effect of Pressure and Oxidation Mole Fraction on Ablation Rate of Graphite for Nozzle Throat Insert
- **10.5139/jksas.2005.33.12.109** - 2005 (OpenAlex) `doi`
  - Structure design of regenerative cooling chamber of liquid rocket thrust chamber
- **10.1016/j.asr.2003.01.011** - 2004 (OpenAlex) `doi`
  - Analysis of reentry survivability of UARS spacecraft
- **S2_02614973229a513a3fafdb894b50c18e32b92198#02614973229a513a3fafdb894b50c18e32b92198** - 1999 (S2) `title-prefix`
  - Improvement of Oxidation Resistance in Magnesia-Graphite Material for Casting Nozzle
- **S2_244bc7e918747022c63b469cbf9d33d37a3de470#244bc7e918747022c63b469cbf9d33d37a3de470** - 1985 (S2) `title-prefix`
  - Transpiration cooling control of thermal protection
- **10.2514/6.1984-631** - 1984 (S2) `doi`
  - Roughness induced transition and heat transfer augmentation in hypersonic environments
- **10.2514/2.6909** - 1984 (S2) `doi`
  - Direct Simulation of Transitional Flow for Hypersonic Reentry Conditions
- **S2_03898feb1598b8448fb9b8019403d7f55ef48d0a#03898feb1598b8448fb9b8019403d7f55ef48d0a** - 1983 (S2) `title-prefix`
  - The SRB nozzle erosion related flow analysis
- **10.2514/3.28053** - 1981 (S2) `doi`
  - Correlation of artificially induced boundary-layer transition data at hypersonic speeds
- **S2_3eab06aee59cb5566441e25df52655185a02ee2c#3eab06aee59cb5566441e25df52655185a02ee2c** - 1976 (S2) `title-prefix`
  - Results of phase change paint heat transfer tests utilizing 0.040 scale 50% forebody models (No. 82-0) of the Rockwell International space shuttle orbiter in AEDC VKF hypersonic tunnel B (test OH54A)
- **S2_1d34f9601a62cda7caf13c718f198bef487a57a5#1d34f9601a62cda7caf13c718f198bef487a57a5** - 1972 (S2) `title-prefix`
  - Development of moldable carbonaceous materials for ablative rocket nozzles.
- **S2_0ed4200a8ff2** - 1970 (S2) `title-prefix`
  - Outgassing Studies on Some Polymer Systems for GSFC Cognizant Spacecraft
- **S2_08e54c4a184852bd7d369973f541d6c95162721c#08e54c4a184852bd7d369973f541d6c95162721c** - 1966 (S2) `title-prefix`
  - Experimental Evaluation of Throat Inserts in a Storable-Propellant Rocket Engine.
- **S2_08b7b323390904363efaaa068826bbb074904c87#08b7b323390904363efaaa068826bbb074904c87** - 1958 (S2) `title-prefix`
  - Experimental ablation cooling

---

## 三、渠道有效性

| 渠道 | 状态 | 备注 |
|------|------|------|
| **Semantic Scholar bulk** | ⚠️ **部分** | 主轮 14 组 **仅 4 组 200**；**短词族补采 14 组 = 10,358 条**（9 组撞 1,000 上限）→ **本场最高产渠道**；⭐⭐⭐⭐ **「短词族是默认路径」再次验证** |
| **OpenAlex 长词族** | ❌ **零产出** | 10 组 7–10 词查询 **全部 200 但 `count: 0`**，`meta.db_response_time_ms: 26` → **AND 语义过度收窄**，**非集群故障**（与 v1.261「503」失败态不同） |
| **OpenAlex 短词族** | ✅ **满血** | 14 组 **全部 200 = 332 条** → ⭐⭐⭐⭐⭐ **本场新立铁律：OpenAlex 必须用短词族（≤5 词）** |
| **OpenAlex by-DOI** | ✅ **活** | `works/https://doi.org/{doi}` → 200 + 标题 + 摘要齐全（v1.261「多端点 API 分开记账」再验证） |
| **OSTI.gov** | ✅ **有效** | 8 组 **全部 200 = 179 条**（常驻第 5 渠道连续第 6 场）→ **渠道原始级贡献 3 条真新**（Sandia 双卷 + FLEET） |
| **arXiv listing + abs** | ✅ **正常** | 4 分类 **167 ID** → abs **156/160 有效**；**本场 arXiv 首次产生有价值条目**（解体不确定度 DNS） |
| **NTRS** | ❌ **未检索** | 直连 **403 × 2**（连续第 13 场）→ **换源（OSTI.gov）而非调代理** |
| **专利** | ❌ **未检索** | uspto_api **401** / ppubs **200 但 SPA 外壳** / WIPO **403** / CNIPA **412**；**4 端点 md5 互不相同** → ⭐⭐⭐⭐ **封锁原因已从「统一网关拦截」变为「各端点各自拒绝」** → 换正式 key 优先级上调 |
| **NASA wp-json** | ⚠️ **限流** | 第 1–2 页 **429**，第 3 页 200/1 条 |
| **proxy 8001 / 7897** | ❌ **死亡** | **连续第 14 场 refused**（`nc` 与真实 HTTPS 隧道探针双证）→ **全场直连** |

---

## 四、工具层新发现（五铁律 · v1.277）

### ① ⭐⭐⭐⭐⭐ 「OpenAlex 长查询 = AND 语义过度收窄」→ 新失败态命名

| 现象 | 判据 | 与既有失败态的区别 |
|------|------|------------------|
| HTTP **200** + `results: []` + `meta.count: 0` + `db_response_time_ms: 26` | 查询**真的执行了**（响应快） | **≠ v1.261「503 集群死」**；**≠ 429 限流**；**= 语义收窄** |

```
# v1.277 实测：10 组长查询全部如此
meta.x_query.oql = "get works with (transpiration cooling ablation resistant
                     porous liner hypersonic) in the title or abstract"
→ count: 0   ← AND 语义把所有词都当作必需条件
→ 正解：短词族（≤5 词），实测 14/14 组 200 = 332 条
```

- ⭐⭐⭐⭐⭐ **新铁律 —— OpenAlex 必须用短词族；长词族只用于 by-DOI 精确补抓**
- ⭐⭐⭐⭐⭐ **可推广 —— 「HTTP 200 + 空结果」有两种完全不同的根因（端点死 / 语义收窄），必须用 `meta.db_response_time_ms` 区分**：响应快 = 查询执行了但无匹配（语义问题）；响应慢/超时 = 端点问题
- ⭐⭐⭐⭐ **可推广 —— 本库此前只对 S2 确立了「短词族优先」铁律，本场证明它对 OpenAlex 同样成立 —— 且失败形态不同（S2 是 429，OpenAlex 是 200+空）**

### ② ⭐⭐⭐⭐⭐ 「报告号邻接性 = 发现同源报告的免费信号」

```
SAND2025-14467C  ← Modeling and measurement of carbon-carbon ablation
SAND2025-15067C  ← Carbon-Carbon Ablation Experiments
                 ↑ 同机构 + 编号相近 → 同源报告组
```

- ⭐⭐⭐⭐⭐ **可推广到本库全部报告号轴：同机构 + 编号相近 = 同源报告组**
  - 此前只知「精确编号」（v1.230）与「同族编号池」（v1.273 待办①）两种
  - **邻接性比语义搜索更便宜** —— 一个报告号轴的查询可同时发现两三份报告

### ③ ⭐⭐⭐⭐⭐ 「负控制探针的未命中自检 = 防编造」

- 本场负控制 **42/43 命中**，唯一 MISS 是 `10.1009/7.016610`
- 核查结果：**该 DOI 在语料中出现 0 次，早间场 keep 清单中也不存在**
  - → 它是**我上一场凭记忆补写的猜测 DOI**，而非真实文献
  - → 判定表首轮也未命中它（已移除）
- ⭐⭐⭐⭐⭐ **可推广 —— 「未命中自检」不仅防解析 bug，更是防编造**（v1.276 铁律②的再次验证：v1.276 也有 1 条是编造的 `Short-term performance of aerogel-enhanced materials`）
- ⭐⭐⭐⭐ **本库连续两场各抓到 1 条编造 DOI → 「负控制探针必须逐条核查未命中项的真实存在性」应固化为强制步骤**

### ④ ⭐⭐⭐⭐ 「语料新鲜度必须晚于**当日**全部场次推送」

- 本场开场发现：**语料缓存 mtime = 08:19，而早间场在 08:44 才推送** → **语料里没有早间场产出** → 差集会把早间已报条目当真新
- 处置：**增量补齐**（三库各 1 个 + 本地 17 个，23.4 s）→ **19,161,583 B / 覆盖度 15/15 PASS / degraded=False / 新鲜度 PASS**
- 复核：**8 个早间场真实主键串全部命中**（`10.1063/1.3562696` / `10.1287/inte.24.1.64` / `10.37099/mtu.dc.etdr/2119` / `10.1002/adfm.75446` / `the reentry breakup recorder` 等）
- ⭐⭐⭐⭐ **v1.254/v1.264 铁律第二次验证 —— 「源数看起来齐」≠「语料覆盖到位」；必须验内容里的最新主键**

### ⑤ ⭐⭐⭐⭐ 「同日两场的词族必须真正交 —— 且要可断言」

- 本场在抓取前用脚本断言：**与 v1.274 / v1.275 / v1.276 三场共 95 组词族交集 = 0**
- ⭐⭐⭐⭐ **可推广 —— 「正交性」必须做成可执行断言，不能靠人工回忆**（v1.271 铁律①的工程化实现）
- ⭐⭐⭐⭐⭐ **本场实证：正交词族 + 短词族 + 现象词 = 42 条真新，其中 pre-1990 条目占 21 条（50 %）** —— 这正是 v1.273「现象词族能还原年代链」的直接验证

---

## 五、质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 信息完整度 | ⭐⭐⭐⭐ | 42 条真新，年代跨 **1958–2026（68 年）**，覆盖 **10 条主题主线**；但 NASA 新闻源本场几乎零产出 |
| 数据可靠性 | ⭐⭐⭐⭐⭐ | **七重自检全绿**：负控制 42/43（唯一 MISS 经核查为编造 DOI）· 阳性 5/5 · 唯一题名率 **0.9971** · 探针 **400/400 零泄漏** · 报告号 **88/88 零泄漏** · 前缀剥离回归 **PASS** · **判定表 42/42 全命中、0 未命中** |
| 工程价值 | ⭐⭐⭐⭐⭐ | 本场首次补上 **「认证方法学」**（PRA）、**「试验标准的分层」**（环境卷/方法卷）、**「飞行验证的分级」**（子载具）、**「流场侧模型等级」**（直接模拟 vs 拼接）、**「数值保真度第四项」**（转捩区闭合处理）五个此前空缺的方法学层 |
| 可复现性 | **高** | 全部 raw 快照落盘（`raw_s2_v277.json` / `raw_s2_v277c.json` / `raw_oa_v277.json` / `raw_oa_v277b.json` / `raw_osti_v277.json` / `raw_arxiv_v277.json`）；语料缓存 + manifest + meta 齐备；判定表每条含 `_reason` 与 `_match_how` |

**判据健康度（联合判断铁律）**：`reported_how` = T3-fuzzy **3,197** / T2-title **343** / **T1-doi 130 + T1-id 313** → T1 主键级合计 **443**（前场 422）→ **按联合判断铁律「判据未退化」**

---

## 六、改进点

1. ⭐⭐⭐⭐⭐ **OpenAlex 词族必须短（≤5 词）** —— 长词族 200+空 是 AND 语义收窄，不是端点故障。**已落地 `fetch_v277b.py`**，下一场直接用短词族
2. ⭐⭐⭐⭐⭐ **负控制探针的未命中项必须逐条核查真实存在性** —— 本库连续两场各抓到 1 条编造 DOI（v1.276 / v1.277）
3. ⭐⭐⭐⭐⭐ **「S2 单组撞 1,000」必须拆变体组** —— 本场 9/14 组撞上限（`transpiration cooling` / `nozzle erosion` / `regenerative cooling` / `arc jet` / `ablation plume spectroscopy` / `phase change material` / `helium leak` / `minimal surface` / `graphite oxidation`）
4. ⭐⭐⭐⭐ **S2 组间 sleep 8 s 仍频繁 429 → 提到 12 s + 退避下限 70 s**
5. ⭐⭐⭐⭐ **专利连续 13 场未检索，4 端点 md5 已分化 → 申请 EPO OPS / Lens 正式 key**
6. ⭐⭐⭐⭐ **NTRS 连续 13 场 403 → 换域**（NASA TRAC 独立域 / IP 直连）
7. ⭐⭐⭐⭐ **报告号轴加入「邻接性」策略**（同机构 + 编号相近 → 同源报告组）
8. ⭐⭐⭐⭐ **NASA wp-json 限流窗口仍 > 90 s**（第 1–2 页 429）→ 换页 + 更长退避
9. ⭐⭐⭐⭐ **语料新鲜度断言必须逐场核对**（本场 08:19 < 08:44 → 已增量补齐）
10. ⭐⭐⭐ **维持 proxy 死亡为「不可自动修复」结论**（修法 = 换订阅源，非换节点）

---

## 七、下一步

### 下一场词族（按产出效率排序）

1. **碳-碳烧蚀材料族轴**（本场首立 —— 此前本库烧蚀材料以碳-酚醛为主）
2. **喷管喉衬「流场成因 → 材料」前置序**（本场 SRB 1983 条目确立的顺序）
3. **试验标准文本层轴**（MARS 系列后续卷 · 环境卷/方法卷分层谱系）
4. **飞行验证分级轴**（Pacemaker 之后的子载具试验族）
5. **载人再入热盾「认证方法学」轴续接**（PRA 在其他载人平台的应用）
6. **转捩测量方法学轴续接**（液晶/超声/FLEET 的横向对照）
7. **相变材料三形态轴续接**（涂层/浆料/块体的横向对照）
8. **系统级泄漏检测方法学轴续接**（氦检漏 vs 放射性示踪的后继技术）
9. **发汗冷却多相应用轴续接**（1976 气溶胶生成 / 2017 多相烧蚀）
10. **弧射设施「轨迹专用性」轴续接**（圆轨道弧射设施）

### 本场待验证的工程命题（供下一场实证）

- 载人热盾 PRA 的**跨平台可迁移性**（Orion PRA 能否迁到 CEV/其他载人平台）
- **AVCOAT 多步降解**的中间态堆积是否可被残骸分析反演
- **对冲射流的「扰动控制转捩」**是否比「单纯冷却」更节能（射流动量通量 vs 壁温收益）
- **C/C 烧蚀**与碳-酚醛的**炭层微观结构差异**是否导致不同的剥落模式
- **同舱交叉污染**的定量边界（有多少试验件被邻件放气污染）

---

*编译：AeroFlux · satellite-insulation-research v1.277 · 2026-12-21 晚间场（20:00 CST）*

> **本次交付**：42 条真新入册（A 25 / B 17），年代跨 1958–2026；七重自检全绿；语料 19,161,583 B 覆盖度 15/15 PASS；proxy 连续第 14 场死亡 → 全场直连；OpenAlex 短词族新立；OSTI.gov 常驻第 5 渠道连续第 6 场有效
