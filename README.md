# 💻 CodeSnippets

> Snippet Manager — AI-generated full-stack web application

Organize code snippets with syntax highlighting, language tags, search, and one-click copy for developer productivity.

**Built by [MiMo](https://100t.xiaomimimo.com/)** 🤖

---

## 📸 Screenshots

### Dashboard View
![CodeSnippets Dashboard](screenshots/project_CodeSnippets_dashboard.png)

### Full Page
![CodeSnippets Full Page](screenshots/project_CodeSnippets_full.png)

---

## ✨ Features

- Syntax highlighting
- Language tag filters
- One-click copy
- Snippet search
- Collection folders
- Share via link

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────┐
│                  CodeSnippets Frontend                  │
├─────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │ index.html│  │ style.css │  │  script.js   │  │
│  │  (Layout) │  │ (Styling) │  │ (Logic+Data) │  │
│  └──────────┘  └──────────┘  └──────────────┘  │
│        │              │              │           │
│        └──────────────┼──────────────┘           │
│                       │                          │
│              ┌────────▼────────┐                 │
│              │   DOM Rendering  │                 │
│              │   Event Handlers │                 │
│              │   Chart Canvas   │                 │
│              └─────────────────┘                 │
└─────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/Kania-agent/CodeSnippets.git
cd CodeSnippets

# Install & Run
npm install
npm start
```

---

## 🛠️ Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Flexbox + Grid layout, responsive design
- **JavaScript** (ES6+) — DOM manipulation, Canvas API
- **Canvas API** — Data visualization charts

---

## 📄 License

MIT © Kania-agent

---

*This project was built as part of the [MiMo](https://100t.xiaomimimo.com/) developer grant program.*
