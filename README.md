# lab-assets

研究室 AI 閘道站（千問大小姐）的網站靜態資產。檔案依顯示需求縮放並重編碼為 WebP；`img/characters/`、`img/logos/`、`img/screenshots/` 是現行路徑，`img/` 底下的同名舊檔為相容保留。

### 各頁開場（全出血背景＋角色）

每個頁面的開場都用不同的插畫當背景，不重複用圖；角色則依「這張圖本身有沒有邊框／底色」決定處理方式。

| 頁面 | 背景檔 | 尺寸 | 重量 | 角色檔 | 處理方式 |
|---|---|---|---|---|---|
| 首頁 | `img/characters/qwen-home-banner.webp` | 1200×675 | 64 KB | `qwen-standing-cut-halo.webp`、`gemini-portrait-cut-halo.webp` | 去背＋燒白色描邊 |
| 關於 | `img/characters/about-bg-beach.webp` | 1536×864 | 92 KB | `qwen-tarot-card.webp` | **不去背**：圖本身就是做舊塔羅牌，保留卡牌邊框斜放 |
| 用戶協議 | `img/characters/terms-bg-flowers.webp` | 1402×1122 | 207 KB | `gemini-cross-poster.webp` | **不去背**：原圖是海報式漸層底，裝進相框當掛畫 |
| 隱私政策 | `img/characters/priv-bg-selfie.webp` | 1448×1086 | 90 KB | `gemini-sitting-cut-halo.webp` | 白底去背＋燒白色描邊（深色照片上要浮得住） |

背景一律用 `object-fit:cover`；1536×864 那張剛好 16:9 完全不裁，其餘兩張比 16:9 高，以 `object-position` 保住人物的臉，只裁裙襬與前景。

### 其他常用資產

| 用途 | 檔案 | 尺寸 |
|---|---|---|
| 站內徽標 | `img/logos/qlab-icon-128.webp` | 128×128 |
| 立繪（舊版關於頁） | `img/characters/qwen-standing-cut.webp` | 723×1384 |
| 接入設定截圖 | `img/screenshots/harness-*.webp`、`mcp-config-masked.webp` | — |
| 品牌標誌 | `img/logos/*.{svg,png,webp}` | — |

## 取用方式

```
https://raw.githubusercontent.com/ghgf566/lab-assets/main/img/characters/<檔名>
```

請用 `/main/`，不要用某個 commit 的固定位址（例如 `…/c9f8247…/img/logo.png`）：commit 位址会把檔案鎖死在當下那個 commit，日後換圖不會生效。
另註：raw.githubusercontent 有邊緣快取，刪除或替換檔案後約一两分鐘才看的到變化。

## 著作權與出處

站內插畫（角色立繪與相關圖）**皆非本研究室原創**，僅以非商業、研究室自用方式重製放置，並保留署名。如需商業使用，請先取得原作者授權。

### ZipZipPipe 創作

首頁與舊版關於頁的角色立繪由 **ZipZipPipe** 創作。原作者於公開貼文表示「發出來方便大家使用」，未附正式授權條款。

### 各頁開場插畫的出處

| 檔案 | 出處 | 署名／授權 |
|---|---|---|
| `about-bg-beach.webp`（夏天的沙灘） | https://xn--pssy23gqgbz2d718b.com/works/qwen202610170002.html | 原作者未標註 |
| `terms-bg-flowers.webp`（花影下的梳毛時光） | https://xn--pssy23gqgbz2d718b.com/works/gemini202611140001.html | 更吹落，星如雨／原作者未標註 |
| `priv-bg-selfie.webp`（Gemini娘的桌邊自拍） | https://xn--pssy23gqgbz2d718b.com/works/gemini202611110001.html | 原作者未標註 |
| `gemini-cross-poster.webp`（Gemini的交叉手勢） | https://xn--pssy23gqgbz2d718b.com/works/gemini202611070009.html | **@798145343h**（https://x.com/798145343h ），經作者同意收錄於 https://github.com/HLgangban/gangban-artworks ；轉載事宜請參照該 repo |
| `gemini-sitting-cut-halo.webp`（星芒貓耳坐姿立繪） | https://xn--pssy23gqgbz2d718b.com/works/gemini-aa33ede6eb3c.html | 原作者未標註（站外來源 https://t.me/feet_and_paws_lover/743 ） |
| `qwen-tarot-card.webp`（做舊塔羅牌千問娘） | https://aigengtu.com/zh-Hant/meme/3646 | 原作者未標註（原始出處 https://mp.weixin.qq.com/s/Y7hz-Zc_u-bWqdiIgngnoA ） |

上述「原作者未標註」者，版權仍歸原始創作者。如原作者要補署名或要求下架，請開 issue，我們會立即處理。

重製理由：原圖散佈在多個第三方圖床，連結一失效就會造成站內破圖；且原圖解析度遠超顯示需求，對頻寬不友善。

本 repo 與 Qwen、Google、ZipZipPipe、@798145343h 及上述各站無隸屬或背書關係。
