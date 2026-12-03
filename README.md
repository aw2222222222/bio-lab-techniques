# 生物实验技术合集

一个用滑块、教学动画和论文案例讲解生物湿实验技术的中文网页。[技术总表](index.html#methods)中的 104 项方法均配有动画，按确认使用的去重论文篇数排序。每项都有原理、应用示例、结果判读和论文案例，其中 46 项配有离线论文原图。[文献湿实验索引](index.html#literature)可按论文反查方法与读图线索。

## 本地使用

下载并解压完整的 ZIP，再用浏览器打开项目根目录的 `index.html`。展开任一技术可播放、暂停、重播或拖动动画进度，点击画面标签可跳转到相应阶段。论文图、动画、技术总表和文献索引均可离线查看，打开论文原文需要联网。在论文案例中点击图版可放大，展开「读图示意」可对照讲解。[下载 ZIP](https://github.com/aw2222222222/bio-lab-techniques/archive/refs/heads/main.zip) · [网页入口](index.html)

## 免责声明

本项目仅供教学与文献阅读。互动图、模拟数值和简化图解用于说明原理。实际实验请遵循所在机构的规范和正式实验方案，临床判断请由专业人员结合实际情况作出。引用研究结果时，请核对论文原文的实验条件、图注和适用范围。第三方内容的使用遵循各自的许可。

## 文件与发布

- `index.html` 包含页面和离线字体。
- `assets/figures/` 包含网页使用的 40 张论文图。目录与网页一同解压，图版通过相对路径加载。
- [项目维护说明](bioLab_readme.md) 记录了新增案例、离线验收、GitHub 发布及 Codex 接续的方法。

如果以后用 GitHub Pages，可将 `index.html` 与 `assets/figures/` 放在发布根目录。第三方图版和内嵌字体沿用各自的许可。带有 NC 条款的图版用于本项目的非商业教学。

## 图版来源

图片来自下列论文的对应图版。截取和 PNG 转存保留图中的标签、坐标、信号及比例尺。Yin 等的 Fig. 2h 和 2i 分别按原始面板截取，保留面板内的原始像素。页面另有独立制作的教学示意。

| 技术 | 图版与文件 | 许可 | 原文 |
|---|---|---|---|
| PCR | [Fig. 2N](assets/figures/fig2n-pcr.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Hou 等，Theranostics，2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC11898302/) |
| 凝胶电泳 | [Fig. 5b](assets/figures/fig5b-gel.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Hwang 等，Nature Communications，2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC7873242/) |
| RT-qPCR | [Fig. 1C](assets/figures/fig1c-rt-qpcr.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Li 等，Theranostics，2024](https://doi.org/10.7150/thno.101575) |
| Western blot | [Fig. 1B](assets/figures/fig1b-western-blot.png) | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) | [Zhang 等，Nucleic Acids Research，2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12038396/) |
| ELISA | [Fig. 2i](assets/figures/fig2i-elisa.png) | [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) | [Yin 等，Nature Communications，2026](https://doi.org/10.1038/s41467-026-78920-z) |
| 荧光显微镜 | [Fig. 2h](assets/figures/fig2h-fluorescence.png) | [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) | [Yin 等，Nature Communications，2026](https://doi.org/10.1038/s41467-026-78920-z) |
| ATAC-seq | [Fig. 3b](assets/figures/fig3b-atac-seq.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Godfrey 等，Nature Communications，2019](https://doi.org/10.1038/s41467-019-10844-3) |
| ChIP-seq | [Fig. 2b](assets/figures/fig2b-chip-seq.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Godfrey 等，Nature Communications，2019](https://doi.org/10.1038/s41467-019-10844-3) |
| CUT&Tag | [Fig. 2a](assets/figures/fig2a-cut-and-tag.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Kaya-Okur 等，Nature Communications，2019](https://doi.org/10.1038/s41467-019-09982-5) |
| 免疫共沉淀 | [Fig. 4J](assets/figures/fig4j-co-ip.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Li 等，Theranostics，2024](https://doi.org/10.7150/thno.101575) |
| 流式细胞术 | [Fig. 4Q](assets/figures/fig4q-flow-cytometry.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Hou 等，Theranostics，2025](https://doi.org/10.7150/thno.104713) |
| MeRIP-qPCR | [Fig. 3I](assets/figures/fig3i-merip-qpcr.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Hou 等，Theranostics，2025](https://doi.org/10.7150/thno.104713) |
| 同一微卫星位点在组织 DNA、单细胞 DNA 和 RNA 中的变异比例及置信区间 | [Fig. 2b](assets/figures/wang-fig2b-genome-rna.png) | 公有领域 | [Wang 等，bioRxiv 预印本，2026](https://doi.org/10.64898/2026.02.04.703915) |
| 脑和脊髓组织中的原位测序细胞分布图，含色标和比例尺 | [Fig. 2C](assets/figures/kukanja-fig2c-spatial-iss.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Kukanja 等，Cell，2024](https://doi.org/10.1016/j.cell.2024.02.030) |
| ARID1B、LMO4 及对照区域的染色质轨道和 ChIP-qPCR 富集柱图 | [Fig. 4c](assets/figures/godfrey-fig4c-chip-qpcr.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Godfrey 等，Nature Communications，2019](https://doi.org/10.1038/s41467-019-10844-3) |
| ARID1B 区域的两条 Capture-C 轨道、染色质标记及开放性信号 | [Fig. 1e](assets/figures/godfrey-fig1e-capture-c.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Godfrey 等，Nature Communications，2019](https://doi.org/10.1038/s41467-019-10844-3) |
| ARID1B 区域的新生 RNA 测序轨道和平均信号柱图 | [Fig. 2g](assets/figures/godfrey-fig2g-nascent-rna.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Godfrey 等，Nature Communications，2019](https://doi.org/10.1038/s41467-019-10844-3) |
| 野生型及增强子突变克隆中 ARID1B 和 CDK6 的相对表达 | [Fig. 2a](assets/figures/godfrey-fig2a-enhancer-phenotype.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Godfrey 等，Nature Communications，2019](https://doi.org/10.1038/s41467-019-10844-3) |
| SRSF6 区域对照和 NSUN2 敲除组的 MeRIP-seq 轨道 | [Fig. 3H](assets/figures/hou-fig3h-merip-seq.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Hou 等，Theranostics，2025](https://doi.org/10.7150/thno.104713) |
| 对照和两种敲除细胞中 SRSF6 RNA 的核内与胞质相对表达图 | [Fig. 3K](assets/figures/hou-fig3k-rna-fraction.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Hou 等，Theranostics，2025](https://doi.org/10.7150/thno.104713) |
| TMT-MS 测得的蛋白丰度变化火山图，标注上下调数量 | [Fig. 3A](assets/figures/hou-fig3a-proteomics.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Hou 等，Theranostics，2025](https://doi.org/10.7150/thno.104713) |
| m⁵C 点杂交与亚甲蓝总 RNA 信号，显示对照和两种敲除样本 | [Fig. 2B](assets/figures/hou-fig2b-dot-blot.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Hou 等，Theranostics，2025](https://doi.org/10.7150/thno.104713) |
| 不同细胞组的多柔比星浓度与相对细胞活力曲线 | [Fig. 2D](assets/figures/hou-fig2d-cell-viability.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Hou 等，Theranostics，2025](https://doi.org/10.7150/thno.104713) |
| 同组样本的考马斯亮蓝总蛋白和糖蛋白染色对照 | [Fig. 4D](assets/figures/hou-fig4d-glycoprotein.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Hou 等，Theranostics，2025](https://doi.org/10.7150/thno.104713) |
| 有无 PNGase F 条件下 ABC 转运蛋白分子量迁移图 | [Fig. 4E](assets/figures/hou-fig4e-deglycosylation.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Hou 等，Theranostics，2025](https://doi.org/10.7150/thno.104713) |
| 低级别和高级别膀胱癌的 SPOP 染色切片与比例尺 | [Fig. 1F](assets/figures/li-fig1f-ihc.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Li 等，Theranostics，2024](https://doi.org/10.7150/thno.101575) |
| 两组 T24 移植瘤体积随时间变化的曲线 | [Fig. 2A](assets/figures/li-fig2a-xenograft.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Li 等，Theranostics，2024](https://doi.org/10.7150/thno.101575) |
| 四种共培养与表达状态组合的 MTT 吸光度条形图 | [Fig. 3A](assets/figures/li-fig3a-mtt.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Li 等，Theranostics，2024](https://doi.org/10.7150/thno.101575) |
| 成球数量与同组明场和荧光图及尺度 | [Fig. 3B–C](assets/figures/li-fig3bc-sphere.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Li 等，Theranostics，2024](https://doi.org/10.7150/thno.101575) |
| SPOP 敲低组与对照组 5637 细胞的差异表达热图 | [Fig. 4A](assets/figures/li-fig4a-bulk-rna.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Li 等，Theranostics，2024](https://doi.org/10.7150/thno.101575) |
| STAT3 回收样本的泛素化拖尾和输入对照 | [Fig. 4L](assets/figures/li-fig4l-ubiquitination.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Li 等，Theranostics，2024](https://doi.org/10.7150/thno.101575) |
| SPOP 敲低样本中 STAT3 相对蛋白水平随时间的曲线 | [Fig. 4P](assets/figures/li-fig4p-chx.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Li 等，Theranostics，2024](https://doi.org/10.7150/thno.101575) |
| SPOP 启动子野生型与突变型在有无 VEZF1 条件下的报告信号 | [Fig. 7L](assets/figures/li-fig7l-luciferase.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Li 等，Theranostics，2024](https://doi.org/10.7150/thno.101575) |
| 两个 shRNA 样本、对照的 SPOP 与 GAPDH 条带 | [Fig. 3E](assets/figures/li-fig3e-rna-interference.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Li 等，Theranostics，2024](https://doi.org/10.7150/thno.101575) |
| 共聚焦和 3D-SIM 成像对比，含 DAPI 核染色和损伤焦点 | [Fig. 1b](assets/figures/natale-fig1b-microscopy.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Natale 等，Nature Communications，2017](https://doi.org/10.1038/ncomms15760) |
| 不同时间点的 STED 显微图、比例尺和焦点尺寸统计 | [Fig. 2b](assets/figures/natale-fig2b-sted.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Natale 等，Nature Communications，2017](https://doi.org/10.1038/ncomms15760) |
| 不同时点的 TUNEL、损伤标记和细胞核叠加图 | [Fig. 7f](assets/figures/natale-fig7f-tunel.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Natale 等，Nature Communications，2017](https://doi.org/10.1038/ncomms15760) |
| 内源 RNA 的多聚核糖体分布及沉降曲线 | [Fig. 4d](assets/figures/hwang-fig4d-polysome.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Hwang 等，Nature Communications，2021](https://doi.org/10.1038/s41467-021-21197-1) |
| eIF3b 和 IgG 免疫沉淀中各 RNA 相对输入的富集图 | [Fig. 4f](assets/figures/hwang-fig4f-clip.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Hwang 等，Nature Communications，2021](https://doi.org/10.1038/s41467-021-21197-1) |
| 目标 RNA 的红色原位信号、蛋白信号和细胞核叠加图 | [Fig. 5f](assets/figures/hwang-fig5f-rna-fish.png) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Hwang 等，Nature Communications，2021](https://doi.org/10.1038/s41467-021-21197-1) |
