# 生物实验技术合集

一个用滑块、示意图和论文案例讲解常见生物实验技术的中文网页。内容包括 PCR、凝胶电泳、RT-qPCR、Western blot、ELISA 和荧光显微镜。

## 本地使用

下载项目目录，用浏览器打开 `index.html`。网页可以离线使用，打开论文原文需要联网。选择一种技术后，可以先用滑块观察信号变化，再看对应的文献案例。点击已附的论文图版可放大，展开「读图示意」可对照讲解。[网页入口](index.html)

## 免责声明

本项目仅供教学与文献阅读。互动图、模拟数值和简化图解用于说明原理。实际实验请遵循所在机构的规范和正式实验方案，临床判断请由专业人员结合实际情况作出。引用研究结果时，请核对论文原文的实验条件、图注和适用范围。第三方内容的使用遵循各自的许可。

## 文件与发布

- index.html 包含页面和离线字体。图版通过相对路径加载。
- assets/figures/ 是允许随项目再分发的截取图。署名、原文和许可见下表。
- assets/local-figures/ 存放本地学习用的四张图，已列入 .gitignore。浏览本地项目可以看到它们。对外发布时，这些案例会显示读图示意和论文入口。

如果以后用 GitHub Pages，可将 index.html 与 assets/figures/ 放在发布根目录。下列第三方图版和内嵌字体沿用各自的许可。公开非商业版本若要加入 CC BY-NC 图，应保留署名与许可说明。其他本地图版按原文的许可范围或取得的授权使用。

## 图版来源

截图来自所列论文的对应图版。处理仅包含裁切及转为 PNG，保留图中的标签、坐标和信号。页面另有独立制作的教学示意。

| 技术 | 图版与文件 | 许可 | 原文 |
|---|---|---|---|
| PCR | Fig. 2N `assets/figures/fig2n-pcr.png` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Hou 等，Theranostics，2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC11898302/) |
| 凝胶电泳 | Fig. 5b `assets/figures/fig5b-gel.png` | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Hwang 等，Nature Communications，2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC7873242/) |
| RT-qPCR | Fig. 1A `assets/local-figures/fig1a-rt-qpcr.png` | 保留所有权利 | [Wang 等，Toxicology Research，2024](https://doi.org/10.1093/toxres/tfae079) |
| Western blot | Fig. 1B `assets/local-figures/fig1b-western-blot.png` | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) | [Zhang 等，Nucleic Acids Research，2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12038396/) |
| ELISA | Fig. 2i `assets/local-figures/fig2i-elisa.png` | [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) | [Yin 等，Nature Communications，2026](https://doi.org/10.1038/s41467-026-78920-z) |
| 荧光显微镜 | Fig. 2h `assets/local-figures/fig2h-fluorescence.png` | [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/) | [Yin 等，Nature Communications，2026](https://doi.org/10.1038/s41467-026-78920-z) |
