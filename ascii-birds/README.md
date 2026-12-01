# ascii-birds

一群由字符组成的鸟，在纸色的天空里扇翅、滑翔、聚散。

> **原创归属**：字符渲染的创意与画法出自 **[stackedlol/ascii-sharks](https://github.com/stackedlol/ascii-sharks)**（作者 drewdi，MIT License）。本项目只是把原作的海洋换成天空，把鱼群和鲨鱼换成鸟群。沿用了哪些内容、原许可证全文，见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 打开

双击 `index.html` 即可，不需要安装或构建。

- 轻点天空：附近的鸟会被惊起，惊慌在鸟群里一只传一只。
- 鼠标靠近：鸟会绕开。
- 跟随系统深浅色；开启“减少动态效果”时显示静止画面。
- 默认是又小又密的鸟群；网址末尾加 `#large` 换成少而大的鸟。

## 怎么画的

1. **飞行**：Reynolds boids（分离 / 对齐 / 聚合），参照原仓库的鱼群；再加一个缓慢游移的引导点，让整群鸟留在画面里。
2. **扇翅**：每只鸟在连续扇翅和滑翔之间切换。从下往上看，翅膀在上下止点时最短；下扑时翼尖前探，上收时翅膀变窄。转弯时内侧翅膀缩短。
3. **渲染**：沿用原仓库的方法。先把鸟的剪影画到低分辨率缓冲上，每个字符格做 3×4 次采样，再按覆盖率选字：边缘用 `.':;`，身体用 `8#@`。远处的鸟更淡、更小。

## License

- 本项目新写的代码：MIT，见 [LICENSE](LICENSE)。
- 原仓库 stackedlol/ascii-sharks：MIT，Copyright (c) 2026 drewdi，见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
