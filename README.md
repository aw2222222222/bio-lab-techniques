# 生物实验技术合集

一个用滑块、教学动画和论文案例讲解生物湿实验技术的中文网页。[技术总表](index.html#methods)中的 104 项方法均配有动画，按确认使用的去重论文篇数排序。其中 12 项还配有原始论文图版和读图说明。[文献湿实验索引](index.html#literature)可按论文反查方法与读图线索。

## 本地使用

下载并解压完整的 ZIP，再用浏览器打开项目根目录的 `index.html`。展开任一技术可播放、暂停、重播或拖动动画进度，点击画面标签可跳转到相应阶段。论文图、动画、技术总表和文献索引均可离线查看，打开论文原文需要联网。在论文案例中点击图版可放大，展开「读图示意」可对照讲解。[下载 ZIP](https://github.com/aw2222222222/bio-lab-techniques/archive/refs/heads/main.zip) · [网页入口](index.html)

## 免责声明

本项目仅供教学与文献阅读。互动图、模拟数值和简化图解用于说明原理。实际实验请遵循所在机构的规范和正式实验方案，临床判断请由专业人员结合实际情况作出。引用研究结果时，请核对论文原文的实验条件、图注和适用范围。第三方内容的使用遵循各自的许可。

## 文件与发布

- `index.html` 包含页面和离线字体。
- `assets/figures/` 包含网页使用的 12 张论文图。目录与网页一同解压，图版通过相对路径加载。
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
