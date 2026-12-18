# Black Forest Labs FLUX.2 / Kontext Pro 精选提示词与实战工作流

[English](README.md) | [简体中文](README.zh-CN.md)

FLUX.2 Kontext Pro 在 Plykit 主打单张参考图的上下文局部改图与光影重塑，覆盖 1:1 至 21:9 共 8 种画幅。统一目录 40 积分/次（120 体验积分可实测 3 次），默认私有存储且失败自动退分。

- **在 Plykit 在线体验 Black Forest Labs FLUX.2 / Kontext Pro**：https://plykit.ai/zh/flux-2?utm_source=github&utm_medium=readme&utm_campaign=batch1b_model_repo
- **Plykit 当前开放模式**：`reference-to-image, text-to-image`
- **积分与计费说明**：统一目录 40 积分/次，覆盖 8 种画幅（新号赠 120 体验积分可实测 3 次；旧专线路由为 50 积分）。

> 提示：在 iOS 应用内浏览器（WebView）中打开时，请切换至 Safari / Chrome 或使用邮箱验证码登录。

## 已验证提示词索引（共 4 条）

| ID | 提示词标题 | 模式 | 文件 |
|---|---|---|---|
| `flux-2-qs-1` | 咖啡杯暖焰光影重塑 | `reference-to-image` | [查看提示词](prompts/flux-2-qs-1.md) |
| `flux-2-qs-2` | 21:9 电影宽银幕重构 | `reference-to-image` | [查看提示词](prompts/flux-2-qs-2.md) |
| `flux-2-qs-3` | 单图台面材质换景 | `reference-to-image` | [查看提示词](prompts/flux-2-qs-3.md) |
| `flux-2-qs-4` | 昼转暮光影过渡帧 | `reference-to-image` | [查看提示词](prompts/flux-2-qs-4.md) |

## Agent Skill

面向 AI 助手的精简规格与边界说明见 [`skills/flux-2/SKILL.md`](skills/flux-2/SKILL.md)。

## 能力边界与独立声明

Plykit 提供独立在线入口，与 Black Forest Labs 无隶属关系。单次最多接收 1 张参考图（不支持多图合成）；按上游契约已隐藏分辨率、步数、引导系数与 seed 开关，且同族 FLUX.2 Pro/Flex 编辑模式暂未恢复。

Plykit 为独立多模型在线调用平台，与 Black Forest Labs 无隶属或官方背书关系。如有反馈或署名沟通，请联系 `hello@plykit.ai`。
