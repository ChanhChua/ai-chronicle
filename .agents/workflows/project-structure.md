---
description: Project Structure
---

ai-chronicle/
├── main.go                # Entry point cho Wails app
├── wails.json             # File cấu hình Wails (name, binary name, v.v.)
├── build/                 # Chứa icon và các file binary sau khi đóng gói
│
├── app/                   # Go Backend (The Core)
│   ├── app.go             # Wails binding methods (API cho Frontend gọi)
│   ├── watcher/           # Module theo dõi thay đổi file/Git hooks
│   ├── parser/            # Module Git Commit Parser (đọc git log/metadata)
│   ├── analyzer/          # Module File Diff Analyzer (Go-Git logic)
│   └── database/          # SQLite management (Gorm hoặc Glebarez)
│       ├── models.go      # Định nghĩa struct cho SQLite (Sessions, Logs)
│       └── sqlite.go      # Logic khởi tạo và query DB
│
├── frontend/              # Frontend (The Dashboard)
│   ├── src/
│   │   ├── api/           # Các hàm gọi Go methods qua Wails bindings
│   │   ├── components/    # Reusable UI (Card, Sidebar, Timeline)
│   │   ├── views/         # Các màn hình chính (Tree View, Stats, Reports)
│   │   ├── hooks/         # Custom React hooks
│   │   └── App.tsx        # Cửa ngõ chính của React
│   ├── tailwind.config.js # Cấu hình CSS
│   └── vite.config.ts     # Cấu hình build frontend
│
├── cli/                   # Module CLI (Nếu muốn chạy mode không UI)
│   └── cmd/               # Các command: init, scan, sync
│
├── scripts/               # Các file Git Hooks (để user cài vào .git/hooks)
├── go.mod                 # Quản lý dependencies của Go
└── README.md