# LittleStone · AI Builder in Taiwan

I maintain equipment in Taichung, Taiwan. When a machine’s power light is on, I still check whether it’s doing its job. I use the same habit when building automation tools with Codex.

我在台中從事設備維修，習慣從現場症狀找出能驗證的問題。這裡分享我和 Codex 一起做的小工具，讓你能重現故障、試著修正，再用測試檢查結果。

## [Alive But Stale](https://github.com/apecqq/alive-but-stale)

**Can a healthy heartbeat hide a stalled feed?** Try the offline demo. Set heartbeat age to 4 minutes and data age to 15. Change one comparison and watch case 3.

**程式還有回報，資料卻停了？** 下載解壓後開啟 AliveButStale.html，把「超過 15 分鐘」改成「滿 15 分鐘」，看看第三個測試怎麼變。接著把心跳調到 5 分鐘，觀察哪個警示優先。

[Download the example / 下載範例](https://github.com/apecqq/alive-but-stale/archive/HEAD.zip) · PowerShell 7 · JavaScript · MIT

## [Repair Handoff](https://github.com/apecqq/repair-handoff)

**Repair Handoff** · Python · Codex

A failed retest slipped through because Python treats the string "fail" as true. I asked one Codex agent to fix the condition and another to test both the fix and its reversal. The review covered 270 input pairs, including the ten original cases.

一張複驗失敗的工單竟然能結案。我把修正和驗收分給兩個 Codex 代理，最後再換回舊版，看測試能不能抓到同一個錯誤。下載後執行 `python3 replay.py`，看看第 5 和第 6 例各抓到了什麼。

[Download the exercise / 下載練習](https://github.com/apecqq/repair-handoff/archive/HEAD.zip)

## [TV Focus Lab](https://github.com/apecqq/tv-focus-lab)

**Why can a broken Back button pass ten tests?** Start on tile 1 every time and you may never notice that focus always jumps there. Enable the fault switch and try tile 6. This browser exercise was tested in Chrome at six viewport sizes.

**按返回鍵，游標跑去哪裡？** 解壓後用 Chrome 開啟 `index.html`，勾選「模擬返回錯位」。分別從第 1 格和第 6 格按 Enter，再按 Esc 返回。取消勾選後重試，看看差異。這是網頁模擬，尚未在實體電視盒上驗證。

[Download the demo / 下載範例](https://github.com/apecqq/tv-focus-lab/archive/HEAD.zip) · JavaScript · Playwright

## Try a case · 換你試試

If you try Alive But Stale, tell me which input surprised you and what output you expected. Use simulated data only.

試過第一個練習後，歡迎在該專案的 Issues 留下讓你意外的一組輸入和原先預期的結果。請只用模擬資料。
