在支持的视频站内的网页中点击视频链接会打开[QLivePlayer](https://github.com/IsoaSFlus/QLivePlayer/)来播放。相比原版网页，此播放器更专注于观看体验，在保持在线播放、弹幕显示时，提供了更快的加载、更低的占用、清爽的界面和对硬件解码的良好支持，与mpv无缝集成。

其官方仓库中的提供了脚本[`open-with-qliveplayer.user.js`](https://github.com/IsoaSFlus/QLivePlayer/blob/master/misc/open-with-qliveplayer.user.js)，此脚本与原版区别：

- 原版需按下`Alt-Q`然后动一下鼠标以打开指向的链接；此脚本则拦截了单击，您仍可使用右键菜单来打开网页版。

- 原版操作设计得以在页面空白处实施，以打开当前页面；此脚本无法效仿，也没有设计其它途径来打开当前页面。

- 原版在链接上方部分区域实施操作也可（取决于页面布局）；此脚本只查找确实被光标指向着的节点中的链接。

- 除了能被浏览器识别目标地址的普通`<a>`链接外，另外一种不显示地址的、由脚本代码实现的链接也能被正确地拦截。

- 原版暂时无法针对某些iframe中的内容生效（比如b站的那个下拉动态）；此脚本可以生效。

- 原版不支持直播链接；此脚本支持直播链接。

- 改进代码质量、优化性能。

**目前支持站点及下载链接：**
- [BiliBili](https://github.com/Chinory/tampermonkey-scripts/raw/main/click-to-qliveplayer-bilibili.js)
- [Douyu](https://github.com/Chinory/tampermonkey-scripts/raw/main/click-to-qliveplayer-douyu.js)
- [Huya](https://github.com/Chinory/tampermonkey-scripts/raw/main/click-to-qliveplayer-huya.js)
- [Twitch](https://github.com/Chinory/tampermonkey-scripts/raw/main/click-to-qliveplayer-twitch.js)

**TODO:**

- 设计仅用鼠标的方法来打开当前页面，可能是上下文菜单
