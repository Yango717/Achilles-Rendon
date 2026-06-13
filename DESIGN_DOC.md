# 跟腱 Achilles Tendon 科普网站 — 设计文档

## 项目概述

一个参加比赛的解剖学科普交互式网页，主题为跟腱（Achilles Tendon）。采用沉浸式电影化叙事，风格参考 Nanfu Global 国际官网 + Apple 产品页 + Tesla 展示页。

- **技术栈**：纯静态 HTML/CSS/JS，零构建步骤，浏览器直接打开
- **语言**：中文为主，解剖学术语保留英文（如"跟腱 Achilles Tendon"）
- **视觉方向**：生物力学叙事风 — 滚动驱动的力量传导之旅
- **交付物**：单个 `index.html` + `images/` 目录，双击 `index.html` 即可运行

---

## 全局视觉系统

### 配色方案

| 用途 | 色值 | 说明 |
|------|------|------|
| 背景主色 | `#0A0A0F` | 纯黑偏蓝底色 |
| 能量橙（主强调色） | `#FF4D00` | 跟腱能量脉冲、高亮线条 |
| 暖橙（辅助强调） | `#FF8C42` | 次级高亮、渐变过渡 |
| 深蓝（辅助） | `#1A1A2E` | 卡片背景、区块底色 |
| 白色 | `#FFFFFF` | 主标题、核心文字 |
| 灰色（层级） | `#888888` / `#CCCCCC` / `#666666` | 正文、副标题、辅助信息 |

### 字体方案（Google Fonts CDN）

```
- Inter（700, 900）        → 英文标题、数字
- Noto Sans SC（300, 400, 700） → 中文正文
- JetBrains Mono（400）    → 数据展示
```

### 动效语言

| 类型 | 技术 | 应用场景 |
|------|------|---------|
| 序列帧动画 | CSS `@keyframes` + JS 阶段控制 | Act 1 开场一镜到底 |
| 滚动驱动 | GSAP ScrollTrigger（CDN） | Act 3-10 内容渐现 |
| 粒子效果 | Canvas 2D | Act 4 能量流、背景粒子 |
| 数字滚动 | `IntersectionObserver` + `requestAnimationFrame` | Act 3/5/9 数据展示 |
| 3D 视差 | CSS `perspective` + `translateZ` + 鼠标跟随 | Act 2 Hero 模型旋转 |
| 微交互 | CSS `transition` / `transform` | hover、卡片悬浮 |

### 全局 CSS 变量

```css
:root {
  --bg-primary: #0A0A0F;
  --bg-card: #1A1A2E;
  --accent: #FF4D00;
  --accent-warm: #FF8C42;
  --text-primary: #FFFFFF;
  --text-secondary: #CCCCCC;
  --text-muted: #888888;
  --text-dim: #666666;
  --border-subtle: rgba(255, 255, 255, 0.06);
  --font-title: 'Inter', 'Noto Sans SC', sans-serif;
  --font-body: 'Noto Sans SC', sans-serif;
  --font-mono: 'JetBrains Mono', monospace;
}
```

---

## 文件结构

```
/
├── index.html              # 单页面，所有 CSS/JS 内嵌
└── images/
    ├── opening/            # Act 1 开场序列帧（6张）
    │   ├── phase1-athlete.png      # 运动员起跑剪影
    │   ├── phase2-zoom.png         # 镜头推进跟腱
    │   ├── phase3-collagen.png     # 胶原纤维内部
    │   ├── phase4-tunnel.png       # 能量通道隧道
    │   ├── phase5-pullback.png     # 后退重组
    │   └── phase6-final.png        # 定格发光跟腱
    ├── hero/
    │   └── tendon-hero.png         # Hero 区跟腱模型（大图，用于视差旋转）
    ├── anatomy/
    │   ├── tendon-anatomy.png      # 跟腱解剖结构标注图
    │   └── force-path.png          # 力量传导路径图
    ├── motion/
    │   ├── walking.png             # 行走剪影
    │   ├── running.png             # 跑步剪影
    │   ├── jumping.png             # 跳跃剪影
    │   └── sprinting.png           # 冲刺剪影
    ├── injury/
    │   ├── healthy.png             # 健康跟腱
    │   ├── tendinitis.png          # 炎症
    │   ├── degeneration.png        # 退化
    │   ├── partial-tear.png        # 部分撕裂
    │   └── rupture.png             # 断裂
    ├── recovery/
    │   ├── injury.png
    │   ├── treatment.png
    │   ├── rehabilitation.png
    │   ├── rebuild.png
    │   └── return.png
    ├── prevention/
    │   ├── warmup.png
    │   ├── stretching.png
    │   ├── strength.png
    │   ├── load.png
    │   └── footwear.png
    └── ending/
        └── final-athlete.png       # 结尾运动员冲刺
```

- **所有图片由用户提供**，文件名请与上述一致
- 图片格式建议 PNG（透明底）或 WebP
- Hero 区建议提供 1200×1200 以上的跟腱模型图

---

## 页面结构（10幕）

整个页面是一个 `<main>` 容器，内含 10 个 `<section>`，每幕至少 `100vh`。

```
<section id="act-1-opening">
<section id="act-2-hero">
<section id="act-3-strongest">
<section id="act-4-force">
<section id="act-5-motion">
<section id="act-6-injury">
<section id="act-7-recovery">
<section id="act-8-prevention">
<section id="act-9-science">
<section id="act-10-finale">
<footer>
```

---

## 各幕详细设计

### Act 1 · 一镜到底开场 `#act-1-opening`

**目的**：电影级开场，自动播放，用户观看（非交互驱动）

**时长**：约 8-10 秒

**状态机**：6 个 Phase 自动推进，使用 JavaScript `setTimeout` 链控制

| Phase | 时长 | 画面 | 技术实现 |
|-------|------|------|---------|
| 1 | 0-1.5s | 纯黑背景，运动员剪影渐现（`opacity 0→1`），跟腱区域橙红色脉冲光（`box-shadow` 动画 + `@keyframes pulse`） | CSS opacity + box-shadow animation |
| 2 | 1.5-3s | 镜头"推进"，画面 `scale(1→2.5)`，能量沿跟腱向上流动 | CSS `transform: scale()` + `transition` |
| 3 | 3-5s | 穿透皮肤，进入胶原纤维内部。纤维束图片渐现，Canvas 粒子沿纤维方向高速流动 | 图层 opacity 切换 + Canvas 粒子流 |
| 4 | 5-7s | 能量通道隧道效果——Canvas 绘制径向粒子隧道，橙红粒子从中心向外高速穿越 | Canvas 2D 粒子隧道（极坐标粒子系统） |
| 5 | 7-8.5s | 镜头后退，画面 `scale(2.5→1)`，纤维重组为跟腱 → 脚踝 → 透明解剖模型 | CSS reverse scale + 图层替换 |
| 6 | 8.5-10s | 定格于发光跟腱 → 渐隐（`opacity 1→0`），过渡到 Act 2 | fade out |

**交互**：
- 开场期间 `overflow: hidden` 锁死滚动
- 右下角 "Skip →" 跳过按钮（opacity 0.3，hover 变亮）
- 开场结束后自动解锁滚动，Act 1 `display: none`

**Canvas 粒子隧道算法**（Phase 4）：
```
每帧:
  在中心生成 N 个粒子
  每个粒子有: 角度θ, 半径r, 速度v, 生命life
  r += v * dt  (向外运动)
  life -= dt
  绘制: 粒子颜色从 #FF4D00(r=0) 渐变到 #FF8C42(r=max) 再渐隐
  粒子坐标: x = cx + r*cos(θ), y = cy + r*sin(θ)
  速度随 r 增大: v = baseSpeed * (1 + r/100)  → 远处粒子更快，产生透视隧道感
```

---

### Act 2 · Hero `#act-2-hero`

**目的**：首页冲击力，确立了"这不是医学网站"的调性

**布局**：左右分栏
- 左侧（50%）：文字区
- 右侧（50%）：3D 视差模型

**文字内容**：
```
<h1>运动的力<br><span>始于此处</span></h1>
<p>THE POWER OF MOVEMENT</p>
<p>Every step begins here.</p>
```

**跟腱模型区域**：
- 图片 `images/hero/tendon-hero.png` 放在一个 CSS 3D 透视容器中
- 容器：`perspective: 1000px; transform-style: preserve-3d;`
- 鼠标移动时，图片跟随旋转：`rotateY(±15deg) rotateX(±10deg)`
- 跟腱区域叠加一个发光层（`radial-gradient` 叠加，`mix-blend-mode: screen`）

**鼠标跟随公式**：
```js
container.addEventListener('mousemove', (e) => {
  const rect = container.getBoundingClientRect();
  const x = (e.clientX - rect.left) / rect.width - 0.5;  // -0.5 ~ 0.5
  const y = (e.clientY - rect.top) / rect.height - 0.5;
  image.style.transform = `rotateY(${x * 30}deg) rotateX(${-y * 20}deg)`;
});
```

---

### Act 3 · 人体最强韧的肌腱 `#act-3-strongest`

**目的**：数据冲击感，回答"为什么跟腱重要"

**布局**：标题居中上方，3 个数据卡片横向排列

**文字**：
```
<h2>人体最强韧<br>的肌腱</h2>
<p>THE STRONGEST TENDON IN THE HUMAN BODY</p>
```

**3 个数据卡片**：
| 数值 | 标签 | 备注 |
|------|------|------|
| 15,000N | 最大承载负荷 Maximum Load Capacity | |
| 30% | 比钢更强（按重量）Stronger Than Steel By Weight | |
| 2× | 每步承受体重 Body Weight Every Step | |

- 卡片进入视口时（`IntersectionObserver`，threshold 0.5），数字从 0 滚动到目标值
- 背景使用 `images/anatomy/tendon-anatomy.png`，以视差效果缓慢上移（`translateY` 随 scroll 变化）
- 卡片：半透明深蓝底 `background: rgba(26, 26, 46, 0.8)`，`backdrop-filter: blur(10px)`，边框 `1px solid rgba(255, 77, 0, 0.15)`

**数字滚动算法**：
```js
function animateNumber(el, target, duration = 2000) {
  const start = 0;
  const startTime = performance.now();
  function update(now) {
    const elapsed = now - startTime;
    const progress = Math.min(elapsed / duration, 1);
    // easeOutExpo
    const eased = progress === 1 ? 1 : 1 - Math.pow(2, -10 * progress);
    const current = start + (target - start) * eased;
    el.textContent = formatNumber(current, target);
    if (progress < 1) requestAnimationFrame(update);
  }
  requestAnimationFrame(update);
}
```

---

### Act 4 · 力量如何传递 `#act-4-force`

**目的**：用户直观看到力量如何通过跟腱传递

**标题**：
```
<h2>力量如何传递</h2>
<p>HOW FORCE IS TRANSFERRED</p>
```

**内容**：纵向流程图 + Canvas 粒子流

```
  [肌肉收缩 Muscle Contraction]
         ↓  ← Canvas 粒子沿此路径流动
  [跟腱 Achilles Tendon]
         ↓
  [跟骨 Calcaneus]
         ↓
  [地面反作用力 Ground Reaction Force]
```

- 4 个节点从上到下排列，每个节点是一个圆角卡片
- 节点之间用 Canvas 线条连接，橙红色粒子沿线条从上向下流动
- 滚动触发：每个节点进入视口时亮起（`opacity 0.3→1`，边框发光）
- Canvas 覆盖在节点区域上方，`pointer-events: none`

**粒子沿路径流动算法**：
```js
// 路径定义为贝塞尔曲线或直线段数组
const paths = [
  { from: node1Bottom, to: node2Top },
  { from: node2Bottom, to: node3Top },
  { from: node3Bottom, to: node4Top },
];
// 每个路径上分布粒子
// 粒子在路径上的 t 值随时间增加（0→1），到达终点后从起点重新开始
// 粒子间距随机（模拟自然流动），速度略有随机变化
```

---

### Act 5 · 运动中的跟腱 `#act-5-motion`

**目的**：展示跟腱在不同运动中的受力差异

**标题**：
```
<h2>运动中的跟腱</h2>
<p>ACHILLES IN ACTION</p>
```

**布局**：4 张卡片横向排列，响应式可换行

| 动作 | 图片 | 受力倍数 | 英文 |
|------|------|---------|------|
| 行走 | `walking.png` | 3× 体重 | Walking |
| 跑步 | `running.png` | 5× 体重 | Running |
| 跳跃 | `jumping.png` | 8× 体重 | Jumping |
| 冲刺 | `sprinting.png` | 10× 体重 | Sprinting |

- 每张卡片：深蓝底，圆角 16px
- 卡片中央为人体剪影图片，跟腱位置叠加发光（CSS `radial-gradient` + absolute 定位）
- hover 时卡片 `translateY(-8px)` + 边框亮起橙红色
- 受力数字进入视口时从 0 动画滚动到目标值

---

### Act 6 · 损伤演变过程 `#act-6-injury`

**目的**：通过横向时间轴展示跟腱损伤的5个阶段

**标题**：
```
<h2>损伤演变过程</h2>
<p>INJURY TIMELINE</p>
```

**布局**：横向滚动时间轴
- 5 个阶段节点沿一条水平线排列
- 每个节点：圆形图标 + 阶段名称 + 跟腱状态小图
- 节点之间用渐变线条连接（健康绿 → 警告橙 → 危险红）

| 阶段 | 颜色 | 图片 |
|------|------|------|
| 健康 Healthy | `#4CAF50` 绿 | `healthy.png` |
| 肌腱炎 Tendinitis | `#FFC107` 黄 | `tendinitis.png` |
| 退化 Degeneration | `#FF9800` 橙 | `degeneration.png` |
| 部分撕裂 Partial Tear | `#F44336` 红 | `partial-tear.png` |
| 断裂 Rupture | `#B71C1C` 深红 | `rupture.png` |

**交互**：
- 进入此 section 时，水平滚动锁定（`overflow-x` 由 GSAP ScrollTrigger 接管）
- 向下滚动转化为时间轴向右推进
- 当前活跃节点放大（`scale 1.3`），已过节点保持绿色，未到节点灰色
- 也可以点击节点直接跳转

**GSAP ScrollTrigger 横向滚动**：
```js
// 伪代码
gsap.to(timeline, {
  x: () => -(timeline.scrollWidth - window.innerWidth),
  ease: 'none',
  scrollTrigger: {
    trigger: '#act-6-injury',
    start: 'top top',
    end: () => `+=${timeline.scrollWidth - window.innerWidth}`,
    scrub: 1,
    pin: true,
  }
});
```

---

### Act 7 · 康复旅程 `#act-7-recovery`

**目的**：Apple 式逐屏叙事，展示康复全过程

**标题**：
```
<h2>康复旅程</h2>
<p>RECOVERY JOURNEY</p>
```

**布局**：5 个子节，每个子节占 `100vh`，垂直排列

```
Injury（损伤）     →  图片 + "了解损伤程度是第一步"
  ↓ scroll
Treatment（治疗）   →  图片 + "科学治疗，精准干预"
  ↓ scroll
Rehabilitation（康复） → 图片 + "循序渐进，重建力量"
  ↓ scroll
Rebuild（重建）     →  图片 + "更强的跟腱，更好的自己"
  ↓ scroll
Return To Sport（重返赛场） → 图片 + "回到你热爱的一切"
```

- 每个子节：左侧文字（固定），右侧图片区域（随滚动变化）
- 子节之间用一根发光竖线连接（表示旅程连续性）
- 滚动进入每个子节时：文字从下方 `translateY(40px)` + `opacity 0` 渐入
- 当前阶段竖线段亮起橙红色，已过阶段保持亮色，未到阶段灰色

---

### Act 8 · 预防 `#act-8-prevention`

**目的**：实用信息，Bento Grid 布局增加视觉趣味

**标题**：
```
<h2>预防胜于治疗</h2>
<p>PREVENTION IS POWER</p>
```

**布局**：Bento Grid（不规则宫格），2 大 + 3 小

```
┌─────────────────────┬──────────────┐
│                     │              │
│   热身 Warm-up      │  拉伸        │
│   （大卡片）        │  Stretching  │
│                     │  （小卡片）   │
├──────────────┬──────┴──────────────┤
│ 力量训练     │                     │
│ Strength     │   负荷管理          │
│ Training     │   Load Management  │
│ （小卡片）   │   （大卡片）        │
├──────────────┴─────────────────────┤
│                                     │
│   合适的鞋具 Proper Footwear       │
│   （横向长卡片）                    │
│                                     │
└─────────────────────────────────────┘
```

- 使用 CSS Grid：`grid-template-columns: 1fr 1fr; grid-template-rows: auto auto auto;`
- 每张卡片：背景图片 + 渐变遮罩 + 标题文字
- hover 时：卡片 `translateY(-4px)`，边框橙色发光，内部图片轻微放大 `scale(1.05)`
- 点击卡片展开 Modal 详情（包含预防建议文字）

**Modal**：
- 全屏半透明黑色遮罩 `rgba(0,0,0,0.8)`
- 居中白色卡片，圆角，包含标题 + 详细内容 + 关闭按钮
- 打开/关闭有 `scale(0.95→1)` / `scale(1→0.95)` + opacity 过渡

---

### Act 9 · 科学数据 `#act-9-science`

**目的**：数据密度冲击，建立权威感

**标题**：
```
<h2>科学数据</h2>
<p>SCIENCE. DATA. EVIDENCE.</p>
```

**布局**：4 个巨型数字，2×2 Grid

| 数值 | 标签 |
|------|------|
| 15,000N | 最大承载负荷 Load Capacity |
| 30% | 运动损伤涉及跟腱 Sports Tendon Injuries |
| 80% | 规范康复可重返运动 Return With Proper Rehab |
| 7-12× | 冲刺时承受体重 Body Weight During Sprinting |

- 每个数字进入视口时从 0 动画计数
- 背景有少量漂浮粒子（Canvas，全局复用），缓慢随机漂移
- 数字使用 `font-family: 'JetBrains Mono'` 等宽字体
- 数字下方标签使用橙色

---

### Act 10 · 升华结尾 `#act-10-finale`

**目的**：情感升华，留下记忆点

**动画序列**（滚动触发，GSAP Timeline）：
1. 跟腱发光模型 → 镜头拉远（`scale` 缩小）
2. 完整人体运动员出现
3. 运动员开始冲刺（序列帧或图片切换模拟）
4. 镜头跟随 → 定格
5. 大标题渐入

**标题**：
```
<h1>更强的肌腱<br>更强的你</h1>
<p>STRONGER TENDON<br>STRONGER YOU</p>
<p>每一步。每一次跳跃。每一个目标。</p>
<p>Every Step. Every Jump. Every Goal.</p>
```

**Footer**：
- 简洁暗色 Footer
- 版权信息 + 参考资料链接
- 极简设计，不抢戏

---

## 全局交互规范

### 滚动行为
- 使用 GSAP ScrollTrigger 管理所有滚动触发动画
- 平滑滚动：`scroll-behavior: smooth`（CSS）
- Act 1 期间锁死滚动（`overflow: hidden` on `<body>`），动画结束后解锁
- Act 6 横向滚动段使用 GSAP `pin` + 横向位移

### 光标
- 全局：默认白色箭头
- 可点击卡片：`cursor: pointer`
- Hero 模型区域：`cursor: grab` / `cursor: grabbing`（拖拽旋转感）

### 性能
- Canvas 粒子仅在对应 section 可见时运行（`IntersectionObserver`）
- 离开视口的 Canvas 暂停 `requestAnimationFrame` 循环
- 图片使用 `loading="lazy"` 延迟加载
- CSS 动画使用 `transform` 和 `opacity`（GPU 加速属性）

### 响应式
- 桌面优先设计（1920×1080 / 1440×900）
- 移动端：不做复杂适配，保证内容可读即可（比赛展示用桌面）
- 断点：`max-width: 768px` 时卡片纵向堆叠，字号缩小

---

## CDN 依赖

```html
<!-- GSAP + ScrollTrigger -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>

<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700;900&family=Noto+Sans+SC:wght@300;400;700&family=JetBrains+Mono:wght@400&display=swap" rel="stylesheet">
```

---

## 实现优先级

1. **骨架搭建**：HTML 结构 + CSS 全局样式 + 所有 section 布局
2. **Act 2 Hero**：鼠标跟随 3D 视差（核心视觉锚点）
3. **Act 3 数据数字**：滚动触发计数器（数字冲击力）
4. **Act 1 开场**：序列帧动画（电影级开场）
5. **Act 4 力量传导**：Canvas 粒子流
6. **Act 5 运动展示**：卡片 hover 交互
7. **Act 6 损伤时间轴**：GSAP 横向滚动
8. **Act 7 康复旅程**：逐屏渐现
9. **Act 8 预防 Bento**：Grid 布局 + Modal
10. **Act 9 科学数据**：第二轮数字动画
11. **Act 10 结尾**：序列帧冲刺 + 标题渐入
12. **全局打磨**：粒子背景、过渡动画、性能优化

---

## 注意事项

- 所有图片（`images/` 目录下的文件）由你提供，请按上述文件名命名
- 如果某张图片暂时没有，先用纯色 placeholder 代替，不影响开发
- 页面需在 Chrome/Edge 最新版测试（比赛展示用）
- Canvas 粒子系统注意性能——粒子总数控制在 500 以内
- GSAP ScrollTrigger 需要 `gsap.registerPlugin(ScrollTrigger)` 注册
