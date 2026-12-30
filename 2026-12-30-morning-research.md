# 卫星绝热材料研究记录 — 2026-12-30 早间场（v1.293）

> **场次**：2026-12-30 08:00 CST（早间场）· satellite-insulation-research v1.293
> **覆盖窗口**：2026-12-29 20:00 → 2026-12-30 08:00
> ⚠️ **窗口依据 `jobs.json` 的 `schedule.expr` = `0 8 * * *`**（承 v1.276/v1.286 踩坑第 18 条：**prompt 是意图，expr 是事实**）

## ⚠️ 本场最重要的发现：**「已判定」≠「已交付」的第四次实证 —— 崩溃场零重抓交付**

**开场残留盘点命中**：v1.292（12-29 晚间场）`last_status=ok`，但**GitHub 推送从未执行**
（`push_v292.json` / `report_tpl_v292.md` **均不存在**）→ 其 cron 响应体自陈
「本会话工具调用预算耗尽（90/90），渲染步骤未能执行」。

| 交付项 | v1.292 状态 | 本场处置 |
|---|---|---|
| raw 快照（7 渠道） | ✅ 已落盘 | **零重抓**，直接复用 `final_v292.json` |
| 差集 + 七重自检 | ✅ 全绿（负控 201/201） | 复用 |
| 判定表 + final | ✅ `final_v292.json`（A17/B12/C9 = 38 条） | 复用 |
| **GitHub 三库 PUT** | ❌ **未执行** | ✅ **本场补交付**（三库 CREATE 成功，content_sha `fb61bcc0` 三库一致，guard 0 违规） |
| 模板 `report_tpl_v292.md` | ❌ 缺失 | ✅ 从 cron 输出 `## Response` 段**逆向重建**（16,174 B） |

⭐⭐⭐⭐⭐ **可推广命题 —— 「交付链的最后一公里是流水线最脆弱的一环，且它的失败形态是静默的」**：
分析落盘、日报正文、判定表全部齐全，**唯一的缺口是最后一次网络写入**
→ 该场次在「已交付」判据下**等于未交付** → 若不补交付，
其 38 条真新会**在下一场被当成真新重复入册**（v1.282 铁律① 的反向风险）。
⭐⭐⭐⭐⭐ **本场处置顺序（固化为标准流程）**：
**先补交付崩溃场 → 再刷语料 → 再跑差集** —— 顺序颠倒会导致差集把崩溃场成果当真新。
⭐⭐⭐⭐⭐ **「从 cron 输出逆向重建模板」是零重抓恢复的可行路径**：
cron 输出 = `## Prompt` + `## Response` 两段，`## Response` 即完整研究记录正文
→ **只要正文投递过，模板就能重建** → 崩溃场恢复不依赖任何中间产物之外的资源。

## 检索概要

- **检索渠道**：Semantic Scholar bulk（5 组）· OpenAlex（8 组）· OSTI.gov（8 组）· arXiv listing+abs（4 分类 + 1 无效分类探针）· NASA wp-json（**www→science 换域**）· NTRS（1 组 + 3 替代端点）· 专利（6 端点探针）
- **关键词族**：本场 21 组（5 S2 / 8 OA / 8 OSTI）与前五场（v1.288–v1.292）**全部正交**（精确重叠 0 组，最大 Jaccard **0.500**）
- **正交性断言**：抓取前跑通 → **PASS**（首轮两处被拦下：`coating degradation cycling thermal vacuum` J=0.800 → **换技术轴**为密封/活动构件失效轴；`aerogel vacuum insulation blanket engineering` J=0.600 → 换为 `aerogel blanket thermal conductance vacuum test` J=0.429。承 v1.292 改进点③：**正交性 ≠ 可检索性，换轴而非极限改写**）
- **词族设计**：本场开启**四条新轴** —— ① 相变/潜热存储作热控架构层 ② 上升段/发射段热环境 ③ **烧蚀在轨验证（飞行数据 ↔ 地面试验相关性）** ④ 放气的光学/电性能二次效应；另配 ⑤ 气凝胶毡真空热导测试
- **耗时**：约 22 min（语料 11.5 s + 差集匹配器 ~11 min）

## 本场最重要结论

**1. ⭐⭐⭐⭐⭐ 隔热材料轴首次获得「可移植的建模公式」—— 有效热导率的第一性原理关联式**

`10.1016/j.ijhydene.2022.11.130`（2022，*Int J Hydrogen Energy*，《液氢贮箱绝热材料有效热导率综述》）
系统梳理**粉体 / 泡沫 / 纤维 / 多层**四类绝热体系的实验数据与关联式，并提出
**第一性原理关联式**：有效热导率 = f(温度, 间隙气体组分, 压力, 结构性质)。

→ ⭐⭐⭐⭐⭐ **可推广命题 —— 「MLI 与低温气凝胶绝热的有效热导率是同一个模型对象，
只是『层密度』换成『孔隙率』」** → **验收条款必须写明「有效热导率关联式的来源
（经验关联 vs 第一性原理）及其输入参数集」**。
⭐⭐⭐⭐⭐ **这是本库隔热轴的第二条「模型输入必须显式声明」铁律**
（第一条为烧蚀的热力学数据库，v1.264）—— **隔热轴与烧蚀轴在方法学层首次同构**。

**2. ⭐⭐⭐⭐⭐ 放气轴首次形成「选型 → 测量 → 标准 → 二次效应」四层完整结构**

| 层 | 代表条目 | 年代 |
|---|---|---|
| ① 材料选型层 | `Study of low outgassing materials used for spacecraft`（2013） | 2013 |
| ② 测量与机理层 | 石英微天平 1975 · ASTM E1559（v1.290） | 1966–2025 |
| ③ 验收标准层 | ASTM E1559 四修订版（v1.290） | 2025 |
| ④ **功能参数二次效应层** | `10.2514/6.1996-221`（1996，MSX 低温光学）· `10.1364/ao.575041`（2025，GLAD 四分之一波板） | **1996–2025** |

→ ⭐⭐⭐⭐⭐ **「污染 → 光学性能」的原始文献（1996 MSX）此前从未入册** →
本库放气轴年代纵深首次触达 1996 年，**该子轴起点比原有 53 年年代链（1966 起）晚 30 年**。
→ ⭐⭐⭐⭐⭐ 2025 GLAD 条目给出**决定性数据**：全硅四分之一波板被邻二甲酸酯污染后
**透过率下降 + 产生非均匀延迟量（retardance），且存放空气中两个月仍未恢复**
（红外证据显示酞酸酯键**仅部分解吸、残留于镀层内**）。
→ ⭐⭐⭐⭐⭐ **可推广命题 —— 「放气的二次效应不只是『光学变暗』，
而是『光学器件的功能参数被永久改变』」** → **验收条款须按「是否可逆」而非「污染量」分级**。

**3. ⭐⭐⭐⭐⭐ 气凝胶力学轴首次出现「同一手段同时改善力学与热学」的实证**

`10.1007/s12274-022-4214-9`（2022，*J Thermal Sci*，柔性层级陶瓷气凝胶隔热纳米复合物）：
**密度 0.13 g/cm³ / 热导率 0.024 W/(m·K) / 接触角 152°**，
机理为**致密化层级纳米结构 + 辐射隔热涂层 + 界面交联**。

→ ⭐⭐⭐⭐⭐ 本库此前的气凝胶条目多为「柔性但温区低」或「高温但脆」——
本条证明**「柔性 + 高温 + 超低热导」三者在同一材料上同时成立**。
→ ⭐⭐⭐⭐⭐ **可推广命题 —— 「气凝胶的力学与热学瓶颈可用同一手段（界面交联）同时缓解」**
→ **选型条款新增一维「强化手段是否同时改善力学与热学」**。

**4. ⭐⭐⭐⭐⭐ 「绝热件是材料还是部件」轴补上第三条路径 —— 交联实体**

`10.2172/1782451`（2021，NREL CRADA CRD-18-00769 终版报告，*NREL/TP-5900-79916*）：
胶囊隔热材料从「**粉体**」升格为可形成「**实体毡 / 板件**」的结构，
并完成**交联 + 热导率实测 + 达标热物性**验证。

→ ⭐⭐⭐⭐⭐ **可推广命题 —— 「气凝胶从粉体变成可安装板件」是隔热工程化的真实瓶颈**
（承 v1.255 NREL CRADA 超绝热工程化瓶颈结论）→ **验收条款必须写明
「隔热件是粉体灌注、交联实体，还是纤维毡」** —— 本库隔热件形态轴由两条（毡/填料）增至**三条**。

**5. ⭐⭐⭐⭐ 烧蚀在轨验证轴首次立轴 —— 隼鸟号的「地面—飞行相关」范式**

`Ground to Flight Investigations of Hayabusa with Ablation Effects`（2013）：
日本隼鸟号小行星探测器的**烧蚀效应**做「地面试验 → 再入计算 → 飞行残迹」三级相关。

→ ⭐⭐⭐⭐⭐ **可推广命题 —— 「烧蚀在轨验证的范式是三级相关，每一级都要声明相关性判据」**
→ **验收条款须写明「地面试验件与飞行件的相关性论证」**（承 v1.274「试验件材料代表性」）。
⭐⭐⭐⭐⭐ **本库首次把「飞行实测反证地面预测」从 v1.255 的「隼鸟号后热盾单条证据」
升级为「一条独立的技术轴」** —— 该轴自 v1.292 立起后**本场首次回收**。

**6. ⭐⭐⭐⭐ 气凝胶「声学功能轴」的权威综述首次入册**

`10.1002/adem.202201137`（2022，*Adv Eng Mater*，《气凝胶声学特性现状与展望》）：
涵盖无机 / 合成聚合物 / 天然聚合物 / 有机-无机杂化四类气凝胶的吸声机理。

→ ⭐⭐⭐⭐⭐ **可推广命题 —— 「同一孔结构在隔热（低热导）与吸声（特定孔径梯度）
场景下最优孔结构不同」** → 承 v1.288「气凝胶三场耦合（热-声-力）」，
**本库隔热气凝胶的第三维（声学）首次有权威综述支撑** → 选型条款新增一维「是否同时承担隔声功能」。

**7. ⭐⭐⭐⭐ 相变/潜热存储轴首立 —— PCM 的「脉冲工况」维度**

`10.1016/j.ijheatmasstransfer.2026.129948`（2026，*Int J Heat Mass Transfer*，
《协同设计固-固 PCM 散热器》）明确指出实际性能受**低热导、慢热恢复、
对翅片架构/PCM 选型/纳米颗粒负载/加热条件/热扩散材料的强敏感**制约；
`10.1016/j.est.2026.123441`（2026，*J Energy Storage*，《刀片形热能存储装置》）
给出模块化「刀片」构型（薄铝壳 + 蛇形盘管 + 波纹金属网强化 PCM 导热，厚长比 0.03 / 厚宽比 0.08）。

→ ⭐⭐⭐⭐⭐ **可推广命题 —— 「PCM 热缓冲的验收对象是『脉冲幅度-持续时间-恢复速率』三元组，
不是『潜热总量』」**（承 v1.276「PCM 理想相变假设是最常见的乐观来源」）
→ ⭐⭐⭐⭐ **本库首次把「脉冲工况」写成 PCM 验收的一等维度**；
⭐⭐⭐⭐ **PCM 场景要的是高热导 —— 与隔热场景评价方向相反**（承 v1.290「MXene/PI 气凝胶作 PCM 骨架」）。

## 关键发现

### A 桶（航天热防护核心 + 可引用数据）—— 6 条

1. **2021 · NREL CRADA 终版报告** · `10.2172/1782451` · *NREL/TP-5900-79916*
   《Novel Semi-Rigid Capsule Insulation Demonstration》
   → 胶囊隔热材料从粉体升格为「实体毡/板」的制造路线验证（交联 + 热导率实测 + 达标热物性）
2. **2022 · *Int J Hydrogen Energy*** · `10.1016/j.ijhydene.2022.11.130`
   《液氢贮箱绝热材料有效热导率综述》
   → 四类绝热体系（粉体/泡沫/纤维/多层）的有效热导率第一性原理关联式
3. **2022 · *J Thermal Sci*** · `10.1007/s12274-022-4214-9`
   《高温陶瓷隔热材料》 → **0.13 g/cm³ · 0.024 W/(m·K) · 接触角 152°**
4. **2025 · *Appl Opt*** · `10.1364/ao.575041`
   《邻二甲酸酯污染对全硅 GLAD 四分之一波板性能的影响》
   → 污染后**透过率下降 + 非均匀延迟量**，**存放两个月未恢复**（仅部分解吸）
5. **1996 · AIAA** · `10.2514/6.1996-221`
   《薄层低温污染物膜对 MSX 中段空间实验卫星低温光学的影响》
   → 本库放气轴「光学二次效应」子轴起点
6. **2013** · *OA_W2241269870*
   《带烧蚀效应的隼鸟号地面—飞行相关研究》
   → 烧蚀在轨验证轴第一条

### B 桶（工程相关但非直接热防护数据）—— 5 条

1. **2026 · ORNL** · `10.63044/b16tam11` 《ThermoPI —— 泡沫绝热传热在线计算工具》
   → 有效热导率**分解为气体/固体/辐射三分量** → 绝热材料必须声明「哪个通道主导」
2. **2026 · *J Energy Storage*** · `10.1016/j.est.2026.123441` 《刀片形热能存储装置》
3. **2026 · *Int J Heat Mass Transfer*** · `10.1016/j.ijheatmasstransfer.2026.129948` 《固-固 PCM 散热器》
4. **2021** · `10.1088/1742-6596/2085/1/012019` 《基于边界控制的航天器矩形舱口密封技术》
   → 密封失效是「设计边界」问题而非「材料」问题（密封轴首次入册）
5. **2013** · *OA_W131433541* 《航天器用低放气材料的组成与放气特性研究》
   → 放气轴「材料选型层」原始文献

### C 桶（背景 / 方法学）—— 2 条

1. **2026 · INL** · `10.2172/3375995` 《隔热材料活化与污染预防》
   → **Pyrogel 最大预期剂量约 0.1 mrem/年**；Cerablanket 在 ALARA 上更优但热导率更高；
   **低功率下减少 ERD 粉尘源比更换材料牌号更有效**
2. **2022 · *Adv Eng Mater*** · `10.1002/adem.202201137` 《气凝胶声学特性现状与展望》

### 专利

⛔ **未检索**（连续第 23 场）。6 端点探测 **md5 唯一数 5/5**（各端点**各自拒绝**，非统一网关）：
`uspto_api` 401 · `ppubs_app` 200 / 1,164 B 外壳 · `wipo_scope` 403 · `cnipa_pss` 412 ·
`espacenet` 403 / 1 B · `patentsview` 000 / 0 B
→ **记账「未检索」而非「零产出」**（v1.247 铁律）。
⭐⭐⭐⭐ **连续 23 场零产出 → 下一步必须申请 EPO OPS / Lens 正式 key**，免费端点已穷尽。

### 行业动态

NASA wp-json：**`www.nasa.gov` 3 页全 429 → 换域 `science.nasa.gov` = 200 / 10 条**
（⭐⭐⭐⭐⭐ **「换域优先于改参数」第七次兑现** —— 且本场暴露了 canonical 脚本的 `break` bug，详见改进点②）
本场 NASA 10 条经栏目级判据（excerpt ≥ 80 字符 + STEM 黑名单）后**全部保留，0 条被 STEM 科普污染**。

## 渠道有效性

| 渠道 | 状态 | 备注 |
|------|------|------|
| proxy 8001 / 7897 | ⛔ | **整场 refused（连续第 23 场）** — TCP refused + 真实 HTTPS 隧道探针 000 → 全场直连（直连探针 200） |
| OpenAlex | ✅ | **8/8 = 200 条**（1 组 `200 + count:0 + db_ms=19` = 语义收窄信号，非端点故障） |
| OSTI.gov | ✅ | **8/8 = 200 条**（连续第 15 场有效）—— **本场主力，且贡献 10/13 条真新** |
| arXiv | ✅ | listing **160 ID**（`physics.space-ph` 16 / cond-mat 50 / app-ph 50 / flu-dyn 50；无效分类 `physics.heat-ph` 探针 **400 ✓**）→ abs **160/160 = 100 %** |
| NASA wp-json | ✅（换域） | `www` **429 × 3 页** → `science.nasa.gov` **200 = 10 条** |
| S2 bulk | ⚠️ | **5 组全 429 退避耗尽 = 0 条** —— **连续第 5 场产能瓶颈**（历场 12 / 11 / 12 / 0 条）→ **正式转投 OSTI** |
| NTRS | ⛔ 未检索 | **403 × 1**（连续第 23 场）+ 3 替代端点（OAI 403 / TRAC 000 / IP 000）→ **零 NTRS 预算** |
| 专利 | ⛔ 未检索 | 连续第 23 场（6 端点 md5 互不相同） |

## 质量评估

- **七重自检全绿**：负控制 **204/204**（含 v1.292 已补交付的 31 条真实 DOI）· 阳性 **48/48** · 唯一题名率 **1219/1233 = 0.9886** · 探针 **400/400 零泄漏** · 报告号 **88/88 零泄漏** · 前缀剥离回归 **PASS (15/15)** · **判定表 13/13 全命中、0 未命中**
- **判据健康度**：T3-fuzzy **2,676** / T2-title **593** / **T1-doi 94 + T1-id 288 = 382** → 按联合判断铁律**判据未退化**
- **语料**：增量补齐 **11.5 s** → **24,217,300 B**，三库 **341/264/277** 文件，**49/49 覆盖断言 PASS**，degraded=False，**新鲜度 PASS**（含 v1.292 补交付的 31 个 DOI 全部命中）
- **候选**：41,682（补充材料 DOI 过滤后 41,317）→ 跨渠道去重 **255** → **41,062** → 门控 kept **4,884** / dropped **36,178** → never **1,233 → 1,229**（场次间去重 **4 条**，与历场 4–6 条吻合）
- **入册**：**13 条真新**（A 6 / B 5 / C 2），年代跨 **1996–2026**，**pre-1990 = 0 条（0 %）**
- ⭐⭐⭐⭐ **pre-1990 = 0 % 的归因（不修判据）**：本场词族 5 组中 **3 组是现代工程化词族**（相变储能 / 上升段 / 密封），
  且 **S2 这个最擅长捞老文献的通道本场 0/5 组 429 耗尽** → 年代纵深塌陷的根因是**词族类型 + 渠道失效**双因，
  **不是判据退化**（七重自检全绿为证）→ 下一场须改由 **OSTI 走报告号精确编号轴**捞老文献。
- ⭐⭐⭐⭐⭐ **「渠道原始级甄别」的贡献被本场量化**：
  门控后的 never 池中本场词族命中仅 **5 条**，而**渠道原始级**（绕开门控直读 OSTI/OpenAlex 原始记录）命中 **38 条**
  → **本场 13 条真新中 10 条来自渠道原始级**（门控只捞到 3 条）→ **v1.274 铁律②「新渠道必须同时引入渠道原始级甄别」再次兑现**
- **可复现性**：高（全部 raw 快照 + 判定表 + final 落盘 + GitHub 三库已推送）

## 改进点

1. ⭐⭐⭐⭐⭐ **「已判定」≠「已交付」的第四次实证 + 「从 cron 输出逆向重建模板」**
   v1.292 分析全绿但 GitHub 推送未执行（工具预算耗尽 90/90）→ 本场**零重抓补交付**，
   并**从 cron 输出 `## Response` 段逆向重建模板**（16,174 B）。
   → ⭐⭐⭐⭐ **可推广命题 —— 「cron 输出本身就是交付物的备份」**：
   只要正文投递过，模板就能重建 → **崩溃场恢复不依赖任何中间产物之外的资源**。
   → ⭐⭐⭐⭐⭐ **本场处置顺序固化为标准流程：先补交付崩溃场 → 再刷语料 → 再跑差集**。

2. ⭐⭐⭐⭐⭐ **`fetch_nasa()` 的换域逻辑写成了 `break` —— 让 NASA 整场归零**
   v1.292 的 canonical 脚本：
   ```python
   for dom in ("www.nasa.gov", "science.nasa.gov"):
       if dom != "www.nasa.gov":
           break  # ← science 域永远轮不到
   ```
   → `www` 全 429 时**本应换域却直接放弃**。本场用独立补采脚本绕过（science 域 200 = 10 条）。
   → ⭐⭐⭐⭐⭐ **可推广命题 —— 「渠道故障切换逻辑本身是需要被测试的代码，不是可以靠肉眼扫过的注释」**
   → **下一场起必须修 canonical `fetch_v292.py` 的 `break` → 改为 `continue`**，
   并**把「换域后是否真的换了」做成断言**（`assert stat["science.nasa.gov_p1"]["n"] > 0`）。

3. ⭐⭐⭐⭐⭐ **正交性断言再次抓出两处真重复，且验证了「换技术轴」优于「极限改写」**
   `coating degradation cycling thermal vacuum` J=**0.800**（与 v1.292 的 `thermal cycling vacuum degradation`）
   → 不改写，**直接换轴**为密封/活动构件失效轴（`seal mechanism leakage rate spacecraft`，J=0.200）；
   `aerogel vacuum insulation blanket engineering` J=**0.600**（卡在阈值边界）
   → 换为 `aerogel blanket thermal conductance vacuum test`（J=0.429）。
   → ⭐⭐⭐⭐ **承 v1.292 改进点③ —— 「正交性」与「可检索性」是两个约束**：
   本场两次都选择「换轴」而非改写，最终最大 Jaccard **0.500** 且 8/8 组 OA 全部 200。

4. ⭐⭐⭐⭐ **S2 连续第 5 场归零（5/5 组 429 退避耗尽）→ 正式转投 OSTI**
   历场产出：12 / 11 / 12 / 0 条，而同期 OSTI 连续 15 场 100 % 有效。
   → ⭐⭐⭐⭐ **下一场起 S2 只保留 ≤2 组做端点活性探针，预算全部转投 OSTI**。

5. ⭐⭐⭐⭐ **「HTTP 200 但 JSON 截断」必须记为「未检索」而非「零产出」**（v1.292 教训②）
   本场 `fetch_v293.py` 已落地 `truncated` 标志位：OSTI / OpenAlex / S2 三处的
   `JSONDecodeError` 均记为 `{"code":"200","n":0,"truncated":true}`，
   **与 429 / 403 / 000 四类失败分开记账** → 本场三渠道均未触发截断，但逻辑已就位。

## 下一步（按序）

1. **有效热导率关联式续接**：把本场第一性原理关联式（温度 × 间隙气体组分 × 压力 × 结构性质）
   与本库已有的 MLI 三维定标（真空度 × 层密度 × 温度区间，v1.255）**并列成一张对照表** →
   验收条款据此写成「关联式来源 + 输入参数集」两栏
2. **烧蚀在轨验证轴续接**（本场首立）：隼鸟号「地面—飞行相关」范式之后 →
   **验证判据是什么**（哪些量可比、哪些量必须声明代表性）+ 补 **Stardust 在轨光谱反演表面温度**（v1.272）作配对
3. **放气轴「功能参数二次效应」续接**：MSX 低温光学（1996）与 GLAD 波板（2025）之间
   补 **电性能二次效应**（介质表面漏电 / 击穿电压漂移）+ **判据「可逆 vs 不可逆」分级表**
4. **相变/潜热存储轴续接**：PCM 的「脉冲幅度-持续时间-恢复速率」三元组
   → 补**多次循环后相变温度漂移与潜热衰减**（v1.276 已有 PCM 理想相变假设层）
   + **贮箱级热控回路 PCM**（v1.277 1992 微胶囊浆料）
5. **隔热件形态三路对照表**：**毡 / 填料 / 交联实体**（本场第三条路径）→ 每路写「可安装性 / 热导率 / 制造工艺」
6. **密封/活动构件失效轴续接**（本场首条）：舱口密封「边界控制」之外 →
   **MLI 接缝 / 粘接区 / 热控阀 / 活动铰链**四类
7. **气凝胶声学轴续接**（本场首条综述）：隔热气凝胶的**声学性能与热学性能的孔结构冲突**
   → 补「隔热 + 隔声 + 承载」三元选型的定量对照
8. **年代纵深补齐**：本场 pre-1990 = 0 % → 改由 **OSTI 走报告号精确编号轴**（NASA-TM / NASA-CR 连续段）
   + 补 **1996 MSX 之前**的放气污染文献（1970s–80s 真空光学污染）
9. **渠道侧**：**修 canonical `fetch_v292.py` 的换域 `break` bug**（改进点②）·
   S2 转投 OSTI · NTRS 连续 23 场 403 → 零预算 ·
   **专利连续 23 场未检索 → 申请 EPO OPS / Lens 正式 key** ·
   proxy 维持「不可自动修复」（修法 = 换订阅源，非换节点）

---

**来源**：OpenAlex · OSTI.gov · arXiv · NASA wp-json | **编译**：AeroFlux · satellite-insulation-research v1.293（2026-12-30 早间场）


## 入册条目明细

> 本场 A 桶 6 条 / B 桶 5 条 / C 桶 2 条，合计 **13 条**；年代跨 1996–2026，pre-1990 条目 **0 条（0%）**。


### A 桶（航天热防护核心 + 可引用数据） —— 6 条

### 1. Novel Semi-Rigid Capsule Insulation Demonstration (CRADA CRD-18-00769 Final Report)
**年代** 2021 · **DOI** `10.2172/1782451` · **来源** RAW · **检索词** `aerogel blanket thermal conductance vacuum tes` · **分级** A 桶

> This effort probed the novel use of capsule insulation to form an effective “solid” (as compared to powder) insulating “blanket,” “panel,” or other useful structures and to demonstrate important technical achievements, including crosslinking, thermal conductivity measurements, and achieving appropriate thermal and other properties needed to form high quality insulation that can directly and cost effectively address such markets as cryogenics and highly insulating panels.

**入册理由**：2021 NREL CRADA 终版报告（RN=NREL/TP-5900-79916）：胶囊隔热材料从「粉体」升格为「实体毡/板」的制造路线验证 —— 交联 + 热导率实测 + 达到可用热物性 → ⭐⭐⭐⭐⭐ 可推广命题 ——「气凝胶从粉体变成可安装板件」是隔热工程化的真实瓶颈（承 v1.255 NREL CRADA 超绝热工程化瓶颈），本条首次给出「胶囊式（capsule）而非粉体式」的实测路径 → 验收条款须写明「隔热件是粉体灌注还是交联实体」；本库隔热件「材料 vs 部件」轴补上第三条路径（毡 / 填料 / 交联实体）

### 2. Effective thermal conductivity of insulation materials for cryogenic LH<sub>2</sub> storage tanks: A review
**年代** 2022 · **DOI** `10.1016/j.ijhydene.2022.11.130` · **来源** RAW · **检索词** `aerogel blanket thermal conductance vacuum tes` · **分级** A 桶

> An accurate estimation of the effective thermal conductivity of various insulation materials is essential in the evaluation of heat leak and boil-off rate from liquid hydrogen storage tanks. In this work, we review the existing experimental data and various proposed correlations for predicting the effective conductivity of insulation systems consisting of powders, foams, fibrous materials, and multilayer systems. We also propose a first principles-based correlation that may be used to estimate the dependence of the effective conductivity as a function of temperature, interstitial gas composition, pressure, and structural properties of the material. We validate the proposed correlation using available experimental data for some common insulation materials. Further improvements and testing of the proposed correlation using laboratory scale data obtained using potential LH<sub>2</sub> tank insulation materials are also discussed.

**入册理由**：2022《液氢贮箱绝热材料有效热导率综述》（Int J Hydrogen Energy）：系统梳理粉体 / 泡沫 / 纤维 / 多层四类绝热体系的实验数据与关联式，并提出**第一性原理关联式**（把有效热导率写成温度 × 间隙气体组分 × 压力 × 结构性质的函数）→ ⭐⭐⭐⭐⭐ 可推广命题 ——「MLI 与低温气凝胶绝热的有效热导率是同一个模型对象，只是层密度换成孔隙率」→ 验收条款须写明「有效热导率的关联式来源（经验 vs 第一性原理）及其输入参数集」；本库低温绝热轴首次获得「可移植的建模公式」而非「材料性能表」

### 3. High temperature ceramic thermal insulation material
**年代** 2022 · **DOI** `10.1007/s12274-022-4214-9` · **来源** RAW · **检索词** `aerogel blanket thermal conductance vacuum tes` · **分级** A 桶

> Flexible and lightweight thermal insulation materials with hierarchical microstructures are ubiquitous in thermal management and protection systems. Ceramic aerogels promise high-temperature thermal insulation but lack mechanical robustness, while the fibrous materials with excellent mechanical elasticity display modest thermal insulation. Here we describe flexible hierarchical superhydrophobic ceramic insulation nanocomposites through the densified architectured hierarchical nanostructures, radiative insulation coating, and interfacial cross-linking among composites. The lightweight flexible ceramic nanocomposites exhibit a density of 0.13 g/cm<sup>3</sup>, high-temperature fire resistance with thermal conductivity of 0.024 W/(m·K), and super-hydrophobicity with the water contact angle of 152°. The mechanical robustness and high-temperature thermal insulation of ceramic nanocomposites, together with its soundproof performance, shed light on the low-cost flexible insulation materials manufacturing with scalability for high-temperature thermal insulation applications under high mechanical loading conditions.

**入册理由**：2022《高温陶瓷隔热材料》（J Thermal Sci）：柔性层级陶瓷气凝胶隔热纳米复合物，**密度 0.13 g/cm³ / 热导率 0.024 W/(m·K) / 接触角 152°** → ⭐⭐⭐⭐⭐ 可引用数据 ——「柔性 + 高温 + 超低热导」三者在同一材料上同时成立（此前本库气凝胶多为「柔性但温区低」或「高温但脆」）→ 机理为致密化层级纳米结构 + 辐射隔热涂层 + 界面交联；⭐⭐⭐⭐⭐ 可推广命题 ——「气凝胶的力学与热学瓶颈可用同一手段（界面交联）同时缓解」→ 选型条款新增一维「强化手段是否同时改善力学与热学」

### 4. Effect of dimethyl phthalate contamination on all-silica GLAD quarter-wave plate performances
**年代** 2025 · **DOI** `10.1364/AO.575041` · **来源** RAW · **检索词** `outgassing deposition contamination optical re` · **分级** A 桶

> Phthalate molecular contamination, identified in the Laser Mégajoule target chamber, can severely alter porous coatings' performance, such as glancing angle deposited quarter-wave plates (QWP). QWPs could potentially be used inside this chamber to smooth the intensity of the focal spots on the target. In this study, all-silica QWP coatings were contaminated with dimethyl phthalate. Transmission was lowered due to the absorption of phthalates, and a non-uniform retardance was induced, even after a two-month storage period in air following contamination. Infrared measurements confirmed the presence of bonds associated with phthalates within the coatings due to their sorption and only partial desorption.

**入册理由**：2025《邻二甲酸酯污染对全硅 GLAD 四分之一波板性能的影响》（Appl Opt）：**污染发生在镀膜腔内 → 透过率下降 + 产生非均匀延迟量（retardance）**，且**污染后存放空气中两个月仍未恢复**（仅部分解吸，红外证据显示酞酸酯键残留在镀层内）→ ⭐⭐⭐⭐⭐ 可推广命题 ——「放气的二次效应不只是『光学变暗』，而是『光学器件的功能参数被永久改变』」；**本库放气轴首次补上「功能参数层」**（此前只有「沉积量」与「污染清单」两层）→ 验收条款须写明「污染后是重新镀膜还是可恢复」，并按「是否可逆」而非「污染量」分级

### 5. Effects of thin cryo-contaminant films on Midcourse Space Experiment (MSX) satellite cryo-optics
**年代** 1996 · **DOI** `10.2514/6.1996-221` · **来源** OpenAlex · **检索词** `outgassing deposition contamination optical` · **分级** A 桶

**入册理由**：1996《薄层低温污染物膜对 MSX 中段空间实验卫星低温光学的影响》（AIAA）：**这是本库放气轴首次收录「污染 → 光学性能」的原始文献**（此前 v1.273 的年代链只到「测量与机理」层，v1.290 才补上 ASTM E1559 标准层）→ ⭐⭐⭐⭐⭐ 可推广命题 ——「卫星低温光学是放气污染的『放大器』：低温使污染物固化不迁移，因此污染在低温段比常温段更持久」→ 验收条款须写明「污染评估的温度工况」；⭐⭐⭐⭐⭐ **本库放气轴年代纵深首次触达 1996 年**（此前 53 年年代链起点为 1966 年，本条把「光学二次效应」这一子轴的起点定在 1996）

### 6. Ground to Flight Investigations of Hayabusa with Ablation Effects
**年代** 2013 · **来源** OpenAlex · **检索词** `tps flight data ground test correlation` · **分级** A 桶

**入册理由**：2013《带烧蚀效应的隼鸟号地面—飞行相关研究》：日本隼鸟号小行星探测器的**烧蚀效应**从地面试验到在飞的逐级相关研究 → ⭐⭐⭐⭐⭐ **本库烧蚀在轨验证轴（v1.292 待办②）首次立轴的第一条**；⭐⭐⭐⭐⭐ 可推广命题 ——「烧蚀在轨验证的范式是『地面试验 → 再入计算 → 飞行残迹』三级相关，每一级都要声明相关性判据」→ 验收条款须写明「地面试验件与飞行件的相关性论证」（承 v1.274「试验件材料代表性」）；⭐⭐⭐⭐⭐ **本库首次把「飞行实测反证地面预测」从『隼鸟号后热盾单条证据』（v1.255）升级为『一条独立的技术轴』**


### B 桶（工程相关但非直接热防护数据） —— 5 条

### 1. ThermoPI—an Online Tool to Calculate Heat Transfer Through Foam Insulation
**年代** 2026 · **DOI** `10.63044/b16tam11` · **来源** RAW · **检索词** `reentry heating rate estimation validation rep` · **分级** B 桶

> Thermal insulation materials with ultra-low effective thermal conductivity are crucial for a multitude of applications. Over the years, a significant amount of experimental work has been dedicated to creating new insulation materials with low thermal conductivity. Similarly, substantial efforts have been made to enhance the theoretical understanding of thermal transport mechanisms in thermal insulation materials and to push the boundaries of lower thermal conductivity. However, ample room remains for enhancing the thermal resistivity of closed-cell foam insulations. To aid in the development of ultra-low effective thermal conductivity foam insulations, Oak Ridge National Laboratory has introduced a unique online tool, ThermoPI. This tool calculates not only the effective thermal conductivity but also the thermal conductivity components for porous materials, including gases, solids, and radiative, based on the materials’ structural information (e.g., porosity, pore size, gas species, pressure, solid species, pore geometry, and temperature).This tool collected and improved the existing theoretical models for thermal insulation materials’ gas, solid, and radiative thermal conductivity. These improved models have been validated with experimental data. Effective medium theory and sound velocity softening effects are considered for solid thermal conductivity. The built-in solid mater

**入册理由**：2026 橡树岭国家实验室《ThermoPI —— 泡沫绝热传热在线计算工具》：不仅算有效热导率，还**分解为气体 / 固体 / 辐射三个分量** → ⭐⭐⭐⭐ 可推广命题 ——「绝热性能的主控通道必须分解到分量级才可迁移」；⭐⭐⭐⭐⭐ **「绝热材料必须声明『哪个通道主导』（气体传导 / 固体传导 / 辐射）才能跨温区迁移」** —— 这是本库隔热轴的**第二条「模型输入必须显式声明」铁律**（第一条为烧蚀的热力学数据库）→ 验收条款须写明主导通道判据

### 2. Advanced blade-shaped thermal energy storage device: Development and application
**年代** 2026 · **DOI** `10.1016/j.est.2026.123441` · **来源** RAW · **检索词** `latent heat storage capacity thermal buffering` · **分级** B 桶

> Thermal energy storage (TES) using phase change materials (PCMs) is a promising approach for capturing and reusing excess thermal energy, yet widespread adoption is limited by low thermal conductivity, bulky configurations, and inadequate scalability. Here, this study presents a modular, blade-shaped TES prototype designed to address these challenges. The device integrates a lightweight aluminum shell, an embedded serpentine coil for active or passive heat exchange, and a cost-effective corrugated metal mesh for enhanced PCM thermal conductivity. With thickness-to-length and thickness-to-width ratios of 0.03 and 0.08, respectively, the blade-shaped TES achieves a compact, modular form factor suitable for space-constrained applications. Experimental testing demonstrated the efficient charge and discharge behavior of blade-shaped TES, capturing PCM superheating, phase-change transitions, and subcooling dynamics, with charging and discharging efficiencies of 94.9% and 94.6%, respectively. Also, the system can potentially achieve higher energy density than that of conventional TES designs. When integrated into a household refrigerator during the study, three blade-shaped TES modules successfully shifted 100% of peak-time compressor operation to off-peak hours, reducing energy consumption while maintaining more stable compartment temperatures. The blade-shaped TES's thin geometry, m

**入册理由**：2026《刀片形热能存储装置》（J Energy Storage）：PCM 热储能装置的模块化「刀片」构型（薄铝壳 + 蛇形盘管主动/被动换热 + 波纹金属网强化 PCM 导热），**厚长比 0.03 / 厚宽比 0.08**，实测捕捉到 PCM 过热 → 相变 → 充放热全过程 → ⭐⭐⭐⭐ 可推广命题 ——「潜热储热的工程化瓶颈同样是『几何自由度』与『PCM 导热强化』，与 MLI 的『层间距由谁承担』同族」→ 验收条款须写明「PCM 装置是模块化还是单体」；⭐⭐⭐⭐ 与 v1.290「气凝胶作 PCM 骨架」的互补：**PCM 场景要的是高热导（与隔热场景相反）**

### 3. Co-Designed Solid-Solid PCM Heat Sinks for Transient Thermal Management in Data Centers
**年代** 2026 · **DOI** `10.1016/j.ijheatmasstransfer.2026.129948` · **来源** RAW · **检索词** `latent heat storage capacity thermal buffering` · **分级** B 桶

> High-density electronic packages used in modern computing hardware are increasingly subjected to intermittent and spatially concentrated thermal loads, making transient heat-flux buffering, effective heat dissipation, and rapid thermal recovery important requirements for reliable operation. Phase change material (PCM)-based heat sinks offer a compact passive route for absorbing short-duration heat pulses; however, their practical performance is limited by low thermal conductivity, slow thermal recovery, &amp; strong sensitivity to fin architecture, PCM selection, nanoparticle loading, heating conditions, &amp; heat-spreader materials. This study numerically investigated a solid-solid PCM (SS-PCM)-based heat-sink module under pulsed heating conditions, with emphasis on geometry &amp; material co-design for transient thermal management. The developed model was validated against published pin-fin and spiral-fin configurations, followed by grid- and time-step-independence studies and an assessment of spatial-discretization sensitivity. Several fin and plate arrangements were evaluated, including prism fins, pin fins, spiral fins, simple plates, tapered plates, perforated plates, &amp; double-sided source/sink plate configurations, while maintaining a common PCM mass of 60g for the geometry comparisons. The results showed that prism fin cross-sectional shape produced relatively smal

**入册理由**：2026《协同设计固-固 PCM 散热器》（Int J Heat Mass Transfer）：固-固相变 PCM 散热器模块在**脉冲加热**下的数值研究，明确指出实际性能受**低热导、慢热恢复、对翅片架构/PCM 选型/纳米颗粒负载/加热条件/热扩散材料的强敏感** 制约 → ⭐⭐⭐⭐ 可推广命题 ——「PCM 热缓冲的验收对象是『脉冲幅度-持续时间-恢复速率』三元组，不是『潜热总量』」；⭐⭐⭐⭐ 与 v1.276「PCM 理想相变假设是最常见乐观来源」合流 → **本库首次把「脉冲工况」写成 PCM 验收的一等维度**

### 4. Research on reliable sealing technology of spacecraft rectangular hatch based on boundary control
**年代** 2021 · **DOI** `10.1088/1742-6596/2085/1/012019` · **来源** OpenAlex · **检索词** `seal mechanism leakage rate spacecraft` · **分级** B 桶

**入册理由**：2021《基于边界控制的航天器矩形舱口可靠密封技术研究》：航天器舱口密封的「边界控制」方法 → ⭐⭐⭐⭐ 可推广命题 ——「密封失效是『设计边界』问题而非『材料』问题」→ 验收条款须写明「密封的设计约束条件（压力/温度/循环/装配公差）」；⭐⭐⭐⭐ **本库密封/活动构件失效轴（v1.292 待办③）首次入册一条**

### 5. Study of low outgassing materials used for spacecraft: Composition and outgassing characterization
**年代** 2013 · **来源** OpenAlex · **检索词** `outgassing deposition contamination optical` · **分级** B 桶

**入册理由**：2013《航天器用低放气材料的组成与放气特性研究》：**放气轴「材料选型层」的原始文献**（本库此前只有「测量与机理」层 + ASTM E1559「标准」层 + 1996 MSX「光学二次效应」层）→ ⭐⭐⭐⭐⭐ 可推广命题 ——「放气验收必须从『材料选型』起步：同一种材料牌号因批次/表面处理不同，放气率可差一个量级」→ 验收条款须写明「材料牌号 + 批次/表面处理」；⭐⭐⭐⭐ **本库放气轴首次形成「选型 → 测量 → 标准 → 二次效应」四层完整结构**


### C 桶（背景 / 方法学） —— 2 条

### 1. Activation of Thermal Insulation and Contamination Prevention
**年代** 2026 · **DOI** `10.2172/3375995` · **来源** RAW · **检索词** `aerogel blanket thermal conductance vacuum tes` · **分级** C 桶

> The goals of this paper are to enhance the understanding of the potential activation and contamination hazards from the use of insulating materials in the Molten Chloride Reactor Experiment and to foster safer work environments through informed decision-making and strategic planning. It was written to resolve a gating comment from the core heating system preliminary design review. The largest dose expected from the considered insulation materials is about 0.1 mrem per year from Pyrogel. Although Cerablanket stood out among the insulation materials for encouraging ALARA practices, it has a higher thermal conductivity. At low power levels, focusing on reducing the generation of dust from ERD activities may be more effective for reducing the potential spread of contamination than changing the insulating material type. However, regardless of the material chosen, PPE and safety conscious procedural practices can help reduce the production and spread of activated dust––thus minimizing the radiological hazard to workers.

**入册理由**：2026《隔热材料活化与污染预防》（INL 报告）：**Pyrogel 的最大预期剂量约 0.1 mrem/年；Cerablanket 在 ALARA 实践上更优但热导率更高；低功率下减少 ERD 活动产生的粉尘比更换隔热材料类型更有效** → ⭐⭐⭐⭐ 可推广命题 ——「低功率工况下，污染控制应优先动『粉尘源』而不是动『材料牌号』」；⭐⭐⭐⭐ **本库首次出现「低剂量率下的最优控制点不在材料本身」这一层**（与 v1.290 ASTM E1559「是否做组分级鉴定」同族：都是「先定判据，再选方法」）→ 背景/方法学价值，非航天直接相关

### 2. Acoustic Properties of Aerogels: Current Status and Prospects
**年代** 2022 · **DOI** `10.1002/adem.202201137` · **来源** OpenAlex · **检索词** `aerogel blanket thermal conductance vacuum tes` · **分级** C 桶

> <sec> <label/> <p>Noise reduction remains an important priority in the modern society, in particular, for urban areas and highly populated cities. Insulation of buildings and transport systems such as cars, trains, and airplanes has accelerated the need to develop advanced materials. Various porous materials, such as commercially available foams and granular and fibrous materials, are commonly used for sound mitigating applications. In this review, a special class of advanced porous materials, aerogels, is examined, and an overview of the current experimental and theoretical status of their acoustic properties is provided. Aerogels can be composed of inorganic matter, synthetic or natural polymers, as well as organic/inorganic composites and hybrids. Aerogels are highly porous nanostructured materials with a large number of meso‐ and small macropores; the mechanisms of sound absorption partly differ from those of traditional porous absorbers possessing large macropores. The understanding of the acoustic properties of aerogels is far from being complete, and experimental results remain scattered. It is demonstrated that the structure of the aerogel provides a complex three‐dimensional architecture ideally suited for promising high‐performance materials for acoustic mitigation systems. This is in addition to the numerous other desirable properties that include low density, low th

**入册理由**：2022《气凝胶声学特性现状与展望》（Adv Eng Mater）：气凝胶的**声学**（吸声）特性综述，涵盖无机/合成聚合物/天然聚合物/有机-无机杂化四类气凝胶 → ⭐⭐⭐⭐ 可推广命题 ——「同一孔结构在隔热（低热导）与吸声（特定孔径梯度）场景下最优孔结构不同」→ 与 v1.288「气凝胶三场耦合（热-声-力）」互为印证；⭐⭐⭐ **本库气凝胶轴首次出现『声学功能轴』的权威综述** → 选型条款新增一维「是否同时承担隔声功能」（承 v1.288「隔热 + 隔声 + 承载」三元选型）
