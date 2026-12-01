# Third-party notices / 原仓库与致谢

## stackedlol/ascii-sharks

本项目的字符渲染方法来自 **[stackedlol/ascii-sharks](https://github.com/stackedlol/ascii-sharks)**，原作者 **drewdi**（仓库由 [stackedlol](https://github.com/stackedlol) 维护）。字符海洋、字符鲨鱼这一创意及其画法都属于原作者，本项目只是把海洋换成了天空，把鲨鱼和鱼群换成了鸟群。

- 原仓库：https://github.com/stackedlol/ascii-sharks
- 参考版本：[`fff1af0`](https://github.com/stackedlol/ascii-sharks/commit/fff1af0a4d1ba6315d02982bd904b83ca016a14e)（2026-11-19）
- 原仓库许可证：MIT License，全文见本文末尾

### 沿用自原仓库的内容

- **渲染思路**：等宽字符网格；把形状逐格栅格化并做超采样；按覆盖率选字，边缘用稀疏字符、实心处用密集字符（参照原仓库 `src/renderer.ts` 中的 `SKIN_RAMP = ":;t%SX8#@"` 和 `EDGE_LIGHT = ".',\`"`）。
- **配色**：浅色的“纸上石墨”（纸色 `#f7f6f3`，墨色 `#232323`，远处的物体向纸色淡出），以及深色的黑底。
- **字符格与字体**：格高等于格宽 × 1.45，字号为格高 × 0.74，字重 600，等宽字体。
- **群体运动**：参照原仓库 `src/world.ts` 中鱼群的 Reynolds boids 结构（分离 / 对齐 / 聚合），以及惊慌在个体之间传递的做法。

### 本项目新写的内容

`index.html` 中的代码是为本项目重新编写的，没有直接复制原仓库的源文件。鸟的剪影与扇翅、滑翔动作，引导点，点击惊飞，以及单文件页面结构，都是新增的。

无论是否构成“substantial portions”，本项目都保留原作者的版权与许可声明，以示尊重。

### 原仓库许可证全文

```
MIT License

Copyright (c) 2026 drewdi

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 原创风格的来源

“连拍”“留白”“水墨”“诗行”“星图”五种风格是本项目原创的，不来自上面的原仓库。它们的灵感出处如下：

- **连拍**：法国生理学家艾蒂安-朱尔·马雷（Étienne-Jules Marey）19 世纪 80 年代拍摄的鸟类飞行连续摄影，只借用了这个观念。
- **留白**、**水墨**：中国画的留白和水墨、剪纸，属于公共的艺术传统。
- **诗行**：使用的诗句全部出自唐宋诗词，早已进入公有领域：杜甫《绝句》《登高》、王勃《滕王阁序》、张若虚《春江花月夜》、李白《宣州谢朓楼饯别校书叔云》《独坐敬亭山》、柳宗元《江雪》、陶渊明《饮酒·其五》、王维《鸟鸣涧》、贾岛《题李凝幽居》、刘禹锡《乌衣巷》、晏殊《浣溪沙》。
- **星图**：星座图的连线画法。

## Noto Serif SC

“诗行”风格通过 Google Fonts 在线加载 Noto Serif SC 的子集（只含诗句里用到的字，SIL Open Font License 1.1），字体文件不包含在本仓库中。离线时会回退到系统宋体。

## Geist Mono

页面通过 Google Fonts 在线加载 Geist Mono（SIL Open Font License 1.1，© The Geist Project Authors），字体文件不包含在本仓库中。离线时会回退到系统自带的等宽字体。

## Noto Sans SC

“汉字”风格通过 Google Fonts 在线加载 Noto Sans SC 的子集（只含 丶一乙了羽鸟飞，SIL Open Font License 1.1），字体文件不包含在本仓库中。离线时会回退到系统中文字体。
