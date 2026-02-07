# YUMM-1.7 细胞 DTP 耐药诱导与 PDO 类器官培养 / 下游分析标准化 Protocol

**实验逻辑**：YUMM-1.7 亲本细胞培养→DTP 耐药细胞诱导→YUMM-1.7-GFP FACS 分选→PDO 类器官铺板→PDO 传代 / 基质胶去除→mIHC/IF 耐药表型验证

***

## 1. 实验背景与研究整合思路

本实验以携带 BrafV600E 突变的 YUMM-1.7 小鼠黑色素瘤细胞为模型（该细胞系还携带 Cdkn2a-/-、Pten-/- 条件失活突变及 CreERT2 转基因，是耐药机制研究的经典工具），先通过**DTP（Drug-Tolerant Persisters，药物耐受持留细胞）诱导**建立耐药细胞亚群。

**PDO（Patient-Derived Organoids，患者来源类器官）** 模型 ——PDO 可保留亲本肿瘤的异质性与耐药表型，最后通过 mIHC/IF 检测耐药相关蛋白标记（如 SOX9、p-ERK）。



***

## 2. 试剂与耗材准备（含配方与预操作规范）

### 2.1 核心培养基配方（附实验依据）

| 培养基类型           | 具体配方                                                     | 适用场景                            |
| -------------------- | ------------------------------------------------------------ | ----------------------------------- |
| YUMM-1.7 完全培养基  | DMEM-F12 : Ham's F-12 = 1:1（该配比为细胞培养经典通用配方，可平衡 DMEM 的高营养与 Ham's F-12 的微量元素供给），添加 10% FBS（需经 0.22μm 滤膜过滤）、1% 青霉素 - 链霉素（P/S）、1%NEAA | YUMM-1.7 亲本细胞培养、DTP 诱导铺板 |
| PDO 基础培养基       | DMEM-F12（含 15mM HEPES 缓冲液，以维持 3D 培养环境的 pH 稳定） | PDO 清洗、短期维持（≤24h）          |
| PDO 类器官专用培养基 | DMEM-F12 基础培养基 + 生长因子（如 Wnt3a、R-spondin1、EGF，浓度参考试剂盒说明书） + 1% N - 乙酰半胱氨酸（NAC） + 10μM Y27632（ROCK 抑制剂，抑制 3D 培养中细胞凋亡） | PDO 长期培养、传代后复苏            |
| 细胞冻存液           | 1ml DMSO 冻存液 + 5ml YUMM-1.7 完全培养基（体积比 1平衡冻存保护效果与细胞渗透性） | YUMM-1.7 细胞株冻存保种             |
| NEAA                 | 非必需氨基酸溶液（Non-Essential Amino Acids Solution ,NEAA）包括**L-脯氨酸、L-丙氨酸、L-丝氨酸、L-天门冬酰胺、L-天门冬氨酸、L-谷氨酸和甘氨酸**7种非必需氨基酸，能有效改善细胞培养基配比，降低细胞培养时细胞自身生产非必需氨基酸的副作用，促进细胞增殖代谢，是细胞培养中常用的添加剂之一。 |                                     |

注：



* DMEM-F12:Ham's F-12=1:1 为 YUMM-1.7 细胞系专用推荐配方[(78)](https://aimg8.dlssyht.cn/u/2267216/ueditor/file/1134/2267216/1725333289436479.pdf)；

* 血清 0.22μm 过滤为细胞培养通用无菌操作要求，可去除血清中的杂质与潜在污染物[(18)](https://www.sigmaaldrich.com/CA/en/product/sigma/d8437)；

* PDO 类器官专用培养基添加 NAC 与 Y27632 为 3D 类器官培养的常规优化方案，可维持类器官活性与结构完整性[(67)](http://zhxhwkzz.xml-journal.net/article/doi/10.3760/cma.j.cn115610-20240527-00263)。

### 2.2 关键试剂与耗材



| 试剂 / 耗材                      | 规格 / 要求                                             | 用途                          |
| ---------------------------- | --------------------------------------------------- | --------------------------- |
| YUMM-1.7 细胞系                 | 贴壁生长，上皮细胞样                                          | 亲本细胞模型                      |
| YUMM-1.7-GFP 稳转株             | GFP 为 FACS 分选标志物                                    | 活细胞示踪与分选                    |
| Vemurafenib（PLX4032）         | DMSO 溶解，-20℃分装保存                                    | BrafV600E 抑制剂，诱导 DTP 耐药     |
| 基质胶（Matrigel）                | Growth Factor Reduced（GFR）型，-20℃分装（每管 100μl），避免反复冻融 | PDO 3D 支架                   |
| Organoid reagent（类器官基质胶去除试剂） | 无酶配方，4℃保存                                           | 去除 PDO 外基质胶（用于 mIHC/IF 前处理） |
| PDO 类器官消化液                   | 非动物源性酶混合液（如 Collagenase/Dispase）                    | PDO 传代时解离类器官团块              |
| Gibco 终止液                    | 含 10% FBS 的 DMEM-F12                                | 终止 PDO 消化反应                 |
| 0.22μm 滤膜                    | 一次性针头滤器                                             | 过滤血清、培养基                    |
| 细胞培养器皿                       | 60mm 培养皿（适配 240 万细胞铺板，加液量 10ml）、24 孔板（PDO 铺板）       | 细胞 / 类器官培养                  |
| 流式管                          | 5ml 无菌流式管，带 40μm 滤网帽                                | FACS 分选样本制备                 |

注：基质胶分装为通用优化操作，反复冻融会导致基质胶的生长因子活性下降，需分装为单次使用量[(51)](https://www.apexbt.com/downloader/document/K2932/Protocol.pdf)。

### 2.3 仪器设备



* 37℃、5% CO₂恒温培养箱

* 台式高速离心机（可设置 4℃、300g 离心参数）

* 超净工作台（无菌操作环境）

* 倒置显微镜（观察细胞贴壁、生长密度与培养基颜色）

* BD FACSAria Ⅲ 或同类流式细胞分选仪

* 体式显微镜（观察 PDO 形态与生长状态）



***

## 3. YUMM-1.7 细胞常规培养与冻存（DTP 诱导前置步骤）

### 3.1 细胞传代（标准化操作）

YUMM-1.7 为贴壁生长的上皮样细胞，常规传代参数需严格遵循细胞系特性：



1. **传代比例**：1:2 传代（细胞密度过高会加速营养消耗与代谢废物积累，过低则会延长细胞周期，1:2 为细胞健康状态下的最优比例）；健康状态下**2 天一传**（需严格遵循细胞系生长周期，避免密度过高或过低）[(78)](https://aimg8.dlssyht.cn/u/2267216/ueditor/file/1134/2267216/1725333289436479.pdf)。

2. **操作步骤**：

* 吸弃旧培养基，用 37℃预热的 PBS 清洗细胞 1 次（轻柔冲洗，避免吹落贴壁细胞）；

* 加入 0.25% 胰酶 - EDTA（覆盖细胞表面即可），37℃孵育 1-2min（镜下观察细胞变圆、间隙增大时立即终止）；

* 加入等体积 YUMM-1.7 完全培养基终止消化，轻柔吹打细胞（沿培养皿壁垂直方向吹打，避免产生气泡），形成单细胞悬液；

* 按 1:2 比例接种至新培养皿，补充新鲜完全培养基，置于 37℃、5% CO₂培养箱培养。

1. **关键注意事项**：胰酶消化时间需严格控制 —— 过度消化会破坏细胞表面蛋白（如 GFP 标记或耐药相关抗原），导致 FACS 分选或耐药表型检测偏差；消化不足则会形成细胞团块，影响传代均一性[(127)](http://mp.weixin.qq.com/s?__biz=Mzg2MjkwMDE5OQ==\&mid=2247484090\&idx=1\&sn=c68bcd717d6506107eb924853321da84\&scene=0)。

### 3.2 细胞复苏与状态监测



1. **复苏操作**：

* 从液氮罐中取出冻存管，立即置于 37℃水浴锅中快速解冻（1-2min，避免冰晶损伤细胞）；

* 用 70% 乙醇消毒冻存管外壁后，转移至超净工作台，将细胞悬液转移至 15ml 离心管；

* 加入 5ml 预温的 YUMM-1.7 完全培养基，轻柔混匀，300g、4℃离心 5min（低温离心可减少细胞应激损伤）；

* 弃上清，用 2ml 完全培养基重悬细胞，接种至 60mm 培养皿，补充培养基至 10ml，置于培养箱培养；

* 复苏后**每日观察细胞状态**：包括贴壁率（复苏 24h 后贴壁率应≥80%）、细胞形态（是否保持上皮样特征）、培养基颜色（以酚红为指示剂，浅黄色为适宜状态，黄色表示营养耗尽 / 代谢废物积累，需立即换液）[(78)](https://aimg8.dlssyht.cn/u/2267216/ueditor/file/1134/2267216/1725333289436479.pdf)。

1. **冻存操作**：

* 收集对数生长期细胞（细胞密度 70%-80%，此时细胞活性最高），300g、4℃离心 5min；

* 弃上清，用预冷的冻存液（1ml DMSO 冻存液 + 5ml 完全培养基）重悬细胞，调整细胞浓度至 1×10⁶-2×10⁶/ml；

* 将细胞悬液分装至无菌冻存管（每管 1ml），置于程序降温盒中，-80℃过夜后转移至液氮罐长期保存。



***

## 4. YUMM-1.7 细胞 DTP 耐药诱导（核心实验步骤）

### 4.1 铺板准备



1. **细胞准备**：取对数生长期的 YUMM-1.7 细胞，按常规方法消化、离心、重悬，计数调整细胞浓度至**24 万细胞 /ml**。

2. **铺板操作**：向 60mm 培养皿中加入 10ml 细胞悬液（总细胞量**240 万**，该密度适配 60mm 培养皿的生长面积，可保证细胞在加药前达到适宜汇合度），轻轻晃动培养皿使细胞均匀分布，置于 37℃、5% CO₂培养箱培养[(48)](https://www.liankebio.com/summary-of-cell-inoculation-amounts-in-various-well-plates-1361.html)。

3. **预实验建议**：正式诱导前需设置浓度梯度预实验（如 0.1μM、0.5μM、1μM、2μM），检测细胞存活率与耐药表型（如 SOX9 上调），以确定最优诱导浓度 —— 不同细胞系对 vemurafenib 的敏感性存在差异，预实验可避免浓度过高导致细胞全部死亡或过低无法诱导耐药[(92)](https://www.iesdouyin.com/share/video/7548670063592197433)。

### 4.2 加药诱导（严格遵循 “不换液” 要求）



1. **加药时机**：铺板**次日（24h 后）** 直接加药，**无需更换新鲜培养基**—— 更换培养基会稀释细胞分泌的细胞因子，同时改变药物浓度稳定性，干扰耐药持留细胞（DTP）的诱导过程[(138)](https://m.ebiotrade.com/newsf/2026-1/202601240847362622.htm)。

2. **药物浓度**：推荐使用**1μM vemurafenib**（适配 YUMM-1.7 的 BrafV600E 突变背景，为该细胞系 DTP 诱导的通用参考浓度；若需调整，需基于预实验结果）[(137)](https://www.cell.com/cms/10.1016/j.omto.2022.06.001/attachment/0ccd4e55-7985-4d1f-a9a9-3378d307e226/mmc1.pdf)。

3. **操作步骤**：

* 提前将 vemurafenib 储备液（DMSO 溶解，浓度 10mM）置于冰上解冻，用 YUMM-1.7 完全培养基稀释至工作浓度（1μM）；

* 沿培养皿壁缓慢加入稀释后的药物（避免直接冲击细胞），轻轻晃动培养皿使药物均匀分布；

* 继续置于 37℃、5% CO₂培养箱培养，期间每日观察细胞状态（耐药诱导期间细胞增殖会减慢，培养基颜色变化会延迟，需避免误判为细胞死亡）。

1. **诱导时长**：常规诱导 7-10 天，或待细胞存活率降至 30%-40% 时终止（此时耐药持留细胞比例最高）[(138)](https://m.ebiotrade.com/newsf/2026-1/202601240847362622.htm)。

### 4.3 耐药细胞验证（可选但推荐）

诱导结束后，可通过以下方式验证耐药表型：



* **CCK-8/MTT 实验**：检测细胞对 vemurafenib 的 IC50 变化（耐药细胞 IC50 应显著高于亲本细胞）；

* **qPCR/WB**：检测耐药相关基因 / 蛋白（如 SOX9、p-ERK）的表达变化（SOX9 上调是 YUMM-1.7 耐药的经典标志物）[(138)](https://m.ebiotrade.com/newsf/2026-1/202601240847362622.htm)；

* **YUMM-1.7-GFP 分选**：若使用稳转株，可通过 FACS 分选 GFP 阳性活细胞，富集高纯度耐药细胞亚群。



***

## 5. YUMM-1.7-GFP FACS 分选（用于 PDO 模型构建）

### 5.1 样本制备（严格无菌操作）



1. **细胞消化**：吸弃诱导后培养基，用 37℃预热的 PBS 清洗细胞 1 次；加入 0.25% 胰酶 - EDTA，37℃孵育 1-2min（镜下观察细胞变圆后立即终止）；加入等体积 YUMM-1.7 完全培养基终止消化，轻柔吹打形成单细胞悬液（吹打次数不超过 10 次，避免细胞损伤）[(127)](http://mp.weixin.qq.com/s?__biz=Mzg2MjkwMDE5OQ==\&mid=2247484090\&idx=1\&sn=c68bcd717d6506107eb924853321da84\&scene=0)。

2. **过滤与离心**：将细胞悬液通过 40μm 滤网过滤至 5ml 流式管（去除细胞团块，避免堵塞分选喷嘴），300g、4℃离心 5min；弃上清，用 2ml 预冷的 PBS 重悬细胞，调整细胞浓度至 1×10⁶-5×10⁶/ml（该浓度为 FACS 分选的最优上样密度）[(100)](https://www.iesdouyin.com/share/video/7244808770692402484)。

3. **死细胞排除**：向细胞悬液中加入 7-AAD（终浓度 5μg/ml），室温避光孵育 5min——7-AAD 可穿透死细胞的细胞膜结合核酸，从而在 FACS 中分选时排除死细胞，避免死细胞干扰 GFP 阳性活细胞的分选结果[(123)](https://med.szu.edu.cn/bms/ptfw/lspt)。

### 5.2 分选参数设置（以 BD FACSAria Ⅲ 为例）



1. **激光与滤光片**：使用 488nm 蓝光激光激发 GFP，530/30nm 带通滤光片检测 GFP 信号；使用 633nm 红光激光激发 7-AAD，695/40nm 带通滤光片检测死细胞信号 —— 该参数组合为 GFP 与 7-AAD 的经典检测方案，可有效区分活细胞与死细胞[(99)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3924885/)。

2. **电压优化**：

* FSC（前向散射光）电压：调整至使细胞群位于 FSC 轴的 10⁴-10⁵区间（反映细胞大小，YUMM-1.7 细胞的 FSC 信号应与同类型上皮细胞一致）；

* SSC（侧向散射光）电压：调整至使细胞群位于 SSC 轴的 10³-10⁴区间（反映细胞颗粒度，耐药细胞的 SSC 信号可能略高于亲本细胞）；

* GFP 通道电压：以未转染的 YUMM-1.7 细胞为阴性对照，调整电压使阴性对照的 GFP 信号位于 10¹ 以下，阳性细胞信号位于 10³ 以上 —— 该设置可保证 GFP 阳性细胞的分选纯度[(146)](https://www.manualslib.com/manual/1260537/Bd-Facscalibur.html?page=90)。

1. **分选策略**：

* 第一步：FSC/SSC 双参数门排除细胞碎片与死细胞团块；

* 第二步：7-AAD/GFP 双参数门分选**GFP 阳性、7-AAD 阴性**的活细胞（该门可富集高活性的耐药细胞）；

* 分选模式：选择 “Single Cell” 模式（保证每个分选液滴仅含一个细胞），分选速度不超过 10,000 细胞 / 秒（避免高速分选导致细胞损伤）[(97)](https://lifetech.ustc.edu.cn/uploads/tinsfile/1698735221wjdxa.pdf)。

1. **分选后处理**：将分选后的细胞收集至含 5ml 预温 YUMM-1.7 完全培养基的 15ml 离心管中（培养基可中和流式缓冲液的渗透压，维持细胞活性），300g、4℃离心 5min，弃上清，用 PDO 类器官专用培养基重悬细胞，用于后续 PDO 铺板[(100)](https://www.iesdouyin.com/share/video/7244808770692402484)。



***

## 6. PDO 类器官铺板培养（耐药模型构建核心）

### 6.1 基质胶 - 培养基混合液配制（冰上操作！）

基质胶在室温下会快速凝固，因此所有操作需在冰上进行：



1. **融化基质胶**：提前将分装的基质胶置于 4℃冰箱过夜融化（禁止 37℃水浴融化，否则会破坏基质胶的凝胶结构）。

2. **混合液配制**：在冰上按以下比例混合基质胶与 PDO 类器官专用培养基：

* 比例 1：基质胶：培养基 = **2 : 8**（即 60μl 基质胶 + 240μl 培养基，适合耐药细胞的 3D 生长，不易出现胶滴坍塌）；

* 比例 2：基质胶：培养基 = **3 : 7**（即 90μl 基质胶 + 210μl 培养基，适合成瘤性强的细胞，胶滴机械强度更高）；

  推荐优先使用比例 1（适配 YUMM-1.7 耐药细胞的生长特性）[(54)](https://www.cn-healthcare.com/articlewm/20251107/wap-content-1660358.html)。

1. **细胞重悬**：将 FACS 分选后的 YUMM-1.7-GFP 耐药细胞重悬于上述混合液中，调整细胞浓度至**1×10⁵细胞 /ml**（该浓度可保证每个胶滴含适量细胞，避免类器官过密或过疏）[(11)](https://www.procell.com.cn/resource/guide/436)。

### 6.2 铺板操作（严格控制孵育时间）

以 24 孔板为例，标准化操作如下：



1. **滴加混合液**：用预冷的移液器枪头（避免枪头温度过高导致基质胶提前凝固），向 24 孔板的每个孔中央滴加**10μl**基质胶 - 细胞混合液（每孔约含 1000 个细胞），确保混合液在孔中央形成 “穹顶” 状液滴（避免液滴接触孔壁，否则会影响胶滴的球形结构）[(108)](https://www.iesdouyin.com/share/video/7521790085387341113)。

2. **凝胶固化**：将 24 孔板置于 37℃、5% CO₂培养箱中孵育**30min**，使基质胶完全凝固（若孵育时间不足，基质胶未完全固化，加入培养基后会导致胶滴分散；若孵育时间过长，会导致基质胶收缩，影响类器官生长）[(108)](https://www.iesdouyin.com/share/video/7521790085387341113)。

3. **添加培养基**：凝胶固化后，沿孔壁缓慢加入 500μl 预温的 PDO 类器官专用培养基（避免直接冲击胶滴，导致胶滴移位或破碎），置于培养箱培养[(54)](https://www.cn-healthcare.com/articlewm/20251107/wap-content-1660358.html)。

4. **培养基更换**：每 3 天更换一次培养基，每次更换时吸弃旧培养基的上半部分（保留 100μl 左右，避免扰动胶滴），加入新鲜预温的专用培养基[(11)](https://www.procell.com.cn/resource/guide/436)。

### 6.3 PDO 生长监测

* 每日用体式显微镜观察 PDO 形态：正常生长的 PDO 呈球形或类球形，边缘光滑，内部细胞排列紧密；若出现边缘模糊、细胞脱落或培养基浑浊，提示可能存在污染或类器官凋亡[(131)](https://researchprofiles.ku.dk/files/375970479/1_s2.0_S2666166723006500_main_1_.pdf)。

* 培养 7-10 天后，PDO 直径达到 100-200μm 时，可进行传代或下游实验（如 mIHC/IF）[(54)](https://www.cn-healthcare.com/articlewm/20251107/wap-content-1660358.html)。

***

## 7. PDO 类器官传代与基质胶去除（下游实验前置步骤）

### 7.1 PDO 传代操作（含消化液用量逻辑）

PDO 传代需平衡解离效率与细胞活性，操作如下：

1. **吸弃培养基**：用移液器轻轻吸弃 24 孔板中的培养基（避免扰动胶滴）。

2. **清洗胶滴**：向每个孔中加入 500μl 预温的 PDO 基础培养基（DMEM-F12），轻柔晃动孔板清洗胶滴 1 次，吸弃清洗液（去除残留的专用培养基与代谢废物）[(67)](http://zhxhwkzz.xml-journal.net/article/doi/10.3760/cma.j.cn115610-20240527-00263)。

3. **消化处理**：向每个孔中加入**2ml PDO 类器官消化液**（用量依据：若 PDO 成团率高（≥70%），可增加至 2.5ml；若成团率低（≤50%），可减少至 1.5ml—— 成团率高意味着类器官团块更大，需要更多消化液才能充分解离）[(56)](https://d1med.com/uploadfile/2025/0103/20250103085735305.pdf)。

4. **孵育与吹洗**：将孔板置于 37℃培养箱中孵育**15min**，**每 5min**用移液器轻轻吹洗胶滴 1 次（吹洗时枪头需贴近孔底，避免用力过大导致类器官破碎）—— 每 5min 吹洗可促进消化液均匀接触类器官，避免局部过度消化[(56)](https://d1med.com/uploadfile/2025/0103/20250103085735305.pdf)。

5. **终止消化**：向每个孔中加入**6ml Gibco 终止液**（含 10% FBS 的 DMEM-F12），轻柔混匀，终止消化反应（FBS 可抑制消化酶的活性，避免过度消化）[(56)](https://d1med.com/uploadfile/2025/0103/20250103085735305.pdf)。

6. **离心收集**：将细胞悬液转移至 15ml 离心管，300g、4℃离心 5min，弃上清，用 PDO 类器官专用培养基重悬细胞，用于重新铺板（传代比例推荐 1:2，即每孔消化后的细胞接种至 2 孔）[(11)](https://www.procell.com.cn/resource/guide/436)。

### 7.2 基质胶过夜处理（回收液 vs 消化液对比）

若需优化基质胶去除效率，可进行过夜处理对比实验：

1. **分组设置**：将 PDO 胶滴分为两组：

* 回收液组：加入 500μl 类器官回收液（无酶配方），4℃过夜孵育；

* 消化液组：加入 2ml PDO 消化液，37℃孵育 15min（常规消化条件）。

1. **结果评估**：回收液组的 PDO 活性更高（无酶配方不会损伤细胞表面蛋白），但基质胶去除效率较低（约 60%-70%）；消化液组的基质胶去除效率更高（约 90% 以上），但 PDO 活性略有下降（约 10%-15%）—— 需根据下游实验需求选择：若需保留细胞活性（如 FACS 分选），优先使用回收液组；若需完全去除基质胶（如 mIHC/IF），优先使用消化液组[(53)](http://mogengel.com/upload/files/base/r/w/1005.pdf)。

### 7.3 Organoid reagent 去除基质胶（mIHC/IF 专用操作）

该方法为无酶去胶，可最大程度保留细胞表面抗原完整性，适合 mIHC/IF 前处理：

1. **收集 PDO**：吸弃培养基，用 PDO 基础培养基清洗胶滴 1 次；用预冷的移液器枪头轻轻刮下胶滴，转移至 1.5ml 离心管中（每管最多收集 2-3 孔 PDO，避免体积过大导致去胶不充分）[(49)](https://m.beyotime.com/product/C5519-100ml.htm)。

2. **加入 reagent**：向离心管中加入 1ml 预冷的 Organoid reagent（类器官基质胶去除试剂），轻柔吹打混匀（吹打次数不超过 5 次，避免类器官破碎）[(49)](https://m.beyotime.com/product/C5519-100ml.htm)。

3. **冰浴孵育**：将离心管置于冰上孵育**30-60min**（孵育时间越长，基质胶去除越充分，但需注意：孵育超过 60min 可能会导致类器官凋亡，需根据预实验结果调整）[(49)](https://m.beyotime.com/product/C5519-100ml.htm)。

4. **离心收集**：300g、4℃离心 5min，弃上清（含溶解的基质胶）；用 PDO 基础培养基清洗 2 次，每次 300g、4℃离心 5min，弃上清；此时可获得无基质胶的 PDO 细胞团，用于后续 mIHC/IF 实验[(49)](https://m.beyotime.com/product/C5519-100ml.htm)。



***

## 8. PDO 样本 mIHC/IF 检测（耐药表型验证）

### 8.1 样本固定与通透化（3D 类器官专属参数）

3D 类器官的固定与通透化参数需适配其立体结构，操作如下：

1. **固定**：将无基质胶的 PDO 细胞团重悬于 1ml 4% 多聚甲醛（PFA）中，4℃固定**1-2h**（固定时间不足会导致细胞形态不完整，固定时间过长会导致抗原表位被破坏）[(82)](https://www.abcam.cn/protocols/immunocytochemistry-immunofluorescence-protocol)。

2. **清洗**：弃 PFA，用 1×PBS 清洗 3 次，每次 5min（轻柔晃动离心管，避免类器官团块破碎）[(82)](https://www.abcam.cn/protocols/immunocytochemistry-immunofluorescence-protocol)。

3. **通透化**：加入 1ml 含**0.1-0.5% Triton X-100**的 PBS 溶液，室温孵育**10-20min**（通透化强度需根据靶标蛋白定位调整：若靶标为胞内蛋白（如 SOX9），使用 0.5% Triton X-100；若靶标为胞膜蛋白（如 EGFR），使用 0.1% Triton X-100——Triton X-100 可破坏细胞膜的脂质结构，使抗体进入细胞内）[(84)](https://www.xiaohongshu.com/discovery/item/693d5bac000000001e00cf4e)。

4. **封闭**：弃通透液，加入 1ml 含 1% BSA 的 PBS 溶液，室温孵育 30min（BSA 可封闭非特异性结合位点，减少抗体背景信号）[(82)](https://www.abcam.cn/protocols/immunocytochemistry-immunofluorescence-protocol)。

### 8.2 抗体孵育与染色

1. **一抗孵育**：吸弃封闭液，加入 200μl 一抗稀释液（一抗用含 1% BSA 的 PBS 按 1:100-1:200 稀释，具体稀释比例参考抗体说明书），4℃孵育过夜（4℃孵育可减少非特异性结合，同时保证抗体与抗原的充分结合）[(82)](https://www.abcam.cn/protocols/immunocytochemistry-immunofluorescence-protocol)。

2. **一抗回收与清洗**：回收一抗工作液（可重复使用 2-3 次，需 4℃保存），用含 0.1% Tween-20 的 PBS（PBST）清洗 3 次，每次 10min（PBST 可去除未结合的一抗，减少背景信号）[(82)](https://www.abcam.cn/protocols/immunocytochemistry-immunofluorescence-protocol)。

3. **二抗孵育**：加入 200μl 荧光二抗稀释液（二抗用含 1% BSA 的 PBS 按 1:200-1:500 稀释，需与一抗种属匹配，且避免与 GFP 信号串色 —— 如 GFP 为绿色，二抗可选择红色或远红色荧光），室温避光孵育 1-2h（避光可避免荧光二抗淬灭）[(82)](https://www.abcam.cn/protocols/immunocytochemistry-immunofluorescence-protocol)。

4. **二抗清洗**：用 PBST 清洗 3 次，每次 10min；再用 1×PBS 清洗 1 次，5min（去除 PBST 中的 Tween-20，避免影响核染效果）[(82)](https://www.abcam.cn/protocols/immunocytochemistry-immunofluorescence-protocol)。

5. **核染**：加入 1ml 含 5μg/ml DAPI 的 PBS 溶液，室温避光孵育 5min（DAPI 可结合细胞核 DNA，用于定位细胞核）[(105)](https://www.sigmaaldrich.com/US/en/technical-documents/protocol/cell-culture-and-cell-culture-analysis/3d-cell-culture/protocol-guide--immunofluorescent-staining-of-whole-mount-organo)。

6. **清洗与封片**：用 1×PBS 清洗 2 次，每次 5min；将 PDO 细胞团转移至载玻片上，用抗荧光淬灭封片剂封片（抗荧光淬灭封片剂可延长荧光信号的保存时间），置于荧光显微镜或共聚焦显微镜下观察[(105)](https://www.sigmaaldrich.com/US/en/technical-documents/protocol/cell-culture-and-cell-culture-analysis/3d-cell-culture/protocol-guide--immunofluorescent-staining-of-whole-mount-organo)。

### 8.3 结果分析

* 观察 GFP 信号（YUMM-1.7-GFP 细胞标记）与靶标蛋白（如 SOX9、p-ERK）的共定位情况，评估耐药表型的表达水平；

* 可使用 ImageJ 或 MetaXpress 等图像分析软件，定量分析靶标蛋白的荧光强度与阳性细胞比例，确保结果的客观性与可重复性[(105)](https://www.sigmaaldrich.com/US/en/technical-documents/protocol/cell-culture-and-cell-culture-analysis/3d-cell-culture/protocol-guide--immunofluorescent-staining-of-whole-mount-organo)。



***

## 9. 实验关键质控点与问题排查

### 9.1 基质胶操作质控

| 问题现象          | 原因分析               | 解决方案                                      |
| ------------- | ------------------ | ----------------------------------------- |
| 基质胶提前凝固       | 操作未在冰上进行；移液器枪头未预冷  | 所有基质胶相关操作需在冰上进行；枪头提前置于 - 20℃预冷 30min      |
| 胶滴无法形成 “穹顶” 状 | 基质胶浓度过低；铺板时枪头接触孔壁  | 调整基质胶与培养基的比例（如增加至 3:7）；铺板时枪头悬空于孔中央，避免接触孔壁 |
| 胶滴在加培养基后分散    | 基质胶未完全固化；培养基加入速度过快 | 延长 37℃孵育时间至 40min；沿孔壁缓慢加入培养基，避免冲击胶滴       |

### 9.2 PDO 消化质控

| 问题现象                  | 原因分析                       | 解决方案                                               |
| --------------------- | -------------------------- | -------------------------------------------------- |
| PDO 消化后呈单细胞状态（过度消化）   | 消化液用量过多；孵育时间过长；吹洗过于剧烈      | 减少消化液用量至 1.5ml；缩短孵育时间至 10min；降低吹洗频率至每 10min1 次     |
| PDO 消化后仍为大团块（消化不足）    | 消化液用量过少；孵育时间过短；吹洗频率过低      | 增加消化液用量至 2.5ml；延长孵育时间至 20min；增加吹洗频率至每 3min1 次      |
| PDO 活性低（分选后存活率 < 70%） | 胰酶消化时间过长；FACS 分选速度过快；离心力过高 | 严格控制胰酶消化时间（1-2min）；降低分选速度至 5000 细胞 / 秒；降低离心力至 200g |

### 9.3 DTP 诱导质控

| 问题现象      | 原因分析                | 解决方案                                              |
| --------- | ------------------- | ------------------------------------------------- |
| 诱导后细胞全部死亡 | 药物浓度过高；细胞铺板密度过低     | 降低药物浓度（如至 0.5μM）；提高铺板密度至 300 万细胞 / 60mm 培养皿       |
| 诱导后无耐药表型  | 药物浓度过低；诱导时间过短；细胞状态差 | 增加药物浓度（如至 2μM）；延长诱导时间至 14 天；使用对数生长期的健康细胞          |
| 培养基过快变黄   | 细胞铺板密度过高；代谢废物积累     | 降低铺板密度至 200 万细胞 / 60mm 培养皿；每日观察培养基颜色，必要时补充少量新鲜培养基 |

### 9.4 FACS 分选质控

| 问题现象                 | 原因分析                         | 解决方案                                                     |
| -------------------- | ---------------------------- | -------------------------------------------------------- |
| GFP 阳性细胞比例低          | 细胞消化不足（形成团块）；GFP 表达量低；电压设置不当 | 延长胰酶消化时间至 2min；使用 GFP 高表达的稳转株；调整 GFP 通道电压，使阳性信号与阴性信号分离   |
| 分选后细胞活性低             | 分选速度过快；离心力过高；样本处理时间过长        | 降低分选速度至 5000 细胞 / 秒；降低离心力至 200g；样本处理后立即上机分选，避免放置超过 30min |
| 分选纯度低（GFP 阳性率 < 90%） | 电压设置不当；死细胞未排除；细胞团块未过滤        | 优化 GFP 通道电压，使阳性门仅包含强阳性细胞；加入 7-AAD 排除死细胞；用 40μm 滤网过滤样本    |

### 9.5 mIHC/IF 质控

| 问题现象  | 原因分析                  | 解决方案                                                 |
| ----- | --------------------- | ---------------------------------------------------- |
| 背景信号强 | 封闭不充分；一抗浓度过高；二抗非特异性结合 | 延长封闭时间至 1h；降低一抗浓度至 1:200；使用种属匹配的二抗，增加 PBST 清洗次数至 5 次 |
| 靶标信号弱 | 固定时间过长；通透化不足；一抗浓度过低   | 缩短固定时间至 1h；增加 Triton X-100 浓度至 0.5%；提高一抗浓度至 1:100    |
| 核染信号弱 | DAPI 浓度过低；孵育时间过短      | 提高 DAPI 浓度至 10μg/ml；延长孵育时间至 10min                    |

***

## 10. 实验记录规范

为保证实验的可重复性与溯源性，需严格遵循以下记录规范：

1. **细胞培养记录**：每日记录细胞状态（贴壁率、形态、培养基颜色）、传代时间、传代比例、冻存 / 复苏时间、冻存管编号与位置；

2. **DTP 诱导记录**：记录铺板细胞量、药物浓度、加药时间、诱导时长、细胞存活率变化、耐药验证结果（如 CCK-8 IC50、SOX9 表达量）；

3. **FACS 分选记录**：记录样本编号、细胞浓度、分选参数（FSC/SSC 电压、GFP 通道电压、分选速度）、分选细胞量、分选后存活率、GFP 阳性率；

4. **PDO 培养记录**：记录基质胶比例、铺板细胞量、每孔胶滴体积、培养基更换时间、PDO 生长状态（直径、形态、成团率）、传代时间、传代比例；

5. **mIHC/IF 记录**：记录样本编号、固定 / 通透化时间、一抗 / 二抗浓度与孵育时间、荧光染料类型、图像采集参数、定量分析结果。

所有记录需使用实验记录本或电子实验记录系统（如 LabArchives），确保数据的完整性与可追溯性。

**参考资料&#x20;**

\[1] 培养皿\[微生物或细胞培养的实验室器皿]\_百科[ https://m.baike.com/wiki/%E5%9F%B9%E5%85%BB%E7%9A%BF/1425625](https://m.baike.com/wiki/%E5%9F%B9%E5%85%BB%E7%9A%BF/1425625)

\[2] 各种培养瓶、培养皿规格及加液量-逸漠细胞库[ http://www.immocell.com/?cjwt/4086.html](http://www.immocell.com/?cjwt/4086.html)

\[3] 细胞培养器皿全攻略：选对培养皿/瓶/板，实验成功一半！[ http://mp.weixin.qq.com/s?\_\_biz=Mzg2MzYzMzU0MA==\&mid=2247491484\&idx=2\&sn=046de7a60e00eb861f23d29d234be3cd\&scene=0](http://mp.weixin.qq.com/s?__biz=Mzg2MzYzMzU0MA==\&mid=2247491484\&idx=2\&sn=046de7a60e00eb861f23d29d234be3cd\&scene=0)

\[4] 优盛达孵化箱多型号参数及规格详解[ https://www.iesdouyin.com/share/video/7474900830353755433](https://www.iesdouyin.com/share/video/7474900830353755433)

\[5] 一次性培养皿的材质、规格与选型指南-广东环凯生物科技有限公司[ http://www.gdhuankai.cn/articleShow\_182.html](http://www.gdhuankai.cn/articleShow_182.html)

\[6] 食品伙伴网手机版―关注食品安全，探讨食品技术，中国食品行业专业网站[ http://m.foodmate.net/index.php?itemid=166798\&moduleid=28](http://m.foodmate.net/index.php?itemid=166798\&moduleid=28)

\[7] 培养皿[ http://mp.weixin.qq.com/s?\_\_biz=MzkwNjc2MTkxNA==\&mid=2247485511\&idx=1\&sn=1d9e74b55b2d221d593414e41fbad481\&scene=0](http://mp.weixin.qq.com/s?__biz=MzkwNjc2MTkxNA==\&mid=2247485511\&idx=1\&sn=1d9e74b55b2d221d593414e41fbad481\&scene=0)

\[8] 福

Winter 2015

福

\-

\| new produc[ https://tools.thermofisher.cn/content/sfs/brochures/CellCulturePromosQualifyingProducts.pdf](https://tools.thermofisher.cn/content/sfs/brochures/CellCulturePromosQualifyingProducts.pdf)

\[9] Organoid preparation protocol[ https://t.uhcancercenter.org/pdf/chen-lab-protocols/liver\_tumor\_organoid\_protocol.pdf](https://t.uhcancercenter.org/pdf/chen-lab-protocols/liver_tumor_organoid_protocol.pdf)

\[10] Untitled[ https://dctd.cancer.gov/drug-discovery-development/reagents-materials/pdmr/using-pdmr/sops/sop30101.pdf](https://dctd.cancer.gov/drug-discovery-development/reagents-materials/pdmr/using-pdmr/sops/sop30101.pdf)

\[11] 人胚胎干细胞来源肝脏类器官培养方案-武汉普诺赛生命科技有限公司[ https://www.procell.com.cn/resource/guide/436](https://www.procell.com.cn/resource/guide/436)

\[12] 体外类器官培养技术流程与压差培养箱应用解析[ https://www.iesdouyin.com/share/video/7521790085387341113](https://www.iesdouyin.com/share/video/7521790085387341113)

\[13] Scientists Helping Scientists™[ https://cdn.stemcell.com/media/files/techbulletin/TBDX22914-Supplementary\_Protocols\_for\_IntestiCult\_Organoid\_Growth\_Medium\_Human.pdf](https://cdn.stemcell.com/media/files/techbulletin/TBDX22914-Supplementary_Protocols_for_IntestiCult_Organoid_Growth_Medium_Human.pdf)

\[14] Dulbecco's Modified Eagle Medium F12 (DMEM F12)[ https://www.sigmaaldrich.com/US/en/products/cell-culture-and-analysis/cell-culture-media-and-buffers/classical-media-and-buffers/dmem-f12](https://www.sigmaaldrich.com/US/en/products/cell-culture-and-analysis/cell-culture-media-and-buffers/classical-media-and-buffers/dmem-f12)

\[15] DMEM/F12基础培养基——用于生物制药研发及生产[ http://www.opmbiosciences.com/m/DMEMF12.pdf](http://www.opmbiosciences.com/m/DMEMF12.pdf)

\[16] 正常小鼠小肠类器官体外培养体系的建立与功能鉴定[ http://www.cjn.org.cn/CN/10.3760/cma.j.cn441217-20220725-00154](http://www.cjn.org.cn/CN/10.3760/cma.j.cn441217-20220725-00154)

\[17] YUMM1.7D4 Mouse Melanoma Cell Line[ https://www.sigmaaldrich.com/US/en/deepweb/assets/sigmaaldrich/product/documents/305/748/scc227ds.pdf](https://www.sigmaaldrich.com/US/en/deepweb/assets/sigmaaldrich/product/documents/305/748/scc227ds.pdf)

\[18] DMEM/F-12 With ʟ-glutamine, HEPES, sodium pyruvate and sodium bicarbonate, liquid, sterile-filtered, suitable for cell culture | Sigma-Aldrich[ https://www.sigmaaldrich.com/CA/en/product/sigma/d8437](https://www.sigmaaldrich.com/CA/en/product/sigma/d8437)

\[19] Growth and continuous passage of COMMA-D mouse mammary epithelial cells in hormonally defined serum-free medium - PubMed[ https://pubmed.ncbi.nlm.nih.gov/3297308/](https://pubmed.ncbi.nlm.nih.gov/3297308/)

\[20] 基于NGN2转录因子的iPSC神经元分化实验流程[ https://www.iesdouyin.com/share/video/7436953316690578697](https://www.iesdouyin.com/share/video/7436953316690578697)

\[21] Dulbecco's Modified Eagle's Medium (DME)/Ham's Nutrient Mixture F-12[ https://www.sigmaaldrich.com/IN/en/deepweb/assets/sigmaaldrich/product/documents/337/339/d6905for.pdf](https://www.sigmaaldrich.com/IN/en/deepweb/assets/sigmaaldrich/product/documents/337/339/d6905for.pdf)

\[22] Dulbecco′s Modified Eagle′s Medium/Nutrient Mixture F-12 Ham[ https://www.sigmaaldrich.com/US/en/product/sigma/D8437](https://www.sigmaaldrich.com/US/en/product/sigma/D8437)

\[23] m\u0026e GEnE\n迈晨科技M\u0026C GE[ http://www.macgene.com/upload/0230/acb/CM16405.pdf](http://www.macgene.com/upload/0230/acb/CM16405.pdf)

\[24] 【新品上新】DMEM/F-12(1:1) 基础培养基！一款真正“通用型”的基础培养解决方案！[ http://mp.weixin.qq.com/s?\_\_biz=Mzk1NzkyOTEzNQ==\&mid=2247507509\&idx=1\&sn=780fce3992b96b44730f944816246a3f\&scene=0](http://mp.weixin.qq.com/s?__biz=Mzk1NzkyOTEzNQ==\&mid=2247507509\&idx=1\&sn=780fce3992b96b44730f944816246a3f\&scene=0)

\[25] IPS诱导肠类器官培养攻略(第三阶段)\_min\_金属冰\_abs[ https://m.sohu.com/a/869526145\_121269992](https://m.sohu.com/a/869526145_121269992)

\[26] 类器官大量传代的离心机械法操作流程[ https://www.iesdouyin.com/share/video/7340229778580065573](https://www.iesdouyin.com/share/video/7340229778580065573)

\[27] Harvesting Organoids for Biochemical Analysis[ https://resources.bio-techne.com/bio-techne-assets/images/protocols/bio-techne-harvesting-organoids-biochemical-analysis-protocol-v2.pdf](https://resources.bio-techne.com/bio-techne-assets/images/protocols/bio-techne-harvesting-organoids-biochemical-analysis-protocol-v2.pdf)

\[28] Mouse Intestinal Organoid Kit[ https://www.apexbt.com/downloader/document/K2932/Protocol.pdf](https://www.apexbt.com/downloader/document/K2932/Protocol.pdf)

\[29] 模基生物类器官回收液[ http://mogengel.com/upload/files/base/r/w/1005.pdf](http://mogengel.com/upload/files/base/r/w/1005.pdf)

\[30] Fixing Epithelial Organoids for Immunostaining[ https://www.stainsfile.com/protocols/fixing-epithelial-organoids-for-immunostaining/](https://www.stainsfile.com/protocols/fixing-epithelial-organoids-for-immunostaining/)

\[31] In-Depth Comparison of Matrigel Dissolving Methods on Proteomic Profiling of Organoids - PubMed[ https://pubmed.ncbi.nlm.nih.gov/34871808/](https://pubmed.ncbi.nlm.nih.gov/34871808/)

\[32] 类器官消化液\_厦门模基生物科技有限公司& 上海诺娃医药科技有限公司[ https://mogengel.com/content/show/683/164](https://mogengel.com/content/show/683/164)

\[33] 乳腺癌类器官共培养技术的建立和优化[ https://xuebao.shsmu.edu.cn/CN/abstract/abstract13132.shtml](https://xuebao.shsmu.edu.cn/CN/abstract/abstract13132.shtml)

\[34] 中国消化内镜诊疗相关肠道准备指南(2019，上海) - 中华医学杂志[ https://rs.yiigle.com/cmaid/1154518](https://rs.yiigle.com/cmaid/1154518)

\[35] Caco-2细胞(人结直肠腺癌细胞株)-细胞资源库平台[ http://www.atcccells.com/ryxibaoxi/622.html](http://www.atcccells.com/ryxibaoxi/622.html)

\[36] 类器官大揭秘—胰腺类器官(3)之胰腺导管类器官的建立\_搜狐网[ https://m.sohu.com/a/972242046\_121624273/](https://m.sohu.com/a/972242046_121624273/)

\[37] 基于患者来源器官芯片的胰腺癌肿瘤微环境模型与药物反应研究 - 生物通[ https://m.ebiotrade.com/newsf/2026-1/202601310004585182.htm](https://m.ebiotrade.com/newsf/2026-1/202601310004585182.htm)

\[38] 个性化肺癌PDO模型及其制备方法与检测试剂盒[ https://patentimages.storage.googleapis.com/12/ba/34/4d109244405009/CN110564689A.pdf](https://patentimages.storage.googleapis.com/12/ba/34/4d109244405009/CN110564689A.pdf)

\[39] 高温堆肥经验分享[ https://www.xiaohongshu.com/discovery/item/639f3ab0000000001f02648a](https://www.xiaohongshu.com/discovery/item/639f3ab0000000001f02648a)

\[40] \[12]发明专利申请公开说明书[ https://patentimages.storage.googleapis.com/4e/4e/3c/9acfdd867524c8/CN1351841A.pdf](https://patentimages.storage.googleapis.com/4e/4e/3c/9acfdd867524c8/CN1351841A.pdf)

\[41] 细胞培养实验室工具及数值-赛默飞 | Thermo Fisher Scientific - CN[ https://www.thermofisher.com/cn/zh/home/references/gibco-cell-culture-basics/cell-culture-protocols/cell-culture-useful-numbers.reg.tr.html](https://www.thermofisher.com/cn/zh/home/references/gibco-cell-culture-basics/cell-culture-protocols/cell-culture-useful-numbers.reg.tr.html)

\[42] OriCell® YUMM1.7小鼠黑色素瘤细胞系产品手册[ https://www.oricellbio.cn/media/uploads/OriCell-M5-0701-%E8%AF%B4%E6%98%8E%E4%B9%A6.pdf](https://www.oricellbio.cn/media/uploads/OriCell-M5-0701-%E8%AF%B4%E6%98%8E%E4%B9%A6.pdf)

\[43] 小鼠黑色素瘤细胞 YUMM1.7 说明书 货号 VCM00111[ https://aimg8.dlssyht.cn/u/2267216/ueditor/file/1134/2267216/1725333289436479.pdf](https://aimg8.dlssyht.cn/u/2267216/ueditor/file/1134/2267216/1725333289436479.pdf)

\[44] 常见培养器皿底面积与细胞传代接种计算方法[ https://www.iesdouyin.com/share/video/7377989998773062952](https://www.iesdouyin.com/share/video/7377989998773062952)

\[45] Useful Numbers for Cell Culture[ https://www.thermofisher.com/us/en/home/references/gibco-cell-culture-basics/cell-culture-protocols/cell-culture-useful-numbers.reg.cn.html](https://www.thermofisher.com/us/en/home/references/gibco-cell-culture-basics/cell-culture-protocols/cell-culture-useful-numbers.reg.cn.html)

\[46] 不同培养器皿接种密度对比[ http://mp.weixin.qq.com/s?\_\_biz=MzkwNjc2MTkxNA==\&mid=2247485534\&idx=1\&sn=4022752d09e982b9cf91633f627de282\&scene=0](http://mp.weixin.qq.com/s?__biz=MzkwNjc2MTkxNA==\&mid=2247485534\&idx=1\&sn=4022752d09e982b9cf91633f627de282\&scene=0)

\[47] 各种细胞培养瓶、培养皿规格及加液量-细胞资源库平台[ http://www.atcccells.com/question/167.html](http://www.atcccells.com/question/167.html)

\[48] 细胞培养器皿 : 各种规格孔板、培养瓶细胞接种量、加液量小结[ https://www.liankebio.com/summary-of-cell-inoculation-amounts-in-various-well-plates-1361.html](https://www.liankebio.com/summary-of-cell-inoculation-amounts-in-various-well-plates-1361.html)

\[49] 碧云天-C5519-100ml-BeyoOrganoid类器官分离回收液[ https://m.beyotime.com/product/C5519-100ml.htm](https://m.beyotime.com/product/C5519-100ml.htm)

\[50] 史上最详类器官培养攻略-四川祜宇生物科技有限公司[ https://www.bio-pivot.com/newsinfo/7058361.html](https://www.bio-pivot.com/newsinfo/7058361.html)

\[51] Mouse Intestinal Organoid Kit[ https://www.apexbt.com/downloader/document/K2932/Protocol.pdf](https://www.apexbt.com/downloader/document/K2932/Protocol.pdf)

\[52] 类器官大量传代的离心机械法操作流程[ https://www.iesdouyin.com/share/video/7340229778580065573](https://www.iesdouyin.com/share/video/7340229778580065573)

\[53] 模基生物类器官回收液[ http://mogengel.com/upload/files/base/r/w/1005.pdf](http://mogengel.com/upload/files/base/r/w/1005.pdf)

\[54] 类器官传代技巧——具体情况具体分析|器官|基质|传代|min|收集|-健康界[ https://www.cn-healthcare.com/articlewm/20251107/wap-content-1660358.html](https://www.cn-healthcare.com/articlewm/20251107/wap-content-1660358.html)

\[55] TheWell Bioscience:VitroGel类器官回收溶液-艾美捷科技有限公司[ https://www.amyjet.com/brand/vitrogel-organoid.shtml](https://www.amyjet.com/brand/vitrogel-organoid.shtml)

\[56] NGC organoid™ 类器官消化液使用说明[ https://d1med.com/uploadfile/2025/0103/20250103085735305.pdf](https://d1med.com/uploadfile/2025/0103/20250103085735305.pdf)

\[57] Untitled[ https://dctd.cancer.gov/drug-discovery-development/reagents-materials/pdmr/using-pdmr/sops/sop30101.pdf](https://dctd.cancer.gov/drug-discovery-development/reagents-materials/pdmr/using-pdmr/sops/sop30101.pdf)

\[58] 森贝伽细胞培养系列产品与进口品牌成分对比\_技术文章\_技术支持\_南京森贝伽生物科技有限公司[ http://www.senbeijia.com/article.php?id=111](http://www.senbeijia.com/article.php?id=111)

\[59] 精准营养，塑造未来:类器官培养基的新纪元-企业动态-丁香通[ https://m.biomart.cn/news/16/3250853.htm](https://m.biomart.cn/news/16/3250853.htm)

\[60] 体外类器官培养技术流程与压差培养箱应用解析[ https://www.iesdouyin.com/share/video/7521790085387341113](https://www.iesdouyin.com/share/video/7521790085387341113)

\[61] DMEM/F12培养基 | Thermo Fisher Scientific - CN[ https://www.thermofisher.cn/cn/zh/home/life-science/cell-culture/mammalian-cell-culture/classical-media/d-mem-f12.html](https://www.thermofisher.cn/cn/zh/home/life-science/cell-culture/mammalian-cell-culture/classical-media/d-mem-f12.html)

\[62] DMEM/F12 培养基[ https://www.sigmaaldrich.cn/CN/zh/products/cell-culture-and-analysis/cell-culture-media-and-buffers/classical-media-and-buffers/dmem-f12](https://www.sigmaaldrich.cn/CN/zh/products/cell-culture-and-analysis/cell-culture-media-and-buffers/classical-media-and-buffers/dmem-f12)

\[63] Dulbecco's Modified Eagle Medium F12 (DMEM F12)[ https://commerce.thermofisher.com/uk/en/home/life-science/cell-culture/mammalian-cell-culture/cell-culture-media/dmem-f12.html](https://commerce.thermofisher.com/uk/en/home/life-science/cell-culture/mammalian-cell-culture/cell-culture-media/dmem-f12.html)

\[64] 如何选择正确的DMEM培养基?高糖、低糖、DMEM/F-12培养基的区别与应用指南-细胞培养基、细胞培养液[ https://www.huachenyang.cn/%e5%a6%82%e4%bd%95%e9%80%89%e6%8b%a9%e6%ad%a3%e7%a1%ae%e7%9a%84dmem%e5%9f%b9%e5%85%bb%e5%9f%ba%ef%bc%9f%e9%ab%98%e7%b3%96%e3%80%81%e4%bd%8e%e7%b3%96%e3%80%81dmem-f-12%e5%9f%b9%e5%85%bb%e5%9f%ba/](https://www.huachenyang.cn/%e5%a6%82%e4%bd%95%e9%80%89%e6%8b%a9%e6%ad%a3%e7%a1%ae%e7%9a%84dmem%e5%9f%b9%e5%85%bb%e5%9f%ba%ef%bc%9f%e9%ab%98%e7%b3%96%e3%80%81%e4%bd%8e%e7%b3%96%e3%80%81dmem-f-12%e5%9f%b9%e5%85%bb%e5%9f%ba/)

\[65] Implementing patient derived organoids in functional precision medicine for patients  with advanced colorectal cancer[ https://link.springer.com/content/pdf/10.1186/s13046-023-02853-4.pdf](https://link.springer.com/content/pdf/10.1186/s13046-023-02853-4.pdf)

\[66] Impact of enzymatic isolation on the propagation efficiency of patient-derived colorectal cancer organoids[ https://www.nature.com/articles/s41598-025-97650-8.pdf](https://www.nature.com/articles/s41598-025-97650-8.pdf)

\[67] 人胃癌类器官构建、质量控制与保藏团体标准[ http://zhxhwkzz.xml-journal.net/article/doi/10.3760/cma.j.cn115610-20240527-00263](http://zhxhwkzz.xml-journal.net/article/doi/10.3760/cma.j.cn115610-20240527-00263)

\[68] 类器官组织消化高效方法与避坑指南[ https://www.iesdouyin.com/share/video/7441515444650986752](https://www.iesdouyin.com/share/video/7441515444650986752)

\[69] Muthuswamy Laboratory Protocol[ https://ccr.cancer.gov/sites/default/files/2025-06/Colon-Cholangio-Gut%20Tumor%20Organoids.pdf](https://ccr.cancer.gov/sites/default/files/2025-06/Colon-Cholangio-Gut%20Tumor%20Organoids.pdf)

\[70] 经内镜消化系统常见恶性肿瘤组织取样及类器官培养专家共识2024(完整版).docx-原创力文档[ https://m.book118.com/html/2024/0603/8012104071006075.shtm](https://m.book118.com/html/2024/0603/8012104071006075.shtm)

\[71] がん患者由来オルガノイドで疾患モデルを構築する方法|モレキュラーデバイスジャパン株式会社[ https://www.moleculardevices.co.jp/app-note/disease-modeling-methods-with-cancer-patient-derived-organoids.html](https://www.moleculardevices.co.jp/app-note/disease-modeling-methods-with-cancer-patient-derived-organoids.html)

\[72] Molecular Cancer综述：类器官“复刻”消化道肿瘤（文末有福利）[ http://mp.weixin.qq.com/s?\_\_biz=MzYzNzEyNTA0OA==\&mid=2247484001\&idx=1\&sn=cb728272c5291fa2c4bd0ac416ee2072\&scene=0](http://mp.weixin.qq.com/s?__biz=MzYzNzEyNTA0OA==\&mid=2247484001\&idx=1\&sn=cb728272c5291fa2c4bd0ac416ee2072\&scene=0)

\[73] YUMM1.7[ https://www.atcc.org/products/crl-3362](https://www.atcc.org/products/crl-3362)

\[74] OriCell® YUMM1.7 细胞系完全培养基产品手册[ https://www.oricellbio.cn/media/uploads/OriCell-CMM5-0701%E5%AE%8C%E5%85%A8%E5%9F%B9%E5%85%BB%E5%9F%BA%E8%AF%B4%E6%98%8E%E4%B9%A6.pdf](https://www.oricellbio.cn/media/uploads/OriCell-CMM5-0701%E5%AE%8C%E5%85%A8%E5%9F%B9%E5%85%BB%E5%9F%BA%E8%AF%B4%E6%98%8E%E4%B9%A6.pdf)

\[75] YUMM1.7细胞专用培养基\_完全培养基\_产品中心\_上海瑾原生物科技有限公司[ https://www.ssrcc.com.cn/product/?id=6497](https://www.ssrcc.com.cn/product/?id=6497)

\[76] C2C12细胞分化培养基更换马血清方法[ https://www.iesdouyin.com/share/video/7365343775247420683](https://www.iesdouyin.com/share/video/7365343775247420683)

\[77] YUMM1.7 小鼠黑色素瘤细胞系\_免疫系统\_价格\_厂家\_科研试剂-赛业生物OriCell[ https://www.oricellbio.cn/product/YUMM-cell-lines-M5-0701.html](https://www.oricellbio.cn/product/YUMM-cell-lines-M5-0701.html)

\[78] 小鼠黑色素瘤细胞 YUMM1.7 说明书 货号 VCM00111[ https://aimg8.dlssyht.cn/u/2267216/ueditor/file/1134/2267216/1725333289436479.pdf](https://aimg8.dlssyht.cn/u/2267216/ueditor/file/1134/2267216/1725333289436479.pdf)

\[79] YUMMER1.7 H2B-GFP Mouse Melanoma Cell Line[ https://ebiz-newtest.merckmillipore.com/deepweb/assets/sigmaaldrich/product/documents/397/070/scc245ds.pdf](https://ebiz-newtest.merckmillipore.com/deepweb/assets/sigmaaldrich/product/documents/397/070/scc245ds.pdf)

\[80] YUMM1.7 : Mélanome murin[ https://jp.labcorp.com/fr/biopharma/nonclinical/therapeutics/oncology/cell-lines/yummi-7](https://jp.labcorp.com/fr/biopharma/nonclinical/therapeutics/oncology/cell-lines/yummi-7)

\[81] 《多重免疫组化mIHC技术规范》-20251216105823.pdf-原创力文档[ https://m.book118.com/html/2025/1216/5023322344013033.shtm](https://m.book118.com/html/2025/1216/5023322344013033.shtm)

\[82] 免疫细胞化学实验方案 | Abcam[ https://www.abcam.cn/protocols/immunocytochemistry-immunofluorescence-protocol](https://www.abcam.cn/protocols/immunocytochemistry-immunofluorescence-protocol)

\[83] 免疫荧光实验步骤详解及操作注意事项[ https://www.iesdouyin.com/share/video/7357305916233895204](https://www.iesdouyin.com/share/video/7357305916233895204)

\[84] 同济研1️⃣|免疫荧光染色（附文档）[ https://www.xiaohongshu.com/discovery/item/693d5bac000000001e00cf4e](https://www.xiaohongshu.com/discovery/item/693d5bac000000001e00cf4e)

\[85] Immunofluorescence (IF) protocol[ https://cdn.mybiosource.com/tds/protocol\_manuals/800000-9999999/MBS9700518\_PROTOCOL.pdf](https://cdn.mybiosource.com/tds/protocol_manuals/800000-9999999/MBS9700518_PROTOCOL.pdf)

\[86] 免疫荧光法(IF)方案-义翘神州[ https://cn.sinobiological.com/category/if-protocol](https://cn.sinobiological.com/category/if-protocol)

\[87] 免疫细胞化学/免疫荧光 (ICC/IF) 实验操作全流程! 一看就懂噻\~ | MCE[ https://www.medchemexpress.cn/literature/MCE-Immunocytochemistry.html](https://www.medchemexpress.cn/literature/MCE-Immunocytochemistry.html)

\[88] 免疫荧光(IF)实验操作流程-企业官网[ https://dongxisw.com/newsinfo/906042.html](https://dongxisw.com/newsinfo/906042.html)

\[89] Nucleic acid metabolism in yeast. I. Inhibition of RNA and DNA synthesis by high concentrations of exogenous deoxythymidine 5'-monophosphate in 5'-dTMP low requiring strains - PubMed[ https://pubmed.ncbi.nlm.nih.gov/1214779/](https://pubmed.ncbi.nlm.nih.gov/1214779/)

\[90] 强力霉素-北京华越洋生物[ http://www.huayueyang.com.cn/productinfo/851906.html?templateId=1133605](http://www.huayueyang.com.cn/productinfo/851906.html?templateId=1133605)

\[91] 缩氨基硫脲类化合物DpC抗头颈肿瘤活性的体外研究[ http://www.zlfzyj.com/fileZLFZYJ/journal/article/zlfzyj/html/2016/2/8578.2016.02.003.htm](http://www.zlfzyj.com/fileZLFZYJ/journal/article/zlfzyj/html/2016/2/8578.2016.02.003.htm)

\[92] 实验用药浓度确定的方法与注意事项[ https://www.iesdouyin.com/share/video/7548670063592197433](https://www.iesdouyin.com/share/video/7548670063592197433)

\[93] Allergic Inflammation Caused by Dimerized Translationally Controlled Tumor Protein is Attenuated by Cardamonin[ https://pubmed.ncbi.nlm.nih.gov/34690788/](https://pubmed.ncbi.nlm.nih.gov/34690788/)

\[94] Untitled[ https://www.jstage.jst.go.jp/article/jphs1951/17/4/17\_4\_499/\_pdf](https://www.jstage.jst.go.jp/article/jphs1951/17/4/17_4_499/_pdf)

\[95] 多聚D-赖氨酸在辅助悬浮细胞转染及集落形成实验中的应用 - 白血病·淋巴瘤[ https://rs.yiigle.com/cmaid/1515861](https://rs.yiigle.com/cmaid/1515861)

\[96] Optimization of the prokaryotic expression of mouse interleukin ⁃3 and investigation of its bioactivity in mast cell differentiation[ http://jnmu.njmu.edu.cn/zr/aumnen/article/html/20230205](http://jnmu.njmu.edu.cn/zr/aumnen/article/html/20230205)

\[97] 流式细胞分选——原理及实验准备[ https://lifetech.ustc.edu.cn/uploads/tinsfile/1698735221wjdxa.pdf](https://lifetech.ustc.edu.cn/uploads/tinsfile/1698735221wjdxa.pdf)

\[98] 流式分选原理及实验流程——以BD FACSARIA Ⅲ为例，介绍仪器结构和实验操作[ https://lifetech.ustc.edu.cn/uploads/tinsfile/1667805940ozbqf.pdf](https://lifetech.ustc.edu.cn/uploads/tinsfile/1667805940ozbqf.pdf)

\[99] A simple and effective method for differentiating GFP and YFP by flow cytometry using the violet laser[ https://pmc.ncbi.nlm.nih.gov/articles/PMC3924885/](https://pmc.ncbi.nlm.nih.gov/articles/PMC3924885/)

\[100] 流式细胞术分选细胞流程与操作要点[ https://www.iesdouyin.com/share/video/7244808770692402484](https://www.iesdouyin.com/share/video/7244808770692402484)

\[101] Regional Cell Specific RNA Expression Profiling of FACS Isolated Drosophila Intestinal Cell Populations[ https://buchonlab.com/uploads/3/4/4/6/34468417/cp\_stem\_cell\_biology\_-\_2015\_-\_dutta\_-\_regional\_cell\_specific\_rna\_expression\_profiling\_of\_facs\_isolated\_drosophila.pdf](https://buchonlab.com/uploads/3/4/4/6/34468417/cp_stem_cell_biology_-_2015_-_dutta_-_regional_cell_specific_rna_expression_profiling_of_facs_isolated_drosophila.pdf)

\[102] 酵母流式细胞荧光分选流程

Fluorescence Activated Cell Sorting of Yeast Cells Using Flow Cytometry[ https://en-cdn.bio-protocol.org/pdf/Bio-protocol1010332.pdf?rel\_link=Y24uYmlvLXByb3RvY29sLm9yZy9iaW8xMDEvZTEwMTAzMzI=](https://en-cdn.bio-protocol.org/pdf/Bio-protocol1010332.pdf?rel_link=Y24uYmlvLXByb3RvY29sLm9yZy9iaW8xMDEvZTEwMTAzMzI=)

\[103] Tissue-Specific Gene Expression Profiling by Cell Sorting[ https://sci-hub.ru/downloads/2019-02-02/9f/ip2015.pdf#navpanes=0\&view=FitH](https://sci-hub.ru/downloads/2019-02-02/9f/ip2015.pdf#navpanes=0\&view=FitH)

\[104] 微生物流式分选的单细胞样品制备及存活率提高的方法优化[ http://journals.im.ac.cn/html/wswxtbcn/2023/11/tb23115068.htm](http://journals.im.ac.cn/html/wswxtbcn/2023/11/tb23115068.htm)

\[105] Protocol Guide: Immunofluorescent Staining of Whole-mount Organoids Using Antibodies[ https://www.sigmaaldrich.com/US/en/technical-documents/protocol/cell-culture-and-cell-culture-analysis/3d-cell-culture/protocol-guide--immunofluorescent-staining-of-whole-mount-organo](https://www.sigmaaldrich.com/US/en/technical-documents/protocol/cell-culture-and-cell-culture-analysis/3d-cell-culture/protocol-guide--immunofluorescent-staining-of-whole-mount-organo)

\[106] 科学网-实验操作 | mIHC 实验流程 + 常见问题 (详细版) | MCE-蒲姣姣的博文[ https://wap.sciencenet.cn/blog-3536222-1500970.html?mobile=1](https://wap.sciencenet.cn/blog-3536222-1500970.html?mobile=1)

\[107] 冰冻切片如何做mIHC?|荧光|洗脱|抗体|切片|孵育|-健康界[ https://www.cn-healthcare.com/articlewm/20251204/wap-content-1662048.html](https://www.cn-healthcare.com/articlewm/20251204/wap-content-1662048.html)

\[108] 体外类器官培养技术流程与压差培养箱应用解析[ https://www.iesdouyin.com/share/video/7521790085387341113](https://www.iesdouyin.com/share/video/7521790085387341113)

\[109] Quantification of cell death and proliferation of patient-derived ovarian cancer organoids through 3D imaging and image analysis[ https://researchprofiles.ku.dk/files/375970479/1\_s2.0\_S2666166723006500\_main\_1\_.pdf](https://researchprofiles.ku.dk/files/375970479/1_s2.0_S2666166723006500_main_1_.pdf)

\[110] 类器官荧光染色实验流程-金准生物专注于干细胞和免疫细胞磁珠分选与培养，是干细胞,免疫学研究的专业化服务平台[ http://www.pbmedicals.com/index.php?a=new\_nav\_list\&m=Article\&newid=260](http://www.pbmedicals.com/index.php?a=new_nav_list\&m=Article\&newid=260)

\[111] STAR Protocols 穿刺活检、胸腹积液高效制备患者来源类器官方法\_搜狐网[ https://m.sohu.com/a/948232434\_121774867/](https://m.sohu.com/a/948232434_121774867/)

\[112] Novel assay methods for cancer patient derived organoids[ https://www.moleculardevices.com/sites/default/files/en/assets/scientific-posters/dd/3d-biology/novel-assay-methods-for-cancer-patient-derived-organoids.pdf?request\_type=Demo\&type=bundle](https://www.moleculardevices.com/sites/default/files/en/assets/scientific-posters/dd/3d-biology/novel-assay-methods-for-cancer-patient-derived-organoids.pdf?request_type=Demo\&type=bundle)

\[113] Combination of a STAT3 inhibitor with anti-PD-1 immunotherapy is an effective treatment regimen for a vemurafenib-resistant melanoma[ https://www.cell.com/cms/10.1016/j.omto.2022.06.001/attachment/0ccd4e55-7985-4d1f-a9a9-3378d307e226/mmc1.pdf](https://www.cell.com/cms/10.1016/j.omto.2022.06.001/attachment/0ccd4e55-7985-4d1f-a9a9-3378d307e226/mmc1.pdf)

\[114] Cerebrospinal fluid concentrations of vemurafenib in patients treated for brain metastatic BRAF-V600 mutated melanoma[ https://www.sci-hub.ru/download/2024/5716/8330137ba6ef5c4642a5bbeead00f67f/10.1097@cmr.0000000000000162.pdf](https://www.sci-hub.ru/download/2024/5716/8330137ba6ef5c4642a5bbeead00f67f/10.1097@cmr.0000000000000162.pdf)

\[115] A phase I, randomized, open-label study of the multiple-dose pharmacokinetics of vemurafenib in patients with BRAF V600E mutation-positive metastatic melanoma - PubMed[ https://www.ncbi.nlm.nih.gov/pubmed/24178368](https://www.ncbi.nlm.nih.gov/pubmed/24178368)

\[116] BRAF V600E突变在儿童型低级别胶质瘤中的[ https://www.iesdouyin.com/share/video/7473479209071955239](https://www.iesdouyin.com/share/video/7473479209071955239)

\[117] 深圳湾实验室肿瘤研究所[ https://icr.szbl.ac.cn/ResearchResults/info.aspx?itemid=487](https://icr.szbl.ac.cn/ResearchResults/info.aspx?itemid=487)

\[118] Combination Treatment with the BRAFV600E Inhibitor Vemurafenib and the BH3 Mimetic Navitoclax for BRAF-Mutant Thyroid Carcinoma - PubMed[ https://pubmed.ncbi.nlm.nih.gov/30869573/](https://pubmed.ncbi.nlm.nih.gov/30869573/)

\[119] Src-dependent DBL family members drive resistance to vemurafenib in human melanoma[ https://aacrjournals.org/cancerres/article-pdf/doi/10.1158/0008-5472.CAN-19-0244/2876382/0008-5472\_can-19-0244v1.pdf](https://aacrjournals.org/cancerres/article-pdf/doi/10.1158/0008-5472.CAN-19-0244/2876382/0008-5472_can-19-0244v1.pdf)

\[120] Vemurafenib Induces Senescent Phenotype with Increased Adhesion in BRAF Mutant A375 but not in Wild Type BRAF SK-MEL-2 Melanoma Cells[ https://apb.tbzmed.ac.ir/PDF/apb-15-176.pdf](https://apb.tbzmed.ac.ir/PDF/apb-15-176.pdf)

\[121] Optimizing Optical Flow Cytometry for Cell Volume-Based Sorting and Analysis[ https://pmc.ncbi.nlm.nih.gov/articles/PMC3024321/](https://pmc.ncbi.nlm.nih.gov/articles/PMC3024321/)

\[122] 4 Core Techniques For Improving Fluorescence Activated Cell Sorting Results[ https://expertcytometry.com/4-techniques-improving-fluorescence-activated-cell-sorting-results/](https://expertcytometry.com/4-techniques-improving-fluorescence-activated-cell-sorting-results/)

\[123] 流式平台\_平台服务\_基础医学院[ https://med.szu.edu.cn/bms/ptfw/lspt](https://med.szu.edu.cn/bms/ptfw/lspt)

\[124] 流式细胞术常见问题与解决方案优化实验精准度[ https://www.iesdouyin.com/share/video/7485962657510493499](https://www.iesdouyin.com/share/video/7485962657510493499)

\[125] 5 Ways to Improve Your Fluorescent Protein Sorting[ https://bitesizebio.com/26862/5-ways-to-improve-your-fluorescent-protein-sorting/](https://bitesizebio.com/26862/5-ways-to-improve-your-fluorescent-protein-sorting/)

\[126] Flow Cytometry Optimisation[ https://stjohnslabs.com/flow-cytometry-optimisation/](https://stjohnslabs.com/flow-cytometry-optimisation/)

\[127] 怡起做科研｜流式分选进阶：实验流程优化与科学设计[ http://mp.weixin.qq.com/s?\_\_biz=Mzg2MjkwMDE5OQ==\&mid=2247484090\&idx=1\&sn=c68bcd717d6506107eb924853321da84\&scene=0](http://mp.weixin.qq.com/s?__biz=Mzg2MjkwMDE5OQ==\&mid=2247484090\&idx=1\&sn=c68bcd717d6506107eb924853321da84\&scene=0)

\[128] Mastering FACS for Synthetic Biology[ https://www.numberanalytics.com/blog/mastering-facs-synthetic-biology](https://www.numberanalytics.com/blog/mastering-facs-synthetic-biology)

\[129] Organoid Immunohistochemistry Protocol[ https://wellslab.dgsom.ucla.edu/sites/default/files/media/documents/Organoid\_CulturedCell\_staining.pdf](https://wellslab.dgsom.ucla.edu/sites/default/files/media/documents/Organoid_CulturedCell_staining.pdf)

\[130] Breast cancer patient-derived organoids for the investigation of patient-specific tumour evolution[ https://link.springer.com/content/pdf/10.1186/s12935-024-03375-5.pdf](https://link.springer.com/content/pdf/10.1186/s12935-024-03375-5.pdf)

\[131] Quantification of cell death and proliferation of patient-derived ovarian cancer organoids through 3D imaging and image analysis[ https://researchprofiles.ku.dk/files/375970479/1\_s2.0\_S2666166723006500\_main\_1\_.pdf](https://researchprofiles.ku.dk/files/375970479/1_s2.0_S2666166723006500_main_1_.pdf)

\[132] Studying Immunogenic Cell Death in Human Colorectal Cancer Organoids[ https://www.dovepress.com/studying-immunogenic-cell-death-in-human-colorectal-cancer-organoids-peer-reviewed-fulltext-article-OTT](https://www.dovepress.com/studying-immunogenic-cell-death-in-human-colorectal-cancer-organoids-peer-reviewed-fulltext-article-OTT)

\[133] A method for sectioning and immunohistochemical analysis of stem cell-derived 3D organoids[ https://pmc.ncbi.nlm.nih.gov/articles/PMC4900235/](https://pmc.ncbi.nlm.nih.gov/articles/PMC4900235/)

\[134] Establishment and Analysis of Three-Dimensional (3D) Organoids Derived from Patient Prostate Cancer Bone Metastasis Specimens and their Xenografts | Protocol (Translated to Japanese)[ https://www.jove.com/t/60367/establishment-analysis-three-dimensional-3d-organoids-derived-from?language=Japanese](https://www.jove.com/t/60367/establishment-analysis-three-dimensional-3d-organoids-derived-from?language=Japanese)

\[135] Establishment of a large-scale patient-derived high-risk colorectal adenoma organoid biobank for high-throughput and high-content drug screening[ https://bmcmedicine.biomedcentral.com/counter/pdf/10.1186/s12916-023-03034-y.pdf](https://bmcmedicine.biomedcentral.com/counter/pdf/10.1186/s12916-023-03034-y.pdf)

\[136] Single-Cell Resolution Three-Dimensional Imaging of Intact Organoids

&#x20;Published: June 5, 2020

doi: 10.3791/60709[ https://www.jove.com/t/60709/single-cell-resolution-three-dimensional-imaging-intact-organoids](https://www.jove.com/t/60709/single-cell-resolution-three-dimensional-imaging-intact-organoids)

\[137] Combination of a STAT3 inhibitor with anti-PD-1 immunotherapy is an effective treatment regimen for a vemurafenib-resistant melanoma[ https://www.cell.com/cms/10.1016/j.omto.2022.06.001/attachment/0ccd4e55-7985-4d1f-a9a9-3378d307e226/mmc1.pdf](https://www.cell.com/cms/10.1016/j.omto.2022.06.001/attachment/0ccd4e55-7985-4d1f-a9a9-3378d307e226/mmc1.pdf)

\[138] Sox9依赖性的药物抗性“记忆状态”获得会诱导BRAF黑色素瘤中Sox6和Sox7的相互表达 - 生物通[ https://m.ebiotrade.com/newsf/2026-1/202601240847362622.htm](https://m.ebiotrade.com/newsf/2026-1/202601240847362622.htm)

\[139] Design, Synthesis, and Bioactivity Assessment of Modified Vemurafenib Analog[ https://pdfs.semanticscholar.org/60e8/649dba308860cbfd2667e39d8cf559101e5c.pdf](https://pdfs.semanticscholar.org/60e8/649dba308860cbfd2667e39d8cf559101e5c.pdf)

\[140] Understanding therapeutic tolerance through a mathematical model of drug-induced resistance[ https://www.biorxiv.org/content/10.1101/2024.09.04.611211v1.full.pdf](https://www.biorxiv.org/content/10.1101/2024.09.04.611211v1.full.pdf)

\[141] Design, Synthesis, and Bioactivity Assessment of Modified Vemurafenib Analog[ https://mdpi-res.com/d\_attachment/pharmaceuticals/pharmaceuticals-18-01161/article\_deploy/pharmaceuticals-18-01161.pdf?version=1754391403](https://mdpi-res.com/d_attachment/pharmaceuticals/pharmaceuticals-18-01161/article_deploy/pharmaceuticals-18-01161.pdf?version=1754391403)

\[142] Assessing OATP1B1- and OATP1B3-Mediated Drug-Drug Interaction Potential of Vemurafenib Using R-Value and Physiologically-Based Pharmacokinetic Models[ https://pubmed.ncbi.nlm.nih.gov/32590030/](https://pubmed.ncbi.nlm.nih.gov/32590030/)

\[143] Hypoxia-Driven Mechanism of Vemurafenib Resistance in Melanoma[ https://aacrjournals.org/mct/article-pdf/15/10/2442/1850741/2442.pdf](https://aacrjournals.org/mct/article-pdf/15/10/2442/1850741/2442.pdf)

\[144] HSP70 Inhibition Limits FAK-Dependent Invasion and Enhances the Response to Melanoma Treatment with BRAF Inhibitors[ https://cancerres.aacrjournals.org/content/canres/76/9/2720.full.pdf](https://cancerres.aacrjournals.org/content/canres/76/9/2720.full.pdf)

\[145] Tissue-Specific Gene Expression Profiling by Cell Sorting[ https://sci-hub.ru/downloads/2019-02-02/9f/ip2015.pdf#navpanes=0\&view=FitH](https://sci-hub.ru/downloads/2019-02-02/9f/ip2015.pdf#navpanes=0\&view=FitH)

\[146] Optimizing Settings - BD FACSCalibur Instructions For Use Manual[ https://www.manualslib.com/manual/1260537/Bd-Facscalibur.html?page=90](https://www.manualslib.com/manual/1260537/Bd-Facscalibur.html?page=90)

\[147] Untitled[ https://www.edwinvanderpol.com/downloads/articles/2024/Woud\_2024\_Cytometry\_A\_Calibrated\_imaging\_flow\_cytometer\_Suppl2.pdf](https://www.edwinvanderpol.com/downloads/articles/2024/Woud_2024_Cytometry_A_Calibrated_imaging_flow_cytometer_Suppl2.pdf)

\[148] Flow cytometry analysis (FACS)[ https://bio-protocol.org/exchange/minidetail?id=9538170\&type=30\&searchid=EM1692662400021453\&sort=169](https://bio-protocol.org/exchange/minidetail?id=9538170\&type=30\&searchid=EM1692662400021453\&sort=169)

\[149] 1 Add your fluorochromes to th[ https://cdn.fccf.aws.mskcc.org/Sony\_ID\_7000\_Create\_an\_Experiment\_SOP\_a8f16911b5.pdf](https://cdn.fccf.aws.mskcc.org/Sony_ID_7000_Create_an_Experiment_SOP_a8f16911b5.pdf)

\[150] Checklist for FACS Cell Analysis/Cell Sorting[ https://www.uniklinikum-jena.de/iki/en/Device+Center+Cytometry/Checklist+for+FACS+Cell+Analysis\_Cell+Sorting-p-25.html](https://www.uniklinikum-jena.de/iki/en/Device+Center+Cytometry/Checklist+for+FACS+Cell+Analysis_Cell+Sorting-p-25.html)

\[151] Fluorescence-Activated Cell Sorting for Analysis of Cell Type-Specific Responses to Salinity Stress in Arabidopsis and Rice[ https://pmc.ncbi.nlm.nih.gov/articles/PMC4164160/](https://pmc.ncbi.nlm.nih.gov/articles/PMC4164160/)

\[152] The Basic FACS on ALDEFLUOR™: The Quick Guide to Flow Cytometry[ https://www.stemcell.com/basic-facs-on-aldefluor-the-quick-guide-to-flow-cytometry-lp.html](https://www.stemcell.com/basic-facs-on-aldefluor-the-quick-guide-to-flow-cytometry-lp.html)

> （注：文档部分内容可能由 AI 生成）