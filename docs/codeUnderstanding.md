# GLSL 着色器代码分析

## 问题一：smoothstep 参数顺序分析

**代码位置**：`frontend/index.html` 第 832 行
```glsl
float mouseEffect = smoothstep(uMouseRadius, 0.0, mouseDist);
```

### 结论
⚠️ **从 GLSL 规范来说是未定义行为，但在主流 GPU 上实际可以正常工作**

### GLSL 规范中的说明
> **Results are undefined if edge0 ≥ edge1.**

OpenGL / GLSL 规范明确指出，当 `edge0 ≥ edge1` 时，smoothstep 的结果是未定义的。理论上说，驱动程序可以返回任意值。

### 主流 GPU 的实际行为
在 NVIDIA、AMD、Intel 等主流 GPU 上，实际实现相当于：
```c
t = clamp((x - edge0) / (edge1 - edge0), 0, 1);
return t * t * (3 - 2 * t);
```

所以当 `edge0 > edge1` 时，分母为负数，效果等价于：
- 插值方向反转
- 结果相当于 `1 - smoothstep(0.0, uMouseRadius, mouseDist)`

| mouseDist 值范围 | 返回值 mouseEffect | 物理意义 |
|----------------|------------------|----------|
| `≤ 0` (距离极近) | `= 1.0` | 鼠标完全覆盖粒子，效果最强 |
| `0 < dist < radius` | `0 < effect < 1` | 粒子在鼠标影响范围内 |
| `≥ radius` (超出范围) | `= 0.0` | 粒子不受鼠标影响 |

### 如果按"常规"写法会怎样
如果写成 `smoothstep(0.0, uMouseRadius, mouseDist)`，那么：
- 距离为 0 时 effect = 0
- 距离越大 effect 越大
- 这与"鼠标越近效果越强"的设计目标完全相反

### 规范兼容的写法
虽然目前主流硬件都能正常工作，但严格符合 GLSL 规范的写法应该是：
```glsl
float mouseEffect = 1.0 - smoothstep(0.0, uMouseRadius, mouseDist);
```

**这是一个常见的着色器惯用法，利用主流 GPU 的一致行为来简化代码。虽然严格来说不符合 GLSL 规范，但在实际项目中非常普遍。**

---

## 问题二：乘以 clipPos.w 的作用分析

**代码位置**：`frontend/index.html` 第 834 行
```glsl
clipPos.xy += toMouse * mouseEffect * 0.18 * clipPos.w;
```

### clipPos.w 是什么
在齐次裁剪空间中：
- `clipPos = projectionMatrix * mvPosition`
- `w` 分量本质上等于 `-mvPosition.z`（视图空间深度）
- 近处的粒子 `w` 小，远处的粒子 `w` 大

### 乘以 clipPos.w 的数学意义
透视投影的最后一步是**透视除法**：
```glsl
ndcPos = clipPos.xy / clipPos.w  // 转 NDC 空间
```

原代码在 **透视除法前** 加偏移，等价于：
```
新 ndcPos.xy = (原 clipPos.xy + 偏移 * w) / w
             = 原 ndcPos.xy + 偏移
```

**所以乘以 `clipPos.w` 是为了在透视除法后得到一个与深度无关的、NDC 空间中恒定的偏移量。**

### 去掉 clipPos.w 会发生什么
如果直接写成：
```glsl
clipPos.xy += toMouse * mouseEffect * 0.18;
```

那么透视除法后：
```
新 ndcPos.xy = 原 ndcPos.xy + (0.18 / w)
```

视觉上的差别：
- ✅ **有 `clipPos.w`**：所有粒子不管远近，被鼠标吸引的位移量在屏幕上看起来是一致的
- ❌ **去掉 `clipPos.w`**：远处的粒子（w 大）位移会变得非常微小，几乎不动；只有屏幕最前面的粒子才会明显被吸引

**这是透视投影下做屏幕空间位移必须的"反透视除法"修正，是 3D 粒子交互中非常重要的细节处理。**

---

## 问题三：mouseEffect 三通道叠加效果

### mouseEffect 同时控制的三个维度
| 控制项 | 代码位置 | 公式 | 影响方式 |
|-------|---------|------|----------|
| **位移吸引** | 834行 | `*= mouseEffect` | 粒子向鼠标方向移动 |
| **点大小** | 839行 | `* (1.0 + mouseEffect * 2.0)` | 最大放大到原来的 3 倍 |
| **透明度** | 842行 | `+ mouseEffect * 0.35` | 最大提升 35% 不透明度 |

### 叠加效果分析

当鼠标从远到近靠近一个粒子时，会依次产生三层视觉反馈：

```
距离 = radius 边缘
   ↓ mouseEffect 从 0 开始上升
   ├─ 开始轻微向鼠标靠拢
   ├─ 开始缓慢变大
   └─ 亮度开始提升
   
距离 = radius/2 中间区域
   ↓ mouseEffect ≈ 0.5
   ├─ 位移：半程吸引（smoothstep 曲线中段最平缓）
   ├─ 大小：放大到原来的 2 倍
   └─ 透明度：提升约 17%
   
距离 → 0 鼠标覆盖
   ↓ mouseEffect → 1.0
   ├─ 位移：被"吸附"到鼠标指针位置
   ├─ 大小：放大到原来的 3 倍（最大尺寸）
   └─ 透明度：达到 0.53 + 呼吸震荡 = 几乎不透明
```

### 设计上的巧妙之处

1. **非线性同步**：三者共享同一个 smoothstep 曲线，S 形的衰减让变化非常自然，不是生硬的线性变化

2. **分层感知**：
   - 位移最先被感知（空间关系）
   - 大小变化次之（几何存在感）
   - 透明度最后感知（能量感/发光感）

3. **叠加 = 立体感**：粒子被吸引过来的同时变大变亮，模拟了：
   - 仿佛被鼠标"抓取"起来的物理感
   - 粒子"激活"的视觉反馈
   - 自然的景深暗示

**三种效果虽然用同一个因子控制，但由于各自的变换方式不同（乘 vs 加、不同的系数），实际上构成了一个有层次、有节奏的交互反馈链。**

---

## 总结
这三段代码体现了非常专业的着色器编写技巧：
1. 利用 smoothstep 参数反转实现距离衰减
2. 正确处理透视投影下的空间变换一致性
3. 用单一因子驱动多维度的复合视觉效果
