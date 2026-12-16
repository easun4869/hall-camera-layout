# 大厅相机布局 3D

40 × 30 × 3 m 大厅（约 30 人）多相机布局方案的三维预览。纯静态单页（`index.html`），浏览器直接打开即可，不需要构建。

- 5 套方案对比（12 根 / 6 根柱，最远距离 11 m / 13 m，至少 3 / 4 视角）
- 地面每点可用视角数热图（≥3 为合格）
- 点相机：查看可用覆盖区、被柱子挡住/超距区域，以及按内参和位姿模拟的画面
- 点地面：查看该点被哪几台相机看到、视线最大夹角

依赖从 CDN 加载：three.js 0.147.0（cdnjs）、OrbitControls（jsDelivr）、IBM Plex 字体（Google Fonts）。需要支持 WebGL 的浏览器。

本地预览：`python3 -m http.server` 后打开 http://localhost:8000/ ，或直接双击 `index.html`。
