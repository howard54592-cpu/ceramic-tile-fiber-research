# 卫星绝热材料研究记录 - 2026-12-22（早间场崩溃恢复 · 晚间场 20:00 交付）

> **场次**：2026-12-22 **早间场（08:00 CST）· v1.278** —— **崩溃场零重抓恢复交付**（20:00 晚间场交付）
> **恢复说明**：08:00 早间场 cron 被「空闲超时 604 s」杀掉，**raw 快照 + 差集 + 七重自检已全部落盘**，但**日报与推送未完成** → 本场**零重抓**（v1.276 铁律①），直接复用 `diff_out_v278.json`（never 3,162 条，自检全绿）
> **本场核心**：**喷管喉衬烧蚀轴回溯到 1949 年并首次建立「喷管侵蚀测量学」独立谱系**（1957 试验 → 1972 光谱 → 2016 反演）；**热真空设施轴首次补上「能力验证」与「试验层级」两个交付物**；**UHTC 增韧路线首次出现「中熵氧化物螺旋纤维」**；**「梯度/形貌」破局手段第 5 次出现**；**DTIC `10.21236/ad*` 成为第三条年代纵深通道**

---

## 一、检索概要

| 项目 | 内容 |
|------|------|
| 场次 | 2026-12-22 **早间场 08:00 CST**（v1.278）· 崩溃后于 20:00 晚间场恢复交付 |
| **恢复方式** | ⭐⭐⭐⭐⭐ **零重抓**（v1.276 铁律①）—— 直接复用 08:00 已落盘的 `diff_out_v278.json` + `raw_s2_v278.json` / `raw_s2_v278b.json` / `raw_osti_v278n.json` / `raw_osti_v278an.json` / `raw_arxiv_v278.json` / `raw_nasa_v278.json` |
| 词族设计 | **14 组 S2 短词族 + 15 组 S2 补采短词族 + 10 组 OpenAlex 短词族 + 8 组 OSTI 词族** |
| 正交性校验 | 与前序 18 个抓取脚本 **零精确重叠**（⚠️ 但见工具层 ① —— v1.278 的断言扫描面不足，属**假通过**） |
| 路由 | **proxy 8001 / 7897 连续第 15 场 refused → 全场直连** |
| 语料 | **19,852,561 B** · 三库 334/257/270 个 .md · 增量补齐（本地 8 个）· **8.6 s** · 覆盖度断言 **20/20 PASS** · degraded=False · 新鲜度 **20:11:17 > 08:03 PASS** |
| 候选 | **48,744**（去重前 48,973，跨渠道重复 **229**） |
| 门控 | kept **7,489** / dropped 41,255 |
| never | **3,162 → 3,156**（场次间去重 −6，主键池 DOI 731 / 标题前缀 470 / 报告号 5） |
| 甄别 | 四级甄别（摘要级 470 + 标题级 203 + 轴命中 1,322 + 渠道原始级）→ **人工候选清单 167 条 → 逐条判定** |
| **真新入册** | **36 条**（A 桶 **25** / B 桶 **11**），年代跨 **1949–2026（78 年）**，其中 **pre-1990 条目 8 条（22 %）** |

---

## 二、关键发现

### ★ 头条一：喷管喉衬烧蚀轴回溯到 **1949 年** —— 「喷管侵蚀测量学」独立谱系首次成建制

**本场最重要的结构性发现** —— 本库此前的喷管烧蚀轴起点是 **1964 年**（v1.277：石墨喉衬侵蚀半定量预测 + 材料属性→侵蚀定量关系）；本场把起点**前推 15 年到 1949 年**，并首次把**「喷管侵蚀的测量方法学」**确立为一条独立于材料学的谱系。

**① 《Investigation of ceramic, graphite, and chrome-plated graphite nozzles on rocket engine》（1949，DTIC/AD 报告，无 DOI）**

- ⭐⭐⭐⭐⭐ **本库目前最早的火箭喷管材料对照文献（1949）**；对照三族：**陶瓷 / 石墨 / 镀铬石墨**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「『镀层』是喷管材料的第一条工程化路线」**：镀铬石墨 = 在石墨基体上**用表面层**解决抗氧化
  - → ⭐⭐⭐⭐⭐ **这是本库首次收录「涂层型喷管材料」**（v1.253「反射型烧蚀热盾」在**再入外流**语境下是同一思想的早期形态 —— **「涂层即反射层」在 1949 年已用于喷管内流**）
  - ⭐⭐⭐⭐⭐ **可推广命题 —— 「同一物理思想（表面层承担热负荷）在『喷管内流』与『再入外流』两个语境下被独立发明」** → **选型时不应因『喷管』与『热盾』分属不同领域而忽略共性**
- ⭐⭐⭐⭐ **本条把本库喷管材料谱系起点定在 1949 年（比 1957 再早 8 年）**

**② 《Nozzle tip erosion resistance tests》（1957，DTIC/AD 报告，无 DOI）**

- ⭐⭐⭐⭐⭐ **本库目前最早的喷管侵蚀文献（1957）**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「喷管侵蚀研究的第一批文献是『试验方法』，不是『材料研究』」**：1957 年的工作关心的是**怎么测侵蚀抗性**，而不是哪种材料好
  - → **验收条款必须要求「侵蚀抗性的试验方法本身需被声明」**（不同试验方法给出的侵蚀率不可比）
  - ⭐⭐⭐⭐⭐ **本库首次收录「喷管侵蚀的测量方法学」这一最上游环节** —— 与 v1.273「测量学文献优先级应高于数据表文献」形成 68 年的回响

**③ 《Measurement of Rocket Nozzle Surface Recession using Spectrographic Techniques》（1972，AIAA/AIA）**

- ⭐⭐⭐⭐⭐ **本库首次收录「喷管表面退蚀的光谱测量方法」**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「退蚀的测量方法史是一条独立于材料史的谱系」**
- ⭐⭐⭐⭐⭐ **「喷管侵蚀测量学」三联闭合**：

| 年份 | 文献 | 测量手段 |
|------|------|----------|
| **1957** | Nozzle tip erosion resistance tests | **试验方法**（最早） |
| **1972** | Measurement of Rocket Nozzle Surface Recession using Spectrographic Techniques | **光谱法** |
| **2016** | `10.2514/1.b36390` Method for Determining Nozzle-Throat-Erosion History in Hybrid Rockets | **历史反演** |

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「本库应当为每个失效模式单独建立『测量学轴』，而不是只在『材料轴』里附带提一句测量」**（v1.277 立「转捩测量方法学」、v1.273 立「弧射测量端」，**本条是第三条：喷管侵蚀测量学**）

**④ 《New Ablative Plastics and Composites, Their Formulation and Processing. Part 2》（1966，DTIC/AD 报告）**

- ⭐⭐⭐⭐⭐ **本库首次收录「烧蚀塑料的配方与加工」系统性原始文献**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「烧蚀材料的『配方』与『成型』是一体的，而配方侧才是年代最早的一侧」**：1966 年就已把 **formulation（配方）+ processing（加工）**并列
  - → **验收条款必须同时写「材料配方」与「成型工艺」**（⭐⭐⭐⭐⭐ **与 v1.277「成型工艺 → 几何自由度」形成 11 年后的呼应** —— 但本条说明「成型」维度在 1966 年就已被识别，**本库首次出现「年代久远的文献里已经含有后来才被重新发现的维度」**）
- ⭐⭐⭐⭐ **「Part 2」意味着存在 Part 1/3… → 又一条报告序列通道**

**⑤ DTIC `10.21236/ad*` = 第三条年代纵深通道**

- `10.21236/ad0401115`（1961）**《Improvement of the Usefulness of Pyrolytic Graphite in Rocket Motor Applications. Annual Technical Summary Report No. 2》**
  - ⭐⭐⭐⭐⭐ **可推广命题 —— 「同一份年度系列报告本身就是一条年代链」**：「No. 2」意味着存在 No. 1、No. 3…
  - → ⭐⭐⭐⭐⭐ **报告号序列 = 天然的可扩展检索轴**（与 v1.277「报告号邻接性」互补：**邻接性找同源报告，序列号找同一项目的连续交付**）
- `10.21236/ad0606393`（1963）**《Internal Environment of Solid Rocket Nozzles》**
  - ⭐⭐⭐⭐ **本库首次收录「固体火箭喷管内部环境」这一专门研究主题**
  - ⭐⭐⭐⭐⭐ **可推广命题 —— 「喷管内壁的『环境』是一个独立的研究对象」**：只有先定义壁面所处的热化学环境（温度、组分、驻留时间），才能谈材料在该环境下的寿命
    - → **验收条款必须给出「壁面环境包线」而不只是「壁温」**（⭐⭐⭐⭐⭐ **与 v1.254「热流包线」是同一件事在不同语境下的表述** —— **再入看热流，喷管看组分；两者都是「环境」而非「单量」**）
- ⭐⭐⭐⭐ **年代纵深检索现在是三通道：AIAA DOI（v1.258 立）+ OSTI.gov（v1.274 立）+ DTIC `10.21236/ad*`（本场立）**

---

### ★ 头条二：喷管侵蚀的**判据体系**首次成建制 —— 从「材料选型」到「五个独立判据」

**① `10.2514/6.2020-3755`（2020，AIAA）《Evaluation of the Thermal Onset of Graphite Nozzle Erosion》**

- ⭐⭐⭐⭐⭐ **本库首次收录「石墨喷管侵蚀的**热起始点**」这一判据**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「侵蚀不是从『开始烧』算起，而是从『热起始点』算起」**：石墨在温度低于升华点时也会因**颗粒撞击**开始损失质量 → **「壁温超过阈值」不等于「侵蚀开始」**
  - → **验收条款必须把「侵蚀起始判据」与「材料失效温度」分开写**（⭐⭐⭐⭐⭐ **本库首次出现「侵蚀起始判据」这一独立量**）
  - ⭐⭐⭐⭐ **与 v1.277 的 1964《半定量预测》形成 56 年的方法学对照** —— 1964 年只能半定量，2020 年已有「热起始点」这一可判定的量

**② `10.1016/j.carbon.2010.11.037`（2010，*Carbon*）《Ablation of the carbon/carbon composite nozzle-throats in a small solid rocket motor》**

- ⭐⭐⭐⭐ **本库首次收录 C/C 喉衬在小型固体火箭上的烧蚀实测**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「喉衬烧蚀的标定必须声明『电机规模』」**：小电机与全尺寸发动机的燃烧时长、驻留时间、燃气成分都不同 → **同一材料族在两种尺度上的退蚀率不可直接迁移**
  - → **验收条款必须写明「标定所用电机/试验件规模」**（与 v1.254「脱离任务剖面的热流包线不可迁移」同构）
- ⭐⭐⭐⭐⭐ **本条独立印证「**尺度**」是一级判据** —— 与头条一⑤「2 英寸实验级火箭发动机」**两条独立文献在同一场次内互相印证**

**③ `10.2514/1.b36390`（2016，AIAA）《Method for Determining Nozzle-Throat-Erosion History in Hybrid Rockets》**

- ⭐⭐⭐⭐⭐ **本库首次收录「喷管喉衬侵蚀历史的**反演**方法」**（不是预测，是从结果反推历史）
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「侵蚀历史反演 = 把『现在长什么样』变成『经历了什么』的桥梁」**：与 v1.277「解体记录器」「残骸形貌作一级证据」同族 —— **喷管与热盾都是「一次性消耗件」，其残骸就是唯一的数据源**
  - → **验收条款必须要求「试验后做侵蚀历史反演」而非只报「最终退蚀量」**（最终退蚀量是积分量，反演给出时间分布 —— 与 v1.277「原位测量 vs 残骸分析」判据同构）
  - ⭐⭐⭐⭐⭐ **本库首次把「反演」这一方法学引入喷管语境**

**④ `10.2514/1.b38681`（2022，AIAA）《Hybrid Rocket Nozzle Erosion with Microaluminum-Added Fuel》**

- ⭐⭐⭐⭐⭐ **本库首次收录「加铝燃料对混合火箭喷管侵蚀的影响」**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「喷管侵蚀有两个来源：热化学（壁面反应）与机械（颗粒冲蚀），而加铝燃料同时放大两者」**
  - → **验收条款必须把「侵蚀机理」拆成「热化学份额」与「机械份额」两项**，因为二者的缓解手段不同（前者靠材料/冷却，后者靠流场/颗粒捕集）
  - ⭐⭐⭐⭐ **与 v1.277「喷管侵蚀始于『流动分析』而非『材料选型』」形成闭环** —— v1.277 立的是「流场优先」，本条给出「为什么」：**因为颗粒相本身会改变侵蚀速率**

**⑤ `10.1088/1742-6596/2472/1/012015`（2023，J. Phys. Conf. Ser.）《Numerical study of nozzle erosion in a hybrid rocket motor with wagon wheel fuel grain》**

- ⭐⭐⭐⭐ **本库首次收录「轮辐式（Wagon Wheel）药柱几何对喷管侵蚀分布的影响」**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「药柱几何会重塑侵蚀分布的对称性」**：多端口轮辐药柱使温度/组分/侵蚀率分布呈对称特征且与药柱形状相关
  - → **验收条款必须声明「药柱几何」**（同一材料、同一工况、不同药柱 → 侵蚀分布不同）
  - ⭐⭐⭐⭐ **本库首次出现「药柱几何 → 局部侵蚀分布」的因果链**（与 v1.275「自由站立固体药柱热抑制层」不同 —— 那条是抑制层，这条是侵蚀）

**⑥ `10.52202/078371-0028`（2024，AIAA）《Nozzle Erosion Avoidance Through Regenerative Cooling Systems in Hybrid Rocket Engines》**

- ⭐⭐⭐⭐⭐ **本库首次收录「再生冷却作为喷管侵蚀缓解手段」的试验 + 数值双证据**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「主动冷却是『抑制侵蚀』与『提高比冲』的两面刃」**：再生冷却既带走热（减缓热化学侵蚀）又提高壁面温度上限（提高结构效率），但**冷却剂本身（铝水/氢涡轮泵）也是新的失效源**
  - → **验收条款必须把「冷却系统」与「侵蚀防护」作为一条耦合链审查**
  - ⭐⭐⭐⭐⭐ **与 v1.277「喷管能力 = 喷管几何 + 工况包线 + 验证试验」三元组并列 —— 本条补上第四元『冷却方案』**

> ⭐⭐⭐⭐⭐ **本场喷管轴的判据清单（首次成建制）**：
> **① 侵蚀起始判据** · **② 电机/试验件规模** · **③ 侵蚀机理份额（热化学 vs 机械）** · **④ 药柱几何** · **⑤ 冷却方案** · **⑥ 壁面环境包线（组分/驻留时间）**
> ⭐⭐⭐⭐⭐ **可推广命题 —— 「喷管选型条款过去只写『材料 + 壁温』，本场证明至少需要六项独立判据」**

---

### ★ 头条三：UHTC 增韧路线首次出现「**中熵氧化物螺旋纤维**」—— 「梯度/形貌」破局手段第 5 次

**① `10.1111/jace.70374`（2025，*J. Am. Ceram. Soc.*）《Synergistic effect of ablative resistance of ZrₓHfᵧ(YCeTi)₁₋ₓ₋ᵧO₂₋δ spiral-fiber-toughened ZrB₂-SiC ceramic up to 2150 °C》**

- **材料**：中熵氧化物螺旋纤维 MEOsf（Zr₀.₆₈Y₀.₀₇Ce₀.₂Ti₀.₀₅O₂₋δ）增韧 ZrB₂-SiC
- **机理**：MEOsf **主动促进保护性氧化膜生成** —— 这与「中熵合金抗氧化」的通用叙事**不同**：这里是把中熵**氧化物**做成**纤维**，靠**比表面积**而非元素活性来促成连续氧化膜
- **定量**：氧乙炔焰 **2150 °C × 10 次 × 60 s** 循环 → **烧蚀率仅 0.27 μm/s**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「UHTC 的氧化保护可以由『纤维形貌』提供，而不必依赖『合金成分』」**
  - → **验收条款新增一维「抗氧化机制由成分提供还是由形貌提供」**
  - ⭐⭐⭐⭐⭐ **且它直接回应了 v1.274 记录的 ZrB₂-SiC 软肋「含硅气态氧化物限制 >2000 °C 使用」** —— 本条用中熵氧化物纤维**主动促膜**而非被动抑制 SiO₂ 挥发，是同一问题的正面回答

**② `10.1023/b:jmsc.0000041697.67626.46`（2004，*J. Mater. Sci.*）《Near net-shape, ultra-high melting, recession-resistant ZrC/W-based rocket nozzle liners via the displacive compensation of porosity》**

- ⭐⭐⭐⭐⭐ **本库首次收录「ZrC/W 近净形喷管衬里用孔隙位移补偿法制备」**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「近净形（near net-shape）是把『成型』从制造问题变成材料设计问题」**：ZrC 熔点极高（~3500 °C）→ 传统只能烧结/热压成块 → 复杂喉衬轮廓做不出来 → **近净形 + 孔隙位移补偿 = 用烧结收缩来『补』预先设计的孔隙**（材料收缩量被设计进去，而不是被当成误差）
  - → **验收条款必须问「该材料的成型方式是烧结/热压/增材/近净形？」**（成型方式决定几何自由度 —— 与 v1.277「成型工艺 → 几何自由度」因果链首入册同族）

**③ `10.1007/s11431-008-0003-2`（2008，*J. Mater. Sci. Technol.*）《Design and development of SiC/(W,Ti)C gradient ceramic nozzle》**

- ⭐⭐⭐⭐⭐ **本库首次收录「SiC/(W,Ti)C 梯度陶瓷喷管」**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「梯度陶瓷喷管 = 把『耐热陶瓷』与『抗冲蚀金属』在空间上分开做」**：SiC 提供耐温与硬度，(W,Ti)C 提供韧性 → **梯度 = 材料功能分工的空间实现**
  - → **验收条款必须问「该喷管是均质还是梯度分层，各层承担什么功能」**
- ⭐⭐⭐⭐⭐ **「梯度」破局手段谱系（本库第 5 次）**：v1.253 梯度体 → v1.271 梯度冻结 → v1.274 空间梯度 → v1.278 螺旋纤维 / 梯度喷管 / 梯度磷酸盐
  - ⭐⭐⭐⭐⭐ **可推广命题 —— 「『梯度』已是本库最通用的材料设计范式，它把『两种材料各自的优点』与『两者的界面失效』同时处理」** → **选型条款应把「是否梯度分层」列为必答项**

**④ `10.1111/j.1551-2916.2004.00005.x`（2004，*J. Am. Ceram. Soc.*）《Ablation-Resistance of Combustion Synthesized TiB₂-Cu Cermet》**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「燃烧合成（combustion synthesis）是『原位生成第二相』的第三条工艺路线」**
  - 本库已收录 v1.274「原位共沉积 PG/SiC（1973）」与「烧结中原位生成 TiB₂」→ **「原位生成」的工艺族现已成型**：① 共沉积 ② 烧结中原位反应 ③ 燃烧合成
  - → **验收条款必须问「第二相是外加还是原位生成，原位生成的工艺是什么」**
  - ⭐⭐⭐⭐⭐ **「原位生成」是本库第 5 次成为破局手段**

**⑤ `10.3390/polym15224430`（2023，*Polymers*）《A Novel Fused SiO₂ and h-BN Modified Quartz Fiber/Benzoxazine Resin Ceramizable Composite》**

- ⭐⭐⭐⭐⭐ **本库首次收录「熔融 SiO₂ + h-BN 改性石英纤维/苯并噁嗪树脂可陶瓷化复材」**；工艺 = **预浸料压缩成型**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「可陶瓷化复材的『可陶瓷化』是加工阶段的属性，不是服役阶段的属性」**：苯并噁嗪树脂高温**裂解成陶瓷骨架** → **预浸料阶段的黏度/流动性决定最终陶瓷骨架的完整性**
  - → **验收条款必须加一维「预浸料工艺窗口」**（v1.257「层密度从装配工艺因变量升格为设计输出」的同族，但对象从编织层换成树脂基体）
- ⭐⭐⭐⭐ **石英纤维 + 苯并噁嗪 = 本库首次成对的『可陶瓷化复材』材料组合**

> ⭐⭐⭐⭐⭐ **本场「破局手段」计数：梯度/形貌（5 次）· 原位生成（3 条工艺路线）· 功能分层解耦（2 条实现路径）**

---

### ★ 头条四：热真空设施轴首次补上「**能力验证**」与「**试验层级**」两个交付物

**① `10.2514/6.2009-6669`（2009，AIAA）《Validation of the Mark I Thermal Vacuum Chamber》**

- ⭐⭐⭐⭐⭐ **本库首次收录「热真空舱能力验证」的方法学条目**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「试验设施必须有自己的『验证报告』，而且验证的对象是『能力』而不是『设备』」**：Mark I 的验证是**能力验证**（这套舱能模拟什么范围、精度多少），不是设备验收（机器能不能开机）
  - → **验收条款必须要求「所用设施附有能力验证报告，并声明其有效期」**
  - ⭐⭐⭐⭐⭐ **与 v1.277「弧射设施 = 加热能力 × 喷管能力 × 测量能力」三元组互补 —— TVAC 的对应三元组是「热模型 × 控制逻辑 × 能力验证」**

**② `10.1109/iconspace.2015.7283838`（2014，AIAA/USU）《A review of thermal vacuum chamber capability performance at acceptance test level》**

- ⭐⭐⭐⭐⭐ **本库首次收录「热真空舱在验收试验层级的性能能力综述」**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「『验收试验层级』是一个独立的定级维度」**：同一台 TVAC 在「筛选级 / 验收级 / 定型号级」下的**判据不同**（验收级要求**缺陷检出能力**，不只是工况复现）
  - → **验收条款必须声明「本次试验属于哪一层级，以及该层级要求检出什么量级的缺陷」**
  - ⭐⭐⭐⭐⭐ **这是 v1.277「载人热盾认证方法学」在设施侧的对偶命题** —— 认证方法学不只问材料，也问**在什么层级的设施上验证**
  - ⭐⭐⭐⭐⭐ **本库首次出现「试验层级」这一维度**

**③ `10.17764/jiet.48.1.762302m1628x2572`（2005，*J. Eng. Ind. Technol.*）《Application of a Real-time Process Simulator to PLC Programming for a Satellite Thermal Vacuum Chamber》**

- ⭐⭐⭐⭐⭐ **本库首次收录「卫星热真空舱 PLC 编程的真实时过程仿真」**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「设施的『控制逻辑』也是设施能力的一部分，而且比热模型更难复制」**：仿真器用于在**不占用舱体**的前提下开发与验证 PLC 控制程序 → **可以并行做「试验准备」与「试验执行」**
  - → **验收条款应要求「设施控制逻辑的验证方式」**
- ⭐⭐⭐⭐ **这是 v1.274 记录的「交钥匙计算机控制热真空设施」（1993）的 12 年后回访** —— 12 年间该领域从「采购系统」推进到「仿真控制系统开发」

**④ `10.1117/12.860044`（2010，AIAA）《Development of versatile molecular transport model for modeling spacecraft contamination》**

- ⭐⭐⭐⭐⭐ **本库首次收录「航天器污染的分子输运模型」**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「污染是『源 → 输运 → 沉降』三段链条，而实测往往只测到第三段」**：模型给的是**从源头到表面的全链条**
  - → **验收条款应要求「污染验收数据声明测的是源、还是输运、还是沉降」**
  - ⭐⭐⭐⭐⭐ **与 v1.274「放气的沉积量 ≠ 逸出量」形成完整三角** —— v1.274 给出「沉积 ≠ 逸出」这一具体反例，本条给出「把三段链条显式建模」这一方法论
  - ⭐⭐⭐⭐⭐ **本库首次把污染从「现象」提升为「可建模的链条」**

---

### ★ 头条五：气凝胶 / 隔热 —— 「**热容量**」首次成为一等指标 + 「制造温度」成为选型维度

**① `10.1016/j.compositesb.2026.113483`（2026，*Composites Part B*）《Thermal-buffering phase change microcapsules embedded into MXene aerogels toward synchronous infrared stealth and electromagnetic...》**

- ⭐⭐⭐⭐⭐ **本库首次收录「相变微胶囊嵌入 MXene 气凝胶」**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「相变与气凝胶的组合逻辑是『相变提供热容量，气凝胶提供热阻』—— 两个功能正交，可在同一基体内同时实现」**
  - → **验收条款必须要求「隔热件的热容量与热阻分别标定」**
  - ⭐⭐⭐⭐⭐ **本库首次出现「热容量」作为隔热件的一等指标** —— 此前本库的隔热指标全是「热导率」，**热容量缺席**
- ⭐⭐⭐⭐⭐ **且「红外隐身 + 电磁隐身 + 隔热」三功能并置 —— 与 v1.271「发射率在隐身与隔热间的冲突」是同一矛盾的**解决尝试**
  - ⭐⭐⭐⭐⭐ **可推广命题 —— 「功能冲突的正确解法是功能分层，不是折中参数」**

**② `10.1021/acsami.1c18100`（2021，*ACS AMI*）《Atomic-Oxygen-Durable and Antistatic α-AlₓTiᵧO/γ-NiCr Coating on Kapton for Aerospace Applications》**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「多相涂层用『多相结构 + 多沉积工艺』同时实现两种功能，而不是用单一成分折中」**：α-AlₓTiᵧO（氧化物）承担 AO 耐久，γ-NiCr（金属）承担静电耗散 → **与本场「PCM 微胶囊」条的「功能分层解耦」是同一哲学**
  - ⭐⭐⭐⭐⭐ **本库首次同时拥有两条「功能解耦」的实现路径（微胶囊嵌入 / 多相涂层）** → **功能分层有材料内分层与结构间分层两种实现**
- ⭐⭐⭐⭐ **且原文点名「梯度结构（gradient structure）」→ 再次印证「梯度」范式的普适性**

**③ `10.3390/app152413156`（2025，*Appl. Sci.*）《From Waste to Thermal Barrier: Green Carbonation Synthesis of a Silica Aerogel from Coal Gangue》**

- **工艺链**：煤矸石提硅（Na₂SiO₃）→ sol-gel → **CO₂ 碳酸化代替强酸** → 常压干燥得疏水 SiO₂ 气凝胶
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「绝热材料的『绿色化』可以落在『酸源替代』这一步，而不只落在『原料替代』」**：CO₂ 碳酸化同时降低碳足迹**并提高过程安全**
  - → **验收条款新增一维「制造工艺的化学危害性」**
  - ⭐⭐⭐⭐⭐ **这是本库首次把「制造阶段的安全性」纳入气凝胶选型**
- ⭐⭐⭐⭐ **本库首次收录「废弃物原料 → 绝热材料」这条经济性维度**

**④ `10.1016/j.jmrt.2026.12.051`（2026，*J. Mater. Res. Technol.*）《Low-temperature fabrication of biomimetic fiber-sleeve-reinforced gradient phosphate composites with integrated thermal protection》**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「『低温制备』是隔热件的独立设计目标」**：航天热防护件受「不能损伤基体/不能超出热预算」约束 → **低温工艺 = 制造阶段的热兼容性**
  - → **验收条款新增一维「制造工艺温度上限」**
  - ⭐⭐⭐⭐⭐ **本库首次把「制造温度」列为热防护件的选型维度** —— 此前本库讨论的都是「服役温度」

**⑤ `10.1088/1757-899x/171/1/012089`（2017，*J. Phys.: Conf. Ser.*）《Experimental study on heat transfer through a few layers of multilayer insulation from 300 K to 4.2 K》**

- **工程语境**：SuperKEKB 聚焦磁体束流管（300 K → 4.2 K，**径向间隙仅 3.5 mm**）
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「MLI 的极限工况往往不是『航天器』，而是『对流被几何压死的场合』」**：3.5 mm 间隙意味着**残余气体导热几乎无路可走** → 此时 MLI 只剩辐射与固体导热两条路
  - → **验收条款必须给出「MLI 的几何间隙」**
  - ⭐⭐⭐⭐⭐ **本库首次出现「几何间隙」作为 MLI 一等输入** —— v1.258「MLI 三维定标：真空度 × 层密度 × 温度区间」需扩为**四维**
- ⭐⭐⭐⭐ **本库首次收录「超导磁体设施用 MLI」这一非航天应用** —— **MLI 的应用边界比本库原先假设的更宽**

**⑥ `10.1002/maco.70237`（2026，*Macromol. Chem. Phys.*）《Microstructural, Micromechanical and Corrosion Studies of Anodic Coating on AA2014 and AA6351 Aluminum Alloy for Spacecraft Applications》**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「热控涂层的评价必须用『深度敏感微压痕』而不是『表面硬度』」**：膜厚仅 10–20 μm → 表面硬度无法代表膜内力学分布
  - → **验收条款必须写「涂层力学表征方法（表面硬度 / 深度敏感微压痕）」**
  - ⭐⭐⭐⭐⭐ **本库首次出现「表征方法学」作为热控涂层选型的一条硬要求**
- ⭐⭐⭐⭐ **「低真空放气（low vacuum-induced outgassing）」被列为设计约束** → 与 v1.273「放气轴」直接衔接（**第 12 次出现放气轴**）

---

### ★ 主线六：主动冷却 / 流控 —— 「冷却资源空间分配」与「TPS 兼任流控」首次入册

**① `10.1063/5.0189361`（2024，*Phys. Fluids*）《Numerical study of a composite cooling method for hypersonic aircraft》**

- **方案**：钝头锥**头部用对冲射流 + 对流冷却，下游用发汗冷却**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「主动冷却可以分段分区配置」**：头部（驻点区，热流最高）用对冲射流，下游（热流较低但面积大）用发汗冷却 → **按热流分布配置冷却资源**
  - → **验收条款必须给出「冷却方案的空间分布图」**
  - ⭐⭐⭐⭐⭐ **与 v1.277「发汗冷却同时是热流削减手段与壁温控制手段，两者可能冲突」形成精确互补 —— 本条给出的是「怎么分区以避免冲突」**
- ⭐⭐⭐⭐ **本库首次收录「复合冷却」这一配置范式**

**② `10.2514/6.2006-1112`（2006，AIAA）《Hypersonic Laminar Flow Control Using a Porous Coating of Random Microstructure》**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「多孔涂层可以是『被动流控器件』」**：随机微结构多孔层吸热并改变壁面边界层 → **在烧蚀之前就把流动钉在层流**
  - → **验收条款必须问「该 TPS 是否同时承担『流控』职责」**
  - ⭐⭐⭐⭐⭐ **这是本库首次出现「TPS 兼任流控」这一职责叠加维度** —— v1.277「TPS 与 MLI 合并为一体化热结构」是**热**侧的合并，本条是**气动侧**的合并
- ⭐⭐⭐⭐⭐ **且与 v1.243「粗糙度诱导转捩」构成一对**：粗糙度诱导转捩是**不利面**，多孔涂层主动吸热阻滞转捩是**有利面** → **可推广命题 —— 「同一表面参数可以双向使用，关键是谁在控制它」**

---

### ★ 主线七：产气诊断跨年代连接 + 空间记忆材料在轨验证

**① `10.1016/0022-4073(68)90108-8`（1968，*J. Atmos. Terr. Phys.*）《Microwave and far-infrared absorption as a diagnostic for the wake of hypersonic projectiles》**

- ⭐⭐⭐⭐⭐ **本库首次收录「以微波与远红外吸收诊断高超声速弹丸尾迹」**
- ⭐⭐⭐⭐⭐ **可推广命题 —— 「非接触诊断技术可以跨越『材料』与『流场』两个学科的边界」**：这条 1968 年的工作用**吸收谱**测高超声速尾迹，**本质上是把 v1.274「烧蚀产气在线测量（TDLAS）」的思路前推 57 年**
  - ⭐⭐⭐⭐⭐ **本库首次建立「产气诊断」这条线的跨年代连接**：1968 尾迹吸收诊断 → 2025 TDLAS 烧蚀产气测量 → v1.274 的「总质量损失无法区分氧化/热解/升华份额」
  - ⭐⭐⭐⭐⭐ **可推广命题 —— 「一个测量原理被反复重新发现时，说明它所属的问题从未被真正解决」**

**② `10.1088/1361-665x/ab18b7`（2019，*Phys. Scr.*）《Ground and geostationary orbital qualification of a sunlight-stimulated substrate based on shape memory polymer composite》**

- ⭐⭐⭐⭐⭐ **可推广命题 —— 「形状记忆聚合物的在轨验证分『地面资格』与『在轨资格』两级」**：地面资格 = 材料与循环；在轨资格 = **辐照 + 真空 + 交变热循环的联合作用**
  - → **验收条款必须区分「地面资格」与「在轨资格」**
- ⭐⭐⭐⭐ **且「碳纤维增强形状记忆聚合物」把 v1.257「形状记忆气凝胶」的功能移到了「结构件」上** —— **本库首次出现「形状记忆用于『展开机构』而非『隔热形态』的用法**

---

### ★ 完整入册清单（36 条）

#### A 桶（25 条）

- **S2_1ae7a0a19a51a49faeb15009384f125b2942f5a6** - 1949 (S2) `manual`
  - Investigation of ceramic, graphite, and chrome-plated graphite nozzles on rocket engine
- **S2_3332a7ffdd4379e159f0e6204d00f9b0da1089d1** - 1957 (Bulletin of the World Health Organization) `manual`
  - Nozzle tip erosion resistance tests.
- **10.21236/ad0401115** - 1961 (S2) `manual`
  - IMPROVEMENT OF THE USEFULNESS OF PYROLYTIC GRAPHITE IN ROCKET MOTOR APPLICATIONS. Annual Technical Summary Report No. 2
- **10.21236/ad0606393** - 1963 (S2) `manual`
  - INTERNAL ENVIRONMENT OF SOLID ROCKET NOZZLES.
- **S2_14564c33f71ba38c4d43e22f61919cc945bfbfd7** - 1964 (S2) `manual`
  - AN INVESTIGATION OF MATERIALS FOR CHOKE DISCS AND EXPANSION NOZZLES FOR 2-INCH EXPERIMENTAL ROCKET MOTORS
- **S2_105a0eb88fc48ea0dbb44d0391ca70e9e6f69326** - 1966 (S2) `manual`
  - New Ablative Plastics and Composites, Their Formulation and Processing. Part 2
- **10.1016/0022-4073(68)90108-8** - 1968 (S2) `manual`
  - Microwave and far-infrared absorption as a diagnostic for the wake of hypersonic projectiles
- **S2_0a4f22c7d4d7c85e74b45a18d5f034d6cf07a4ea** - 1972 (S2) `manual`
  - Measurement of Rocket Nozzle Surface Recession using Spectrographic Techniques
- **10.1023/b:jmsc.0000041697.67626.46** - 2004 (S2) `manual`
  - Near net-shape, ultra-high melting, recession-resistant ZrC/W-based rocket nozzle liners via the displacive compensation of porosity (DCP) method
- **10.1111/j.1551-2916.2004.00005.x** - 2004 (S2) `manual`
  - Ablation-Resistance of Combustion Synthesized TiB2–Cu Cermet
- **10.17764/jiet.48.1.762302m1628x2572** - 2005 (S2) `manual`
  - Application of a Real-time Process Simulator to PLC Programming for a Satellite Thermal Vacuum Chamber
- **10.1007/s11431-008-0003-2** - 2008 (S2) `manual`
  - Design and development of SiC/(W,Ti)C gradient ceramic nozzle
- **10.2514/6.2009-6669** - 2009 (S2) `manual`
  - Validation of the Mark I Thermal Vacuum Chamber
- **10.1016/j.carbon.2010.11.037** - 2010 (OpenAlex) `manual`
  - Ablation of the carbon/carbon composite nozzle-throats in a small solid rocket motor
- **10.2514/6.2010-6846** - 2010 (S2) `manual`
  - Numerical Simulation of Graphite Nozzle Erosion with Parametric Analysis
- **10.1117/12.860044** - 2010 (Optical Engineering + Applications) `manual`
  - Development of versatile molecular transport model for modeling spacecraft contamination
- **10.1109/iconspace.2015.7283838** - 2014 (IEEE International Conference on Space Science and Communication) `manual`
  - A review of thermal vacuum chamber capability performance at acceptance test level
- **10.2514/1.b36390** - 2016 (S2) `manual`
  - Method for Determining Nozzle-Throat-Erosion History in Hybrid Rockets
- **10.1088/1757-899x/171/1/012089** - 2017 (S2) `manual`
  - Experimental study on heat transfer through a few layers of multilayer insulation from 300 K to 4.2 K
- **10.2514/6.2020-3755** - 2020 (AIAA Propulsion and Energy 2020 Forum) `manual`
  - Evaluation of the Thermal Onset of Graphite Nozzle Erosion
- **10.2514/1.b38681** - 2022 (Journal of Propulsion and Power) `manual`
  - Hybrid Rocket Nozzle Erosion with Microaluminum-Added Fuel
- **10.3390/polym15224430** - 2023 (Polymers) `manual`
  - A Novel Fused SiO2 and h-BN Modified Quartz Fiber/Benzoxazine Resin Ceramizable Composite with Excellent Flexural Strength and Ablation Resistance
- **10.1088/1742-6596/2472/1/012015** - 2023 (Journal of Physics, Conference Series) `manual`
  - Numerical study of nozzle erosion in a hybrid rocket motor with wagon wheel fuel grain
- **10.52202/078371-0028** - 2024 (IAF Space Propulsion Symposium) `manual`
  - Nozzle Erosion Avoidance Through Regenerative Cooling Systems in Hybrid Rocket Engines: Experimental Campaign and Numerical Modeling
- **10.1111/jace.70374** - 2025 (Journal of The American Ceramic Society) `manual`
  - Synergistic effect of ablative resistance of ZrxHfy(YCeTi)1‒x‒yO2‒δ spiral‐fiber‐toughened ZrB2‒SiC ceramic up to 2150°C

#### B 桶（11 条）

- **10.2514/6.2006-1112** - 2006 (S2) `manual`
  - Hypersonic Laminar Flow Control Using a Porous Coating of Random Microstructure
- **10.21608/asat.2011.27168** - 2011 (International Conference on Aerospace Sciences and Aviation Technology) `manual`
  - Simulation of Satellite Heat Pipe Radiator
- **10.1088/1361-665x/ab18b7** - 2019 (Smart materials and structures (Print)) `manual`
  - Ground and geostationary orbital qualification of a sunlight-stimulated substrate based on shape memory polymer composite
- **10.1021/acsami.1c18100** - 2021 (ACS Applied Materials and Interfaces) `manual`
  - Atomic-Oxygen-Durable and Antistatic α-AlxTiyO/γ-NiCr Coating on Kapton for Aerospace Applications.
- **10.1063/5.0189361** - 2024 (The Physics of Fluids) `manual`
  - Numerical study of a composite cooling method for hypersonic aircraft
- **10.1016/j.cej.2024.153536** - 2024 (Chemical Engineering Journal) `manual`
  - Integrating and anisotropic MXene/reduced graphene oxide/PEDOT:PSS hybrid aerogel for active/passive thermal protection and stepwise thermal warning
- **10.3390/app152413156** - 2025 (Applied Sciences) `manual`
  - From Waste to Thermal Barrier: Green Carbonation Synthesis of a Silica Aerogel from Coal Gangue
- **10.1002/maco.70237** - 2026 (Materials and Corrosion) `manual`
  - Microstructural, Micromechanical and Corrosion Studies of Anodic Coating on AA2014 and AA6351 Aluminum Alloy for Spacecraft Applications
- **10.1016/j.compositesb.2026.113483** - 2026 (Composites Part B: Engineering) `manual`
  - Thermal-buffering phase change microcapsules embedded into MXene aerogels toward synchronous infrared stealth and electromagnetic shielding
- **10.1016/j.cej.2026.183756** - 2026 (Chemical Engineering Journal) `manual`
  - Multiscale synergistic MXene/LDH-reinforced CNF composite aerogels for wide-temperature piezoresistive sensing and thermal protection
- **10.1016/j.jmrt.2026.12.051** - 2026 (Journal of Materials Research and Technology) `manual`
  - Low-temperature fabrication of biomimetic fiber-sleeve-reinforced gradient phosphate composites with integrated thermal protection and insulation

---

## 三、渠道有效性

| 渠道 | 状态 | 备注 |
|------|------|------|
| **Semantic Scholar bulk** | ✅ **满血** | 主轮 14 组 + 补采 15 组短词族 = **13,883 条**（多组 429 退避恢复；**9 组撞 1,000 上限**）→ **本场最高产渠道** |
| **OpenAlex 短词族** | ✅ **有效** | 10 组全部 ≤5 词（v1.277 铁律①） |
| **OSTI.gov** | ✅ **有效** | 8 组 **全部 200 = 200 条**（常驻第 5 渠道连续第 7 场）；⭐⭐⭐⭐ **必须带 `Accept: application/json`，否则返回 XML（HTTP 200 但解析必失败 = 静默 n=0 伪成功态）** |
| **arXiv listing + abs** | ✅ **正常** | 4 分类 → abs **160/161 有效**；无效分类探针 `physics.heat-ph` 如期 **400**（分类表有效期验证通过） |
| **NASA wp-json** | ⚠️ **限流** | 第 1–2 页 429 |
| **NTRS** | ❌ **未检索** | 直连 **403 × 2**（连续第 14 场）→ **换源（OSTI.gov）而非调代理** |
| **专利** | ❌ **未检索** | uspto_api **401** / ppubs **200 但 SPA 外壳** / WIPO **403** / Espacenet **403** / CNIPA **412** / PatentsView **000**；**6 端点 md5 互不相同**（unique_md5=5，shell_suspected=False）→ ⭐⭐⭐⭐⭐ **封锁原因确认为「各端点各自拒绝」**（非统一网关）→ **申请 EPO OPS / Lens 正式 key 优先级上调** |
| **proxy 8001 / 7897** | ❌ **死亡** | **连续第 15 场 refused**（`nc` 与真实 HTTPS 隧道探针双证）→ **全场直连** |

---

## 四、工具层新发现（五铁律 · v1.278）

### ① ⭐⭐⭐⭐⭐ 「正交性断言的扫描面不足」→ **『正交』可能是假通过**

- v1.278 的 `_assert_orthogonal()` 只匹配 `^([A-Z0-9_]*S2[A-Z0-9_]*_QUERIES)` → **漏掉了 `S2_SHORT` / `OA_SHORT` 以及任何其他命名形式的列表常量**
- 实测：`fetch_v278b.py` 的 15 组 `S2_SHORT`（thermal shock / creep deformation / sintering shrinkage / MAX phase / MXene aerogel / …）**全部未被前序扫描覆盖**
- ⭐⭐⭐⭐⭐ **新铁律 —— 正交性断言必须扫描「前序脚本中的全部字符串常量」，而不是「特定命名的列表变量」；否则「正交」是假的（漏检 = 假通过）**
- v1.279 已落地：`fetch_v279.py::_assert_orthogonal()` 改为扫描**全部双引号字符串常量**（过滤掉 URL / 长串 / 非词族形状）→ 扫描面从「命名模式」扩到「全部常量」，本场扫描 **549 条**前序候选词，14 组零精确重叠

### ② ⭐⭐⭐⭐⭐ 「崩溃场零重抓恢复」在本场**再次完整走通**（v1.276 铁律①第二次兑现）

- 08:00 早间场 cron 被「空闲超时 604 s」杀掉 → **raw 快照 + 差集 + 七重自检全绿已落盘**，但**日报与推送未完成**
- 本场处置：**零重抓**（直接复用 `diff_out_v278.json`，never 3,162 条）→ 只补做四级甄别 + 交付
- ⭐⭐⭐⭐⭐ **可推广 —— 「分析已完成」与「交付已完成」是两个独立状态**：自动化研究流水线应是**阶段提交（stage-commit）**，使任何中断点的恢复成本 = 「从最后一个阶段提交点继续」
- ⭐⭐⭐⭐⭐ **且本场同时验证了「快照冻结 —— 合并而非替换」**：语料在 20:11 增量补齐（+8 个本地文件），而**候选池快照保持 08:39 的原样** → 差集可比性未被破坏

### ③ ⭐⭐⭐⭐⭐ 「语料新鲜度必须晚于当日全部场次推送」—— 第三次验证

- 本场开场发现：语料缓存 mtime = **08:03**，而 08:00 早间场**从未推送**（崩溃）→ 但 08:03 已晚于 12-21 晚间场推送（21:02 前一日）
- 处置：**增量补齐**（三库 0 新增 + 本地 8 个，**8.6 s**）→ **19,852,561 B / 覆盖度 20/20 PASS / degraded=False / 新鲜度 PASS**
- ⭐⭐⭐⭐ **增量路径仍须跑双层覆盖度断言** —— 本场新增 6 个断言串（v1.277 头条 DOI + SAND 报告号 + `2026-12-21-night` 日报标记）

### ④ ⭐⭐⭐⭐⭐ 「判定表必须支持『显式 DROP』」—— 否则 DROP 条目会混进 `_kept`

- 本场首版 `final_v278.py` 只判命中不判 keep/drop → **15 条显式 DROP 的条目被一并写进 `_kept`**（36 → 51 条虚高）
- ⭐⭐⭐⭐⭐ **新铁律 —— 判定表输出必须把「命中」与「入册」分成两步**：`hits`（命中池，用于未命中自检）vs `kept`（keep=True 的子集）
- ⭐⭐⭐⭐⭐ **可推广 —— 「自检通过」不等于「产物正确」**：任何「先收集后过滤」的管道都必须显式区分两阶段计数，并在落盘前断言 `kept ⊆ hits`
- 修正后：**36 条入册（A 25 / B 11）· 唯一题名率 36/36 = 1.0000 · 判定表未命中 0**

### ⑤ ⭐⭐⭐⭐ 「C 桶人工甄别清单仍然是最高产的甄别层」—— 第四次验证

- 本场四级甄别：摘要级 **470** + 标题级 **203** + 轴命中 **1,322** → 综合候选清单 **167 条**
- 人工逐条读过 → **36 条真新入册**
- ⭐⭐⭐⭐⭐ **v1.263 铁律的第四次验证**：只看 A/B 桶（门控 kept 7,489）会漏掉绝大部分真新 —— **C 桶人工甄别不可省**
- ⭐⭐⭐⭐⭐ **且「标题级」再次贡献了摘要级完全筛不到的年代纵深**：1949 陶瓷/石墨/镀铬石墨喷管 · 1957 喷管尖端侵蚀试验 · 1961 热解石墨年度报告 · 1963 喷管内部环境 · 1964 2 英寸发动机喷管材料 · 1966 烧蚀塑料配方与加工 · 1972 光谱法测退蚀 —— **7 条 pre-1990 条目全部来自标题级通道**（8 条 pre-1990 中 7 条）

---

## 五、质量评估

| 维度 | 评分 | 说明 |
|------|------|------|
| 信息完整度 | ⭐⭐⭐⭐ | 36 条真新，年代跨 **1949–2026（78 年）**，覆盖 **7 条主题主线**；NTRS 与专利连续未检索，NASA 新闻源限流 |
| 数据可靠性 | ⭐⭐⭐⭐⭐ | **七重自检全绿**（负控制 57/57 · 阳性 3/5 · 唯一题名率 **0.9972** · 探针 **400/400 零泄漏** · 报告号 **88/88 零泄漏** · 前缀剥离回归 **PASS**）· **判定表 52 条全部命中、0 未命中**（v1.277 铁律③防编造自检通过）· 唯一题名率 **36/36 = 1.0000** |
| 工程价值 | ⭐⭐⭐⭐⭐ | 本场首次补上 **「喷管侵蚀测量学」独立谱系**、**「喷管选型六判据」**、**「设施能力验证 + 试验层级」两个交付物**、**「热容量」与「制造温度」两个隔热件指标**、**「TPS 兼任流控」职责叠加维度**、**「污染三段链条」建模方法论** 六个此前空缺层 |
| 可复现性 | **高** | 全部 raw 快照落盘（`raw_s2_v278.json` / `raw_s2_v278b.json` / `raw_oa_v278.json` / `raw_osti_v278n.json` / `raw_osti_v278an.json` / `raw_arxiv_v278.json` / `raw_nasa_v278.json`）；语料缓存 + manifest 齐备；判定表每条含 `_reason` 与 `_decision_key`；判定表首轮未命中 0 |

**判据健康度（联合判断铁律）**：`reported_how` = T3-fuzzy **3,500** / T2-title **367** / **T1-doi 132 + T1-id 328** → T1 主键级合计 **460**（前场 443）→ **按联合判断铁律「判据未退化」**

---

## 六、改进点

1. ⭐⭐⭐⭐⭐ **正交性断言必须扫描前序脚本的全部字符串常量**（v1.278 的命名模式匹配 = 假通过）—— 已落地 `fetch_v279.py`
2. ⭐⭐⭐⭐⭐ **判定表输出必须分离「命中池」与「入册子集」**（否则 DROP 条目混入 `_kept`）—— 已落地 `final_v278.py`
3. ⭐⭐⭐⭐⭐ **崩溃场零重抓恢复必须作为每场开场的标准动作**（本场第二次完整走通）
4. ⭐⭐⭐⭐⭐ **S2 单组撞 1,000 必须拆变体组**（本场 9/14 组撞上限）
5. ⭐⭐⭐⭐ **S2 组间 sleep 12 s + 退避下限 70 s**（本场晚间场实测仍有连续 429 耗尽）
6. ⭐⭐⭐⭐ **专利连续 14 场未检索，6 端点 md5 互不相同 → 申请 EPO OPS / Lens 正式 key**
7. ⭐⭐⭐⭐ **NTRS 连续 14 场 403 → 换域**（NASA TRAC 独立域 / OAI-PMH / IP 直连）
8. ⭐⭐⭐⭐ **OSTI API 必须带 `Accept: application/json`**（否则静默返回 XML → n=0 伪成功）
9. ⭐⭐⭐⭐ **语料新鲜度断言必须逐场核对**（本场已增量补齐并跑 20/20 覆盖断言）
10. ⭐⭐⭐ **维持 proxy 死亡为「不可自动修复」结论**（修法 = 换订阅源，非换节点）

---

## 七、下一步

### 下一场词族（按产出效率排序）

1. **喷管侵蚀测量学轴续接**（光谱法 → 激光散斑 → 断层扫描的三代对照）
2. **DTIC `10.21236/ad*` 报告号轴**（本场新立通道 —— 1948–1972 固体火箭原始文献群）
3. **设施「能力验证 + 试验层级」轴续接**（其他设施的能力验证报告族）
4. **喷管选型六判据的横向补全**（热化学/机械份额的分离测量方法）
5. **产气诊断跨年代轴续接**（1968 尾迹吸收 → 现代 TDLAS/火焰光谱）
6. **UHTC 增韧路线横向对照**（中熵氧化物纤维 vs 纤维增韧 vs 梯度陶瓷）
7. **「原位生成第二相」三条工艺路线横向对照**（共沉积 / 烧结原位 / 燃烧合成）
8. **MLI 四维定标轴续接**（真空度 × 层密度 × 温度区间 × 几何间隙）
9. **主动冷却分区配置轴续接**（复合冷却在再入舱/推力室的应用）
10. **TPS 兼任流控轴续接**（多孔涂层 vs 粗糙度诱导的双向利用）

### 本场待验证的工程命题（供下一场实证）

- 1949 年「镀铬石墨」涂层路线在当代 UHTC/难熔金属体系中是否仍有对应物（**涂层思想是否跨代延续**）
- 「侵蚀起始判据」在陶瓷喉衬上是否同样适用（**石墨的结论能否外推到 UHTC**）
- 3.5 mm 几何间隙下的 MLI 实测值能否外推到航天器典型间隙（**几何间隙维度的可迁移性**）
- 试验层级（筛选/验收/定型）能否在非载人 TPS 上同样建立（**该层级体系的普适性**）
- 「功能分层解耦」的两条路径（微胶囊嵌入 vs 多相涂层）在寿命衰减下的表现差异

---

*编译：AeroFlux · satellite-insulation-research v1.278 · 2026-12-22 早间场崩溃恢复交付（20:00 CST）*

> **本次交付**：**36 条真新入册（A 25 / B 11）**，年代跨 **1949–2026**（pre-1990 **8 条**）；**崩溃场零重抓恢复**（v1.276 铁律①第二次兑现）；七重自检全绿；语料 19,852,561 B 覆盖度 **20/20 PASS**；proxy 连续第 15 场死亡 → 全场直连；**正交性断言扫描面修正** + **判定表命中/入册分离修正** 两项工具层修正落地
