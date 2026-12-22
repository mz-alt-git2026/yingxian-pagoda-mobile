# 应县木塔 · 一木千年（手机端）

从 [yingxian-pagoda](https://github.com/huangbai-AI/yingxian-pagoda) 中提取主 3D 模型、木纹材质与环境背景，
单独制作的手机构图单页。保留了原项目的木塔模型、扫描木纹、月夜氛围与宋体字形，
去掉了桌面端的长页面、后处理与多章节导览，把体验压缩成一段自动播放的镜头。

## 在线访问

- GitHub Pages：<https://mz-alt-git2026.github.io/yingxian-pagoda-mobile/>
- 发布仓库（只保存构建产物）：<https://github.com/mz-alt-git2026/yingxian-pagoda-mobile>

## 页面流程

1. **仰观**（0–5.8s）：正面低机位，镜头沿塔身自下而上。
2. **绕塔**（5.8–16.0s）：从塔顶高度开始，自上而下绕塔一周，回到正面。
3. **千年**（16.0–21.0s）：绕塔结束时，介绍卡片开始用 5 秒缓慢升起，与最后一段镜头
   落位同步；21.0s 镜头停下时，卡片恰好完全打开。塔身保留在卡片上方作为背景。
4. **阅读与自由观塔**：在卡片内下滑（滚动）可阅读五段图文，四张上传图片随文展示，
   点击图片可在页内查看大图，再次点击图片或空白处即可关闭。点击卡片顶部“下滑收起”，或在顶部把手上向下滑，
   卡片会整体滑出屏幕，只在底部留一根无文字、无边框的居中横杆。此时镜头时间轴冻结，
   塔身静止，可用单指旋转、双指缩放；在底部横杆上向上滑或轻点一下，卡片会重新升起，
   并保留刚才的观看角度和阅读位置。右上角“重播”或卡片中的“重新仰望”会回到正面
   起始视角重新播放（在减少动态效果模式下则回到介绍卡片）。

右上角“跳过”可直接进入文字介绍，进入后按钮变为“重播”；手动跳过时卡片快速打开，
只有自然播放到结尾时才使用与镜头同步的 5 秒缓开。
`prefers-reduced-motion` 生效时会跳过镜头和展开动画，直接显示介绍；卡片收起后
仍保留底部横杆与“重播”按钮用于返回原视角。镜头播放期间也可以点击底部横杆提前
跳过，直接打开介绍卡片。

## 本地运行

```bash
npm install
npm run dev
```

开发地址默认是 `http://localhost:5173/`。构建并预览生产版本：

```bash
npm run build
npm run preview
```

本机当前使用的静态服务（监听所有网卡，手机可访问）：

```bash
python -m http.server 5189 --bind 0.0.0.0 --directory dist
# 电脑本机：http://127.0.0.1:5189/
# 手机（同一 Wi-Fi / 热点）：http://<电脑局域网 IP>:5189/
```

当前电脑的局域网地址是 `http://10.227.244.190:5189/`（IP 会随网络变化），
二维码见 `shots/phone-qr.png`。

也可以使用开发服务器：`npm run dev -- --host 0.0.0.0`，再用手机打开终端里
显示的局域网地址。手机和电脑需要在同一个 Wi-Fi/热点下；如果打不开，先检查
Windows 防火墙是否允许 Python 或所用端口。

### 关于 `.tmp`

Vite 构建时的 esbuild 会往 `os.tmpdir()` 写中间文件。`vite.config.js` 已把
`TEMP`/`TMP`/`ESBUILD_TMPDIR` 指到项目下的 `.tmp`，在拒绝访问
`AppData\Local\Temp` 的环境里也能正常构建。

## 技术实现

- Vite + Three.js；GLTFLoader + DRACOLoader 加载 Draco 压缩的 `yingxian.glb`
- 自定义镜头时间轴：正面上升 → 下降并绕 Y 轴 360° → 落回正面（16.0s）→
  卡片 5 秒缓开，与镜头在 21.0s 同时落位
- 卡片常驻：收起后底部只留一根无文字、无边框的横杆；横杆上滑或轻点展开，
  卡片顶部把手下滑或点击收起
- 自然播完时卡片使用 5 秒缓开，与最后一段镜头同步；跳过或手动重开使用 0.72s 快开
- 卡片收起后冻结时间轴，启用 OrbitControls（单指旋转、双指缩放、滚轮缩放）；
  重新展开卡片不会重置已选视角
- 正文独立滚动，图片懒加载；点击在页内打开大图，再次点击、点击右上角关闭按钮或按 Esc 退出
- 模型去除 3 组重复内嵌贴图，由外部扫描木纹接管；网格简化并重新 Draco 压缩
- 台基与阶梯保持轴向对齐，上方六层相对台基旋转 22.5°，使带牌匾和门口的正面朝向默认起始镜头
- 扫描木纹（颜色 / 法线 / 粗糙度）与月夜背景改为 WebP，保留古木、浅木、朱漆等色差
- 原项目的场景环境与一次性阴影贴图；镜头/灯光/模型静止后停止重绘
- 手机屏幕的渲染倍率上限为 1.6，桌面为 1.8
- 响应式布局：竖屏（含 320px 小屏）、桌面、以及横屏时的紧凑底部卡片
- 纯 CSS 背景（大气云层、月亮、雾光与暗角，底部渐隐压掉角落树影），不依赖后期处理

## 资产与内容来源

- 3D 模型 `public/models/yingxian.glb`：取自原项目 `public/models/yingxian.glb`，去除内嵌贴图并经
  meshoptimizer 简化后重新做 Draco 压缩（18.63 MB → 6.46 MB，三角面约 176 万 → 106 万）
- 木纹 `public/materials/timber-{color,normal,roughness}.webp`：取自原项目 `public/materials/`
  并转为 1536px WebP
- 背景 `public/environment/{atmosphere,night-sky}.webp`：取自原项目 `public/environment/`
  并转为 WebP
- 构建产物约 11.0 MB（优化前约 32.5 MB）
- 字体 `public/fonts/pagoda-serif*.woff2`：取自原项目 `public/fonts/`
- Draco 解码器：取自原项目 `public/draco/`
- 图文素材 `public/content/yingxian-{photo,levels,national-geographic,interior}.jpg`：
  用户提供的实景、结构示意图、立面图解与剖面图；图示作者与出处在页面图注中标注

模型与背景资产版权归原作者所有，这里仅用于科普展示。木塔为数字科普重建，
依据公开资料与建筑照片制作，不是文物测绘模型。

## 目录

```
index.html            页面结构与文字
src/main.js           镜头时间轴、加载与控制
src/surface.js        木纹材质替换
src/environment.js    地面、石板与栏杆程序化场景
src/style.css         全部视觉样式与响应式规则
public/               模型、材质、背景、字体、Draco
scripts/              Playwright 验证脚本（需要本机 Chrome）
shots/                各阶段验证截图
```

## 验证

在 390×844 的移动视口、375×667、320×568、412×915、844×390 横屏和
1440×900 桌面上运行过 Playwright 检查：介绍卡片无横向溢出，正文可以滚动，
四张插图全部加载；在 390×844 上验证了底部仅横杆的收起状态、横杆上滑/轻点展开、
顶部把手下滑收起、点击横杆提前跳过、单指旋转、双指缩放、滚轮缩放、
重新展开保留视角，以及“重播”回到正面起始视角；图片点击后在页内打开大图，
再次点击大图即关闭，且按 Esc 关闭大图不会收起卡片；自然播完时卡片缓慢打开且
与 21.0s 的镜头结束同步，手动跳过时仍快速打开；减少动态效果模式与横屏底部卡片
布局也已覆盖。截图见 `shots/peek.png`、`shots/auto-mid.png`、`shots/auto-open.png`、
`shots/card-top.png`、`shots/card-reopened.png`、`shots/explore-peek.png`、
`shots/lightbox.png`、`shots/before-close.png`、`shots/after-r035-close.png` 等。
