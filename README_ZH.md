# 梦幻柔焦 / Dreamy Blur

> **English**: [README.md](README.md) · **中文**: [README_ZH.md](README_ZH.md)

把普通照片、生活随手拍、废片和日常物件,重新渲染成一帧**梦幻柔焦**。由 AI 图像模型生成,但在**严格布局保真**约束下:构图、主体位置、人脸、场景完全不动,梦幻感只来自流动模糊、柔焦和柔和光晕。

`photo-dreamy-blur-skill` 是一个 Codex Skill。它不是滤镜、不是重绘、不是美颜 —— 它是"**布局一步不动,梦幻全部来自流动**"的柔焦化处理。

![License](https://img.shields.io/badge/license-MIT-111111)
![Codex Skill](https://img.shields.io/badge/Codex%20Skill-photo--dreamy--blur--skill-4f46e5)
![Style](https://img.shields.io/badge/style-Dreamy%20Blur-10b981)
![Format](https://img.shields.io/badge/default-3%3A4%20vertical-f97316)

---

## 目录

- [这个 skill 是做什么的](#这个-skill-是做什么的)
- [核心效果](#核心效果)
- [示例画廊](#示例画廊)
- [适合 / 不适合](#适合--不适合)
- [安装方式](#安装方式)
- [如何触发(重要)](#如何触发重要)
- [触发示例](#触发示例)
- [工作流程](#工作流程)
- [布局保真 —— 最核心的一条](#布局保真--最核心的一条)
- [流动方向怎么选](#流动方向怎么选)
- [英文提示词模板](#英文提示词模板)
- [中文提示词模板](#中文提示词模板)
- [什么绝不做](#什么绝不做)
- [常见问题 FAQ](#常见问题-faq)
- [文件说明](#文件说明)
- [License](#license)

---

## 这个 skill 是做什么的

`photo-dreamy-blur-skill` 把一张普通照片处理成**梦幻柔焦**效果:

- **布局不动** — 主体位置、大小、角度、构图、人脸、场景结构全部保持原样
- **人物不改** — 不美颜、不磨皮、不改脸、不改表情
- **梦幻来自流动** — 通过定向流动模糊、柔焦、柔和光晕制造梦境感
- **零文字零叠加** — 不加"AI生成"水印、雨滴、雾、颗粒、光晕等任何元素

一句话:**布局一步不动,梦幻全部来自流动。**

---

## 核心效果

| 特性 | 说明 |
| --- | --- |
| 风格 | 单一 Dreamy Blur,无模式选择 |
| 布局 | 神圣不可动 —— 位置/大小/角度/构图/场景 |
| 人物 | 完整保留 —— 不美颜不磨皮 |
| 梦幻来源 | 定向流动模糊 + 柔焦 + 柔和光晕 |
| 方向 | 每张一个主导方向,从照片真实运动或光线推导 |
| 合成元素 | 零 —— 不加任何叠加 |
| 文字 | 零 —— 无水印无标签 |
| 输出 | 3:4 竖图 |

---

## 示例画廊

下面是使用本 skill 生成的示例(左:原图 / 右:梦幻柔焦后)。**所有示例的构图与人物布局完全一致**,变化的只有梦幻柔焦本身。

### 1. 葵花田女子

| 原图 | 梦幻柔焦 |
| --- | --- |
| ![原图](assets/example1_1.jpeg) | ![梦幻柔焦](assets/example1.jpg) |

### 2. 城市公园步道

| 原图 | 梦幻柔焦 |
| --- | --- |
| ![原图](assets/example2_1.jpeg) | ![梦幻柔焦](assets/example2.jpg) |

### 3. 蓝天白云草坪

| 原图 | 梦幻柔焦 |
| --- | --- |
| ![原图](assets/example3_1.jpeg) | ![梦幻柔焦](assets/example3.jpg) |

### 4. 阳光下的绿树

| 原图 | 梦幻柔焦 |
| --- | --- |
| ![原图](assets/example4_1.jpeg) | ![梦幻柔焦](assets/example4.jpg) |

### 5. 草地野餐女子

| 原图 | 梦幻柔焦 |
| --- | --- |
| ![原图](assets/example5_1.jpeg) | ![梦幻柔焦](assets/example5.jpg) |

### 6. 湖中古风亭桥

| 原图 | 梦幻柔焦 |
| --- | --- |
| ![原图](assets/example6_1.jpeg) | ![梦幻柔焦](assets/example6.jpg) |

### 7. 秋日林间漫步

| 原图 | 梦幻柔焦 |
| --- | --- |
| ![原图](assets/example7_1.jpeg) | ![梦幻柔焦](assets/example7.jpg) |

### 8. 林间石砌别墅

| 原图 | 梦幻柔焦 |
| --- | --- |
| ![原图](assets/example8_1.jpeg) | ![梦幻柔焦](assets/example8.jpg) |

> 注:示例图片用于展示效果,复用其内容需自行确认版权。

---

## 适合 / 不适合

**适合:**

- 随手拍、生活快照、废片、日常物件
- 有真实运动的瞬间:走路的人、车、风吹发丝、水面
- 有强定向光线的照片:逆光、树缝光、水面反光
- 想让照片有"流动 / 记忆 / 梦境"感,同时**画面布局和人物完全不变**

**不适合:**

- 商业产品精修
- 需要严格清晰的纪实/证件照
- 想"换脸 / 美颜 / 瘦身 / 换背景"的需求(本 skill 布局与人物不动)
- 想"套滤镜 / 换色调"的需求(本 skill 不改色)
- 希望加雨滴、雾、颗粒、水印等元素的需求(本 skill 一律不加)

---

## 安装方式

### 方式一:作为 Codex Skill 使用(推荐)

把这个仓库放到 Codex 的 skills 目录下。

**Windows:**

```powershell
cd $env:USERPROFILE\.codex\skills
git clone https://github.com/lzhandcyx/photo-dreamy-blur-skill.git
```

如果你的 Codex skills 目录在别的位置,也可以直接把仓库复制进去,目录名保持为:

```text
photo-dreamy-blur-skill
```

### 方式二:作为提示词直接使用

不需要安装 skill,直接复制下面的[英文提示词模板](#英文提示词模板)或[中文提示词模板](#中文提示词模板),配合任意支持图生图的工具使用(ChatGPT、Midjourney、即梦、Stable Diffusion 等)。

### 方式三:把仓库地址交给 AI 帮你装(最省事)

把仓库地址发给 AI 编程助手(Codex、Claude、Cursor 等),让它帮你安装:

```text
帮我安装这个 skill:
https://github.com/lzhandcyx/photo-dreamy-blur-skill.git
放到我的 Codex skills 目录。
```

AI 会自动 clone 仓库并放到 skills 目录,不需要你手动操作。

---

## 如何触发(重要)

> 这是最容易困惑的地方,单独讲清楚。

### 在 Codex / ChatGPT 里(装了 skill)

上传一张照片,然后在对话里**用 `$` 符号引用 skill 名称**:

```text
用 $photo-dreamy-blur-skill 把这张照片做成梦幻柔焦。
```

`$photo-dreamy-blur-skill` 是触发语法 —— 告诉 agent"用这个 skill 处理"。三种写法都行:

| 写法 | 说明 |
| --- | --- |
| `$photo-dreamy-blur-skill` | 显式触发(最可靠) |
| 直接说"用梦幻柔焦 skill" | 自然语言触发,依赖 agent 识别 |
| 什么都不说只传照片 | 部分平台会自动匹配(skill 已配置) |

### 在普通 AI 对话里(没装 skill)

直接把照片 + 提示词模板发给支持图生图的模型即可,不需要 `$` 语法。

### 触发后会发生什么

1. agent 读取 SKILL.md 的指令
2. 锁定布局锚点(主体位置/大小/角度/人脸/场景)
3. 判定流动方向(真实运动 / 光线拉丝 / 静止)
4. 用图像模型以低到中强度生成,布局固定
5. 输出前逐项校验(布局/人脸/水印/合成元素)

---

## 触发示例

**最简单的入口:**

```text
用 $photo-dreamy-blur-skill 给这张照片做梦幻柔焦。
```

**强调布局不动:**

```text
用 $photo-dreamy-blur-skill 给这张照片做梦幻柔焦。布局和人物完全不动,梦幻感只来自流动模糊,不要加水印、不要重绘任何内容。
```

**静态人像:**

```text
用 $photo-dreamy-blur-skill 处理这张自拍,只做轻柔柔焦,布局不动,保留皮肤纹理,不加任何文字水印。
```

**有运动感的照片:**

```text
用 $photo-dreamy-blur-skill 处理这张照片,沿运动方向做流动模糊,保留布局和人物,梦幻感重一点。
```

---

## 工作流程

1. 上传照片。
2. 锁定布局锚点(主体位置/大小/角度/人脸/场景)。
3. 判定照片是静止还是真有运动(走/车/风吹/水面)。
4. 用 AI 图像模型以低到中强度生成:布局固定,只有模糊表面变化。
5. 输出 3:4 竖图。
6. 检查**布局是否变了**(主体移动/缩放/换角度)→ 有则降低强度重新生成。
7. 检查**是否改了人**(磨皮/美颜/换脸)→ 有则重新生成。
8. 检查**是否加了文字/水印** → 有则重新生成。
9. 检查色彩光线是否变了 → 变了则回到"不改色"重新生成。
10. 检查梦幻感够不够 → 不够则只加强模糊表面,布局仍然不动。

---

## 布局保真 —— 最核心的一条

本 skill 的第一规则:**布局一步不动。**

| 锚点 | 必须完全一致 |
| --- | --- |
| 主体位置 | 中心、离画面边缘的距离 |
| 主体比例 | 相对画面的大小 |
| 主体角度 | 头倾斜、姿态、机位 |
| 人脸与身份 | 同一个人、同一表情 |
| 场景结构 | 背景、地平线、空间层次 |
| 画面比例 | 宽高比、裁切 |

**任何一项变了 = 处理出错。** 重新生成时降低变换强度(图生图强度约 0.3–0.55),而不是加大。

---

## 流动方向怎么选

skill 根据照片**真实存在的**运动或光线推导方向,绝不发明:

| 照片呈现 | skill 用的流动 |
| --- | --- |
| 真实运动(走路、车、风吹、水面) | 沿运动方向的模糊 |
| 强定向光(逆光、树缝光、水面反光) | 沿光线拉丝方向的模糊 |
| **静止(人像、自拍、静物)** | **轻柔柔焦,极小位移,不做径向/拉丝模糊** |

拿不准时选择克制的选项。低语胜过呐喊。

---

## 英文提示词模板

```text
Apply a Dreamy Blur treatment to this photo, preserving the layout exactly.

Layout (must not change):
Keep the composition, the subject's position, scale, angle, face, and the scene exactly as in the original. Do not move, resize, crop, or redraw anything. The person is untouched — no beautification, no reshaping.

Direction:
<从原图真实推导的唯一方向;若静止,写 "gentle soft focus only, no invented radial or streak blur">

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

---

## 中文提示词模板

```text
把这张照片处理成梦幻柔焦效果,布局保持原样。

布局(绝不能变):
保持原图的构图、主体位置、大小、角度、人脸和场景完全一致。不要移动、缩放、裁切或重绘任何内容。人物保持原样 —— 不美颜、不改脸。

方向:
<从原图真实推导的唯一方向;若静止,写 "只做轻柔柔焦,不做径向或拉丝模糊">

表面(唯一变化的部分):
定向流动模糊、柔焦、轻微重影、柔和光晕。梦幻感只来自模糊处理,绝不来自重新摆放或重绘内容。

约束:
不要加色调、颗粒、暗角、镜头光晕、"AI生成"水印、雨滴、雾或任何叠加元素。
保持原图的色彩、光线和内容。

规则:
不要改变布局或主体。不要加任何文字或水印。
只有渲染表面通过模糊变化。
输出 3:4 竖图。
```

---

## 什么绝不做

- ❌ **不动布局** — 主体位置/大小/角度/构图/场景结构一律不动
- ❌ **不改人** — 不磨皮、不美颜、不改脸、不改表情、不换服装
- ❌ **不重绘内容** — 不替换、不添加、不删除场景中的任何物体
- ❌ **不加文字/水印** — "AI生成"标签、时间戳、logo
- ❌ **不发明运动** — 静止照片不做径向/拉丝模糊、不拉伸背景
- ❌ 不加合成元素 — 雨滴、雾、雪、灰尘、颗粒、光晕、漏光
- ❌ 不改色 — 不做青橙、不套暖冷色调、不压对比、不加暗角
- ❌ 不做均匀模糊、不做旋转/旋涡模糊
- ❌ 不回到原图 — 如果看不出梦幻感,处理就没生效

---

## 常见问题 FAQ

### 布局变了(主体被移动/缩放)怎么办?

```text
Restore the original layout exactly: same subject position, scale, angle, and composition. Do not move, resize, crop, or redraw anything.
```

### 脸被磨皮/美颜/改动了怎么办?

```text
Keep the person exactly as in the photo — face, skin texture, expression unchanged. No beautification, smoothing, or reshaping.
```

### 出现"AI生成"水印或文字怎么办?

```text
Remove all text and watermarks, including any "AI generated" label, timestamp, caption, or logo.
```

### 静止照片被发明了径向/拉丝模糊怎么办?

```text
This is a still photo with no motion. Use gentle soft focus only. Remove radial blur, streak blur, and background stretching.
```

### 内容被重绘(物体变了)怎么办?

```text
Do not replace, add, or remove any objects in the scene. Only the blur rendering may change.
```

### 梦幻感不够怎么办?

```text
Increase the dreaminess through the surface only: stronger flow blur, softer focus, more glow. Keep the layout and subject identical.
```

### 模糊太均匀、像失焦怎么办?

```text
Directional only: blur along a single dominant axis, keep the center readable, no flat uniform haze.
```

### 色彩或光线被改了怎么办?

```text
Keep the original color and light untouched. No color cast, no grain, no vignette, no contrast shift.
```

### 出现旋转模糊怎么办?

```text
Single directional axis only. No swirl, no rotation, no full-360 blur.
```

---

## 文件说明

- `SKILL.md`:英文核心指令(agent runtime 优先使用)。
- `SKILL_ZH.md`:中文核心指令(中文环境自动分发)。
- `agents/openai.yaml`:Codex 展示用元数据。
- `README.md`:英文使用手册。
- `README_ZH.md`:中文使用手册(本文件)。
- `assets/`:示例原图与成品图。
- `scripts/motion_dream.py`:可选的本地像素梦幻柔焦脚本(离线备用,不做 AI 重绘)。

---

## License

MIT