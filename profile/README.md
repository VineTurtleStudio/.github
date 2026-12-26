<div align="center">

<img src="https://github.com/VineTurtleStudio.png" width="110" alt="VineTurtleStudio" />

# 藤栖龟舍 · VineTurtleStudio

**多人协作的小型工作室 · 本地优先的桌面工具、文档处理与静态站点**

<a href="#-简体中文">简体中文</a> ·
<a href="#-繁體中文">繁體中文</a> ·
<a href="#-english">English</a> ·
<a href="#-日本語">日本語</a>

</div>

---

## 🇨🇳 简体中文

**藤栖龟舍** 是一个**多人协作的小型工作室**，做「本地优先」的桌面工具、静态站点和自动化脚本。

日常主力是 **Tauri 2 + Rust + React**：窗口要小、启动要快、数据不出本机。目前大部分仓库由 [@VineTurtle](https://github.com/VineTurtle) 代为管理，其他成员在这里建分支、提 PR、共同维护；组织空间也用来放需要独立仓库的项目（公开发布版、协作仓库、静态站点）。

### 项目

| 项目 | 一句话 | 技术栈 |
|---|---|---|
| **[VineHub](https://github.com/VineTurtleStudio/VineHub)** | 文件类工具的统一主面板：单窗口 + iframe 面板 + sidecar 插件 | Tauri 2 + React |
| **[VinePet](https://github.com/VineTurtleStudio/VinePet)** | 2D 桌面宠物：帧动画、像素级点击穿透、沙箱插件 | Tauri 2 + React |
| **[VineReader](https://github.com/VineTurtleStudio/VineReader)** | 本地优先的电子书阅读器（EPUB / PDF / TXT） | Tauri 2 + React |
| **[VineFlow](https://github.com/VineTurtleStudio/VineFlow)** | 项目管理：数据是 Markdown / YAML，局域网加密配对同步 | Tauri 2 + React |
| **[VineUninstaller](https://github.com/VineTurtleStudio/VineUninstaller)** | Linux 应用卸载与残留清理（apt / flatpak / snap / appimage / docker） | Tauri 2 + Rust |
| **[VinePlayer](https://github.com/VineTurtleStudio/VinePlayer)** | 基于 FFmpeg 的桌面媒体播放器 | Tauri 2 + Rust |
| **[VineNode](https://github.com/VineTurtleStudio/VineNode)** | 本机常驻服务统一托管：Minecraft 服务器启停、终端、备份与多隧道穿透 | Rust + Tauri 2 |
| **[VineDeck](https://github.com/VineTurtleStudio/VineDeck)** | 自托管的设备状态总览台：监控、历史曲线、服务探测与告警 | Go |
| **[VineSite](https://github.com/VineTurtleStudio/VineSite)** | Vine 系列产品介绍与下载入口（vine.grapeleafi.top） | Node.js + HTML / CSS / JS |
| **[PageDesk](https://github.com/VineTurtleStudio/PageDesk)** | 扫描件 / PDF / CBZ 逐页转图与自动扶正，为 OCR 准备页图 | Java |
| **[GrapeLeafi-QQbot](https://github.com/VineTurtleStudio/GrapeLeafi-QQbot)** | 本机自建 QQ 机器人框架（NapCatQQ + Node.js，内置防风控） | Node.js |
| **[VineChat](https://github.com/VineTurtleStudio/VineChat)** | 局域网即时通讯：Go 服务端 + Vue 3 网页端 + Wails 桌面端，数据全部留在本机（私有） | Go + Vue 3 + Wails |
| **[VineToolbox](https://github.com/VineTurtleStudio/VineToolbox)** | 离线桌面工具箱：图片、文本、编码、开发者、文件五类工具（私有） | Tauri 2 + React |
| **[VineFolio](https://github.com/VineTurtleStudio/VineFolio)** | 把扫描书页整理成 CBZ / PDF / EPUB 的 Windows 绿色工具（私有） | Python |
| **[VineScore+](https://github.com/VineTurtleStudio/VineScorePlus)** | 手写五线谱识别 → 校对 → 导出 MusicXML 的鸿蒙原生应用，已以「藤谱 VineScore」上架华为应用市场（私有） | HarmonyOS |
| **[VineSinitic](https://github.com/VineTurtleStudio/VineSinitic)** | 2D 等距视角的中国古代城建模拟原型「治世」 | Godot 4 + GDScript |
| **[FileBridge](https://github.com/VineTurtleStudio/FileBridge)** | 局域网网页文件中转：拖拽 / 整文件夹上传、分片传输与打包下载（私有） | Node.js |
| **[VinePlan](https://github.com/VineTurtleStudio/VinePlan)** | 计划 / 待办类 Android 应用（脚手架，筹备中） | Android / Gradle |
| **[藤栖龟舍官网](https://github.com/VineTurtle/VineTurtle.github.io)** | 工作室官网 grapeleafi.top（纯静态，无构建步骤） | HTML / CSS / JS |

> 成员的早期个人项目与实验性代码仍在各自的个人账号下，例如 [@VineTurtle](https://github.com/VineTurtle)。

### 一起做

- 想改哪个项目就在哪个仓库开 issue，说明场景和期望
- 提交代码请走 **分支 + Pull Request**，不要直接推 `main`
- 每个仓库的 README 都写了依赖、启动命令和目录结构，先照着跑起来

## 🇹🇼 繁體中文

**藤棲龜舍** 是一個**多人協作的小型工作室**，製作「本地優先」的桌面工具、靜態網站與自動化腳本。

日常主力是 **Tauri 2 + Rust + React**：視窗要小、啟動要快、資料不出本機。目前大部分倉庫由 [@VineTurtle](https://github.com/VineTurtle) 代為管理，其他成員在此建立分支、提出 PR、共同維護；組織空間也用來放需要獨立倉庫的專案（公開發行版、協作倉庫、靜態網站）。

### 專案

| 專案 | 一句話 | 技術棧 |
|---|---|---|
| **[VineHub](https://github.com/VineTurtleStudio/VineHub)** | 檔案類工具的統一面板：單視窗 + iframe 面板 + sidecar 外掛 | Tauri 2 + React |
| **[VinePet](https://github.com/VineTurtleStudio/VinePet)** | 2D 桌面寵物：幀動畫、像素級點擊穿透、沙箱外掛 | Tauri 2 + React |
| **[VineReader](https://github.com/VineTurtleStudio/VineReader)** | 本地優先的電子書閱讀器（EPUB / PDF / TXT） | Tauri 2 + React |
| **[VineFlow](https://github.com/VineTurtleStudio/VineFlow)** | 專案管理：資料是 Markdown / YAML，區域網路加密配對同步 | Tauri 2 + React |
| **[VineUninstaller](https://github.com/VineTurtleStudio/VineUninstaller)** | Linux 軟體卸載與殘留清理（apt / flatpak / snap / appimage / docker） | Tauri 2 + Rust |
| **[VinePlayer](https://github.com/VineTurtleStudio/VinePlayer)** | 基於 FFmpeg 的桌面媒體播放器 | Tauri 2 + Rust |
| **[VineNode](https://github.com/VineTurtleStudio/VineNode)** | 本機常駐服務統一託管：Minecraft 伺服器啟停、終端、備份與多隧道穿透 | Rust + Tauri 2 |
| **[VineDeck](https://github.com/VineTurtleStudio/VineDeck)** | 自託管的裝置狀態總覽台：監控、歷史曲線、服務探測與告警 | Go |
| **[VineSite](https://github.com/VineTurtleStudio/VineSite)** | Vine 系列產品介紹與下載入口（vine.grapeleafi.top） | Node.js + HTML / CSS / JS |
| **[PageDesk](https://github.com/VineTurtleStudio/PageDesk)** | 掃描件 / PDF / CBZ 逐頁轉圖與自動扶正，為 OCR 準備頁圖 | Java |
| **[GrapeLeafi-QQbot](https://github.com/VineTurtleStudio/GrapeLeafi-QQbot)** | 本機自建 QQ 機器人框架（NapCatQQ + Node.js，內建防風控） | Node.js |
| **[VineChat](https://github.com/VineTurtleStudio/VineChat)** | 區域網路即時通訊：Go 伺服器 + Vue 3 網頁端 + Wails 桌面端，資料全部留在本機（私有） | Go + Vue 3 + Wails |
| **[VineToolbox](https://github.com/VineTurtleStudio/VineToolbox)** | 離線桌面工具箱：圖片、文字、編碼、開發者、檔案五類工具（私有） | Tauri 2 + React |
| **[VineFolio](https://github.com/VineTurtleStudio/VineFolio)** | 把掃描書頁整理成 CBZ / PDF / EPUB 的 Windows 綠色工具（私有） | Python |
| **[VineScore+](https://github.com/VineTurtleStudio/VineScorePlus)** | 手寫五線譜辨識 → 校對 → 匯出 MusicXML 的鴻蒙原生應用，已以「藤譜 VineScore」上架華為應用市場（私有） | HarmonyOS |
| **[VineSinitic](https://github.com/VineTurtleStudio/VineSinitic)** | 2D 等距視角的中國古代城建模擬原型「治世」 | Godot 4 + GDScript |
| **[FileBridge](https://github.com/VineTurtleStudio/FileBridge)** | 區域網路網頁檔案中轉：拖曳 / 整資料夾上傳、分片上傳與打包下載（私有） | Node.js |
| **[VinePlan](https://github.com/VineTurtleStudio/VinePlan)** | 計畫 / 待辦類 Android 應用（腳手架，籌備中） | Android / Gradle |
| **[藤棲龜舍官網](https://github.com/VineTurtle/VineTurtle.github.io)** | 工作室官網 grapeleafi.top（純靜態，無建置步驟） | HTML / CSS / JS |

> 成員的早期個人專案與實驗性程式碼仍在各自的個人帳號下，例如 [@VineTurtle](https://github.com/VineTurtle)。

### 一起做

- 想改哪個專案就在該倉庫開 issue，說明情境與期望
- 提交程式碼請走 **分支 + Pull Request**，不要直接推 `main`
- 每個倉庫的 README 都寫了相依、啟動指令與目錄結構，先照著跑起來

## 🇬🇧 English

**VineTurtleStudio** is a **small collaborative studio** building **local-first** desktop tools, static sites and automation scripts.

The daily stack is **Tauri 2 + Rust + React**: small windows, fast startup, and your data never leaves your machine. Most repositories are currently managed by [@VineTurtle](https://github.com/VineTurtle); the rest of the team works here through branches and pull requests. The organization also hosts projects that need their own space (public releases, shared repos, static sites).

### Projects

| Project | What it is | Stack |
|---|---|---|
| **[VineHub](https://github.com/VineTurtleStudio/VineHub)** | host panel for the file tools: single window, iframe panels, sidecar plugins | Tauri 2 + React |
| **[VinePet](https://github.com/VineTurtleStudio/VinePet)** | 2D desktop pet: frame animation, pixel-level click-through, sandboxed plugins | Tauri 2 + React |
| **[VineReader](https://github.com/VineTurtleStudio/VineReader)** | local-first ebook reader (EPUB / PDF / TXT) | Tauri 2 + React |
| **[VineFlow](https://github.com/VineTurtleStudio/VineFlow)** | project management on Markdown / YAML with encrypted LAN pairing and sync | Tauri 2 + React |
| **[VineUninstaller](https://github.com/VineTurtleStudio/VineUninstaller)** | Linux uninstaller and leftover cleanup (apt / flatpak / snap / appimage / docker) | Tauri 2 + Rust |
| **[VinePlayer](https://github.com/VineTurtleStudio/VinePlayer)** | FFmpeg-based desktop media player | Tauri 2 + Rust |
| **[VineNode](https://github.com/VineTurtleStudio/VineNode)** | host for local long-running services: Minecraft server lifecycle, terminal, backups and tunnel orchestration | Rust + Tauri 2 |
| **[VineDeck](https://github.com/VineTurtleStudio/VineDeck)** | self-hosted device dashboard: metrics, history charts, service probes and alerts | Go |
| **[VineSite](https://github.com/VineTurtleStudio/VineSite)** | Vine product site and download entry (vine.grapeleafi.top) | Node.js + HTML / CSS / JS |
| **[PageDesk](https://github.com/VineTurtleStudio/PageDesk)** | page-by-page image conversion and deskew for scanned PDF / CBZ, preparing clean pages for OCR | Java |
| **[GrapeLeafi-QQbot](https://github.com/VineTurtleStudio/GrapeLeafi-QQbot)** | self-hosted QQ bot framework (NapCatQQ + Node.js, built-in anti-risk-control) | Node.js |
| **[VineChat](https://github.com/VineTurtleStudio/VineChat)** | LAN instant messaging: Go server + Vue 3 web client + Wails desktop app, all data stays local (private) | Go + Vue 3 + Wails |
| **[VineToolbox](https://github.com/VineTurtleStudio/VineToolbox)** | offline desktop toolbox: images, text, encoding, developer and file utilities (private) | Tauri 2 + React |
| **[VineFolio](https://github.com/VineTurtleStudio/VineFolio)** | Windows portable tool that turns scanned book pages into CBZ / PDF / EPUB (private) | Python |
| **[VineScore+](https://github.com/VineTurtleStudio/VineScorePlus)** | HarmonyOS app that recognizes handwritten sheet music, lets you proofread and exports MusicXML; published on Huawei AppGallery as “藤谱 VineScore” (private) | HarmonyOS |
| **[VineSinitic](https://github.com/VineTurtleStudio/VineSinitic)** | 2D isometric ancient-Chinese city-building simulation prototype | Godot 4 + GDScript |
| **[FileBridge](https://github.com/VineTurtleStudio/FileBridge)** | LAN web file drop: drag-and-drop / whole-folder upload, chunked transfer and zipped downloads (private) | Node.js |
| **[VinePlan](https://github.com/VineTurtleStudio/VinePlan)** | planning / to-do Android app (scaffold, in preparation) | Android / Gradle |
| **[VineTurtleStudio website](https://github.com/VineTurtle/VineTurtle.github.io)** | studio website at grapeleafi.top (plain static, no build step) | HTML / CSS / JS |

> Early personal projects and experiments stay on each member's own account, for example [@VineTurtle](https://github.com/VineTurtle).

### Working together

- Open an issue in the relevant repo and describe the use case and what you expect
- Send changes as **branch + pull request**; please don't push to `main` directly
- Every repo's README covers dependencies, start commands and layout — get it running first

## 🇯🇵 日本語

**藤棲亀舎（VineTurtleStudio）** は **少人数の協働スタジオ** です。**ローカルファースト** なデスクトップツール、静的サイト、自動化スクリプトを作っています。

主力は **Tauri 2 + Rust + React**：小さいウィンドウ、速い起動、データはマシンの外に出ません。現在ほとんどのリポジトリは [@VineTurtle](https://github.com/VineTurtle) が管理しており、他のメンバーはブランチと Pull Request で参加しています。独立したリポジトリが必要なプロジェクト（公開版・共同リポジトリ・静的サイト）もこの Organization に置いています。

### プロジェクト

| プロジェクト | 内容 | スタック |
|---|---|---|
| **[VineHub](https://github.com/VineTurtleStudio/VineHub)** | ファイル系ツールの統合パネル（単一ウィンドウ + iframe + sidecar プラグイン） | Tauri 2 + React |
| **[VinePet](https://github.com/VineTurtleStudio/VinePet)** | 2D デスクトップペット：フレームアニメ、ピクセル単位のクリック透過、サンドボックス | Tauri 2 + React |
| **[VineReader](https://github.com/VineTurtleStudio/VineReader)** | ローカルファーストの電子書籍リーダー（EPUB / PDF / TXT） | Tauri 2 + React |
| **[VineFlow](https://github.com/VineTurtleStudio/VineFlow)** | Markdown / YAML ベースのプロジェクト管理、LAN 暗号化ペアリング同期 | Tauri 2 + React |
| **[VineUninstaller](https://github.com/VineTurtleStudio/VineUninstaller)** | Linux のアンインストーラと残骸削除（apt / flatpak / snap / appimage / docker） | Tauri 2 + Rust |
| **[VinePlayer](https://github.com/VineTurtleStudio/VinePlayer)** | FFmpeg ベースのデスクトップメディアプレイヤー | Tauri 2 + Rust |
| **[VineNode](https://github.com/VineTurtleStudio/VineNode)** | 常駐サービスの統合ホスト：Minecraft サーバーの起動・停止、ターミナル、バックアップ、トンネル | Rust + Tauri 2 |
| **[VineDeck](https://github.com/VineTurtleStudio/VineDeck)** | セルフホストのデバイス監視ダッシュボード：メトリクス、履歴、死活監視、アラート | Go |
| **[VineSite](https://github.com/VineTurtleStudio/VineSite)** | Vine シリーズの紹介とダウンロードページ（vine.grapeleafi.top） | Node.js + HTML / CSS / JS |
| **[PageDesk](https://github.com/VineTurtleStudio/PageDesk)** | スキャン PDF / CBZ のページ画像変換と傾き補正、OCR 向けの前処理 | Java |
| **[GrapeLeafi-QQbot](https://github.com/VineTurtleStudio/GrapeLeafi-QQbot)** | セルフホスト QQ ボットフレームワーク（NapCatQQ + Node.js、リスク対策内蔵） | Node.js |
| **[VineChat](https://github.com/VineTurtleStudio/VineChat)** | LAN 内インスタントメッセージ：Go サーバー + Vue 3 Web + Wails デスクトップ、データはすべてローカル（非公開） | Go + Vue 3 + Wails |
| **[VineToolbox](https://github.com/VineTurtleStudio/VineToolbox)** | オフラインデスクトップツールボックス：画像・テキスト・エンコード・開発者・ファイルの 5 種類（非公開） | Tauri 2 + React |
| **[VineFolio](https://github.com/VineTurtleStudio/VineFolio)** | スキャンした書頁を CBZ / PDF / EPUB にまとめる Windows ポータブルツール（非公開） | Python |
| **[VineScore+](https://github.com/VineTurtleStudio/VineScorePlus)** | 手書き五線譜の認識 → 校正 → MusicXML 書き出しを行う HarmonyOS アプリ。Huawei AppGallery で「藤谱 VineScore」として公開中（非公開） | HarmonyOS |
| **[VineSinitic](https://github.com/VineTurtleStudio/VineSinitic)** | 2D アイソメトリック視点の中国古代都市建設シミュレーション試作 | Godot 4 + GDScript |
| **[FileBridge](https://github.com/VineTurtleStudio/FileBridge)** | LAN 内 Web ファイル中継：ドラッグ＆ドロップ / フォルダ一括アップロード、分割転送、ZIP ダウンロード（非公開） | Node.js |
| **[VinePlan](https://github.com/VineTurtleStudio/VinePlan)** | 計画 / ToDo 系 Android アプリ（スキャフォールド、準備中） | Android / Gradle |
| **[藤棲亀舎公式サイト](https://github.com/VineTurtle/VineTurtle.github.io)** | スタジオ公式サイト grapeleafi.top（静的のみ、ビルド不要） | HTML / CSS / JS |

> メンバーの初期の個人プロジェクトや実験的なコードは、各自のアカウントにあります（例：[@VineTurtle](https://github.com/VineTurtle)）。

### 参加するには

- 変更したいリポジトリで issue を立て、利用シーンと期待を書いてください
- 変更は **ブランチ + Pull Request** で送ってください。`main` への直接 push は避けてください
- 各リポジトリの README に依存関係・起動コマンド・構成をまとめています

---

### 🛠 Tech Stack

<p>
<img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
<img src="https://img.shields.io/badge/Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=white" alt="Tauri" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
<img src="https://img.shields.io/badge/Godot-478CBF?style=flat-square&logo=godotengine&logoColor=white" alt="Godot" />
</p>

### 📊 Stats

<p>
<img height="165" src="https://github-readme-stats.vercel.app/api?username=VineTurtleStudio&show_icons=true&hide_border=true&theme=tokyonight&locale=cn" alt="Organization stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=VineTurtleStudio&layout=compact&hide_border=true&theme=tokyonight&locale=cn&langs_count=8" alt="Top languages" />
</p>

---

<div align="center">
<sub>藤栖龟舍 · 把重复的操作做成工具</sub>
</div>
