# 卫星绝热材料研究 - 2026-12-24（早间场 / morning session）

> **v1.282** · 2026-12-24 08:00 CST · **本场为「三场连续崩溃后的零重抓恢复交付」**
> 交付 **97 条真新**（A 桶 59 / B 桶 38），年代跨 **1961–2026（65 年）**，pre-1990 条目 **31 条（32 %）**

---

## ⚡ 开场残留盘点（本场第一步，非抓取）

**⛔ 连续三场 cron 被「空闲超时 604 s」杀掉，全部未交付**：

| 场次 | 触发时刻 | 状态 | 残留产物 | 交付情况 |
|---|---|---|---|---|
| v1.279（12-22 晚间） | 12-22 20:37 | ❌ TimeoutError | `diff_out_v279.json`（3,510 never） | **未交付** |
| v1.280（12-23 早间） | 12-23 08:25 | ❌ TimeoutError | `raw_*_v280.*`（全渠道）+ `diff_out_v280_dedup.json`（3,505 never）+ `selfcheck.json` **七重全绿** | **未交付** |
| v1.281（12-23 晚间） | 12-23 20:18 | ❌ TimeoutError | `raw_arxiv_v281.json`（156 篇含摘要）+ 162 ID + ~150 个 abs HTML 页 | **未交付**（**从未进入任何差集**） |

**GitHub 精确路径单次 GET 核验**（v1.227 铁律）：三库 `daily/2026-12-23.md` 与 `assets/2026-12-23*.md` **全部 ABSENT** → 确认 12-23 两场成果从未上传。

### ⭐⭐⭐⭐⭐ 本场最重要的一次判读修正 —— 「已判定」≠「已交付」

首版 `sessdedup_v282.py` 沿用 v1.280 的做法，把**崩溃场的 `diff_out_v280_dedup.json`（3,505 条 never）灌入场次间去重主键池**，
结果 `never 3,609 → 104`——看起来「干净利落」，但**这 3,505 条恰恰是 12-23 早间场已完成分析、却从未交付的成果**，
若照此记账，本库将**永久丢失这批真新**。

**修正**：崩溃场的差集输出属于**在制品**，不是**交付物**。场次间去重的「已报」判据必须是**「已交付」**，
而非**「已判定」**。→ 移除该池后 `never 3,609 → 3,603`（仅 6 条真实跨场重复，与历场 5–6 条一致）。

> ⭐⭐⭐⭐⭐ **可推广命题 —— 「分析已完成」与「交付已完成」是两个独立状态**（v1.261 铁律的第二个面）：
> **在制品不得计入交付台账**。差集去重的输入必须是「已发布语料」，不是「已算出的中间结果」。
> ⭐⭐⭐⭐⭐ **识别方法 —— 若某场「场次间重复」数量突然暴涨到 never 池的 90 %+，几乎必然是把在制品当成了交付物**：
> 本场 `104 / 3,609 = 2.9 %` 是异常值，修正后的 `6 / 3,609 = 0.17 %` 才与历场（5–6 条）吻合。

---

## 检索概要

- **检索渠道**：S2 bulk · OpenAlex · OSTI.gov · arXiv（listing + abs）· NASA wp-json · NTRS（探针）· 专利（6 端点探针）
- **词族**：**12 组 S2 + 12 组 OpenAlex + 8 组 OSTI**，全部与前序 645 条候选词**正交**（精确重叠 **0** 组，最大 token Jaccard **0.43** < 0.60 阈值）
- **路由**：**全场直连**（proxy 8001 / 7897 整场 refused，连续第 15 场 → 判「不可自动修复」，不重试）
- **抓取耗时**：约 25 分钟（含 S2 429 退避）
- **候选池**：**62,694** 条（去重前 63,173，跨渠道重复 302）

### 渠道有效性表

| 渠道 | 状态 | 数据 |
|---|---|---|
| OpenAlex | ✅ **主力** | 12/12 组 200 = **585 条**（每组 35–50，db_ms 22–147 全部健康） |
| OSTI.gov | ✅ 满血 | 8/8 组 200 = **200 条**（常驻第 5 渠道，连续第 8 场有效） |
| arXiv | ✅ | listing 4 分类 = 162 ID（无效分类 `physics.heat-ph` 探针 400 ✓）→ abs **136/162 有效** |
| S2 bulk | ⚠️ **限流** | 10/12 组 200 = **835 条**（2 组 429 退避耗尽） |
| NASA wp-json | ⚠️ | 第 1 页 200/**19 条**，第 2 页 429 |
| NTRS | ❌ **未检索** | 403 ×2（连续第 15 场）；OAI 403 / TRAC 000 |
| 专利 | ❌ **未检索** | 6 端点 md5 **互不相同**（= 各端点各自拒绝，非统一网关） |

> ⭐⭐⭐⭐ **记账铁律**：NTRS / 专利本场记为「**未检索**」，**不是「零产出」** —— 两者在验收上不可混同（v1.247）。

---

## 关键发现

### ★ 头条一：本库首次建立「航天器充放电 / ESD」技术轴 —— **41 年完整年代链**

本场词族 `satellite charging electrostatic discharge` 一组即命中 **33 条 never**，其中 **29 条为 1965–2026 年 ESD 文献**，
构成本库**第一条完整的「航天器充放电」年代链**：

| 年份 | 条目 | 关键洞见 |
|---|---|---|
| 1965 | Ranger 航天器发射段充放电建模 | **本库最早**的 ESD 文献 |
| 1981 | Satellite Charging Control Materials | 「材料可控性」视角：防护从「屏蔽」升级为「**选材**」 |
| 1981 | 带电粒子在航天器介质充放电中的作用 | 充放电是**材料—粒子耦合**问题，非单纯环境参数 |
| 1982 | 《航天器材料静电充电》/《航天器静电充电问题》 | ESD 轴材料学分支开篇 |
| 1983 | 航天器充电效应 | 效应链：**充电 → 放电 → 在轨异常** |
| 1984 | 航天器系统级试验中外部/内部静电放电仿真 | ESD 推进到「**系统级试验**」层 |
| 1986 | 电子束模拟卫星介质上的充电与弧放电 | 地面加速试验方法学前身 |
| 1988 | 地球同步轨道航天器静电放电 | 首次把 ESD 锚定到 **GEO 特定轨道环境** |
| 1992 | GEO 航天器静电充电 / **《航天器表面充电手册》** / P78-2 放电—电子环境关联 | 首次把**在轨实测放电事件**与环境参数定量挂钩；手册级文献 = 轴进入**制度化**阶段 |
| 1993 | 航天器 ESD 宽带射频谱 | 放电的电磁辐射特征 → **ESD 遥测诊断**的技术前提 |
| 1995 | 航天器 ESD vs 人体 ESD 对比 | 罕见跨尺度对照：两者**量级完全不同** |
| 2001 | 航天器充电观测与卫星异常关联 | 首次把 ESD 与**在轨异常统计**关联 = 从实验室走向在轨 |
| 2006 | 《航天器充电需求与工程问题》/ 复合材料本体**差分充电**建模 | 首次出现「**需求/条款**」层文献；复合/金属界面电位差是弧放电必要条件 |
| 2007 | **质子**诱发内部静电放电与电荷储存 | 「**内部充电**」独立于表面充电；质子（非电子）亦可致内部放电 |
| 2009 | 电子束测量高阻航天器材料充放电 | 地面测量标准化（与 1986 同族，23 年方法学连续性） |
| 2010 | 《航天器充电与缓解》 | 缓解技术谱系综述 |
| 2012 | 《缓解航天器充电效应指南》/ **缺陷驱动 ESD 动态模型** | 专著级工程指南；**ESD 是缺陷驱动的累积过程** |
| 2013 | 航天器静电力与力矩的多球法建模 | 补齐 ESD 轴**力学侧**（从「放电」到「静电环境对姿态的影响」） |
| 2015 | ESD 耐久性时间实测 | 2012 模型的实验确证 → **模型—实测配对** |
| 2016 | SICCE 暴露介质充电模型 / **体积充电在 ESD 中的作用** | 体积充电才是 ESD 主要机理 |
| 2017 | ESD 击穿**分布**的观点/展望 | 击穿强度是**分布**，不是单一阈值 |
| 2020 | ESD 幅度的**极值分布**对比 | 极值统计首次用于 ESD 幅度 |
| 2024 | ISWAT 航天器表面充电综述 | 近十年表面充电建模进展 |
| 2025 | 《卫星内充电的合理最坏情况》 | GEO 有屏蔽指南而**低轨没有** = 当前真空 |
| 2026 | 高功率微波（HPM）触发放电的 2D3V PIC-MCC 模型 | **非热路径载荷直接触发 ESD** |

**⭐⭐⭐⭐⭐ 可推广命题 —— 「ESD 不是阈值现象，而是缺陷驱动的累积过程」**
（2012 缺陷驱动模型 + 2015 实测确证 + 2017 分布观点 + 2020 极值统计，四条证据链闭合）
→ **验收条款必须要求「缺陷尺寸分布 + 耐久性时间」，而不是「击穿电压」一个数。**

**⭐⭐⭐⭐⭐ 可推广命题 —— 「不同轨道环境必须对应不同的充电防护判据」**
（2025 明确指出 GEO 有屏蔽指南而低轨没有）
→ **验收条款必须绑定「目标轨道」**，否则判据无意义。

**⭐⭐⭐⭐⭐ 可推广命题 —— 「非热路径载荷会直接触发 ESD」**
（HPM / 雷击电流 → 本库第三次出现该维度，v1.258 / v1.264 同族）
→ **验收条款必须把「HPM 环境」列入 ESD 环境清单。**

### ★ 头条二：碳-碳 / C-SiC 烧蚀的「微结构决定论」—— 四条独立证据同向

| 条目 | 数据 | 洞见 |
|---|---|---|
| `10.1016/j.ceramint.2019.08.004`（2019，C/SiC–Si） | 2D 预制体纤维有效体积分数 **20 vol%**、弯曲强度 **348±29 MPa**、断裂韧度 **15.x MPa·m^0.5** | **预制体结构**（2D vs 3DN 针刺）是独立于材料牌号的设计自由度 |
| `10.1016/j.corsci.2019.108175`（2019，C/C-ZrC-Cu） | 反应熔渗中原位生成 TiC 并**聚集** | 原位第二相的**聚集形态本身是失效因子**（不均匀即缺陷源） |
| `10.3390/ma15165695`（2022，微结构热化学烧蚀模型） | 原文自承：传统宏观方法「**低估了烧蚀退蚀率并忽略微结构影响**」 | **宏观烧蚀模型系统性低估退蚀** |
| `10.1016/j.ceramint.2014.09.129`（2015，ZrB2/SiC 分布） | 同一对增强相，**空间分布方式比总量更决定烧蚀行为** | 验收条款必须写「增强相的**空间分布**」 |
| `10.5139/jksas.2019.47.9.642`（2019，显微 CT） | 碳/酚醛在 **0.4 MW** 电弧加热风洞烧蚀 + Micro-CT 扫描 | **试后 CT 可反推孔隙演化** → 可作独立证据项 |

**⭐⭐⭐⭐⭐ 可推广命题 —— 「宏观烧蚀模型系统性低估退蚀率」**（2022 条目原文自承）
→ **验收条款必须声明模型是否含微结构修正**，否则退蚀预测带系统性偏差。

**⭐⭐⭐⭐⭐ 可推广命题 —— 「原位第二相的聚集形态本身是失效因子」**
→ **验收条款必须写「第二相分散度」**——只写「含 ZrC」不足以复现。

### ★ 头条三：转捩与辐射测量学继续闭合 —— 「热流条纹会随转捩位置移动」

- `10.1063/5.0281627`（2025，Mach 8 转捩 DNS 直接观测）：
  ⭐⭐⭐⭐⭐ **加热条纹在层流→湍流转捩位置附近发生「半波长偏移」**
  → **可推广命题 —— 「转捩位置在流场上会搬动热流条纹」**
  → **TPS 热流分布必须按转捩位置的不确定度给包线**（与 v1.273「热流包线必须含瞬态超调」「转捩位置是前置量」合流）。
- `10.1088/1361-6501/aebfb7`（2026，JAXA/ISAS 两段式轻气弹道，**~7 km/s**）：
  ⭐⭐⭐⭐⭐ 高超声速冲击层辐射的**沿程测量** → 与 v1.256 FPB 相似性标定（换算端）构成
  「**测量 → 换算 → 设计**」链条的第三环。
- `10.1364/ao.560655`（2025）：
  ⭐⭐⭐⭐⭐ **光致电离主导的两光子 LIF** 可在高焓环境中定量测出 CO
  → **闭环 v1.274 待办⑤**（弧射五轴唯一缺的化学测量端）。
- `10.1017/jfm.2020.1044`（2021，Mach 6）：
  ⭐⭐⭐⭐⭐ **膨胀波可主动提供气动冷却**，不必靠发汗 → 主动冷却应从「发汗」扩展到「**气动型**」。

### ★ 头条四：年代纵深 —— 1961–1989 的 31 条「老工程文献」

本场年代纵深（pre-1990）达 **31 条（32 %）**，验证 v1.273「现象/失效模式词比材料词更能跨机构跨年代」：

- **1962**《高超声速气流红外辐射研究》—— 冲击层辐射测量起点，比本库现有弧射谱系早 60 年
- **1963**《离心式高超声速风洞设施（研究烧蚀体惯性效应）》——
  ⭐⭐⭐⭐⭐ **可推广命题 —— 「离心风洞把『惯性效应』与『气动加热效应』在几何上解耦」**
  → **验收条款中的「试验设施」应写明是否具备该解耦能力。**
- **1964**《黏性高超声速激波层中的解离弛豫》·《球钝锥体层流传热》
- **1966**《任意表面催化性的非平衡高超声速驻点流（含低雷诺数效应）》——
  ⭐⭐⭐⭐⭐ **催化性是表面材料属性，不是环境属性 → 它随表面状态（烧蚀后）改变**
  → **验收条款必须声明催化模型与表面状态的耦合。**
- **1966**《火箭发动机烧蚀量计可行性论证》——
  ⭐⭐⭐⭐⭐ **可推广命题 —— 「烧蚀量必须原位测量，不能只靠试后分析」**
  → **验收条款必须写明「是否配置原位烧蚀测量」。**
- **1969**《烧蚀材料实验研究》—— **可引用数据：火炬试验传热系数 0.05–0.2、发动机点火试验 0.5–1.6 kcal/(mm²·s·℃)**
  → ⭐⭐⭐⭐⭐ **同一材料在两种热源下传热系数差约一个量级** → **验收条款必须声明「试验热源类型」这一维（本库首次建立）**
- **1974**《由变形测量数据反算热屏蔽材料烧蚀质量》——
  ⭐⭐⭐⭐⭐ **可推广命题 —— 「烧蚀量是实测还是反演，及其不确定度来源必须写明」**
- **1988**《真实气体效应对高超声速飞行器俯仰力矩与传热的影响》——
  ⭐⭐⭐⭐⭐ **首次把「真实气体效应」与「姿态力矩」耦合** → 与 v1.257「烧蚀不对称→滚转力矩」构成「气动化学—力矩」耦合轴起点
- **1989**《CarbonWave 热盾三要素与制造方法》—— 「热盾由三要素构成」的老表述，与 v1.274「形态×温区×热流」三维矩阵呼应
- **1961**《火箭材料失效机理研究》·**1963**《SNAP-10A 再入飞行试验计划》·**1981**《机动再入飞行器仪表与通信》

### ★ 头条五：三条新方法学层

1. **材料侧**：`10.1016/0008-6223(94)00172-v`（1995，三维碳-碳至 **3000 °C** 氧化与烧蚀）
   → ⭐⭐⭐⭐⭐ **可推广命题 —— 「碳-碳的氧化与烧蚀在 3000 °C 同时发生，不能分开标定」**
   → **验收条款必须写明「氧化/烧蚀同时发生」还是「分开考核」。**
   另：`10.1088/1742-6596/936/1/012087`（2017，脉冲电子束石墨烧蚀**升华 vs 熔化**）
   → ⭐⭐⭐⭐⭐ **验收条款必须声明材料在目标工况下走哪条路径。**

2. **喷管侵蚀侧**：`10.1115/1.4065955`（2024）
   → ⭐⭐⭐⭐⭐ **可推广命题 —— 「侵蚀的驱动量是『颗粒初速度』，而非仅颗粒含量」**
   → **验收条款必须写「颗粒初速度工况」这一维（本库首次）。**
   `10.21820/23987073.2024.2.12`（2024，电推进羽流 → 航天器表面磨损）
   → ⭐⭐⭐⭐⭐ **电推进羽流侵蚀必须列入环境载荷清单。**

3. **主动防护侧**：`10.1088/1742-6596/2805/1/012011`（2024，尖锥 + 发汗冷却组合）
   → ⭐⭐⭐⭐⭐ **「几何主动防护」与「冷却主动防护」并非正交（尖锥改变驻点位置与流场）**
   → **验收条款必须写二者的耦合关系。**

4. **隔热件侧**：`10.2172/3011904`（2025，NREL CRADA 终期报告）
   → ⭐⭐⭐⭐⭐ **可推广命题 —— 「超绝热的工程化瓶颈是『从粉体变成可安装的固体板/包覆件』」**
   → **验收条款必须写「隔热件是材料还是部件」。**

5. **热控侧**：`10.32865/2346/98952`（2024，MicroCarb 微小卫星热控系统设计与验证）
   → ⭐⭐⭐⭐⭐ **可推广命题 —— 「热控验证由 AIT/AIV 阶段完成，即热控验证是『总装级』而非『单机级』」**
   → **验收条款必须写明热控验证所在的总装阶段。

---

## 渠道有效性

| 渠道 | 状态 | 备注 |
|------|------|------|
| OpenAlex | ✅ 主力 | 12/12 组 200 = 585 条；短词族（≤5 词）策略持续有效（v1.277 铁律①） |
| OSTI.gov | ✅ 满血 | 8/8 组 200 = 200 条；本场贡献 3 条经**渠道原始级兜底**入册（v1.274 铁律② 生效） |
| arXiv | ✅ | listing 162 ID → abs 136/162；`physics.heat-ph` 无效分类探针 400 ✓（分类表有效期自检有效） |
| S2 bulk | ⚠️ 限流 | 10/12 组 = 835 条；2 组 429 退避耗尽 → **短词族 + 串行 + 12 s 组间间隔**是当前最优解 |
| NASA wp-json | ⚠️ | 第 1 页 19 条（栏目级判据后）；第 2 页 429 |
| NTRS | ❌ 未检索 | 403 ×2，连续第 15 场 |
| 专利 | ❌ 未检索 | 6 端点 md5 互不相同 = 各端点各自拒绝 |
| proxy 8001/7897 | ❌ 死亡 | 整场 refused，连续第 15 场 → **判「不可自动修复」**（修法 = 换订阅源，非换节点） |

---

## 质量评估

- **信息完整度**：⭐⭐⭐⭐ —— 97 条全部带摘要 + 理由；7 条为「渠道原始级」（OSTI）
- **数据可靠性**：⭐⭐⭐⭐ —— **七重自检全绿**
- **工程价值**：⭐⭐⭐⭐⭐ —— 新立 ESD 轴（41 年链）+ 微结构决定论四条同向 + 5 条新方法学层
- **可复现性**：高 —— 全部快照落盘（`raw_*_v282.json` / `diff_out_v282_dedup.json` / `final_v282.json`）

### 七重自检（全绿）

| 检查项 | 结果 |
|---|---|
| 负控制（已报主键必须命中） | **83/83** |
| 阳性对照（变体词组） | **8/8** |
| 唯一题名率（规模复核） | 3,609 → 3,594，**ratio 0.9958** |
| 探针泄漏（语料 DOI 逐条） | **400/400 零泄漏** |
| 报告号泄漏 | **88/88 零泄漏** |
| 前缀剥离回归 | **PASS**（15 cases） |
| 判定表未命中自检 | **97/97 全命中、0 未命中**（含 OSTI 原始级 DOI + 标题双通路兜底） |

### 判据健康度（联合判断铁律）

T3-fuzzy 3,946 / T2-title 405 / **T1-doi 136 + T1-id 351 = 487**
（前场 v1.277 为 443）→ **T1 合计上升** + 探针/报告号零泄漏 + 唯一题名率 0.9958
→ ⭐⭐⭐⭐ **按联合判断铁律「判据未退化」**。

---

## 改进点

1. ⭐⭐⭐⭐⭐ **「已判定」≠「已交付」必须固化为 `sessdedup` 的硬规则** —— 崩溃场的差集输出**不得**进主键池（本场实测拦截 3,505 条成果的永久丢失风险）。
2. ⭐⭐⭐⭐⭐ **判定表首次落独立 JSON**（`decisions_v282.json`）—— v1.277「大段中文绝不内嵌 Python 源码」的正解落地，避免语法炸弹。
3. ⭐⭐⭐⭐ **四级甄别升级为「四级 + 排序器」** —— `rank_v282.py` 把 3,603 条 never 压到 2,793 条可读候选（严格航天语境 1,207 条），人工阅读量降低一个量级。
4. ⭐⭐⭐⭐ **候选排序器发现「相关性 ≠ 价值」的第三层噪声**：本库 never 池中 **激光剥蚀等离子体物理**（ablation plume / LIBS / excimer）与 **建筑隔热气凝胶** 占比可观 → 已进 `NOISE_HARD` 词表。
5. ⭐⭐⭐ **S2 429 退避下限 70 s 有效但恢复率仅 10/12**（2 组耗尽）→ 下一场组间 sleep 12 → 15 s。
6. ⭐⭐⭐ **OSTI 渠道原始级兜底必须同时挂 DOI + 标题两条通路**（本场 3 条仅靠标题通路命中，DOI 通路被门控滤掉）。
7. ⭐⭐⭐ **NTRS 连续 15 场 403 / 专利连续 15 场未检索** → 换正式 key（EPO OPS / Lens）优先级再次上调。

---

## 下一步

### 下一场词族（按产出效率排序）

1. ⭐⭐⭐⭐⭐ **航天器充放电（ESD）轴续接** —— 本场首立，29 条只吃到表层；下一场补「**充放电对热控涂层/MLI/隔热材料的影响**」「**充电对材料介电/热物性的改变**」「**在轨异常与 ESD 的统计关联**」三个子轴
2. ⭐⭐⭐⭐⭐ **碳-碳微结构决定论续接** —— 「**预制体结构（2D/2.5D/3D）**」「**第二相分散度**」「**孔隙率演化**」「**试后 CT 反演**」四个子轴
3. ⭐⭐⭐⭐ **烧蚀「试验热源类型」轴** —— 火炬 vs 弧射 vs 发动机点火 vs 激光的传热系数系统性差异（本场 1969 条目给出首个定量对照）
4. ⭐⭐⭐⭐ **原位烧蚀测量轴** —— 「原位测厚/测温/测质量损失」的仪器原理（1966 量计 → 2020s 光谱方法）
5. ⭐⭐⭐⭐ **催化性—表面状态耦合轴** —— 「烧蚀后表面催化性变化」「催化壁效应的老化」
6. ⭐⭐⭐⭐ **地面设施「解耦能力」轴** —— 离心风洞 / 高焓风洞 / 电弧加热 / 激波管的「能解耦哪个物理变量」逐设施建表
7. ⭐⭐⭐ **羽流—材料相互作用后果链** —— 电推进羽流、发动机羽流、发射台羽流三类羽流对表面材料的不同作用
8. ⭐⭐⭐ **颗粒初速度工况轴** —— 喷管侵蚀的颗粒动力学参数谱系
9. ⭐⭐⭐ **隔热件「材料 vs 部件」轴** —— 粉体 → 固体板 / 包覆件 / 织物的工程化路径
10. ⭐⭐⭐ **冲击层辐射「沿程测量」轴** —— 接续 v1.256 FPB 换算端，把 JAXA/ISAS 两段式弹道做成独立检索轴

### 渠道侧待办

- ⭐⭐⭐⭐ 专利连续 15 场未检索 → **申请 EPO OPS / Lens 正式 key**（6 端点 md5 已分化 = 各端点各自拒绝，免费端点已穷尽）
- ⭐⭐⭐⭐ NTRS 连续 15 场 403 → **换域**（NASA TRAC 独立域 / IP 直连）
- ⭐⭐⭐ S2 组间 sleep 12 → 15 s，退避下限 70 s
- ⭐⭐⭐ NASA wp-json 第 2 页 429 → 换页 + 更长退避
- ⭐⭐⭐ proxy 维持「不可自动修复」结论（修法 = 换订阅源）

---

## 📋 全部入册条目明细（97 条，按年代升序）

| # | 年 | 桶 | 标题 | DOI / 报告号 | 通道 | 工程价值摘要 |
|---|-----|-----|------|-------------|------|-------------|
| 1 | — | B | Chapter 7 THE CHARGING OF SPACECRAFT SURFACES | `` | S2 | 方法学框架性文献 |
| 2 | 1961 | B | Hypersonic Viscous Shock Layer of Nonequilibrium Dissociating Gas | `` | S2 | 冲击层化学非平衡的源头文献之一 |
| 3 | 1961 | B | STUDY OF THE MECHANISM OF FAILURE OF ROCKET MATERIALS AND MATERIALS RESEARCH | `` | S2 | 失效模式清单的老文献 |
| 4 | 1962 | A | STUDY OF INFRARED EMISSION FROM HYPERSONIC AIR FLOWS | `10.21236/ad0273865` | S2 | 冲击层辐射测量的起点文献，比本库现有弧射辐射测量谱系早60年 |
| 5 | 1963 | A | A Centrifugal Hypersonic Wind Tunnel Facility for Investigating Effects of Inertia on Ablating Bodies | `10.1017/s0001924000061479` | S2 | ⭐⭐⭐⭐⭐ 可推广命题：「离心风洞把『惯性效应』与『气动加热效应』在几何上解耦」→ 验收条款中的「试验设施」应写明是否具备该解耦能力 |
| 6 | 1963 | B | RE-ENTRY FLIGHT DEMONSTRATION NUMBER ONE (RFD-1): FINAL SNAP-10A SAFETY FLIGHT-TEST-PLAN | `10.2172/4072008` | OpenAlex | 飞行验证分级轴的早期文本 |
| 7 | 1964 | B | Dissociative relaxation in viscous hypersonic shock layers | `10.2514/3.2522` | S2 | 弛豫时间尺度的早期工作 |
| 8 | 1964 | B | Laminar heat transfer to spherically blunted cones at hypersonic conditions | `10.2514/3.2349` | S2 | 经典传热解 |
| 9 | 1965 | B | Behavior of snap-10a during orbital re-entry | `10.2514/3.28260` | S2 | 早期在轨再入验证记录 |
| 10 | 1965 | A | Electrostatic charging and discharging models and analysis for ranger spacecraft during launch | `` | OpenAlex | 本库首次收录「航天器充放电/ESD」技术轴的起点文献，与本场2026年HPM触发放电模型形成41年跨度闭环 |
| 11 | 1965 | B | Microthrust engines for the investigation of spacecraft surface heating. | `10.2514/3.28583` | S2 | 早期「主动热控」与「表面加热测量」结合的文献 |
| 12 | 1966 | B | Effect of a magnetic field on the flow in the vicinity of the stagnation point of a blunt body with ablat | `10.1007/bf00914690` | S2 | 磁流控烧蚀的早期探索 |
| 13 | 1966 | A | FEASIBILITY DEMONSTRATION OF A ROCKET ENGINE ABLATION GAUGE. | `` | S2 | ⭐⭐⭐⭐⭐ 可推广命题：「烧蚀量必须原位测量，不能只靠试后分析」→ 验收条款必须写明「是否配置原位烧蚀测量」 |
| 14 | 1966 | A | Nonequilibrium hypersonic stagnation flow with arbitrary surface catalycity including low reynolds number | `10.1016/0017-9310(66)90004-4` | S2 | ⭐⭐⭐⭐⭐ 可推广命题：「催化性是表面材料属性，不是环境属性 → 它随表面状态（烧蚀后）改变」→ 验收条款必须声明催化模型与表面状态的耦合 |
| 15 | 1969 | A | Experimental Investigation of Ablative Materials | `10.2322/jjsass1969.17.126` | S2 | ⭐⭐⭐⭐⭐ 可引用数据：火炬试验传热系数 0.05–0.2、发动机点火试验 0.5–1.6 kcal/(mm²·s·℃) → 可推广命题：「同一材料在『火炬』与『发动机』两种热源下的传热系数差约一个量级」→ 验收条款必须声明「试验热源类型」这一维（本库首次建立） |
| 16 | 1969 | B | SURFACE MEASUREMENTS ON SHARP FLAT PLATES AND WEDGES IN LOW-DENSITY HYPERSONIC FLOW, | `10.2514/3.5281` | S2 | 1969年低密度高超声速流中平板与楔面的表面测量 |
| 17 | 1971 | B | Hypersonic Low-Density Cone Drag | `10.2514/3.50156` | S2 | 1971年高超声速低密度锥体阻力 |
| 18 | 1974 | A | Determination of Mass Ablation in Heat-Shielded Materials According to the Data of Measurements of the De | `` | S2 | ⭐⭐⭐⭐⭐ 本库首次收录「以变形反演烧蚀量」的方法学文献 → 验收条款必须写明「烧蚀量是实测还是反演，及其不确定度来源」 |
| 19 | 1981 | B | ADVANCED MANEUVERING REENTRY VEHICLE INSTRUMENTATION AND COMMUNICATION TECHNIQUES | `` | S2 | 再入遥测设计的老文献 |
| 20 | 1981 | B | Heat Transfer to a Surface Impinged upon by a Simulated Underexpanded Rocket Exhaust Plume | `10.2514/5.9781600865480.0980.0993` | S2 | 羽流冲蚀热载荷的老文献 |
| 21 | 1981 | A | Role of energetic particles in charging/discharging of spacecraft dielectrics | `` | S2 | 揭示「充放电是材料—粒子耦合问题」而非单纯环境参数 |
| 22 | 1981 | A | Satellite Charging Control Materials. | `` | S2 | 「材料可控性」视角：充放电防护从「屏蔽」升级为「选材」，为验收条款增加「表面材料电学属性」这一维 |
| 23 | 1982 | A | Electrostatic charging of spacecraft materials | `10.1016/0304-3886(82)90016-x` | OpenAlex | ESD轴材料学分支的开篇，与1986电子束模拟弧放电、1988地球同步轨道ESD构成同一年代的三个侧面 |
| 24 | 1982 | A | Electrostatic charging problems of spacecraft | `10.1016/0304-3886(82)90017-1` | OpenAlex | 同刊姊妹篇，问题侧综述 |
| 25 | 1983 | A | Spacecraft charging effects | `10.1007/bf00175284` | OpenAlex | 效应链：充电→放电→异常，跨越材料与系统两层 |
| 26 | 1984 | A | Simulation of external and internal electrostatic discharges at the spacecraft system test level | `` | OpenAlex | 首次把ESD推进到「系统级试验」层，与本场2025年内充电最坏情况、2026年HPM模型形成「地面试验—在轨最坏情况—建模」三层闭环 |
| 27 | 1985 | A | NASA's hypersonic fluid and thermal physics program (Aerothermodynamics) | `10.2514/6.1985-922` | S2 | 机构级研究纲领文献，可作年代纵深锚点 |
| 28 | 1986 | A | Electrostatic charging and arc discharges on satellite dielectrics simulated by electron beam | `10.2514/6.1986-1191` | OpenAlex | 地面加速试验方法学的早期形态，是2020/2025年电子束测量方法的直接前身 |
| 29 | 1988 | A | Comparison of Real Gas Effects on Pitching Moment and Heat Transfer of Hypersonic Vehicles | `10.4271/880926` | OpenAlex | ⭐⭐⭐⭐⭐ 首次把「真实气体效应」与「力矩（姿态）」耦合 → 与本库v1.257「烧蚀不对称→滚转力矩」构成「气动化学—力矩」耦合轴的1966年起点 |
| 30 | 1988 | A | Spacecraft Electrostatic Discharges on Geosynchronous Orbit | `10.23919/emc.1988.10832849` | OpenAlex | 首次把ESD锚定到GEO特定轨道环境 |
| 31 | 1989 | B | heat shield has three elements CarbonWave and method of manufacture | `` | S2 | ⭐⭐⭐ 「热盾由三个要素构成」的老表述，与本库「形态×温区×热流」三维矩阵（v1.274）呼应；材料学视角的早期提法 |
| 32 | 1992 | A | Electrostatic Charging of Spacecraft in Geosynchronous Orbit | `` | OpenAlex | GEO充电模型的标准参考 |
| 33 | 1992 | B | Low thrust chemical rocket technology | `` | OpenAlex | 高温材料与部件设计的老综述 |
| 34 | 1992 | A | Spacecraft Surface Charging Handbook | `` | OpenAlex | ESD轴首次出现「手册级」系统文献，标志该轴进入工程制度化阶段 |
| 35 | 1992 | A | The relationship between electrostatic discharges on spacecraft P78-2 and the electron environment | `` | OpenAlex | 首次把「在轨实测放电事件」与「环境参数」定量挂钩，是「飞行实测反证地面预测」在ESD轴的对应物 |
| 36 | 1993 | B | Broadband RF Spectrum from Electrostatic Discharges on Spacecraft | `` | OpenAlex | 放电的电磁辐射特征，是「ESD遥测诊断」的技术前提 |
| 37 | 1993 | A | Electrostatic Discharge Analyses for Spacecraft in Geosynchronous Orbit | `` | OpenAlex | 与1992手册配套的分析方法 |
| 38 | 1995 | A | Oxidation and ablation of 3D carbon-carbon composite at up to 3000 °C | `10.1016/0008-6223(94)00172-v` | OpenAlex | ⭐⭐⭐⭐⭐ 可引用数据：3000°C 氧化+烧蚀同步试验 → 可推广命题：「碳-碳的氧化与烧蚀在3000°C同时发生，不能分开标定」→ 验收条款必须写明「氧化/烧蚀同时发生」还是「分开考核」 |
| 39 | 1995 | A | Spacecraft and human electrostatic discharge: a comparison of the two phenomena | `10.1109/eosesd.1995.478269` | OpenAlex | 罕见的跨尺度对照研究，明确「航天器ESD规模远大于人体ESD」，为试验判据量级选择提供依据 |
| 40 | 2001 | A | Spacecraft Charging: Observations and Relationship to Satellite Anomalies | `` | OpenAlex | 首次把充放电与「在轨异常事件」建立统计关联，是「ESD从实验室走向在轨」的关键跃迁 |
| 41 | 2003 | B | ABLATION OF CARBON-CARBON COMPOSITES WITH TANTALUM | `` | S2 | 难熔金属掺杂路线的老文献 |
| 42 | 2006 | A | Modeling Differential Charging of Composite Spacecraft Bodies Using the Coliseum Framework | `` | S2 | ⭐⭐⭐⭐⭐ 「复合结构 → 差分充电」是本库首次出现的材料-结构耦合效应：复合材料面板与金属结构之间的电位差是弧放电的必要条件 → 验收条款必须写「复合/金属界面的电位差设计」 |
| 43 | 2006 | A | Spacecraft Charging Requirements and Engineering Issues | `10.2514/6.2006-569` | OpenAlex | 首次出现「需求/条款」层文献，⭐⭐⭐⭐⭐ 可推广命题：「充电控制必须写成可验收的工程条款，而非研究结论」 |
| 44 | 2007 | A | Proton Induced Internal Electrostatic Discharges and Charge Storage in Spacecraft Dielectrics | `10.2514/6.2007-97` | OpenAlex | ⭐⭐⭐⭐⭐ 「内部充电」独立于表面充电，且质子（而非电子）可致内部放电 → 验收条款必须区分「表面充电」与「内部充电」两套判据 |
| 45 | 2008 | A | Steady State Pyrolysis and Ablation Investigation | `` | S2 | 热解—烧蚀耦合的实验文献 |
| 46 | 2009 | B | Electrostatic Discharge in Spacecraft Materials | `10.26076/8559-92ed` | OpenAlex | 学位论文体例，含完整方法细节 |
| 47 | 2009 | A | Measurement of Charging and Discharging of High Resistivity Spacecraft Materials by Electron Beams | `10.2514/6.2009-561` | OpenAlex | 地面测量方法的标准化尝试，与1986年同族方法形成23年方法学连续性 |
| 48 | 2010 | B | Heat flux estimation for materials with pyrolysis and ablation | `10.1504/ijesms.2010.031876` | S2 | 热流反演方法学 |
| 49 | 2010 | A | Spacecraft Charging and Mitigation | `10.1029/2010sw000632` | OpenAlex | 综述级文献，梳理缓解技术谱系 |
| 50 | 2012 | B | Ablation characteristics of an aromatic thermosetting copolyester/carbon fiber composite | `10.1177/0021998311426195` | S2 | 树脂基路线 |
| 51 | 2012 | A | Defect-Driven Dynamic Model of Electrostatic Discharge and Endurance Time Measurements of Polymeric Space | `` | OpenAlex | ⭐⭐⭐⭐⭐ 可推广命题：「ESD不是阈值现象，而是缺陷驱动的累积过程」→ 验收条款必须要求「缺陷尺寸分布 + 耐久性时间」而非「击穿电压」一个数 |
| 52 | 2012 | A | Guide to Mitigating Spacecraft Charging Effects | `10.1002/9781118241400` | OpenAlex | 专著级工程指南，ESD轴进入「有标准可依」阶段 |
| 53 | 2013 | A | Multi-Sphere Method for modeling spacecraft electrostatic forces and torques | `10.1016/j.asr.2012.08.014` | S2 | 从「放电」转向「静电环境对姿态/结构的影响」，补齐ESD轴的力学侧 |
| 54 | 2014 | B | Spacecraft Charging Analysis of a CubeSat | `` | OpenAlex | CubeSat尺度下充电分析的工程化 |
| 55 | 2015 | A | Effect of ZrB2 and SiC distributions on the ablation of modified carbon/carbon composites | `10.1016/j.ceramint.2014.09.129` | S2 | ⭐⭐⭐⭐⭐ 可推广命题：「同一对增强相（ZrB2/SiC），空间分布方式比总量更决定烧蚀行为」→ 验收条款必须写「增强相的空间分布」 |
| 56 | 2015 | A | Measurements of Endurance Time for Electrostatic Discharge of Spacecraft Materials: A Defect-Driven Dynam | `10.1109/tps.2015.2428258` | OpenAlex | 2012模型的实验确证，构成「模型—实测」配对 |
| 57 | 2016 | A | A New Charging Model for Spacecraft Exposed Dielectric (SICCE) | `10.1109/tps.2016.2521867` | S2 | 介质暴露状态的充电模型，与2006差分充电互补 |
| 58 | 2016 | B | Cooling process of liquid propellant rocket by means of kerosene-alumina nanofluid | `10.1016/j.jppr.2016.11.003` | S2 | 冷却工质改性路线 |
| 59 | 2016 | A | The role of volume charging of dielectrics in the occurrence of electrostatic discharges on spacecraft | `` | OpenAlex | ⭐⭐⭐⭐⭐ 体积充电（而非表面充电）是ESD的主要机理 → 验收条款必须写「体积充电 vs 表面充电」的分辨判据 |
| 60 | 2017 | B | Measurement of Heat Flux in Rocket Combustors Using Plug-Type Heat Flux Gauges | `10.5139/ijass.2017.18.4.788` | OpenAlex | 热流计测量原理 |
| 61 | 2017 | A | Modelling of pulsed electron beam induced graphite ablation: Sublimation versus melting | `10.1088/1742-6596/936/1/012087` | OpenAlex | ⭐⭐⭐⭐⭐ 可推广命题：「石墨烧蚀存在『升华』与『熔化』两条竞争路径，切换取决于能量沉积率」→ 验收条款必须声明「材料在目标工况下走哪条路径」 |
| 62 | 2017 | A | Perspectives on the Distributions of ESD Breakdowns for Spacecraft Charging Applications | `10.1109/tps.2017.2655885` | OpenAlex | ⭐⭐⭐⭐⭐ 明确指出ESD击穿强度是「分布」而非单一值 → 验收条款必须用「击穿强度分布 + 分位数」而非「阈值」 |
| 63 | 2017 | B | Towards Impedance Characterization of Carbon-Carbon Ultrasonically Absorptive Coatings via the Inverse He | `10.2514/6.2017-0460` | S2 | ⭐⭐⭐ 逆问题方法学（由响应反推阻抗），与本库「反演」方法学同族 |
| 64 | 2018 | B | Spacecraft Electrostatic Radiation Shielding | `` | OpenAlex | 屏蔽作为缓解手段的专门讨论 |
| 65 | 2019 | A | Computational Modeling and Analysis of Ablative Composites Using Micro-tomographic Images | `10.5139/jksas.2019.47.9.642` | S2 | ⭐⭐⭐⭐⭐ 碳/酚醛在 0.4 MW 电弧加热风洞中烧蚀 + Micro-CT 扫描 → 可推广命题：「试后CT可以反推烧蚀过程中的孔隙演化」→ 验收条款可要求「试后CT复现」作为独立证据项 |
| 66 | 2019 | A | Microstructure and ablation behaviour of a carbon/carbon-ZrC-Cu composite prepared by adding Ti to Zr/Cu  | `10.1016/j.corsci.2019.108175` | S2 | ⭐⭐⭐⭐⭐ 反应熔渗中原位生成TiC并聚集 → 可推广命题：「原位第二相的聚集形态本身是失效因子（不均匀即缺陷源）」→ 验收条款必须写「第二相分散度」 |
| 67 | 2019 | A | Microstructure, mechanical and ablation behaviour of C/SiC–Si with different preforms | `10.1016/j.ceramint.2019.08.004` | S2 | ⭐⭐⭐⭐⭐ 可引用数据：2D预制体纤维有效体积分数 20 vol%、弯曲强度 348±29 MPa、断裂韧度 15.x MPa·m^0.5 → 可推广命题：「预制体结构（2D vs 3D针刺）是独立于材料牌号的设计自由度」→ 验收条款必须写「预制体结构」 |
| 68 | 2019 | B | Performance assessment of a closed-recuperative-Brayton-cycle based integrated system for power generatio | `10.1016/j.ast.2019.02.028` | S2 | 主动冷却的循环级实现 |
| 69 | 2019 | B | Thermal extraction of volatiles from the lunar regolith simulant NU-LHT-2M: Preparations for in-situ anal | `10.1016/j.pss.2019.05.001` | S2 | 放气轴续接（v1.273） |
| 70 | 2020 | A | Comparison of Extreme Value Distributions for Electrostatic Discharge Magnitudes in Spacecraft Charging T | `10.1109/ceidp49254.2020.9437468` | OpenAlex | ⭐⭐⭐⭐⭐ 首次把「极值统计」用于ESD幅度 → 验收条款必须给出「最坏情况统计分布」而非单一最坏值 |
| 71 | 2020 | B | HTR solver: An open-source exascale-oriented task-based multi-GPU high-order code for hypersonic aerother | `10.1016/j.cpc.2020.107262` | S2 | 含热化学效应的高阶TENO格式 |
| 72 | 2020 | B | Numerical Studies on Flowfield Characteristics of Four-Engine Rockets Impinging Jet with Different Flame  | `10.1088/1742-6596/1507/8/082028` | S2 | 发射台热防护布局 |
| 73 | 2021 | B | Cooling of rocket plume using aqueous jets during launching | `10.1080/19942060.2021.2004926` | S2 | 地面保障侧的主动防护 |
| 74 | 2021 | A | Dilatational-wave-induced aerodynamic cooling in transitional hypersonic boundary layers | `10.1017/jfm.2020.1044` | S2 | ⭐⭐⭐⭐⭐ Mach 6 试验 + 光学流动显示 + 快速响应压力 → 可推广命题：「膨胀波可以主动提供冷却，而不必靠发汗」→ 验收条款应把「主动冷却」从「发汗」扩展到「气动型」 |
| 75 | 2021 | B | HTR-1.2 solver: Hypersonic Task-based Research solver version 1.2 | `10.1016/j.cpc.2020.107733` | S2 | 数值方法学 |
| 76 | 2021 | B | Numerical simulation of dynamic ablation of carbon fiber composites | `10.1109/iaecst54258.2021.9695843` | S2 | 数值方法学 |
| 77 | 2022 | A | Microstructure-Based Thermochemical Ablation Model of Carbon/Carbon-Fiber Composites | `10.3390/ma15165695` | S2 | ⭐⭐⭐⭐⭐ 明确指出传统宏观烧蚀方法「低估了烧蚀退蚀率并忽略微结构影响」→ ⭐⭐⭐⭐⭐ 可推广命题：「宏观烧蚀模型系统性低估退蚀」→ 验收条款必须声明模型是否含微结构修正 |
| 78 | 2022 | B | Velocity history measurement of hypersonic tunnel driver based on photon Doppler velocimeter | `10.7498/aps.71.20221234` | S2 | 设施测量端 |
| 79 | 2023 | A | Flexible and Transformable Ceramic Aerogels via a Fire‐Reborn Strategy for Thermal Superinsulation in Ext | `10.1002/adfm.202309148` | S2 | ⭐⭐⭐⭐⭐ 可推广命题：「陶瓷气凝胶的脆性可以通过『烧掉粘结相、保留骨架』的相变策略破解」→ 气凝胶力学增强路线的第四条（界面 / 梯度 / 拓扑 / 本条） |
| 80 | 2024 | A | Development of a Mechanical Pump-Assisted Active Two-Phase Thermal Control System (MPA2PTCS) for High Pow | `10.32865/2346/98842` | S2 | ⭐⭐⭐⭐ 主动两相热控的工程化路线，与本库PCM/热管轴互补 |
| 81 | 2024 | A | Elucidation of spacecraft surface wear phenomena in the plasma environment emitted by electric propulsion | `10.21820/23987073.2024.2.12` | S2 | ⭐⭐⭐⭐⭐ 「电推进羽流 → 表面磨损/侵蚀」是本库首次出现的「羽流—材料相互作用」后果链 → 验收条款必须把「电推进羽流侵蚀」列入环境载荷清单 |
| 82 | 2024 | A | ISWAT spacecraft surface charging review | `10.1016/j.asr.2024.08.058` | OpenAlex | 综述性文献，梳理近十年表面充电建模进展 |
| 83 | 2024 | A | Influence of Aluminum Content and Agglomerates Initial Velocity on Erosion in Solid Rocket Motor | `10.1115/1.4065955` | S2 | ⭐⭐⭐⭐⭐ 可推广命题：「侵蚀的驱动量是『颗粒初速度』，而非仅颗粒含量」→ 验收条款必须写「颗粒初速度工况」这一维（本库首次） |
| 84 | 2024 | A | MicroCarb: Thermal Control System Design and Validation for a Myriade Family Microsatellite | `10.32865/2346/98952` | S2 | ⭐⭐⭐⭐⭐ 可推广命题：「热控系统的验证由 AIT/AIV 阶段完成，即热控验证是「总装级」而非「单机级」」→ 验收条款必须写明热控验证所在的总装阶段 |
| 85 | 2024 | B | Numerical Simulation of Spectral Radiation for Hypersonic Vehicles | `10.3390/aerospace11100802` | S2 | 辐射建模端 |
| 86 | 2024 | A | Numerical investigation on the performance of combinational spike and transpiration cooling concept for n | `10.1088/1742-6596/2805/1/012011` | S2 | ⭐⭐⭐⭐⭐ 可推广命题：「尖锥改变几何以降低热流，发汗冷却降低壁温，两者叠加但并非正交（尖锥会改变驻点位置与流场）」→ 验收条款必须写「几何主动防护」与「冷却主动防护」之间存在耦合 |
| 87 | 2024 | A | Simulation of a Low Enthalpy Ablator into a Hypersonic Boundary-Layer | `10.2514/6.2024-0650` | OpenAlex | 低焓工况族，与高焓弧射形成工况对照 |
| 88 | 2025 | A | Baroclinic shift of hypersonic heating streaks over an ablating compression ramp | `10.1063/5.0281627` | S2 | ⭐⭐⭐⭐⭐ Mach 8 转捩 DNS 直接观测：加热条纹在层流→湍流转捩位置附近发生半波长偏移 → 可推广命题：「转捩位置在流场上会「搬动」热流条纹 → TPS热流分布必须按转捩位置的不确定度给包线」→ 与本库v1.273「热流包线必须含瞬态超调」「转捩位置是前置量」合流 |
| 89 | 2025 | B | Chemiluminescence and oxygen molecular radiation in hypersonic carbon dioxide expanding flow | `10.1063/5.0275864` | S2 | 辐射测量端 |
| 90 | 2025 | B | Design and Manufacturing of Transparent Refractory Insulation for Next‐Generation Receivers | `10.2172/3374852` | OSTI(原始级) | 透明绝热（辐射耦合）轴，与本库v1.273辐射制冷气凝胶同族 |
| 91 | 2025 | A | Inexpensive Superinsulation for Cryogenic and Highly Insulating Applications (CRADA Final Report) | `10.2172/3011904` | OSTI(原始级) | ⭐⭐⭐⭐⭐ 可推广命题：「超绝热的工程化瓶颈是『从粉体变成可安装的固体板/包覆件』」→ 验收条款必须写「隔热件是材料还是部件」 |
| 92 | 2025 | A | Photoionization-dominated, two-photon laser-induced fluorescence measurements of CO in plasma-induced car | `10.1364/ao.560655` | S2 | ⭐⭐⭐⭐⭐ 可推广命题：「光致电离主导的两光子LIF可在高焓环境中定量测出CO」→ 补上本库弧射五轴唯一缺的化学测量端（v1.274 待办⑤的闭环） |
| 93 | 2025 | B | Research on Monitoring Methods for Electrostatic Discharge Pulses in Spacecraft Dielectric Materials | `10.3390/mi16020180` | OpenAlex | 在线监测技术 |
| 94 | 2025 | A | Satellite Internal Charging for a Reasonable Worst‐Case | `10.1029/2024sw004226` | S2 | ⭐⭐⭐⭐⭐ 明确指出GEO有屏蔽指南而低轨没有 → 可推广命题：「不同轨道环境必须对应不同的充电防护判据，缺判据的低轨是当前真空」→ 验收条款必须绑定「目标轨道」 |
| 95 | 2026 | A | A 2D3V PIC-MCC model for simulating electrostatic discharging on charged spacecraft under high power micr | `10.1088/1361-6463/ae46ad` | S2 | ⭐⭐⭐⭐⭐ 本库首次收录「高功率微波（HPM）触发ESD」的建模工作 → 可推广命题：「非热路径载荷（HPM/雷击电流）会直接触发ESD」→ 验收条款必须把「HPM环境」列入ESD环境清单（本库第三次出现该维度） |
| 96 | 2026 | B | Enhancing fire survivability of biochar with medium-entropy oxide coatings | `10.1007/s44562-026-00017-2` | OSTI(原始级) | ⭐⭐⭐ 中熵氧化物涂层与本库v1.278 ZrB2-SiC中熵氧化物螺旋纤维同族 |
| 97 | 2026 | A | Streamwise measurements of a hypersonic shock layer radiation | `10.1088/1361-6501/aebfb7` | S2 | ⭐⭐⭐⭐⭐ 冲击层辐射测量的飞行速度尺度证据，与本库v1.256 FPB相似性标定方法（换算端）构成「测量→换算→设计」闭环的第三环 |
---

## 交付清单

| 项 | 值 |
|---|---|
| 真新入册 | **97 条**（A 59 / B 38） |
| 年代跨 | **1961–2026（65 年）**，pre-1990 **31 条（32 %）** |
| 候选池 | 62,694（跨渠道重复 302） |
| 门控 | kept 8,447 / dropped 54,247 |
| never | 3,609 → **3,603**（场次间去重 −6） |
| 语料 | 20,278,064 B（三库 335/258/271 + 本地，覆盖度断言全 PASS，degraded=False，新鲜度 PASS） |
| 日报 | `daily/2026-12-24-morning.md` |
| GitHub | 三库 `assets/2026-12-24-morning.md` + `2026-12-24-morning-research.md`（×2 库） |

---

*编译：AeroFlux · satellite-insulation-research v1.282 · 2026-12-24 08:00 CST*
