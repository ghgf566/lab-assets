# QLab 圖片索引

角色與插畫放在 `img/characters/`，品牌與單位識別放在 `img/logos/`。檔名以英文小寫、連字號分詞。原有 `img/` 直屬檔案保留供既有頁面使用。

## 補充插畫

| 圖檔 | 作品頁 | 原圖 |
|---|---|---|
| [gemini-cafe-surprise-3822.jpg](../img/characters/gemini-cafe-surprise-3822.jpg) | [來源](https://aigengtu.com/meme/3822) | [下載](https://img.aigengtu.com/meme/3822.jpg) |
| [gemini-meme-2934.png](../img/characters/gemini-meme-2934.png) | [來源](https://aigengtu.com/meme/2934) | [下載](https://img.aigengtu.com/meme/2934.png) |
| [gemini-office-chair-3981.jpg](../img/characters/gemini-office-chair-3981.jpg) | [來源](https://aigengtu.com/meme/3981) | [下載](https://img.aigengtu.com/meme/3981.jpg) |
| [qwen-cafe-service-3823.jpg](../img/characters/qwen-cafe-service-3823.jpg) | [來源](https://aigengtu.com/meme/3823) | [下載](https://img.aigengtu.com/meme/3823.jpg) |
| [qwen-office-chair-3984.jpg](../img/characters/qwen-office-chair-3984.jpg) | [來源](https://aigengtu.com/meme/3984) | [下載](https://img.aigengtu.com/meme/3984.jpg) |
| [gemini-kimono.jpg](../img/characters/gemini-kimono.jpg) | [來源](https://xn--pssy23gqgbz2d718b.com/zh-hant/works/gemini-734349d4fe60.html) | [下載](https://img.xn--pssy23gqgbz2d718b.com/originals/3b/3b0dfe891c77734349d4fe60aaa519961a95fa7d8b2cbd0b00a90e082e9d9f16.jpg) |
| [gemini-morning-stretch.png](../img/characters/gemini-morning-stretch.png) | [來源](https://xn--pssy23gqgbz2d718b.com/zh-hant/works/gemini-bf86b8f49683.html) | [下載](https://img.xn--pssy23gqgbz2d718b.com/originals/80/809dedbecdb1bf86b8f49683984e7b3e751353fb2f76e7a7a717fc08c9b23f9a.png) |
| [qwen-chin-in-hand.png](../img/characters/qwen-chin-in-hand.png) | [來源](https://xn--pssy23gqgbz2d718b.com/zh-hant/works/sticker_dd6fb0026954c1d8988d73e2.html) | [下載](https://img.xn--pssy23gqgbz2d718b.com/originals/dd/dd6fb0026954c1d8988d73e2e43a0425929c65bca62b34414c559700cc0ce340.png) |

和服 Gemini 娘的作品頁標示圖片署名為秋雨凜；各作品署名與使用條件以原出處為準。

## 去背立繪（`-cut`）與描邊版（`-cut-halo`）

`-cut` 是將原圖去背成 RGBA；`-cut-halo` 在去背版外圍再加一圈白色描邊，供立繪壓在插畫背景上時分離主體。尺寸與原圖一致，HTML 的 `width`/`height` 可直接沿用。

| 圖檔 | 來源 |
|---|---|
| [qwen-standing-cut.webp](../img/characters/qwen-standing-cut.webp) | `img/characters/qwen-standing.webp` 去背 |
| [qwen-standing-cut-halo.webp](../img/characters/qwen-standing-cut-halo.webp) | 同上，另加白色描邊 |
| [gemini-portrait-cut.webp](../img/characters/gemini-portrait-cut.webp) | `img/characters/gemini-portrait.webp` 去背 |
| [gemini-portrait-cut-halo.webp](../img/characters/gemini-portrait-cut-halo.webp) | 同上，另加白色描邊 |
| [qwen-heart-eyes-cut.webp](../img/characters/qwen-heart-eyes-cut.webp) | `img/characters/qwen-heart-eyes.webp` 去背 |
| [qwen-chin-in-hand-512.webp](../img/characters/qwen-chin-in-hand-512.webp) | `qwen-chin-in-hand.png` 置中方形裁切後縮至 512×512，供工作流示意圖的輸出預覽框使用 |

## 插畫（倉庫新增）

| 圖檔 | 作品頁 |
|---|---|
| [gemini-shopping.webp](../img/characters/gemini-shopping.webp) | [來源](https://i0.hdslb.com/bfs/new_dyn/1b5623b16ac3445a37eb1d3a93cb93a532901551.png) |

## 設定畫面（`img/screenshots/`）

金鑰與路徑中的使用者名稱已遮罩，上傳前需逐張覆核。

| 圖檔 | 內容 |
|---|---|
| [mcp-config-masked.webp](../img/screenshots/mcp-config-masked.webp) | VS Code 中 Graphiti MCP 伺服器設定（`mcp-config.json`） |
| [harness-vscode-copilot.webp](../img/screenshots/harness-vscode-copilot.webp) | VS Code `chatLanguageModels.json` 自訂供應商設定 |
| [harness-opencode.webp](../img/screenshots/harness-opencode.webp) | OpenCode `opencode.jsonc` provider 設定 |
| [harness-deepseek.webp](../img/screenshots/harness-deepseek.webp) | DeepSeek 用戶端的模型與 API 設定 |

## 原有素材檔名對照

| 整理後 | 舊路徑 |
|---|---|
| [img/characters/qwen-heart-eyes.webp](../img/characters/qwen-heart-eyes.webp) | `img/emotion.webp` |
| [img/characters/gemini-drawing.webp](../img/characters/gemini-drawing.webp) | `img/gemini-drawing.webp` |
| [img/characters/gemini-thinking.webp](../img/characters/gemini-thinking.webp) | `img/gemini-thinking.webp` |
| [img/characters/gemini-portrait.webp](../img/characters/gemini-portrait.webp) | `img/gemini.webp` |
| [img/characters/qwen-home-banner.webp](../img/characters/qwen-home-banner.webp) | `img/hero.webp` |
| [img/logos/qlab-icon-128.webp](../img/logos/qlab-icon-128.webp) | `img/logo-128.webp` |
| [img/logos/alibaba.svg](../img/logos/alibaba.svg) | `img/logo-alibaba.svg` |
| [img/logos/comfyui.svg](../img/logos/comfyui.svg) | `img/logo-comfyui.svg` |
| [img/logos/nutc-ai-program.png](../img/logos/nutc-ai-program.png) | `img/logo-department2.png` |
| [img/logos/embeddinggemma-2.png](../img/logos/embeddinggemma-2.png) | `img/logo-embeddinggemma2.png` |
| [img/logos/falkordb.webp](../img/logos/falkordb.webp) | `img/logo-falkordb.webp` |
| [img/logos/gemma-symbol.png](../img/logos/gemma-symbol.png) | `img/logo-gemma-symbol.png` |
| [img/logos/google.svg](../img/logos/google.svg) | `img/logo-google.svg` |
| [img/logos/llama-cpp.svg](../img/logos/llama-cpp.svg) | `img/logo-llamacpp.svg` |
| [img/logos/new-api.svg](../img/logos/new-api.svg) | `img/logo-newapi.svg` |
| [img/logos/nutc.gif](../img/logos/nutc.gif) | `img/logo-nutc2.gif` |
| [img/logos/postgresql.png](../img/logos/postgresql.png) | `img/logo-postgresql.png` |
| [img/logos/qwen.svg](../img/logos/qwen.svg) | `img/logo-qwen.svg` |
| [img/logos/stability.png](../img/logos/stability.png) | `img/logo-stability.png` |
| [img/logos/strata.svg](../img/logos/strata.svg) | `img/logo-strata.svg` |
| [img/logos/tailscale.svg](../img/logos/tailscale.svg) | `img/logo-tailscale.svg` |
| [img/logos/zep.svg](../img/logos/zep.svg) | `img/logo-zep.svg` |
| [img/characters/qwen-picture-frame.webp](../img/characters/qwen-picture-frame.webp) | `img/meme.webp` |
| [img/characters/qwen-standing.webp](../img/characters/qwen-standing.webp) | `img/stand.webp` |
