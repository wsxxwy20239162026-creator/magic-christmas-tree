# Magic Christmas Tree

一个零依赖、可直接打开的交互式圣诞动画页面：圣诞老人和驯鹿从远方驶来，雪花旋转后聚成圣诞树；树上挂着礼物和彩球，轻点礼物可以打开，并为每个礼物上传、替换或移除图片。

## 快速开始

直接双击 `index.html`，或启动本地静态服务器：

```bash
python -m http.server 8080
```

访问：

```text
http://localhost:8080
```

浏览器会阻止页面在没有用户交互时自动播放声音，因此打开后需要点击“进入圣诞夜”。点击后会播放内置的《We Wish You a Merry Christmas》旋律；也可以在控制台上传自己的背景音乐。

## 交互功能

- 开场动画：圣诞老人、驯鹿和雪橇从远处驶来。
- 雪花聚树：中央雪花旋转，随后灯点汇聚成圣诞树。
- 礼物互动：轻点树上的礼物，盒盖会打开并显示图片。
- 图片编辑：每个礼物都可以选择本地图片、拖入图片或移除图片。
- 手势缩放：鼠标滚轮、双指捏合、左侧 `＋/−` 按钮或控制台滑块均可缩放。
- 旋转视角：鼠标或单指拖动画面。
- 重播开场：点击“重播开场”可重新播放圣诞老人和聚树动画。
- 配置持久化：标题、配色、礼物数量、音乐开关等保存在 `localStorage`。
- 礼物图片：保存在浏览器 IndexedDB 中，不会上传服务器。

## 文件说明

- `index.html`：当前完整版，包含开场动画、音乐、礼物图片和手势控制。
- `classic-tree.html`：上一版纯代码圣诞树，保留金色螺旋灯、实景背景和缩放控制。
- `LICENSE`：MIT 开源协议。

> 实景背景图可自行放入 `assets/kerry-centre-night.jpg`，或修改 `.photo-bg` 中的图片地址；仓库默认不包含该参考照片。

## 配置项

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | string | `圣诞快乐` | 主标题 |
| `subtitle` | string | `圣诞老人正带着礼物赶来` | 副标题 |
| `theme` | string | `gold` | 主题：`gold`、`red`、`blue` |
| `giftCount` | number | `9` | 树上礼物数量，范围 4–16 |
| `lightCount` | number | `460` | 灯串粒子数量 |
| `snowCount` | number | `230` | 雪花数量 |
| `zoom` | number | `1` | 画面缩放，范围约 0.6–2.2 |
| `autoRotate` | boolean | `true` | 是否自动旋转 |
| `rotateSpeed` | number | `0.1` | 自动旋转速度 |
| `musicEnabled` | boolean | `true` | 进入页面后是否播放音乐 |
| `santaEnabled` | boolean | `true` | 是否显示圣诞老人和驯鹿 |
| `snowEnabled` | boolean | `true` | 是否显示飘雪 |
| `photoBackground` | boolean | `true` | 是否使用实景夜景背景 |

## URL 参数

支持通过 URL 覆盖配置，例如：

```text
index.html?title=圣诞快乐&subtitle=愿你被温柔以待&theme=red&giftCount=12&musicEnabled=true
```

布尔值使用 `true/false` 或 `1/0`。

## 二次开发

页面使用原生 HTML、CSS、Canvas 2D、Web Audio API 和 IndexedDB，没有构建工具或第三方运行时依赖。

核心函数：

- `buildTree()`：生成树体、灯串和彩球数据。
- `buildGifts()`：生成礼物位置、颜色和打开状态。
- `drawSanta()` / `drawReindeer()`：绘制圣诞老人、驯鹿和雪橇。
- `drawSnowflake()`：绘制开场旋转雪花。
- `drawGifts()`：绘制礼物、盒盖和礼物内图片。
- `openGift()` / `handleGiftFile()`：打开礼物并处理图片上传。
- `scheduleMusic()`：使用 Web Audio 调度圣诞旋律。
- `frame()`：动画主循环。

浏览器控制台也可以调用：

```js
ChristmasTree.setConfig({
  title: '新年快乐',
  theme: 'blue',
  giftCount: 12
});

ChristmasTree.openGift('gift-0');
ChristmasTree.replay();
```

## 替换背景图

当前版本使用远程夜景图地址；也可以把图片放到 `assets/kerry-centre-night.jpg`，再修改 `.photo-bg` 中的 `background-image` 地址。

关闭“实景背景”后，页面会使用代码绘制的城市夜景。

## 自定义音乐

内置旋律由 Web Audio 实时合成，不需要音频文件。若要使用自己的音乐，可在控制台点击“上传音乐”，选择 MP3、WAV、M4A 等浏览器支持的音频文件。

## 开源协议

本项目使用 MIT License，详见 `LICENSE`。
