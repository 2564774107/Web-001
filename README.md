# DJI Osmo Pocket 4 — 3D 产品展示网站

> 一寸万象，光影随行

在线预览：**[2564774107.github.io/Web-001](https://2564774107.github.io/Web-001/)**

---

## 项目简介

为 DJI Osmo Pocket 4 口袋云台相机构建的 **3D 产品爆炸拆解展示网页**。采用滚动驱动动画，用户向下滚动即可触发相机零件从中心向外 3D 炸裂飞散；向上回滚则零件原路归位，重新拼合为完整相机。

参考 [Capitolium](https://www.collabcapitolium.fr/) 设计风格，打造暗金轻奢工业高级质感。

---

## 页面结构（8 屏）

| 屏幕 | 内容 | 技术亮点 |
|------|------|----------|
| ① Hero | 全屏视频背景 + 滚动提示 | 原生视频播放，零特效覆盖，流畅不卡顿 |
| ② 3D 爆炸 | 12 个零件从中心辐射炸开，铺满全屏 | Three.js + GSAP ScrollTrigger 1:1 滚动绑定 |
| ③ 影像系统 | 1 英寸堆叠式 CMOS 展示 | 全屏大图背景 + 玻璃质感卡片 + 视差滚动 |
| ④ OLED 屏 | 2.0 英寸触控屏展示 | 左右交替布局 + 逐层文字滑入动画 |
| ⑤ 机身 | 一体化紧凑机身展示 | 渐变遮罩 + 金色装饰角标 |
| ⑥ 云台 | 三轴机械增稳展示 | 多样化入场动效 |
| ⑦ 音频 | 专业音频系统展示 | backdrop-filter 玻璃卡片 |
| ⑧ 智能 | 智能拍摄系统 + 参数 + 购买 | 规格卡片 stagger + 按钮微光动效 |

---

## 技术栈

| 技术 | 用途 |
|------|------|
| **Three.js** | 3D 场景渲染，零件模型加载与动画 |
| **GSAP ScrollTrigger** | 滚动驱动的爆炸动画，scrub 1:1 绑定 |
| **Lenis** | 全局平滑滚动，自定义缓动曲线 |
| **原生 HTML/CSS/JS** | 页面结构、样式、交互逻辑 |
| **rembg (U²-Net)** | AI 背景移除，将零件从白底图中抠出 |

---

## 核心特性

- **滚动 1:1 驱动**：滚动速度 = 拆解/组装速度，丝滑无跳变
- **真正的 3D 爆炸**：零件从产品中心向外飞出，伴随 X/Y/Z 三轴旋转和冲击波缩放脉冲
- **每个零件独立可控**：位置、旋转角度、Z 轴深度、动画延迟均可单独调节
- **Capitolium 风格设计**：暗金配色、全屏大图背景、玻璃质感卡片、段导航点
- **全局可调参数**：`CONFIG` 对象统一管理爆炸强度、旋转幅度、stagger 间隔
- **预留模型替换位**：当前使用 PNG 透明纹理，可替换为 `.glb` 3D 模型
- **响应式适配**：PC / 平板 / 手机均可流畅运行

---

## 本地运行

```bash
cd D:\AI\WEB
python -m http.server 8080
# 浏览器打开 http://localhost:8080
```

---

## 动画参数调节

修改 `index.html` 中的 `CONFIG` 对象（约第 520 行）：

```javascript
const CONFIG = {
  explosionStrength: 1.0,   // 爆炸强度倍率（>1 更强，<1 更弱）
  rotationAmount: 1.0,      // 旋转幅度倍率
  zDepthRange: 6,           // Z 轴深度范围
  staggerBase: 0.025,        // 零件动画 stagger 基数
};
```

---

## 文件结构

```
├── index.html              # 主页面（包含全部 CSS/JS）
├── sucai/
│   ├── images/
│   │   ├── shangpin.png    # 产品完整图
│   │   ├── shangpinchaifen.png  # 爆炸图参考
│   │   ├── shangpin_cutout.png  # 去底产品图
│   │   ├── parts/          # 6 张展示大图（屏 3-8）
│   │   └── parts_cutout/   # 12 张去底零件图（屏 2 爆炸）
│   └── text/
│       ├── vidio.mp4       # Hero 背景视频
│       └── *.md            # 产品文案参考
└── .gitignore
```
