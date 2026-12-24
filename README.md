# 夜市彈珠台｜手機打開就能玩的 3D 物理小遊戲

> A 3D night-market pinball toy for phone and desktop, built with Rapier (physics), Tone.js (sound) and three.js by Claude Opus 5.6, plus a GPU vs CPU benchmark page you can run on your own device.

3D 夜市彈珠台：按住往下拉、放開發射，每根釘子都是一個音，七盞燈全亮就下彈珠雨。附一個顯卡測試頁，看你的手機或電腦跑得動幾顆彈珠。

**直接玩（手機、電腦都可以，不用下載）：https://emilyduet.github.io/rapier-pinball/**

影片：https://youtu.be/TgNyRPtkseI

![彈珠雨](media/jackpot.jpg)

## 怎麼玩

1. 手指按住往下拉（電腦用滑鼠，或按住空白鍵），放開就發射，拉越多越大力。
2. 撞到釘子會響，撞到鼓加 3 分，掉進格子拿分數。第一次點亮的格子分數兩倍，還多送一顆。
3. 七盞燈全部點亮就開大獎，下 300 顆彈珠雨。力道太小掉回來的彈珠，可以免費再打一次。

| 平常的玩法 | 手機直式 |
|---|---|
| ![平常的玩法](media/play.jpg) | ![手機直式](media/phone.jpg) |

## 用顯卡會更快嗎？

我們在同一台電腦（Ryzen 9 9950X3D＋RTX 5090）用同一個畫面各測三輪，取中位數。電腦當時還有別的工作在跑。

| 做什麼 | RTX 5090 | AMD 內建顯示 | 不用顯卡 |
|---|---|---|---|
| 畫 1,000 顆彈珠一格（1080p、有陰影） | 0.9 毫秒 | 23 毫秒 | 574 毫秒 |
| 錄 6 秒影片（1080p、每秒 30 格） | 6.8 秒 | 沒有測 | 87 秒 |

| 算一步物理 | Rapier（CPU） | 我們寫的 WebGPU 版（RTX 5090） |
|---|---|---|
| 200 顆 | 1.0 毫秒 | 3.2 毫秒 |
| 1,000 顆 | 4.4 毫秒 | 3.2 毫秒 |
| 3,000 顆 | 16 毫秒 | 3.1 毫秒 |
| 10,000 顆 | 80 毫秒 | 3.1 毫秒 |
| 30,000 顆 | 沒有測 | 3.3 毫秒 |

- 畫畫面和錄影：用顯卡快非常多。
- 算物理：Rapier 只用 CPU，換顯卡不會變快。彈珠幾百顆以內，CPU 反而比較快；幾千顆以上才值得搬到顯卡。
- WebGPU 版是簡化過的：只算球對球、球對牆，沒有旋轉和摩擦，跟 Rapier 不是一樣精細，只能看趨勢。

測你自己的裝置：https://emilyduet.github.io/rapier-pinball/gpu-test/

## 我們的實測

- Claude Opus 5.6 做這一款花了 10 分 03 秒，輸出 58,538 個 token，遊戲程式 123 行。
- 手機尺寸：模擬手指發射 21 次，890 分，亮 6 盞，每秒 60 格，0 個錯誤。
- 電腦尺寸：滑鼠發射 27 次，七盞全亮開到大獎，每秒 60 格，0 個錯誤。
- 示範 45 秒，物理平均每步 0.2 毫秒。
- 時間和 token 含共用小工具 `kit.js` 和顯卡測試頁。
- 用電腦模擬的手機觸控（390x844）和滑鼠（1280x720）玩過，沒有在每一種實體手機上測過，有問題歡迎開 issue。

## 踩到的坑

- **彈珠卡死**：力道太小會掉回發射道，跟下一顆疊在一起。改成發射道有球就不補，掉回來的免費再打。
- **顏色變白**：環境光、太陽光、點光源加起來太亮，把三個都調低才看得到顏色。
- **聲音破掉**：Chrome 的限幅器（DynamicsCompressor）會自動把音量拉高，大獎時頂到 0 dB。改用 `tanh` 曲線柔性限幅，峰值降到 -3.6 dB。
- **顯卡算完要等**：WebGPU 算完把位置讀回來，每次固定要約 3 毫秒，所以彈珠少的時候反而比 CPU 慢。

## 自己改

1. 按右上角 Code → Download ZIP，解壓縮。
2. 在資料夾裡開一個本機網站（直接點兩下 index.html 不行，瀏覽器會擋）：有 Python 就執行 `python -m http.server 8000`，再打開 http://localhost:8000 。
3. 把 `prompt.txt` 和 `KIT.md` 貼給 Claude Code，說你想改什麼。

網址加 `?demo=1` 會自動玩，加 `?perf=1` 會顯示 fps 和物理花的時間。

## 裡面有什麼

- `index.html`：整個遊戲
- `vendor/kit.js`：我們寫的小工具，把畫面、物理、聲音接起來（用法看 `KIT.md`）
- `prompt.txt`：給 Claude 的題目原文
- `gpu-test/`：顯卡測試頁
- `vendor/rapier`、`vendor/tone`、`vendor/three`：原專案的檔案和授權

## 授權

我們寫的部分採 [CC BY-NC 4.0](LICENSE)：歡迎玩、改、分享，請標示 EmilyDuet 並附上這個專案的連結，不可以商業使用。

[Rapier](https://github.com/dimforge/rapier.js)（Apache-2.0）、[Tone.js](https://github.com/Tonejs/Tone.js)（MIT）、[three.js](https://github.com/mrdoob/three.js)（MIT）照原專案的授權。這是個人研究作品，跟這三個專案沒有合作關係。

製作：[EmilyDuet](https://www.youtube.com/channel/UC3T-DiCgDp4_JdcTGE6ZIFQ)
