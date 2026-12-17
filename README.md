# DSH Codex reasoning slider

[English](./README.en.md) | **简体中文**

给 DeepSeek Harness 的模型选择器换成 Codex 桌面版风格的**推理强度滑块**。

> 这是从原版拆分出来的独立插件，只负责滑块本身。模型排序已拆成单独的插件
> [dsh-model-order-settings](https://github.com/kyf778/dsh-model-order-settings)。

## 功能

- 把原生模型下拉换成 Codex 风格滑条（Off / Low / High / Ultra 四档）
- Ultra 档位的粒子动效
- 模型超过 4 个时自动出现搜索框
  - 搜的是**模糊子序列**：输入 `ds` 就能找到 `Deepseek-V4.1-Flash`，前缀命中排在子串前面，
    子串命中排在子序列前面。DSH 0.2.2-rc.2 移除了旧的 `ui-primitives.rankByName` 后，插件
    自带一份本地排序器（在名字和 id 上匹配，描述仅做子串匹配）；旧宿主仍会优先用旧的 `rankByName`
- 会读取 [dsh-model-order-settings](https://github.com/kyf778/dsh-model-order-settings) 保存的模型顺序
- **提供商分组标题会吸顶**：滚动时分组名固定在列表顶端并显示底色，下一个分组把它顶走；
  停在列表顶部时标题保持透明，不会无谓地挡内容（与原生 DSH 模型菜单的效果一致）
  - 吸顶底色是**完全不透明**的：官方那层 94% 不透明的分组底色下面垫了一层表面底色。
    直接用官方那 6% 的透明度时，从标题下滚过的行文字会隐约透上来，看着像叠字
  - 分组标题的颜色与字重**对齐原生菜单**（`label-tertiary` + 500）；原版用的是
    `label-secondary` + 400，比模型行自己的标签色还重一档，所以看着像"两套配色"

## 来源与致谢

**本插件是衍生作品，基于 [Nachoneko_miao 的原版](https://github.com/bakabaicai/DSH-Codex-reasoning-effort-slider)（MIT）修改而来。**

约四分之三的 `client.js` 是原版的逐字代码（`Selector` 组件、指针与 canvas 逻辑、样式表都来自那边），所以按 MIT 许可证的要求：

- `LICENSE` 中保留了原版的版权声明
- `package.json` 的 `contributors` 列出了原作者
- 下方列明本插件相对原版做过的改动

本插件相对原版做过的改动：

- 拆成独立插件，只负责滑块本身（模型排序已分离为单独插件）
- 新增：读取并应用用户自定义的模型排序
- 新增：提供商分组标题吸顶（复用 DSH 官方 `ui-primitives` 的 `observeStickyMenuGroups`）
- 移除：弹窗右上角的重置按钮

> 原版作者：Nachoneko_miao。如果喜欢，也请给[原仓库](https://github.com/bakabaicai/DSH-Codex-reasoning-effort-slider)点个 Star。

## 独立性

本插件**可单独使用，不依赖**模型排序插件：

- 装了排序插件：按你保存的顺序显示模型
- 没装：按模型目录的默认顺序显示，功能完全正常

两个插件通过同一个 `localStorage` 键（`dsh-codex-slider-model-order-v1`）和一个
`dsh-model-order-changed` 窗口事件通信，因此排序改动会立即反映到这里。

## 安装

在 Harness 里点 **插件 → 添加插件**，粘贴本仓库地址即可。或：

```bash
dsh plugin --profile desktop add github:kyf778/dsh-codex-reasoning-slider
```

装好后点会话输入栏下方的模型名称，展开看到滑条即为成功。

## 兼容性

只在 DeepSeek Harness Desktop **0.2.0-rc.2** 上测试过（Windows 11）。

## 许可证

MIT。见 [LICENSE](./LICENSE) —— 同时包含原版（Nachoneko_miao）与本插件（kyf778）的版权声明。
