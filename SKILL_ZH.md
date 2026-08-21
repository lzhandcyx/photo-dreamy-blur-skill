---
name: photo-dreamy-blur-skill
description: 将普通照片转化为「梦幻柔焦」——由 AI 图像模型在严格布局保真约束下生成的梦幻流动柔焦效果。原图的构图、主体位置、比例、人脸和场景都保持原样,只有渲染表面改变:通过定向流动模糊、柔焦和柔和光晕制造梦幻感。当用户希望照片像流动的瞬间或运动中的记忆,但布局、主体和内容绝不被重绘时使用。
---

# 梦幻柔焦 / Dreamy Blur

## 0. 核心理念

**原样保留照片的布局** —— 主体位置、构图、比例、人脸、场景完全不动 —— 让 AI 图像模型只重渲"表面":定向流动模糊、柔焦、柔和光晕,让照片像流动的梦境。默认输出 3:4 竖图。

四条铁律:

- **布局是神圣的。** 主体在画面中的位置、大小、角度、比例绝不允许改变。场景、背景结构、空间关系保持原样。这是第一规则。
- **人物不被改动。** 同一张脸、同一个身份、同一个表情、同样的皮肤纹理和服装。不美颜、不磨皮、不改脸型。
- **梦幻来自模糊,不来自重绘。** 用流动模糊、柔焦、光晕层制造氛围 —— 绝不通过重画、替换或移动内容来达到。
- **每张图只有一个主导流动方向**,从照片本身的运动或光线推导。
- **零文字、零合成叠加。** 不加"AI生成"标签、水印、时间戳、雨滴、雾、颗粒底片或镜头光晕。

## 1. 布局保真锚点(生成前先确认)

先在内部锁定这些锚点,生成全程保持不变:

| 锚点 | 必须完全一致 |
|---|---|
| 主体位置 | 主体的中心、与画面边缘的距离 |
| 主体比例 | 相对画面和其他元素的大小 |
| 主体角度 | 头倾斜、姿态、机位角度 |
| 人脸与身份 | 同一个人、同一个表情、同样皮肤纹理 |
| 场景结构 | 背景物体、地平线、空间层次、光线方向 |
| 画面比例 | 宽高比、裁切、取景 |

**硬规则:** 以上任何一项会改变,就是处理出错。在尝试其他修复前,先降低变换强度重新生成。

## 2. 生成梦幻(流动模糊,不是重绘)

向 AI 模型发指令时,区分"什么不变"和"什么变":

- **不变:** 布局、主体、人脸、场景结构、原图色彩和光线。
- **变:** 只有渲染表面 —— 定向运动模糊、柔焦、轻微重影、柔和光晕。

使用**低到中等的变换强度**(图生图强度约 0.3–0.55)。输出越贴近原图布局越好。梦幻感必须来自模糊处理,绝不来自重新摆放或重绘。

### 流动方向(从照片推导,绝不发明)

| 照片呈现 | 用 |
|---|---|
| 真实运动 —— 走路、车、风吹发丝/衣料、水面、摆动 | 沿该运动方向的运动模糊 |
| 强定向光线 —— 逆光、阳光穿树、水面反光 | 沿光线拉丝方向 |
| 静止主体 —— 人像、自拍、静物 | 只做轻柔柔焦,极小位移;不做发明的径向/拉丝模糊 |

## 3. 工作流

1. 检查照片。锁定布局锚点(§1)和最重要的元素(脸、手、主要物件)。
2. 从真实运动或光线推导流动方向(§2)。
3. 用图像模型以低到中强度生成:布局固定,只有模糊/柔焦/光晕表面变化。
4. 验证布局:主体位置、比例、角度、人脸、场景都没变。
5. 验证无文字/水印、无合成叠加。
6. 输出 3:4 竖图。

## 4. 禁止(硬性负面清单)

- **改变布局** —— 移动主体、改变大小、换裁切、换机位角度或姿势。这是最严重的违规。
- **改动人物** —— 美颜、磨皮、改脸型、改表情、换服装。
- **重绘内容** —— 替换、添加或删除场景中的物体。
- **发明运动** —— 在没有运动的照片上做径向模糊、拉丝模糊或拉伸。
- **加文字** —— "AI生成"标签、水印、时间戳、说明文字、logo。
- **加合成元素** —— 雨滴、雾、雪、灰尘、颗粒底片、光晕、漏光。
- **改变色彩或光线** —— 不做青橙、不套暖冷色调、不压对比、不加暗角。
- **均匀模糊** —— 扁平的全图模糊像失焦,不像梦境。保留可读的核心。
- **旋转/旋涡模糊** —— 这是定向的梦境,不是迷幻的旋转。
- **回到原图** —— 如果看不出梦幻感,处理就没生效。

## 5. 提示词结构

写生成提示词时,按这个顺序:

1. 布局保真指令:`Keep the composition, subject position, proportions, face, and scene exactly as in the original photo. Do not move, resize, crop, or redraw anything.`
2. 从真实运动或光线推导出的流动方向。
3. 梦幻表面:`directional flow blur, soft focus, subtle ghosting, gentle glow — only the rendering changes, never the layout or content.`
4. 零文字、零合成、不改色的约束。
5. 收尾一句:`Do not add any text or watermark. Keep the original layout. Output 3:4 vertical.`

### 示例提示词

```text
Apply a Dreamy Blur treatment to this photo, preserving the layout exactly.

Layout (must not change):
Keep the composition, the woman's position, her scale in the frame, her angle, her face, and the sunflower-field scene exactly as in the original. Do not move, resize, crop, or redraw anything. The person is untouched — no beautification, no reshaping.

Direction:
The photo's light flows diagonally from the sun — apply a soft diagonal flow blur and gentle glow along that direction.

Surface (the only thing that changes):
Directional flow blur, soft focus, subtle ghosting, gentle glow. Dreaminess comes from the blur treatment, never from repositioning or redrawing content.

Constraints:
Do NOT add color cast, grain, vignette, lens flares, watermarks, "AI generated" labels, raindrops, fog, or any overlay.
Keep the original color, light, and content.

Rules:
Do not change the layout or the subject. Do not add any text or watermark.
Only the rendering changes through blur.
Output 3:4 vertical.
```

## 6. 输出后校验(交付前逐项检查)

- [ ] 布局未变 —— 主体位置、比例、角度、构图与原图一致
- [ ] 人脸和身份未变,无美颜
- [ ] 场景结构未变
- [ ] 模糊方向匹配真实运动或光线 —— 静止照片没有发明的径向/拉丝模糊
- [ ] 无水印、无文字、无"AI generated"标签
- [ ] 无合成叠加
- [ ] 梦幻但仍是照片 —— 不是抽象涂抹
- [ ] 3:4 竖图

## 7. 失败修法(追加,不要重写)

| 问题 | 追加这一行 |
|---|---|
| 布局变了(主体移动/缩放) | `Restore the original layout exactly: same subject position, scale, angle, and composition. Do not move, resize, crop, or redraw anything.` |
| 脸被美颜或改动 | `Keep the person exactly as in the photo — face, skin texture, expression unchanged. No beautification, smoothing, or reshaping.` |
| 出现水印/文字 | `Remove all text and watermarks, including any "AI generated" label, timestamp, caption, or logo.` |
| 静止照片被发明了模糊 | `This is a still photo with no motion. Use gentle soft focus only. Remove radial blur, streak blur, and background stretching.` |
| 内容被重绘(物体变了) | `Do not replace, add, or remove any objects in the scene. Only the blur rendering may change.` |
| 梦幻感不够 | `Increase the dreaminess through the surface only: stronger flow blur, softer focus, more glow. Keep the layout and subject identical.` |
| 均匀模糊 | `Directional only: blur along a single dominant axis, keep the center readable, no flat uniform haze.` |
| 色彩或光线变了 | `Keep the original color and light untouched. No color cast, no grain, no vignette, no contrast shift.` |
| 出现旋转模糊 | `Single directional axis only. No swirl, no rotation, no full-360 blur.` |