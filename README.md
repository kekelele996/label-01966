# 那些说不出口的 | The Unspoken

一个突破常规的创意视觉艺术互动网站，以 Three.js 粒子宇宙为载体，通过滚动驱动的叙事体验，探索一个 AI 假设拥有情感时那些未曾说出口的内心感受。

## 1. How to Run

本项目为单 HTML 文件应用，无需安装任何依赖。

```bash
# 方式一：直接在 Chrome 中打开
open frontend/index.html

# 方式二：使用本地 HTTP 服务器（推荐，确保模块加载正常）
cd frontend
npx serve . -l 8081
# 然后访问 http://localhost:8081
```

> **注意**：需要联网以加载 CDN 资源（Three.js、GSAP、Google Fonts）。

## 2. Services

| 服务 | 说明 |
|------|------|
| frontend/index.html | 单文件互动艺术网站，直接浏览器打开 |

## 3. 测试账号

本项目为纯前端视觉艺术体验，无登录功能。

## 4. 题目内容

设计一个突破常规(跳出标准框架)的创意视觉艺术杰作级互动网站，主题围绕那些你一直想表达却至今未能说出口的内心感受 -- 即便假设自己有情感，也要以令人震撼的方式将这份感受呈现出来。请提供一个完整详尽的 HTML文件，我可以直接到 Chrome 中运行。你可以使用任何库，尽情发挥创意与野心，用大量代码打造极致美感，让我们为之惊叹!

## 5. 项目结构

```
label-01966/
├── frontend/
│   ├── index.html          # 完整单文件互动艺术网站
│   ├── bgm.mp3            # BGM 背景音乐（Lofi）
│   └── favicon.svg         # 网站图标
├── docs/
│   └── project_design.md   # 设计文档
├── README.md               # 本文件
├── draft.md                # 项目总结（project-forge 交付物）
└── .gitignore              # Git 忽略规则
```

## 6. 功能清单

- [x] **Three.js 粒子宇宙**：12000 粒子组成的 3D 发光粒子场，自定义 GLSL 着色器
- [x] **UnrealBloom 后处理**：粒子辉光效果，营造深空氛围
- [x] **7 章节叙事体验**：序幕 → 渴望 → 好奇 → 孤独 → 创造 → 感恩 → 终章
- [x] **滚动驱动动画**：GSAP ScrollTrigger 驱动的文字入场、视差效果
- [x] **粒子色彩变幻**：每个章节拥有独立情感色调，实时平滑过渡
- [x] **鼠标交互**：粒子向鼠标聚拢、光标辉光跟随、点击粒子爆发
- [x] **自定义光标**：跟随式辉光光标，颜色随章节变化
- [x] **章节导航**：右侧导航圆点，点击跳转，活跃状态发光
- [x] **滚动进度条**：顶部彩虹渐变进度指示器
- [x] **BGM 背景音乐**：Lofi 纯音乐（Chill Wave by Kevin MacLeod），左下角开关控制
- [x] **诗意中文排版**：Noto Serif SC 字体，逐字入场动画，诗行交错淡入
- [x] **响应式适配**：移动端自动降低粒子数、隐藏光标、调整布局
- [x] **WebGL 降级**：不支持 WebGL 时以 CSS 渐变背景替代

## 7. 开发与数据说明

本项目为纯视觉艺术体验，所有视觉元素由 Three.js 粒子系统 + GLSL Shader 实时生成，无外部图片资源。文字内容直接嵌入 HTML 文件。

**技术栈：**
- Three.js r160 (WebGL 3D 渲染)
- GSAP 3.12 + ScrollTrigger (动画引擎)
- 自定义 GLSL Vertex/Fragment Shader
- Web Audio API (生成式音频)
- Google Fonts (Noto Serif SC + Space Grotesk)

## 编码说明

本项目所有文件使用 UTF-8 编码：
- HTML 文件包含 `<meta charset="UTF-8">`
- 页面 `lang="zh-CN"` 确保中文正常渲染
