# Matter Insight Engine

AI-powered legal matter analysis tool. Extracts facts from pleadings, builds an evidence-linked fact matrix, surfaces missing facts, and enables multi-turn strategy conversations — all in your browser.

**Powered by [Groq](https://groq.com) (free tier) · Llama 3.3 70b**

---

## Features

- **PDF & file upload** — drag and drop PDFs, TXT, DOCX, or MD files for pleadings, defence, and document collections
- **AI fact extraction** — automatically extracts 8–16 key facts, classifies them as Disputed / Agreed / Unclear, and links evidence
- **Executive briefing** — 3–4 sentence summary of the matter and key battlegrounds
- **Missing facts detection** — surfaces gaps and omissions in the pleadings
- **Defensibility layer** — per-party risk and strength assessment
- **Strategy chat** — multi-turn AI conversation with full matter context; ask about any fact, legal argument, or case strategy
- **CSV export** — download the full fact matrix at any time

---

## Deployment on Render (static site)

1. Push this repository to GitHub
2. Go to [render.com](https://render.com) and create a new **Static Site**
3. Connect your GitHub repository
4. Set:
   - **Build command:** *(leave blank)*
   - **Publish directory:** `.` (or the repo root)
5. Click **Deploy** — that's it

No server, no build step, no environment variables needed. The app runs entirely in the browser.

---

## Usage

1. Visit your deployed URL
2. Get a free Groq API key at [console.groq.com/keys](https://console.groq.com/keys) (no credit card required)
3. Paste the key into the **Groq API key** field in the sidebar
4. Upload or paste your pleadings and defence documents
5. Click **Analyse matter**
6. Use the tabs to explore the briefing, fact matrix, missing facts, and defensibility assessment
7. Switch to **Strategy chat** to ask the AI follow-up questions

---

## Privacy

- Your API key is never stored — it lives only in the browser session
- Documents are processed entirely client-side (PDF extraction happens in the browser via PDF.js)
- Only the extracted text is sent to Groq's API for analysis
- No data is stored on any server

---

## Tech stack

| Component | Technology |
|-----------|------------|
| Frontend  | Vanilla HTML/CSS/JS (single file, no framework) |
| PDF extraction | [PDF.js](https://mozilla.github.io/pdf.js/) (CDN) |
| AI model | Llama 3.3 70b via [Groq API](https://groq.com) |
| Hosting | Render static site |

---

## Legal disclaimer

This tool produces machine-assisted drafts only. Verify all outputs against the original pleadings and source evidence before relying on them. This is not legal advice.
