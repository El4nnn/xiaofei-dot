# 小菲 · Xiaofei Dot

以永雏塔菲 Q 版侦探造型为灵感制作的非官方 ChatGPT / Codex 动态宠物。粉发、金瞳、护目镜、小记事本，还有一点点得意的猫猫表情。

<div align="center">
  <img src="assets/xiaofei.png" width="260" alt="小菲透明背景立绘">
  <img src="preview/Xiaofei-all-states.gif" width="260" alt="小菲九种动作及视线动画演示">
</div>

[完整 MP4 预览](preview/Xiaofei-all-states.mp4) · [逐帧总览](preview/frames.png) · [视线循环](preview/look-loop.gif)

## 下载哪个文件？

| 文件 | 用途 |
| --- | --- |
| [spritesheet-v2.png](assets/spritesheet-v2.png) | 完整版本，1536 × 2288；73 个动作/视线帧，另有一个静态帧。 |
| [spritesheet-v1.png](assets/spritesheet-v1.png) | 兼容版，1536 × 1872；57 个动作帧，适合仅支持旧版格式的客户端。 |
| [desktop/xiaofei](desktop/xiaofei/) | 桌面 / Codex 本地宠物包，含清单及无损 WebP 兼容版。 |
| [xiaofei.png](assets/xiaofei.png) | 原始透明背景立绘，可单独作为头像素材。 |

## 使用教程

### ChatGPT 网页版 / Dot

1. 下载上表的 PNG 精灵图原文件（在 GitHub 文件页使用原始文件下载，而不是另存预览缩略图）。
2. 打开 ChatGPT 的 **Settings → Personalization → Pet**，若提供 **Upload pet**，上传精灵图，命名为“小菲”。
3. 如有 v2 格式支持，可优先尝试完整版本；如果界面只接受 1536 × 1872，使用 v1 兼容版。
4. 在自己的 Dot 外观自定义界面选择对应的宠物，保存。不同客户端的显示及动画触发有所差异。

v2 完整版本已在 ChatGPT 宠物的上传校验中通过，并成功被设置为小菲 Dot 的外观。v1 兼容版和 WebP 均通过精灵图结构校验；未逐一实测所有客户端版本及账号功能。

### Windows 桌面端 / Codex

如果宠物已出现在 **Settings → Pets** 中，直接选中“小菲”。若客户端需要本地宠物包，可下载仓库 ZIP（GitHub → **Code → Download ZIP**），解压，把 `desktop/xiaofei` 文件夹复制到下方目录：

```text
%USERPROFILE%\.codex\pets\xiaofei\
├── pet.json
└── spritesheet.webp
```

如果设置了 `CODEX_HOME`，使用该环境变量指向的目录下的 `pets/xiaofei/`。不要覆盖已有同名且尚未备份的宠物。

回到客户端宠物设置，刷新列表并选择“小菲”。桌面端可通过 `/pet` 或 **Win + Alt + P** 显示悬浮宠物；Codex CLI 可在支持宠物的交互式会话中使用 `/pets` 选择它。

macOS / Linux 的本地目录同理：`${CODEX_HOME:-$HOME/.codex}/pets/xiaofei/`。桌面悬浮宠物与终端兼容性取决于所用客户端。

### 动画

- 待机：轻微呼吸、眨眼。
- 移动：向左跑、向右跑、挥手、蹦跳。
- 状态：失败、等待输入、工作和检查完成。
- v2 额外提供 16 个顺时针视线方向。

实际播放由客户端控制，不是所有动画都会在 Dot 聊天头像中触发。若宠物不动，请检查系统的减少动态效果设置及客户端是否支持动画。

## 精灵图规格

- 每格 192 × 208，8 列，透明 RGBA。
- v1：9 行；v2：11 行。
- v2 第 0 行第 7 格是静态默认帧（从 1 开始数），其他未使用格保持透明。
- 行顺序：idle、running-right、running-left、waving、jumping、failed、waiting、running、review、look 000–157.5°、look 180–337.5°。

## 参考与权利说明

- 灵感来源：虚拟主播永雏塔菲（Ace Taffy）及其 Q 版侦探形象，参考了[公开 Q 版表情素材](https://www.bilibili.com/opus/826022983848951826)。仓库中的小菲立绘与动画为新生成的同人素材，未直接发布参考图。
- 本仓库是非官方同人项目，与永雏塔菲及 OpenAI 的官方产品均无合作或背书关系。原角色设计、商标及相关权益归各自权利人所有。本项目的公开分享不代表对原角色权益的授权。
- 许可范围见 [LICENSE.md](LICENSE.md)。

## 相关官方文档

- [ChatGPT 宠物使用指南](https://learn.chatgpt.com/docs/pets)
- [Dot 入门指南](https://help.openai.com/zh-hans-cn/articles/20001530-getting-started-with-your-dot)
- [Codex 本地宠物文件规范](https://github.com/openai/skills/blob/main/skills/.curated/hatch-pet/references/codex-pet-contract.md)
