---
description: "用 Codex 将经授权的商品海报整理为可复核的图层，并在输出印刷稿前验证位置、透明度和文字。"
---

::: tip 最后核对
本文于 2026-12-21 核对。用固定版本的 Seedream Skill 和公开接口文档确认输入、图层及任务查询字段。图层合成示例使用本地模拟素材。
:::

# Codex × Seedream：把商品海报拆为可交付的图层

一家咖啡店希望沿用现有海报，把拿铁价格改掉，并同时交付电子版和印刷版。店主只留了一张扁平 PNG。这个案例让 Codex 整理可替换的商品区域和背景，把最终文字单独排版，再做一轮位置和内容验收。输入用自有图片，或先取得客户授权。

## 1. 在项目里安装 Skill

```bash
npx skills add https://github.com/AceDataCloud/Skills --skill seedream-image --agent codex -y
```

在项目目录运行，检查 `.agents/skills/seedream-image/SKILL.md`，然后新开 Codex 会话。也可通过 [Seedream MCP](https://docs.acedata.cloud/en/mcp/seedream) 连接。正式调用需要有权限的 Ace Data Cloud 凭据，生成的底图和图层会产生用量。可先做下面的离线检查，再决定是否发送客户图。凭据放在本地环境或客户端的密钥输入，聊天和 Git 中只保留公开配置示例。

## 2. 提交前说清交付边界

```text
使用 seedream-image Skill。先读取这张已授权的菜单海报，列出底图、商品和需人工排版的文字区域。
让我确认可上传的输入和输出上限后，再用 Seedream 5.5 拆层。
保存原始任务 ID。若等待中断，只查回这条任务的状态。
将裁切后的图层按绝对坐标和 z_index 整理为本地清单。标明缺失或不确定的图层。
价格与店名按我提供的文本重新排版；不要从 OCR 猜测金额。
```

返回中的 `z_index: 0` 对应底图。将各 PNG 图层按 `bounding_box.absolute` 放回画布，并按 `z_index` 从小到大叠放。先确认 API 给出的坐标系和底图实际尺寸一致，再把每个图层的边框转成本例脚本使用的 `left, top, right, bottom`。如果响应里没有可靠边框，把该层标为待人工定位。任务结果为空或整次拆分失败时，保留原 ID，先处理失败再决定是否重做。

## 3. 用小样离线验证叠层顺序

以下 Python 片段需要 Pillow。它模拟一张底图和两张透明画布上的素材，故意打乱输入顺序，确认按层级和坐标能重建预期位置。可以先跑这段，再把示例素材和边框换成实际导出的 PNG 和清单。此步骤只操作本地像素。

```python
from PIL import Image

base = Image.new("RGBA", (240, 160), "white")
layers = [
    {"z": 2, "box": (108, 55, 148, 79), "asset": Image.new("RGBA", (40, 24), "#9a3f1c")},
    {"z": 1, "box": (60, 28, 120, 114), "asset": Image.new("RGBA", (60, 86), "#d2ad74")},
]
for layer in sorted(layers, key=lambda item: item["z"]):
    left, top, right, bottom = layer["box"]
    assert 0 <= left < right <= base.width and 0 <= top < bottom <= base.height
    asset = layer["asset"].resize((right - left, bottom - top), Image.Resampling.LANCZOS)
    base.alpha_composite(asset, dest=(left, top))

assert base.getpixel((90, 60))[:3] == (210, 173, 116)
assert base.getpixel((110, 60))[:3] == (154, 63, 28)
assert base.getpixel((0, 0))[:3] == (255, 255, 255)
base.save("menu-layer-check.png")
```

两个采样点分别检查商品位置和覆盖顺序。实际海报还要看边缘有没有残影，透明背景是否保留，以及商品标签、商标与店主核准的文字是否一致。

## 4. 按交付物验收

| 交付物 | 要检查什么 |
| --- | --- |
| 可编辑工程 | 底图、商品、文字分层，修改价格只需改动文字层 |
| 手机预览图 | 在实际显示尺寸读清店名和价格，边缘无遮挡 |
| 印刷稿 | 按印厂规格检查成品尺寸、出血、安全区、字形与导出文件 |

验证记录。本地 Codex 项目已成功安装 `seedream-image`，安装文件与公开 Skill 一致；合成脚本通过示例的三个像素断言。真实分层质量和印刷结果请用自有素材另行验收。

[开源 Skill](https://github.com/AceDataCloud/Skills/blob/e7c79bfe129fbef0b78e416d93fb372ffb8811ca/skills/seedream-image/SKILL.md) · [图层拆分接口](https://docs.acedata.cloud/en/guides/seedream/seedream_images) · [项目图文案例](https://docs.acedata.cloud/zh-Hans/use-cases/branded-ai-business-guide)

供稿关系披露。Ace Data Cloud 团队维护示例 Skill 并运营相关 API。
