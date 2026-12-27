# HaryAI MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-haryai-com-mcp-f0a8130d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-haryai-com-mcp-f0a8130d)

在 Claude、ChatGPT 或编程 Agent 里加一个地址，用 HaryAI 账户登录，之后直接用平常的话让它生成视频和图片。官方价 33 折起，费用从余额里扣。

English: [README.md](README.md).

## 服务器地址

```
https://haryai.com/api/mcp
```

Streamable HTTP, OAuth 2.1 (sign in with your HaryAI account).

## 添加到你的应用

### Claude

1. 打开 claude.ai/customize/connectors，点 + Add，再选 Add custom connector。
2. 粘贴 https://haryai.com/api/mcp，确认名称后点 Add。
3. 点 Connect，登录 HaryAI，再点 Allow。
4. 在对话里点 +，打开 Connectors，把 HaryAI 打开。

所有 Claude 套餐都能用，包括免费版（免费版只能加一个自定义连接器）。在网页版或桌面版加好以后，手机上也能用。

### ChatGPT

1. 在 chatgpt.com 打开 Plugins，点 +，选 Add custom MCP server。
2. 名称填 HaryAI，在 Connection 里粘贴 https://haryai.com/api/mcp，认证方式选 OAuth。
3. 勾选 I understand and want to continue，再点 Create as a plugin。
4. 登录 HaryAI，点 Allow。

只能在网页版添加。Business 或 Enterprise 工作区要由管理员在 Workspace settings > Apps > Create 里添加。

### Claude Code

运行下面这条命令，然后在 Claude Code 里输入 /mcp，登录 HaryAI。

```sh
claude mcp add --transport http haryai https://haryai.com/api/mcp
```

### Codex

运行下面这条命令，在它打开的页面里登录 HaryAI 并点 Allow，Codex 桌面版也能直接用。也可以在桌面版里添加：Settings > Plugins > Add > Add MCP server，名称填 haryai，选 Streamable HTTP，粘贴 https://haryai.com/api/mcp，点 Save，提示登录时登录。

```sh
codex mcp add haryai --url https://haryai.com/api/mcp
```

### Grok Build (Cursor)

把下面的内容加到 ~/.cursor/mcp.json。Grok Build 提示登录时，登录 HaryAI。

```json
{
  "mcpServers": {
    "haryai": {
      "url": "https://haryai.com/api/mcp"
    }
  }
}
```

### VS Code

在命令面板里运行 MCP: Add Server，选 HTTP，粘贴 https://haryai.com/api/mcp，名称填 haryai。提示登录时，登录 HaryAI。

### Gemini CLI

运行下面这条命令，然后在 Gemini CLI 里输入 /mcp auth haryai 并登录。

```sh
gemini mcp add --transport http haryai https://haryai.com/api/mcp
```

### Devin Desktop (Windsurf)

在 Agents 窗口打开 Customize，在 MCPs 里添加 https://haryai.com/api/mcp。如果是加在 ~/.config/devin/mcp_config.json 里，再运行 devin mcp login haryai。

## 然后直接说要什么

想要什么就直接说：用一张照片做 10 秒的产品视频、做一张带标题的海报、同一个镜头出四个版本。它会先告诉你价格，等你同意再生成。视频要几分钟，它会自己去查进度，做好后把链接给你。生成的东西也会出现在 Studio 里，保留 30 天。

## 工具

- `list_models`: The video and image models this account can use, with what each is best for, its sizes or resolutions and lengths, reference limits, and its price next to the official one.
- `quote`: What a video or images would cost on this account, against the official price. Free; call it and tell the user the price before create_image or create_video.
- `create_image`: Makes images and waits for them (up to about a minute). Charged to the balance. Refuses if the price is over max_cost_usd.
- `create_video`: Starts a video and returns its id at once; it takes minutes, so call get_video until it's done. Charged to the balance. Refuses if the price is over max_cost_usd. References: up to two images as the first and last frame, or (reference mode) images, videos and audio the model should follow.
- `get_video`: A video's status; when it's done, the link to the file (kept 30 days).
- `upload_reference`: For agents with a shell: a URL to PUT a local image, video or audio file to (curl -X PUT -H 'content-type: <type>' --data-binary @file '<put>'), then use the returned url as a reference.
- `time_script`: How long a voiceover or dialogue takes to say, split at sentence ends into clips no longer than clip_seconds. Free. Use it to choose a video's length before quoting. Pauses and acting take longer.
- `split_image`: Cuts one image made of panels (a contact sheet, a 3 x 3 grid from create_image) into separate images at the gaps between panels, and returns their URLs, left to right and top to bottom. Free. Each can be a create_video first frame.
- `fit_image`: Puts an image into another shape and returns its URL: cropped, or whole with black bars or with its own blurred edges. Free. Use it to make a first frame match the video's aspect ratio (1920 x 1080, 1080 x 1920 and so on). To have the model paint what's missing instead, use create_image.
- `safe_zone`: Shows a 9:16 frame with the areas the app's buttons and captions cover painted orange, so you can see which faces, text or products would be hidden. The margins are the platforms' own numbers for ads, in pixels of 1080 x 1920. Free.
- `color_palette`: The main colors of an image with hex codes and names, and a sentence to repeat in every shot's prompt so the shots match. Free.
- `storyboard_link`: A link that opens the shot list as a storyboard the user can edit and download as PDF or PNG. Free. Give it to the user to approve before making a video with several shots. Changes the user makes there don't come back here: ask for them.
- `get_account`: The account's email and balance in USD.
- `top_up`: A payment link (Stripe, valid 24 hours) for the user to add balance. Give the link to the user; don't open it yourself.

## 模型

- 视频: Seedance 2.6, Seedance 2.6 Flash, Seedance 2.5, Seedance 2.5 Flash, Seedance 2.0, Seedance 2.0 Fast, Seedance 2.0 mini, HappyWan, Wan 3.0, Kling 4.5 Preview, Kling 4.5 Preview Unlock
- 图片: Seedream 5.5, Nano Banana 3, Nano Banana 2.1, Nano Banana 2, GPT-Image 2.6 Sunburst, GPT-Image 2.6 Flare

## 常见问题

**怎么付费？**

从 HaryAI 余额里扣，按你账户的价格算，官方价 33 折起，没有订阅。余额不够时，它会给你一个付款链接。

**能用哪些模型？**

HaryAI 上所有的视频模型和图片模型。可以让它把模型和价格列出来。

带截图的完整步骤：[haryai.com/zh/mcp](https://haryai.com/zh/mcp?utm_source=github&utm_medium=readme&utm_campaign=mcp)。价格：[haryai.com/zh/pricing](https://haryai.com/zh/pricing?utm_source=github&utm_medium=readme&utm_campaign=mcp)。

在你用的应用里用不了？请发邮件到 support@haryai.com。
