# WebGL 粒子效果代码理解

## 1. smoothstep 参数问题

在顶点着色器中，代码使用了：
```glsl
float mouseEffect = smoothstep(uMouseRadius, 0.0, mouseDist);
```

**⚠️ 重要警告：**
根据 GLSL 规范，**当 edge0 ≥ edge1 时，smoothstep 的结果是未定义的（undefined behavior）**。尽管在某些 GPU/驱动上可能恰好工作，但这是一种不规范的写法，存在跨平台兼容性风险。

**正确的写法应该是：**
```glsl
float mouseEffect = 1.0 - smoothstep(0.0, uMouseRadius, mouseDist);
```

**GLSL 中 smoothstep(edge0, edge1, x) 函数的标准定义（edge0 < edge1）：**
- 当 x <= edge0 时，返回 0.0
- 当 x >= edge1 时，返回 1.0
- 当 x 在两者之间时，返回一个 0.0 到 1.0 之间的平滑插值

**当前写法虽然在某些环境下可能"看起来"工作，但建议修复为标准写法。**

---

## 2. 乘以 clipPos.w 的作用

在顶点着色器中，位移代码是：
```glsl
clipPos.xy += toMouse * mouseEffect * 0.18 * clipPos.w;
```

**clipPos.w 的含义：**
clipPos 是通过投影矩阵计算得到的裁剪空间坐标，clipPos.w 分量是**视深度相关的值**（在透视投影中，通常等于 -mvPosition.z）。

**为什么要乘以 clipPos.w：**
1. **透视校正：** 因为我们在裁剪空间操作，所以需要考虑透视效果
2. **保持视觉一致性：** 远处的粒子（w 值大）和近处的粒子（w 值小）在屏幕上的位移效果会保持一致的视觉比例
3. **正确的空间转换：** toMouse 是在 NDC 空间计算的向量，而 clipPos.xy 是裁剪空间坐标（需要除以 w 才是 NDC）。所以乘以 w 可以让位移在裁剪空间中正确工作

**如果去掉 clipPos.w 会怎样：**
- 位移量不会随深度变化
- 远处的粒子会看起来位移更大
- 近处的粒子会几乎看不出位移
- 整体效果会显得很奇怪，没有正确的透视感

---

## 3. mouseEffect 对三个效果的叠加控制

mouseEffect 同时控制了以下三个方面：

### 3.1 位移（第 834 行）
```glsl
clipPos.xy += toMouse * mouseEffect * 0.18 * clipPos.w;
```
- **效果：** 粒子向鼠标位置移动
- **mouseEffect 的作用：** 离鼠标越近，移动的距离越大

### 3.2 点大小（第 839 行）
```glsl
gl_PointSize = basePtSize * (1.0 + mouseEffect * 2.0);
```
- **效果：** 粒子变大
- **mouseEffect 的作用：** 离鼠标越近，粒子变得越大（最大可达到基础大小的 3 倍）

### 3.3 透明度（第 842 行）
```glsl
vAlpha = 0.18 + 0.12 * sin(uTime * 0.7 + aPhase * 11.0) + mouseEffect * 0.35;
```
- **效果：** 粒子变亮/更不透明
- **mouseEffect 的作用：** 离鼠标越近，粒子的透明度越高（最大增加 0.35）

---

## 整体效果叠加

当鼠标贴近某个粒子时，三个效果会同时发生：
1. **粒子被吸引向鼠标**（位置变化）
2. **粒子尺寸变大**（视觉上更突出）
3. **粒子变得更亮更明显**（透明度增加）

这三者叠加起来，会产生一种强烈的视觉焦点效果，让用户清楚地看到鼠标与哪些粒子正在交互，形成了流畅且富有吸引力的交互体验。
