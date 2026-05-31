# 🎓 國小國語教學駕駛艙

互動式教學平台 — 由 NotebookLM + Claude Code 自動生成

## 🌐 線上預覽

- **首頁**：https://shitsuke0725-web.github.io/teaching-cockpit/
- **第08課 海洋的殺手**：https://shitsuke0725-web.github.io/teaching-cockpit/lesson-08-ocean-killer/

## 📂 倉庫結構

```
teaching-cockpit/
├── index.html                     # 首頁（課程總覽）
├── lesson-08-ocean-killer/        # 第08課教學駕駛艙
│   ├── index.html                  # 駕駛艙主頁
│   ├── quiz.html                   # 隨堂測驗
│   └── assets/                     # 教學資源
│       ├── slides/                 # 簡報 PDF
│       ├── audio/                  # 課程音訊
│       ├── infographics/           # 資訊圖表
│       ├── mindmaps/               # 心智圖 JSON
│       ├── quizzes/                # 測驗資料
│       └── sheets/                 # 試算表 CSV
├── skills/                         # OpenCode Skills
│   ├── teaching-cockpit-builder/   # 駕駛艙生成 skill
│   ├── teaching-cockpit-publisher/ # 駕駛艙發佈 skill
│   ├── lesson-prep-materials/       # 備課素材整理 skill
│   └── session-wrap-up/            # 收工技能
├── .github/workflows/deploy.yml    # 自動部署
└── README.md                       # 本文件
```

## 🚀 功能特色

- 🌊 **海洋主題視覺** — 每課程可自訂主題色系
- 📑 **簡報嵌入** — PDF 簡報直接於頁面內展示
- 🎧 **音訊播放** — 內建播放器，支援速度調整
- 📊 **資訊圖表** — 燈箱放大檢視
- ✏️ **隨堂測驗** — JSON 驅動互動答題
- 🧠 **心智圖** — 結構化知識探索
- 👨‍🏫 **教師 / 學生模式** — 差異化內容顯示

## 🛠️ OpenCode Skills

本倉庫包含四個可分享的 OpenCode Skills：

| Skill | 用途 |
|-------|------|
| `teaching-cockpit-builder` | 從 NotebookLM 備課包製作 HTML 教學駕駛艙 |
| `teaching-cockpit-publisher` | 將駕駛艙部署到 GitHub Pages |
| `lesson-prep-materials` | 整理備課素材、生成產出物心智圖 |
| `session-wrap-up` | 工作階段結束時自動收尾備份 |

## 📝 新增課程流程

1. 使用 NotebookLM 生成備課素材
2. 使用 `lesson-prep-materials` 技能整理素材
3. 使用 `teaching-cockpit-builder` 技能製作駕駛艙
4. 建立新目錄 `lesson-XX-topic/`，放入 `index.html` 與資源
5. 於根目錄 `index.html` 新增課程卡片
6. `git push` 自動觸發 GitHub Pages 部署

## 📄 授權

MIT License
