<p align="center">
  <img src="images/hero.png" alt="AI 面相小站" width="100%">
</p>

<h1 align="center">AI 面相小站</h1>

<p align="center">
  上传一张正脸照，Claude 按传统面相学写一份解读，并生成可保存的图卡。<br>
  <sub>A face-reading toy built on Claude: upload a portrait, get a structured reading and a shareable card. For entertainment only.</sub>
</p>

<p align="center">
  <a href="https://claude.ai/artifact/CWdX9AuYvabgStoP6xKMpK"><b>在线体验 →</b></a>
  <sub>（需要 claude.ai 账号，调用的是你自己账号的额度）</sub>
</p>

---

## 它做什么

- **单人看相 / 两人合盘**：先看眼神，再逐个部位写「看到了什么 → 传统说法 → 好处 → 代价」，并附「科学上怎么看」。
- **图卡**：三种风格（宣纸朱红 / 墨夜金字 / 青瓷），按 Claude 回报的人脸位置裁切，可直接保存。
- **三庭五眼辅助线**：Claude 回报六个比例，页面在照片上画线，可显示、可保存。
- **温和 / 毒舌**、**快速 / 详细**、**和上一次对比**；照片质量检查（分辨率、亮度、清晰度）只提醒不拦截。

## 工作流程

<p align="center"><img src="images/flow.svg" alt="工作流程" width="92%"></p>

## 效果

<p align="center">
  <img src="images/guides.jpg" alt="三庭五眼辅助线" width="48%">
  <img src="images/pair.jpg" alt="两人合盘" width="48%">
</p>
<p align="center"><sub>左：三庭五眼辅助线　右：两人合盘（演示用同一张虚构人脸）</sub></p>

<p align="center">
  <img src="images/toxic.jpg" alt="毒舌版" width="48%">
  <img src="images/compare.jpg" alt="和上次对比" width="48%">
</p>
<p align="center"><sub>左：毒舌版图卡　右：「和上次相比」段落</sub></p>

所有截图均为真 Claude 输出，示例照片是 AI 生成的虚构人脸。

## 设计上的取舍

- **知识库**：从多位博主的面相笔记里提炼「怎么看、各部位说什么」，约 5 万字（本仓库的 `kb.js` 是可运行的 1 千字精简版）。
- **内容边界**：不做暴力或犯罪倾向、说谎出轨判断、疾病寿命、八字；毒舌只吐槽性格和相处场景，不吐槽长相；每个特征既写好处也写代价。
- **提示词**：大笑、墨镜、头发遮挡、广角自拍变形要说明是「表情或拍摄造成的」；看不到的部位如实写看不到。
- **成本**：每次请求带的知识库很长，所以做了快速版（只带通则、少 7 个小节）。
- **隐私**：照片只在浏览器里处理，历史记录只存文字，保存在本机。

## 我是怎么测试和迭代的

用真 Claude 跑完单人（温和 / 毒舌、快速 / 详细）、合盘、和上次对比、三种图卡，逐项看输出，然后修：

| 发现的问题 | 怎么改 |
|---|---|
| 图卡正文压住页脚 | 正文限制行数，合盘卡版式上移 |
| 快速版其实和详细版一样长 | 删掉 7 个小节 |
| 毒舌版太温和 | 提示词加例句：把特征说成生活场景 |
| 「眼神」和「眼睛」两节重复 | 合并 |
| 低清示例照让判断不稳（同一张图两次对额头、下巴的判断不一致） | 换高清示例；页面提示分辨率偏低 |

## 文件

- `index.html`：页面（调用 claude.ai 内置的 Claude，只能在 claude.ai 里运行）
- `kb.js`：知识库精简版
- `images/`：真实运行截图、流程图

## 已知限制

- 脱离 claude.ai 无法运行（没有 Claude 可调）。
- 微信里直接拖出来的图片，浏览器读不到内容，需先另存到桌面。
- 照片越清晰，判断越稳定。

---

<sub>传统面相学没有科学依据，这份解读只是文化娱乐，不构成对任何人的判断。 · MIT License</sub>
