# HaryAI MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-haryai-com-mcp-f0a8130d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-haryai-com-mcp-f0a8130d)

Add one address to Claude, ChatGPT or your coding agent, sign in with your HaryAI account, and ask for videos and images in plain words. Up to 67% off the official price, paid from your balance.

中文说明见 [README.zh-CN.md](README.zh-CN.md)。

## Server address

```
https://haryai.com/api/mcp
```

Streamable HTTP, OAuth 2.1 (sign in with your HaryAI account).

## Add it to your app

### Claude

1. Open claude.ai/customize/connectors, click + Add, then Add custom connector.
2. Paste https://haryai.com/api/mcp, check the name, and click Add.
3. Click Connect, sign in to HaryAI and click Allow.
4. In a chat, click + then Connectors, and turn HaryAI on.

Works on every Claude plan, the Free plan included (one custom connector there). Add it on the web or desktop; it then works on mobile too.

### ChatGPT

1. On chatgpt.com, go to Plugins, click + and choose Add custom MCP server.
2. Name it HaryAI and, under Connection, paste https://haryai.com/api/mcp. Choose OAuth.
3. Tick I understand and want to continue, then Create as a plugin.
4. Sign in to HaryAI and click Allow.

Web only. In a Business or Enterprise workspace, an admin adds it under Workspace settings > Apps > Create.

### Claude Code

Run this, then type /mcp in Claude Code and sign in to HaryAI.

```sh
claude mcp add --transport http haryai https://haryai.com/api/mcp
```

### Codex

Run this, then sign in to HaryAI and click Allow on the page it opens; the Codex app uses it too. Or in the Codex app: Settings > Plugins > Add > Add MCP server, name it haryai, choose Streamable HTTP, paste https://haryai.com/api/mcp, Save, and sign in when asked.

```sh
codex mcp add haryai --url https://haryai.com/api/mcp
```

### Grok Build (Cursor)

Add this to ~/.cursor/mcp.json. Sign in to HaryAI when Grok Build asks.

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

Run MCP: Add Server from the Command Palette, choose HTTP, paste https://haryai.com/api/mcp and name it haryai. Sign in to HaryAI when asked.

### Gemini CLI

Run this, then type /mcp auth haryai in Gemini CLI and sign in.

```sh
gemini mcp add --transport http haryai https://haryai.com/api/mcp
```

### Devin Desktop (Windsurf)

Open Customize from the Agents window, click MCPs and add https://haryai.com/api/mcp. Or run devin mcp login haryai after adding it to ~/.config/devin/mcp_config.json.

## Then just ask

Ask for what you want: a 10-second product video from a photo, a poster with your headline, four takes of one shot. It tells you the price first and waits for your yes. A video takes a few minutes; it checks on it and gives you the link. Everything you make is also in Studio, kept for 30 days.

## Tools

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

## Models

- Video: Seedance 2.6, Seedance 2.6 Flash, Seedance 2.5, Seedance 2.5 Flash, Seedance 2.0, Seedance 2.0 Fast, Seedance 2.0 mini, HappyWan, Wan 3.0, Kling 4.5 Preview, Kling 4.5 Preview Unlock
- Images: Seedream 5.5, Nano Banana 3, Nano Banana 2.1, Nano Banana 2, GPT-Image 2.6 Sunburst, GPT-Image 2.6 Flare

## FAQ

**How do I pay?**

From your HaryAI balance, at your account's prices: up to 67% off the official price, no subscription. If the balance runs short, it gives you a payment link.

**Which models can it use?**

Every video and image model on HaryAI. Ask it to list them with their prices.

Every step with screenshots: [haryai.com/mcp](https://haryai.com/mcp?utm_source=github&utm_medium=readme&utm_campaign=mcp). Prices: [haryai.com/pricing](https://haryai.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=mcp).

Doesn't work in your app? Write to support@haryai.com.
