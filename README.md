# aijob-reliable-automation：可靠的定時任務設計技能包

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-8A2BE2)](https://claude.com/claude-code)
[![GitHub stars](https://img.shields.io/github/stars/AIJobpublic/aijob-reliable-automation?style=social)](https://github.com/AIJobpublic/aijob-reliable-automation/stargazers)

> [English README](README.en.md)

**你的排程任務上線之後，如果哪天悄悄壞掉，你多久會發現？** 這不是一份「怎麼設
定排程」的教學——Claude Code、Codex 這類工具本來就有排程能力，設定本身沒有
難度。這是免費開源的判斷框架，教你排程上線之後怎麼確保它壞掉的時候會被發
現，而不是安靜地壞掉，直到造成真正的損害才有人注意到。

> 由 [AIJOB](https://aijob.com.tw) 開發，蒸餾自真實顧問公司自動化系統上線後
> 踩過的坑（[Jacky Chen](https://aijob.com.tw/consultant/jacky)）

## 為什麼不是又一份排程工具教學

排程任務跟一般程式邏輯錯誤不一樣：邏輯錯了，通常會產出明顯不對的結果，容易
被發現；排程沒觸發，是「什麼都沒發生」——沒有錯誤訊息、沒有異常畫面，只是
該做的事沒做，最危險的失敗模式往往是最安靜的那種。這套技能專門處理這個問
題，不是重複工具文件已經寫過的「怎麼設定 cron」。

## 這是給誰用的

- **正在把一次性腳本變成排程任務的開發者/顧問**：想知道上線前該檢查哪些事，
  不只是「能不能跑」。
- **用 AI Agent 跑自動化流程的團隊**：AI 排程任務失敗的成本往往比傳統程式更
  高（例如漏發通知、重複執行造成的連鎖影響）。
- **不想要下一次「怎麼都沒收到回覆」才發現系統壞掉的人**。

## 這套 Skill 幫你做什麼

- 🔔 **失敗要大聲，不要安靜**：設計主動異常通知機制，而不是只寫進沒人看的紀錄
- 🔁 **冪等性檢查**：確保同一筆資料被處理兩次不會造成重複副作用（重複通知信、
  重複扣款等）
- 🎯 **該不該自動化的判斷框架**：區分「可以完全自動」「要留審核關卡」「不該
  自動化」三種情境
- ✅ **上線前的穩定性驗證期**：功能測過一次成功 ≠ 會持續穩定運行，給出具體的
  驗證流程
- 🧯 **上線後的維運與部署原則**（真實事故整理成的七條）：偵測「跑了沒做完」；
  狀態欄位不能單獨觸發對外訊息，要看證據；重開常駐程式交給 cron／systemd，不手動
  nohup；從部署分支的乾淨副本部署，不從過期的本機資料夾直接上；先測試環境、正式
  環境要人明確點頭；部署前先 whoami 確認帳號；修一個問題要看整個系統

## 怎麼安裝

```bash
git clone https://github.com/AIJobpublic/aijob-reliable-automation.git
ln -s "$PWD/aijob-reliable-automation" ~/.claude/skills/aijob-reliable-automation
```

裝好之後，跟 Claude 說「幫我設計一個定時任務」或「這個自動化流程要怎麼確保
穩定」這類問法就會自動觸發。

## 常見問題

**這個工具會教我怎麼寫 cron 語法或設定排程嗎？**
不會。排程本身的技術設定，你正在用的工具（Claude Code、Codex 等）文件寫得
比這裡清楚。這套技能專門處理「排程上線之後怎麼確保可靠」這件事。

**每個定時任務都需要這麼謹慎嗎？**
不需要。影響範圍小、可逆、錯了也不會傷害到別人的任務，不用套用完整框架。這
套技能是給「排程任務失敗會造成真正損害」的情境用的。

## 授權

MIT License，自由使用、修改、散布。

## 覺得有幫助？

給個 ⭐ 是最簡單的支持方式。如果你想要更完整的自動化系統設計，不只是排程可
靠性，還包括流程本身怎麼串、怎麼跟既有系統整合，這正是 [AIJOB](https://aijob.com.tw)
在做的事——[免費技術診斷](https://lin.ee/ZTgJbYG)。
