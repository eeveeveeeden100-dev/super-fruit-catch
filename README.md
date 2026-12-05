# 🍎 超級接水果 Super Fruit Catch

一款用純 HTML5 Canvas 打造的接水果遊戲，單一檔案、零依賴、免安裝。

[![GitHub Pages](https://img.shields.io/badge/online-live-brightgreen)](https://eeveeveeeden100-dev.github.io/super-fruit-catch/)
[![Play](https://img.shields.io/badge/Play%20Now-立即遊玩-orange)](https://eeveeveeeden100-dev.github.io/super-fruit-catch/)

## 🔗 線上遊玩

**https://eeveeveeeden100-dev.github.io/super-fruit-catch/**

由 GitHub Pages 託管，手機與桌機皆可直接開啟遊玩。

![遊戲預覽](preview.png)

## 玩法規則

| 動作 | 結果 |
|------|------|
| 接到 1 個水果 | **+1 分** |
| 漏接 1 次 | 失去 1 顆愛心 |
| 漏接滿 3 次 | **遊戲結束** |

## 操作方式

- 🖱️ **滑鼠移動** — 桌機直接移動滑鼠控制籃子
- 📱 **拖曳手指** — 手機／平板直接拖動
- ⌨️ **方向鍵 `←` `→`** — 也可用 `A` / `D` 鍵
- ⏸️ **空白鍵** — 暫停／繼續

## 遊戲特色

- **12 種手繪水果**：蘋果、橘子、檸檬、葡萄、西瓜、草莓、桃子、鳳梨、奇異果、西洋梨、櫻桃、芒果
  - 全部以 Canvas 向量繪製，**不依賴 emoji 字體**，任何裝置都能正常顯示
- **動態難度**：掉落速度隨時間加快，後期會同時掉下兩顆水果
- **打擊回饋**：果汁粒子迸濺、`+1` 飄字、連擊提示、合成音效
- **失誤回饋**：紅屏閃爍 + 畫面震動 + 低頻音效
- **連擊系統**：連續接住會累積 Combo，每 5 連有特別提示
- **最高分記錄**：使用 `localStorage` 保存在本地
- **完整結算頁**：顯示本局得分、接住數量、最高連擊
- **自適應排版**：桌機與手機皆可遊玩，支援高 DPI 螢幕

## 技術細節

- 純原生 JavaScript，**無任何框架或第三方套件**
- 單一 HTML 檔案（約 43 KB），包含 HTML / CSS / JS
- Canvas 2D 渲染，`devicePixelRatio` 自適應
- WebAudio API 即時合成音效（無需外部音檔）
- `requestAnimationFrame` 時間差驅動，幀率獨立
- 視窗失焦自動暫停

## 本機執行

直接用瀏覽器開啟 `index.html` 即可，或啟動一個靜態伺服器：

```bash
python3 -m http.server 8000
# 開啟 http://localhost:8000
```

## 授權

MIT License — 歡迎自由使用與修改。
