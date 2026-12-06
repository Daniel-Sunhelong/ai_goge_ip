# ai_goge_ip

[English](./README.en.md)

一个面向 AI Agent 的**个人 3D IP 形象定型与文中一致插图** Skill（`personal-ip-illustrator`）。

帮助自媒体创作者从**一张照片、草图或想法**出发，先定型专属的 **3D 个人 IP 四视角设定表（正面 / 45° / 侧面 / 背面，空手版）**，之后在每一篇文章里让同一个 IP 主角一致地演绎各种动作与场景。

> 需要**纯概念海外深度长文顶图封面**（22 种风格 + 134 张参考图库）？请查看配套仓库：[`ai_goge`](https://github.com/Daniel-Sunhelong/ai_goge)

---

## 一键安装

把下面这句话发给支持 Agent Skills 的 AI 工具即可安装：

```text
请安装这个仓库里的 Skill：https://github.com/Daniel-Sunhelong/ai_goge_ip
```

---

## 两步工作流

### 第一步：一次性定型你的 3D 个人 IP
1. 提供你的参考图、2D 草图或文字设定，选择喜欢的 3D 材质（如磨砂 PVC 潮玩、细腻短毛绒 + 针织、软陶黏土定格）与头身比（2.5 头身 / 2 头身）。
2. 生成 1–3 版主形象对比，锁定你的核心识别锚点（发型、眼镜/五官、标志性穿搭与配色）。
3. 基于定稿主图生成 **16:9 四视角空手设定表（正面 / 45° 斜侧面 / 正侧面 / 背面）**，存入本地 `resources/ip-turnaround.jpg` 并填写 [`ip-character-template.md`](./skills/personal-ip-illustrator/references/ip-character-template.md)。

*(为什么一定要空手四视角？空手设计让你的 IP 在未来文章里可以自由拿起笔、敲电脑、按开关、拿放大镜；四视角锁定则保证不管正脸、侧身还是背影，都不会换脸或衣服走样。)*

### 第二步：持续生成高一致性文中插图
发给 AI 一篇文章或某一段内容，Skill 会自动：
* 提炼最适合视觉化的段落瞬间；
* 带入你的 `ip-turnaround.jpg` 作为视觉锚点，在**极简干净的 3D 影棚舞台**里让你的 IP 主角把段落含义“演”出来；
* 默认**纯图无字或仅留 1 个锚点词**，辅助阅读不抢正文风头。

---

## 使用示例

### 1. 定型自己的 3D 个人 IP
```text
用 personal-ip-illustrator，根据我发给你的这张图，先帮我出 3 种不同 3D 材质的主形象对比，选定后再生成 16:9 空手四视角设定表。
```

### 2. 为文章段落配个人 IP 插图
```text
用 personal-ip-illustrator，用我的 3D IP 为下面这段文章画一张 16:9 文中插图（极简影棚 3D 风格，IP 正站在极简控制台前手按拍板按钮）：
（粘贴文章段落）
```

---

## 开源协议

本项目基于 [MIT License](./LICENSE) 开源。
