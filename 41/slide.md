---
marp: true
title: Flutter 小聚 \#41
description: 2026/12 有趣新知
author: Rainer Fang
keywords: Flutter, Dart
theme: default
size: 16:9
paginate: true
---

<style>
/* GDG brand — https://developers.google.com/community/gdg/brand-guidelines
   選擇器一律帶 section 前綴：Marp 會補上與 default theme 同級的高特異性前綴，
   少了 section 就會被 theme 的 `section :is(h1)` 蓋掉。 */

section {
  --h1-color: #1e1e1e;
  --heading-strong-color: #4285f4;
  --paginate-color: #5f6368;
  background: #ffffff;
  color: #1e1e1e;
  font-family: "Google Sans", "Product Sans", Roboto, "Noto Sans TC",
    "PingFang TC", "Microsoft JhengHei", sans-serif;
  font-size: 26px;
  line-height: 1.65;
  padding: 64px 72px;
}

section h1 {
  font-size: 52px;
  font-weight: 700;
  letter-spacing: -0.01em;
  margin-bottom: 28px;
  padding-bottom: 20px;
  background-image: linear-gradient(
    to right,
    #4285f4 0 25%, #ea4335 25% 50%, #f9ab00 50% 75%, #34a853 75% 100%
  );
  background-repeat: no-repeat;
  background-size: 200px 6px;
  background-position: left bottom;
}

section h2 { font-size: 34px; font-weight: 500; color: #4285f4; }
section h3 { font-size: 28px; font-weight: 400; color: #5f6368; }

section code {
  font-family: "Google Sans Mono", "Roboto Mono", "SF Mono", monospace;
  background: #f0f0f0;
  color: #1e1e1e;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 0.88em;
}
section a { color: #4285f4; text-underline-offset: 3px; }

section ul > li::marker { color: #4285f4; }
section ul ul > li::marker { color: #34a853; }
section ul ul { font-size: 0.92em; color: #3c4043; }
section li { margin: 0.3em 0; }

section blockquote {
  border-left: 5px solid #f9ab00;
  background: #fffdf5;
  margin: 20px 0;
  padding: 12px 22px;
  color: #1e1e1e;
  font-style: normal;
}

/* 封面：疊在 cover-v2.png 上，不要四色底線 */
section.cover h1 {
  background-image: none;
  padding-bottom: 0;
  font-size: 76px;
  margin-top: 120px;
}

/* 段落分隔頁：GDG 藍底 */
section.divider {
  --h1-color: #ffffff;
  --paginate-color: rgba(255, 255, 255, 0.8);
  background: #4285f4;
  color: #ffffff;
}
section.divider h1 {
  font-size: 64px;
  background-image: linear-gradient(
    to right,
    #ffffff 0 25%, #f9ab00 25% 50%, #c3ecf6 50% 75%, #34a853 75% 100%
  );
}
section.divider h2 { color: #ffffff; opacity: 0.92; }
</style>


<!-- _class: cover -->

# Flutter 小聚 #41

### 2026 / 12 ・ GDG Taipei × Flutter Taipei

![bg](../images/cover-v2.png)

---

# 小聚說明

- 主辦社群: **GDG Taipei**、**Flutter Taipei**
- 原則上一個月會舉辦一次，時間會在當月**最後一週的週二**
- 地點：**天瓏書局 2F**
- 活動主要會分成
  - 當月 Flutter 大小事: 介紹當月 Flutter 相關的大小事
  - 開發者經驗分享: 分享與 Flutter 開發的相關內容，題目不限，可洽志工報名
  - Lightning Talk: 現場/活動事前表單報名，在場有任何想法，可洽志工報名
  - 活動任何問題都可以透過 **Slido** 發問
- 小聚任何行為都參照 GDG 台灣 行為準則 https://gdg.tw/code_of_conduct/

---

![bg width:90%](../images/gdg-taipei.svg)

![bg width:80%](../images/gdg-taipei-qr.png)

---

![bg width:90%](../images/flutter-taipei.avif)

![bg width:80%](../images/flutter-taipei-qr.png)

---

# 上台分享可獲得一個 Pin 針 及 帽子

![bg width:75% right ](../images/sharing-swag.jpeg)

---

# 今晚議程

| 時間 | 內容 |
|---|---|
| 19:35 | Flutter 十二月大小事 ｜ Rainer Fang |
| 大小事結束後 | **Lightning Talk 現場開放報名**、自由交流 |

- 活動頁：[Flutter 小聚 #41](https://gdg.community.dev/events/details/google-gdg-taipei-presents-flutter-meetup-41/)

---

# 近期社群活動｜GDG Taipei

- 近期已辦
  - GDG 2026 / 12 月會：**App 資安攻防面面觀**（12/17）
  - **DevFest Taipei 2026**（12/13）[官網](https://devfest-taipei.gdg.tw/2026/)
- 2027 年活動尚未公告，請追蹤 [GDG Taipei](https://gdg.community.dev/gdg-taipei/)

---

# [Slido](https://qr.sli.do/j1a1E6Ccsi4eG9AeQYVRxe)

![bg width:75% right](./images/slido.png)

---

<!-- _class: divider -->

# Flutter 十二月大小事

## Rainer Fang

---

# 十二月重點一覽

- **Flutter Bench**：AI 寫 Flutter 到底行不行
- **Beyond six screens**：電視、手錶、車機
- Hotfix 連發，請上 **3.50.4**
- **`flutter test` 正在磨損你的 SSD**
- **Android 17 QPR2** 進 AOSP
- 有趣的東西：**Apple Watch、VR、3D 小鎮**

---

# Flutter Wrapped 2026

![bg right:35% contain](./images/flutter-wrapped.webp)

> 統計 2025/12 ～ 2026/11

- 合併 **11,042** 個 PR（+17.2%）
- `flutter/packages` **+69.4%**，主因是 Material / Cupertino 搬家
- `flutter/flutter` 首次貢獻者 **278 人**（+72.7%）
- 新開 issue **少 32%**
- 社群第一名一年合併 **107 個 PR**

- 來源：[Flutter blog](https://flutter.dev/blog/flutter-wrapped-2026)

---

# Flutter Bench

![bg right:35% contain](./images/flutter-bench.webp)

> 12/10，官方的 AI coding 評測

- **14 個任務**，每個跑 5 次
- 功能正確 65% + 程式碼品質 35%
- 題目與評分程式**不公開**，避免模型背答案
- 這次是 baseline，**沒裝 MCP 與 skills**

- 來源：[Flutter blog](https://flutter.dev/blog/introducing-flutter-bench)

---

# Flutter Bench：成績節錄

| Agent / Model | 5 次至少過 1 次 | 5 次全過 | 跑一輪成本 |
|---|---|---|---|
| Codex / GPT-6.2 Astra high | 64.3% | 42.9% | $40.90 |
| Claude Code / Fable 5.2 high | 64.3% | 35.7% | $122.77 |
| Claude Code / Fable 5.2 **max** | 57.1% | 21.4% | **$476.62** |
| Antigravity / Gemini 4 Neon high | 50.0% | 42.9% | $29.03 |
| Codex / GPT-6.2 Sol high | 50.0% | 42.9% | **$10.80** |

> effort 開到 max，**不一定比較好，但一定比較貴**。

- 來源：[Leaderboard](https://flutter.dev/flutterbench)（12/29 查詢）

---

# Flutter Bench：怎麼用在日常

- **放心交給 agent**
  - UI 修正、狀態管理、routing、測試、從零建 app
- **要仔細 review**
  - Firebase、登入、後端串接、platform-adaptive UI、web
- **跑過一次不算過**
  - 最好的組合，5 次全過也只有 **42.9%**

---

# Beyond the six screens

![bg right:35% contain](./images/beyond-six-screens.webp)

> 11/25 官方 blog

- 電視：**LG webOS**、**Samsung Tizen**、Apple TV
- 車機：**Toyota** / Automotive Grade Linux
- 其他：watchOS、OpenHarmony、Raspberry Pi
- 問題：往往得 **fork Flutter SDK**

- 來源：[Flutter blog](https://flutter.dev/blog/beyond-the-six-screens)

---

# Pluggable platforms

> 12/19 開了 umbrella issue

- 目標：第三方平台**不用再 fork**
  - 直接接上標準 `flutter` CLI
  - Android / iOS 也改用**同一套擴充介面**
- 提案：`TargetPlatform` enum → 可擴充的 **`RuntimePlatform`**
  - 寫死 `switch (platform)` 的程式碼要留意
- 還在設計階段，官方說**明年有消息**

- 來源：[#199023](https://github.com/flutter/flutter/issues/199023)｜[#199024](https://github.com/flutter/flutter/issues/199024)

---

# Hotfix：3.50.2 ～ 3.50.4

| 版本 | 重點修正 |
|---|---|
| 3.50.2 | Windows GPU 並行 crash、Linux 新 renderer 卡死 |
| 3.50.2 | `gen-l10n` 搭配獨立 `material_ui` 時 import 錯誤 |
| 3.50.3 | iOS 27 **VoiceOver 滑不過**可捲動區域的可見項目 |
| 3.50.3 | Android Vulkan `Picture.toImage` 偶爾**空白** |
| 3.50.4 | Android HCPP 疊 UI，**GPU 記憶體每 frame 增加** |
| 3.50.4 | 本機 debug 工具補上 **`Host` / `Origin` 驗證** |

- 來源：[CHANGELOG](https://github.com/flutter/flutter/blob/master/CHANGELOG.md)

---

# 踩雷：Xcode 27.3 實機 debug 卡住

> 本月新 issue 中 reaction 最多，**尚未修復**

- iOS 27 實機 `flutter run` 卡在 attach
- 原因：LLDB attach 後沒有建立 target
- 暫時解法：關掉 LLDB debugging

```bash
flutter config --no-enable-lldb-debugging
```

- 來源：[#198588](https://github.com/flutter/flutter/issues/198588)｜[修正 PR #198589](https://github.com/flutter/flutter/pull/198589)

---

# `flutter test` 正在磨損你的 SSD

- 空專案每個 test file 就寫入 **約 96 MB**
- 回報者的專案：842 個 test file，跑一次 **約 285 GB**
- 多個 AI agent 狂跑測試，**22 天寫了 58.5 TB**
- 12/16 master 改成「搬移」**少寫一份**，3.50.4 與 3.52 beta **都還沒有**
- 等不及：把 `TMPDIR` 指到 **RAM disk**

- 來源：[#197919](https://github.com/flutter/flutter/issues/197919)｜[PR #196247](https://github.com/flutter/flutter/pull/196247)

---

# 個人經驗：我的 SSD

> Mac Studio 1 TB，當某個 Flutter 專案的 CI 機，3 個 runner

- 兩個月 **4,800+ 次 CI**，平均每天約 78 次
  - 最近一週，`flutter test` 的 job 約 **700 次**
- 整台機器寫入 **398 TB**，耐用度用掉 **14% → 31%**
- CI 的 `TMPDIR` 改到 **RAM disk**：每天 **8.7 → 2.5 TB**
- 下一步：**本機 AI agent** 跑的測試還寫在 SSD

---

# Full-stack agentic UI

![bg right:35% contain](./images/genkit-a2ui.webp)

> 11/24，接續上個月的 A2UI

- **Genkit Dart** 後端 + **`a2ui_flutter`** 前端
- 範例：餐廳訂位 agent，直接回傳**可操作的卡片**
- agent 只能用**你核准的 widget**
- API key 與寫入操作**留在 server**

- 來源：[Flutter blog](https://flutter.dev/blog/full-stack-agentic-ui-genkit-dart-a2ui)

---

# 生態系更新

- **`material_ui` 1.14**：更多 **M3 Expressive**
  - `LoadingIndicator`、emphasized 字級、FAB、TextButton
- **Serverpod 4.2**
  - **Offline-first sync** 正式可用於 production
  - 新 HTTP adapter 用 **Zig** 寫，官方稱快 5～10 倍
- **`a2ui_flutter`**：一個月從 0.5 到 **0.8**
- **Flutter RFC**：設計文件搬到 [GitHub](https://github.com/flutter/rfc)

- 來源：[material_ui](https://pub.dev/packages/material_ui/changelog)｜[Serverpod](https://github.com/serverpod/serverpod/blob/main/CHANGELOG.md)

---

# Android 17 QPR2 進 AOSP

> 12/3，SDK **37.2**

- **App Memory Budgets**：在 manifest 宣告記憶體目標
  - 超過**不會被殺**，系統優先回收你的 cold page
- 新增 `REASON_MEMORY_LIMITER`，查得到**是不是被系統殺的**
- 原生**毛玻璃** API、PiP 改版
- Google Play **記憶體用量要求**：**2027/2/15** 前要符合

- 來源：[Android Developers Blog](https://developer.android.com/blog/posts/android-17-qpr-2-is-live-in-aosp)｜[Play Console](https://support.google.com/googleplay/android-developer/announcements/13412212?hl=en)

---

<!-- _class: divider -->

# 有趣的東西

## Flutter 還能跑在哪裡？

---

# Apple Watch 玩 3D 賽車

![bg right:35% contain](./images/speedrist.webp)

- **Speedrist**：即時 3D 街機賽車
- 用**數位錶冠**轉方向盤
- `flutter_scene` 繪製
- 跑在社群專案 **flutterwatch** 上
- 已上架 App Store

- 來源：[flutterwatch.dev](https://flutterwatch.dev/)

---

# Flutter 跑上 Quest 3

![bg right:40% contain](./images/visual-space.webp)

- 開發者改 engine，讓 `flutter_scene` 直接畫進 **OpenXR**
- 約 **53 → 70 FPS**（作者註明非嚴謹 benchmark）
- 起因：不想同時維護**兩套 renderer**
- 12/22 已提案把 API 送進 upstream
- 右圖：作者的 3D 編輯器 Visual Space

- 來源：[#192059](https://github.com/flutter/flutter/issues/192059)｜[#199224](https://github.com/flutter/flutter/issues/199224)

---

# 用 Flutter + Flame 蓋捷運

![bg right:40% contain](./images/metro-braid.webp)

- **Metro Braid**：地鐵經營遊戲，一人開發
- **25 個城市**，真實海岸線與站名
- **有台北！**
- iPhone / iPad 免費、無廣告

- 來源：[Metro Braid](https://metrobraid.web.app/)｜[Show HN](https://news.ycombinator.com/item?id=50949171)

---

# LanternTown

![bg right:45% contain](./images/lantern-town.webp)

> 12/16，`flutter_scene` 作者 bdero 移植

- 原版是 **three.js**，模型與材質都由程式碼產生
- 用 WASD 在小鎮裡散步，支援 **macOS 與 web**
- 只用 `flutter_scene` 的**公開 API**
- 需要 Flutter **3.50** 以上

- 來源：[lantern_town](https://github.com/bdero/lantern_town)｜[原版線上玩](https://zalo.github.io/LanternTown/)

---

# After Dark

![bg right:45% contain](./images/after-dark.webp)

- 約 **4 分鐘**的即時運鏡，全程 `flutter_scene`
- 中階 Android 手機就能跑，**瀏覽器也能看**
- AI 生初版 2 天、補細節 1 天
- 最後由 `flutter_scene` 作者調校**鏡頭與效能**
- 心得：**看不到的東西就不要更新**

- 來源：[Primio blog](https://primio.dev/blog/how-we-built-after-dark-cinematic-3d-flutter/)

---

# FlutterKaigi 3D 遊戲

![bg right:45% contain](./images/flutterkaigi-game.webp)

> 日本開發者 **K9i** 為 Yumemi 攤位製作

- 「ゆめみ採用試験」：站在赤坂高空的鋼骨上
- **傾斜手機**移動，接住掉下來的東西
- **80 分以上錄取**
- 畫面 `flutter_scene`、邏輯 Dart、UI Flutter

- 來源：[GitHub](https://github.com/K9i-0/flutterkaigi2026)｜[預告片](https://www.youtube.com/watch?v=sv6l7ZY-i70)

---

# multi_device_preview

![bg right:45% contain](./images/multi-device-preview.webp)

> 同樣是 K9i 的作品

- 一個 macOS 視窗，**同時跑多種裝置尺寸**
- 點一台，**其他台同步操作**
- 內建 **iPhone Duo** 開合兩種狀態
- 可輸出 **App Store 截圖**尺寸

```bash
flutter pub add dev:multi_device_preview
```

- 來源：[pub.dev](https://pub.dev/packages/multi_device_preview)

---

# Sozoro

![bg right:45% contain](./images/sozoro.webp)

> K9i 用 Flutter 做的，原名 **CC Pocket**

- 手機遙控電腦上的 **Codex、Claude、Antigravity**
- 一鍵核准指令、看 **git diff**
- 每個 worker 各自一個 **git worktree**
- 自架、免費、MIT，**1.1k stars**

- 來源：[GitHub](https://github.com/K9i-0/sozoro)

---

# OpenRemote

![bg right:45% contain](./images/open-remote.webp)

- 遠端桌面，桌面、手機、web **全平台**
- 區網直連**免帳號**，也可以自架
- 12/1 建立 repo，不到一個月 **1.4k stars**
- Flutter + Go，GPL-3.0

- 來源：[GitHub](https://github.com/pepedd864/open-remote)

---

# mobile-thennow

![bg right:40% contain](./images/mobile-thennow.webp)

- 自動找出 PR **動到哪些畫面**
- 錄下**改前、改後影片**，貼成一則留言
- 支援 Flutter、Android、iOS、React Native
- 本機或 **GitHub Actions** 都能跑

- 來源：[GitHub](https://github.com/msr2604/mobile-thennow)

---

# 更多有趣專案

- **PocketBook 舊電子書閱讀器**原生跑 Flutter [Reddit](https://www.reddit.com/r/FlutterDev/comments/1ys2ylb/just_flutter_running_natively_on_an_old/)
- **flutter-tvos**：Apple TV，已跟上 **3.50.4** [官網](https://fluttertv.dev/)
- **markdown_kit**：為 AI 聊天串流設計的 Markdown [線上 demo](https://k9i-0.github.io/markdown_kit/)
- **lantern_spirit**：住在 app header 裡的 3D 小精靈 [線上玩](https://bdero.me/lantern_spirit/)
- **dartdoom**：DOOM 移植到 Dart，用 Flutter GPU 繪製 [GitHub](https://github.com/bdero/dartdoom)

---

# 下一版預告：3.52 beta

> 12/19 `3.52.0-0.2.pre`，Dart **3.15** beta

- **`dart:html`、`package:js` 預設不能編譯**
  - 改用 `package:web`；暫時解 `--deprecated-js-interop`
- **`dart pub global` deprecated** → `dart install`
- `File.copy` 在 APFS 改用 **clone**，幾乎零成本
- TLS 1.3 支援**後量子**簽章 ML-DSA

- 來源：[Dart CHANGELOG](https://github.com/dart-lang/sdk/blob/main/CHANGELOG.md)

---

# 這個月該做的事

1. 升到 **3.50.4**
2. Xcode 27.3 實機 debug 卡住，先關 **LLDB debugging**
3. Web 專案搜一次 **`dart:html`**，準備遷移
4. Android 量一次**記憶體用量**，2/15 前處理完
5. CocoaPods 已於 12/2 唯讀，還沒搬的**盡快換 SPM**

---

# Q & A

## 新年快樂，2027 見！

![bg width:75% right](./images/slido.png)
