# EduFeed

[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-blue)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688)](https://fastapi.tiangolo.com)
[![MIT License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Made with AI Assistance](https://img.shields.io/badge/AI-Assisted-8A2BE2)](#ai-assistance-notice)

> A professional RSS content curation dashboard with social media import, rich editing, analytics, and workflow tracking.

---

## Problem

Content curators, educators, and researchers often juggle multiple sources — RSS feeds, LinkedIn posts, Facebook updates, Instagram content — with no unified tool to aggregate, read, edit, track, and analyze them. Most RSS readers are read-only and offer no editing, status tracking, or analytics.

## Solution

EduFeed is a **local-first, all-in-one curation dashboard** that lets you:

- Aggregate content from **RSS feeds** and **LinkedIn / Facebook / Instagram** in one place
- **Read, edit, and enrich** articles with a built-in rich text editor (Quill.js)
- **Track progress** with statuses: Read, Done, Posted, WhatsApp Shared
- **Visualize your workflow** with real-time analytics (completion rates, weekly activity, social import counts)
- **Export content** as HTML for cross-publishing to blogs and newsletters

---

## Features

- **RSS Feed Manager** — Add, sync, and delete RSS feeds; automatic article ingestion
- **Social Media Importer** — Import posts from LinkedIn, Facebook, and Instagram via URL
- **Rich Article Editor** — Quill.js WYSIWYG editor with markdown paste support, tables, and RTL
- **Status Workflow** — Mark articles as Read, Done, Posted (Blogger), or WhatsApp Shared
- **Analytics Dashboard** — Chart.js-powered stats: completion rates, weekly activity, import sources
- **Dark Mode** — Full dark theme support
- **Content Planner** — Generate categorized markdown content plans from pending articles
- **Search & Filter** — Full-text search across titles and descriptions; filter by status or source

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.9+ / [FastAPI](https://fastapi.tiangolo.com) / Uvicorn |
| Frontend | Vanilla JavaScript / [TailwindCSS](https://tailwindcss.com) |
| Editor | [Quill.js](https://quilljs.com) v2 |
| Charts | [Chart.js](https://www.chartjs.org) |
| Database | SQLite |
| Parser | [feedparser](https://pythonhosted.org/feedparser/) |

---

## Installation & Setup

### Prerequisites

- Python 3.9 or higher
- A modern web browser (Chrome, Edge, Firefox)

### Step-by-step

```bash
# 1. Clone the repository
git clone https://github.com/saifayyoub/FeedEdu-1.0.git
cd edufeed

# 2. Set up Python virtual environment
cd backend
python -m venv venv

# 3. Activate the virtual environment
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# 4. Install dependencies
pip install -r requirements.txt

# 5. Initialize the database
python database.py

# 6. Start the server
python main.py

# 7. Open the frontend
# Open frontend/index.html in your browser (or double-click run.bat)
```

### Quick Start (Windows)

Simply double-click `run.bat` — it activates the venv, starts the backend, and opens the frontend.

---

## Usage

### Adding an RSS Feed

1. Open the **Add / Import Tools** accordion in the sidebar
2. Paste an RSS feed URL and click **+**
3. Click **Update Feed** to sync articles

### Importing a Social Post

1. Open the **Add / Import Tools** accordion
2. Select the platform tab (LinkedIn / Facebook / Instagram)
3. Paste the post URL and click **Import Post**

### Reading & Editing

- Click any article in the middle pane to open it
- Use the toolbar to mark as Read, Done, Posted, or WhatsApp Shared
- Click **Edit Mode** to modify the title and content with the rich text editor
- Paste markdown text directly — it auto-converts to formatted HTML

### Dashboard

Click **Dashboard** in the sidebar (opens in a new tab) to view:
- Total feeds and articles
- Completion rate
- Weekly activity chart
- Social import breakdown

---

## Dependencies

### Python (backend/requirements.txt)

```
fastapi
uvicorn
feedparser
httpx
pydantic
requests
```

Install with:

```bash
pip install -r requirements.txt
```

### Frontend (CDN, no install needed)

- TailwindCSS
- Quill.js v2
- Chart.js
- marked.js
- Font Awesome 6

---

## AI Assistance Notice

This project was built with the assistance of AI tools for code generation and problem-solving. The design, architecture, testing, and overall ownership are my own. I used AI as a collaborative accelerator — much like using a senior pair programmer — to produce well-structured, maintainable code. Every component has been reviewed, tested, and customized to meet the project's requirements.

---

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

To report a bug or request a feature, [open an issue](https://github.com/saifayyoub/FeedEdu-1.0/issues).

---

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.
