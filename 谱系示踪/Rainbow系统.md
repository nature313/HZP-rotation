# Rainbow系统

对于哺乳动物体系，荷兰的研究人员在2010年开发出Confetti小鼠，当时结果发表在《Cell》杂志上。这是一种报告小鼠，在与表达Cre等位基因的小鼠杂交时，可以用于细胞的追踪。

Confetti 小鼠包含Brainbow 2.1载体，只有当重组事件发生后才表达XFP。组织特异性的Cre重组导致细胞随机表达细胞核GFP、细胞膜CFP、细胞质YFP或细胞质RFP。利用Confetti小鼠，研究人员第一次描绘出肠隐窝内的细胞自我更新。他们认为这是一种研究细胞增殖的有力工具。

两年后，法国马赛吕米尼免疫中心（CIML）的研究人员以Brainbow 1.0-L载体为骨架，开发出另一种转基因小鼠Ubow。在他莫昔芬（tamoxifen）诱导后，小鼠体内表达Cre的每个细胞只发生一次重组事件，使得每个拷贝表达YFP或CFP，而不表达Cre的细胞表达默认的RFP。

他们随后利用Ubow构建体来追踪朗格汉斯细胞的命运。在Ubow小鼠中，表达YFP、CFP和RFP的细胞存在的频率并不相同。利用CFP++细胞群体，他们能够纵向地绘制真皮中朗格汉斯细胞的更新，并确定朗格汉斯细胞是通过特定细胞的增殖而补充的。

**新技术层出不穷**

2018年，日本研究人员开发出最新的Tetbow系统，它通过引入Tet-Off系统来增强XFP的表达，从而克服了Brainbow中XFP表达量低的问题。Tetbow的亮度增强使得人们能够在多个视野内追踪长达数毫米的神经元，而Brainbow技术只能区分单个视野内的神经元。Tetbow可通过质粒的电穿孔或腺相关病毒载体引入体内。

这个实验室还开发出另一个版本的Tetbow。它利用化学标签来取代XFP，适用于组织透明化（tissue clearing）。这种方法是让组织（比如大脑）变得透明，这样就能看到荧光神经元的3D结构。化学标签更加耐受组织透明化方法，并且能标记更稳定的合成荧光基团。

此外，美国奥本大学的Fernando Biase将细胞谱系追踪方法与单细胞测序相结合，来研究早期发育阶段的分化。他在去年9月发表了这种称为Rainbow-seq的方法。

Rainbow-seq是基于哈佛大学开发的Brainbow载体，它含有四种不同的荧光蛋白基因，可整合到细胞的基因组。经过处理后，细胞发出荧光，便于分裂时的追踪。将此方法与Smart-Seq2相结合，Biase追踪到哪个细胞发育成囊胚的哪个部分，然后寻找基因表达的相应变化。

单重组酶介导的单色报告基因就是最基础的使用Cre-loxp系统进行谱系示踪，该技术的关键在于评估驱动Cre的启动子的表达位置。而Cre-loxP系统的多色报告基因可用于单细胞标记和克隆分析，为单细胞增殖、分化后的命运提供了有价值的信息。这种报告系统也被称之为**“Brainbow”系统。**

![图片](https://mmbiz.qpic.cn/sz_mmbiz_jpg/Uibu63fGl6syFHtGx8lYoqxJV1WLWC41djib0MwWic3oygjnXGtEt1T1gXJ3aKVkeJO0VTn8mUXvOVfRCFV6dYd6Q/640?wx_fmt=jpeg&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=1)

在 Brainbow 系统中，Cre/lox重组可在三种或更多荧光蛋白（XFP）之间随机选择表达，从而提供了一种区分相邻神经元和可视化其他细胞相互作用的方法。根据lox 位点不同还可以分为Brainbow-1 与Brainbow-2。



**Brainbow-1**

Brainbow-1是在报告基因之间加入成对的不同的 lox 位点，通过 Cre 介导的切除实现不同的基因重组。

lox位点是一个34bp的序列，由两个13bp的反向回文重复序列和8bp的中间间隔序列组成：ATAACTTCATGTA-NNNTANNN-TATACGAAGTTAT。N表示可变碱基，不同的碱基选择可形成不同的Lox位点，除了野生型loxP，常见的还有Lox2272，Lox511，Lox5171等。在Cre酶的作用下，Lox变体不会与经典 loxP发生重组，但可以与相同的Lox变体发生重组。

利用这一特性，Brainbow-1通过在同一结构中交替使用变异 lox 位点和经典 loxP位点，cre酶会在任意一对相同的lox位点之间进行切除，同时去除另一对位点中的一个，从而防止进一步的重组。

**案例1**

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/Uibu63fGl6syFHtGx8lYoqxJV1WLWC41drSVRe2ZuBlicGOKzhfhIPniaCkuKvCPR1u1A75jibckBQoeibIbrCnDwTA/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=4)

当无Cre酶表达时：

1

该系统按照启动子的方向，表达红色荧光RFP。RFP序列后的Poly A（图示为pA）会介导基因停止表达，后续的元件均不表达，因而细胞呈现**红色**。

当Cre酶表达时，该系统会出现两种可能发生的情况：

1

序列中存在两个同向的loxP位点（图中黑色三角形），Cre酶会切除两个loxP位点之间的序列（红色荧光RFP序列被切除）。之后，该系统按照启动子的方向，表达黄色荧光YFP。YFP序列后的Poly A（图示为pA）会介导基因停止表达，后续的元件均不表达，因而细胞呈现**黄色**。

2

序列中存在两个同向的lox2272位点（图中斜条纹三角形），Cre酶会切除两个lox2272位点之间的序列（红色荧光RFP序列与黄色荧光YFP序列被切除）。之后，该系统按照启动子的方向，表达蓝色荧光M-CFP，因而细胞呈现**蓝色**。

**因此，细胞可能存在三种颜色：红色（cre未表达）；黄色、蓝色（cre表达）**

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/Uibu63fGl6syFHtGx8lYoqxJV1WLWC41dbm44LBLAwxFiaCsOGe2TXGyxRrGC7ng0gKhz0X4qCOolFbzBAO3nTpw/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=5)



**案例2**

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/Uibu63fGl6syFHtGx8lYoqxJV1WLWC41dtiaEJD0jX2QLB6zVVAgCVn9KbsCsSLqCVvicK3yiaaGm4ibWiblDqugzsPg/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=7)

当无Cre酶表达时：

1

该系统按照启动子的方向，表达橙色荧光OFP。OFP序列后的Poly A（图示为pA）会介导基因停止表达，后续的元件均不表达，因而细胞呈现**橙色**。

当Cre酶表达时，该系统会出现三种可能发生的情况：

1

序列中存在两个同向的loxN位点（图中斑点色三角形），Cre酶会切除两个loxN位点之间的序列（橙色荧光OFP序列被切除）。之后，该系统按照启动子的方向，表达红色荧光M-RFP。M-RFP序列后的Poly A（图示为pA）会介导基因停止表达，后续的元件均不表达，因而细胞呈现**红色**。

2

序列中存在两个同向的lox2272位点（图中斜条纹三角形），Cre酶会切除两个lox2272位点之间的序列（橙色荧光OFP序列与红色荧光M-RFP序列被切除）。之后，该系统按照启动子的方向，表达黄色荧光M-YFP，M-YFP序列后的Poly A（图示为pA）会介导基因停止表达，后续的元件均不表达，因而细胞呈现**黄色**。

3

序列中存在两个同向的loxP位点（图中黑色三角形），Cre酶会切除两个loxP位点之间的序列（橙色荧光OFP序列、红色荧光M-RFP序列与黄色荧光M-YFP序列被切除）。之后，该系统按照启动子的方向，表达蓝色荧光M-CFP，因而细胞呈现**蓝色**。

**因此，细胞可能存在三种颜色：橙色（cre未表达）；红色、黄色、蓝色（cre表达）。**

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/Uibu63fGl6syFHtGx8lYoqxJV1WLWC41dIVhffJ6I8ibLx1LxpFECO3jru9V5nQeKWQsLiapeWCcJJo2ha5OAqF3g/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=8)

**Brainbow-2**

在 Brainbow-2 中，存在一对或多对的相反方向的loxP 位点，这些相反的方向loxP 位点分隔多个报告基因的序列。

当两个loxP为反向时，Cre 可以倒转中间的报告基因的序列，从而产生多个重组结果。只要重组酶存在，倒转就可以持续。而通过限制cre酶的活性时间，就可以实现细胞中基因的稳定重组。

**案例1**

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/Uibu63fGl6syFHtGx8lYoqxJV1WLWC41dXwtb9WjHG4u59lM4pnl1x4PwUOoRIPaQkAx8f9pI5r4bobetmnvogw/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=11)

当无Cre酶表达时：

1

该系统按照启动子的方向，表达红色荧光RFP。RFP序列后的Poly A（图示为pA）会介导基因停止表达，后续的元件均不表达，因而细胞呈现**红色**。

当Cre酶表达时，序列中存在一对反向的loxP位点（图中黑色三角形），Cre 可以倒转两个loxP位点之间的序列，该系统会出现两种可能发生的情况：

1

倒转发生奇数次。该系统按照启动子的方向，表达蓝色荧光M-CFP。M-CFP序列后的Poly A（图示为pA）会介导基因停止表达，后续的元件均不表达，因而细胞呈现**蓝色**。

2

倒转发生偶数次。该系统按照启动子的方向，表达红色荧光RFP。RFP序列后的Poly A（图示为pA）会介导基因停止表达，后续的元件均不表达，因而细胞呈现**红色**。

**因此，细胞可能存在两种颜色：红色（cre未表达）；红色、蓝色（cre表达）。**

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/Uibu63fGl6syFHtGx8lYoqxJV1WLWC41dPL97Emv1bgNwdurWC5CmyneDSpkl0mZok5YxicWoiaHF44fOq35QFDgw/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=12)

**案例2**

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/Uibu63fGl6syFHtGx8lYoqxJV1WLWC41dibZQJzExibPo7NV3D7mWnDxEbwQzguD5lhI7mewInia6HLNm9XEY2zSLw/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=14)

当无Cre酶表达时：

1

该系统按照启动子的方向，表达绿色荧光nGFP。nGFP序列后的Poly A（图示为pA）会介导基因停止表达，后续的元件均不表达，因而细胞呈现**绿色**。

当Cre酶表达时，该系统会出现四种可能发生的情况：

**a.** LoxP位点①与③为同向，Cre酶切除①与③位点之间的序列（绿色荧光nGFP序列与黄色荧光YFP序列被切除），并介导反向的loxP位点③与④之间进行倒转：

1

倒转发生奇数次。该系统按照启动子的方向，表达蓝色荧光M-CFP。M-CFP序列后的Poly A（图示为pA）会介导基因停止表达，后续的元件均不表达，因而细胞呈现**蓝色**。

2

倒转发生偶数次。该系统按照启动子的方向，表达红色荧光RFP。RFP序列后的Poly A（图示为pA）会介导基因停止表达，后续的元件均不表达，因而细胞呈现**红色**。

**b.** loxP位点②与④为同向，Cre酶切除②与④位点之间的序列（红色荧光RFP序列与蓝色荧光M-CFP序列被切除），并介导反向的loxP位点①与②之间进行倒转：

3

倒转发生偶数次。该系统按照启动子的方向，表达绿色荧光nGFP。nGFP序列后的Poly A（图示为pA）会介导基因停止表达，后续的元件均不表达，因而细胞呈现**绿色**。

4

倒转发生奇数次。该系统按照启动子的方向，表达黄色荧光YFP。YFP序列后的Poly A（图示为pA）会介导基因停止表达，后续的元件均不表达，因而细胞呈现**黄色**。



**因此，细胞可能存在四种颜色：绿色（cre未表达）；蓝色、红色、绿色、黄色（cre表达）。**

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/Uibu63fGl6syFHtGx8lYoqxJV1WLWC41dIVcTw4xNdvcQrS2bYySvqemOaV9nd628X0iaZribCnAfUYTeb1oEeyHA/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=15)