# perturb-seq

与经典研究思路不同的是，perturb-seq在sgRNA载体中，附加了一段barcode序列，这段序列的功能是记录sgRNA的信息：



![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/laA9uLxm2HEHsDwb8ZNICPHEIykPflYlVWkNSdhUXwd2w70vQiabN99zKXyoCpmj3hR1M8lDic9GF9lq3u4l4ficw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=2)



**Perturb-seq流程及文库载体结构**

在后续的测序中，分别对单细胞的DNA与RNA进行文库构建：在DNA文库中，通过扩增barcode序列间接地获取sgRNA的信息；而RNA文库则用于对细胞转录组进行扩增。

在分析过程中，perturb-seq利用了常规单细胞测序的策略，使用单细胞UMI和barcode（不同于上文中提到的表征sgRNA的barcode序列）对每个细胞进行区分；而建库过程中，对于每一个细胞中的sgRNA及mRNA序列，它们都具有完全相同的barcode。因此，来自同一个细胞的转录谱信息能够与基因敲除信息产生对应，实现“在单细胞水平，发生特定敲除，并检测该细胞转录谱”。



![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/laA9uLxm2HEHsDwb8ZNICPHEIykPflYlSzmL7PIru5U01fk4gWc6kDg0eCd9HMnyq6icRPCAHL6k5AMRWYiaq22Q/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=3)

**Perturb-seq分析原理**

（sgRNA相关序列与mRNA相关序列具有相同的barcode序列）

尽管perturb-seq能够在单细胞水平进行CRISPR筛选，但是，其依然存在一些问题。例如，使用barcode间接代表sgRNA的序列限制了文库的大小（barcode所能编码的文库大小是有限的）；此外，perturb-seq的每个载体中仅含有一条sgRNA，易发生脱靶效应。

**CROP-seq——改良设计**

使用barcode间接代表sgRNA的序列的另一个问题是在进行测序和分析时，易发生鉴定错误。为了解决这一问题，在2017年，Christoph Bock团队开发出一种新的技术——CROP-seq。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/laA9uLxm2HEHsDwb8ZNICPHEIykPflYl14S2eGPxjLceibH6YcaEKRhXMJwNHZPFVHEXYL5iaSQBnWiaszgOVruicg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=4)

***Datlinger, Paul et al. Nat Methods. 2017\***



与perturb-seq不同的是CROP-seq创新性地引入了一种直接对sgRNA进行测序的方法：其在慢病毒载体的3'LTR区域中插入sgRNA序列，当慢病毒发生整合时，3'LTR中的sgRNA元件将发生拷贝，并转移到5'LTR中，且发挥正常的sgRNA功能。而原先3'LTR区域的sgRNA则会与抗性基因一起产生mRNA，且带有polyA尾巴。由于带有polyA的序列能够使用单细胞测序的常规建库方法检测，这一设计巧妙地利用单细胞RNA测序，同时获得了mRNA和sgRNA的序列。



***![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/laA9uLxm2HEHsDwb8ZNICPHEIykPflYlzx5YX7ibTteRYQCUVZTsicTymHNuwibk9ULicupduwUqmG36VoBILRCq3g/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=5)\***

**CROP-seq的载体结构与检测原理**

**（sgRNA 加polyA尾巴，按mRNA方式检测）**

但美中不足的是，这一设计限制了慢病毒载体的装载量，且依然没有解决单个sgRNA敲除中可能存在的脱靶问题。但是，这一技术证明了在单细胞层面同时直接检测sgRNA与mRNA具有可行性，为后续技术的开发奠定了理论基础。



**● Direct Capture Perturb-seq●**

在2020年，Britt Adamson团队提出了一个全新的解决方案——Direct Capture Perturb-seq。这一方案同时解决了Perturb-seq中的两大关键问题：sgRNA可能无法精确检测、单个sgRNA敲除易发生脱靶。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/laA9uLxm2HEHsDwb8ZNICPHEIykPflYlC1qIK1HQ3FwvpUoTlHbYzo2ibtib8dBeH2hgSXWtpoicxOo1KssudVFpQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=6)

***Replogle, Joseph M et al. Nat Biotechnol. 2020\***



与先前的技术相比，Direct Capture Perturb-seq在sgRNA的设计上有着很大的不同。在该技术中，sgRNA的序列经过特殊的优化设计，使其既能发挥sgRNA的功能（敲除基因），又能够在测序时被特异性地捕获。这一设计大大地提高了测序时sgRNA检测的准确率，且保证了文库容量（因为没有引入其它无关序列）。

此外，Direct Capture Perturb-seq的一个载体中能够同时携带2个针对同一个基因的sgRNA，这一设计也大大提高了敲除的效率，有效地减少了脱靶效应的产生。



![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/laA9uLxm2HEHsDwb8ZNICPHEIykPflYlTvvRGicqLfic2zCSjgT1n6hyyrK84hwYG4j3QrAeHMBCyECMLGsZibhug/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=7)

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/laA9uLxm2HEHsDwb8ZNICPHEIykPflYl3Ss9Id20Gj93v9iancFyBAo9ibShOW4k7S1zRSK00tfjZYfFGC7H8GCA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=8)

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/laA9uLxm2HEHsDwb8ZNICPHEIykPflYlatiaGljxRW4yfjoQrI6lCuich4nFrzDjicC9HibZaV3uljZJhUicJgY4dlA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=9)

**Direct Capture Perturb-seq的载体结构**

总之，Direct Capture Perturb-seq结合了Perturb-seq和CROP-seq的优点，是Perturb-seq中的“集大成者”；但是，其也存在一些其它问题：如这一技术只能与10X测序平台兼容，与其它测序平台的兼容性较差。