# Canvas Christmas Tree

一个用纯原生 Canvas 2D 写的粒子圣诞树网页。单文件、零依赖、零构建，双击 `index.html` 就能看。

A single-file Christmas tree rendered with vanilla Canvas 2D — no framework, no build step, no dependencies.

7🔗 **在线体验**：https://ttkx377339.github.io/canvas-christmas-tree/

![preview](assets/preview.png)

## 特性

- **粒子圣诞树**：整棵树由数千个粒子构成，挂件随视角旋转有纵深感
- **极光夜空**：多段带状极光 + 星空 + 飘雪 + 远山剪影，逐帧绘制
- **拖拽交互**：按住鼠标左右拖动旋转树体，上下拖动改变俯仰，滚轮缩放
- **点击放烟花**：点击空白处绽放一朵粒子烟花
- **年份可编辑**：标题上的年份可以直接点开改，保存在浏览器本地（`localStorage`）
- **隔空手势**：调用摄像头做本地像素差分识别，手掌左右移动即可转动树体；**画面不上传、无第三方模型**
- **背景音乐**：默认嵌入《Last Christmas》，外链失效时自动切内置合成伴奏

## 快速开始

```bash
git clone https://github.com/ttkx377339/canvas-christmas-tree.git
cd canvas-christmas-tree
```

然后直接双击 `index.html`，或者起一个本地静态服务器：

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080
```

不需要 `npm install`，不需要打包。

## 交互说明

| 操作 | 效果 |
|---|---|
| 按住拖动（左右） | 旋转树体 |
| 按住拖动（上下） | 调整俯仰角 |
| 滚轮 | 缩放 |
| 点击空白区域 | 放一朵烟花 |
| 点击标题上的年份 | 直接编辑，回车保存 |
| 点击右上「隔空手势」 | 开启摄像头手势控制 |
| 点击左上音乐按钮 | 开/关背景音乐 |

## 技术说明

- 全屏 `<canvas>` + `requestAnimationFrame` 逐帧绘制，没有引入任何图形库
- 极光用离屏 canvas 预烘焙，每帧只做一次 `drawImage`，避免重复计算
- 背景（极光底图 + 压暗 + 上下过渡）烘焙成静态图缓存，减少每帧开销
- 手势识别是逐帧灰度差分 + 质心追踪，全部在浏览器本地完成，无网络请求
- 没有 `fetch` / `XHR` / `WebSocket`，运行时不会向外发送任何数据

## 兼容性

- Chrome / Edge / Safari 近两年版本
- 手势功能依赖 `getUserMedia`：`file://` 直开在 Chrome 下可用；若浏览器限制，请用 `localhost` 或 HTTPS 访问
- 移动端可运行，但粒子数量未针对低端机优化

## 已知限制

- 标题字体通过 Google Fonts 加载，离线时会降级到系统衬线体
- 音乐使用网易云外链播放器，链接失效时自动切内置合成伴奏
- 极光底图为静态图，不随视角变化

## 版权与致谢

- **代码**：© 2026 ttkx377339，以 [MIT](LICENSE) 协议开源，可自由使用、修改、分发，保留版权声明即可
- **音乐**：《Last Christmas》词曲与录音版权归 Wham! 及相应版权方所有。本仓库**不包含任何音频文件**，只通过网易云音乐官方外链播放器引用，仅供个人学习与演示；如需商用请自行取得授权。外链失效时自动切换到内置 WebAudio 合成伴奏（原创，随本仓库以 MIT 授权）
- **字体**：Cormorant Garamond / Great Vibes / Parisienne / Noto Serif SC，经 Google Fonts 加载，遵循 SIL Open Font License
- **背景图**：`assets/aurora.jpg`、`assets/aurora2.jpg` 为项目自带背景素材，商用前请替换为你自己拥有版权的图片
- **无第三方运行时依赖**：手势识别为本地像素差分与质心追踪，不含任何预训练模型，摄像头画面不出本机

## License

[MIT](LICENSE) © 2026 ttkx377339
