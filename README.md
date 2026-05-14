# 📚 EsP Lesson Generator

**AI-powered lesson planning tool for Edukasyon sa Pagpapakatao (EsP), Grades 8–10**
Built for **Naga City Science High School** | DepEd Region V — SDO Camarines Sur

---

## ✨ Features

- **Curriculum navigator** — Grade 8–10 dropdown aligned with the MATATAG curriculum (3-term structure)
- **Three output types** — Detailed Lesson Plan (DLP), Lesson Exemplar (teaching script), and Assessment/Quiz
- **4-stage MATATAG framework** — Engage → Explore → Experience → Empathize
- **Bilingual output** — Filipino-English code-switching, typical of EsP instruction
- **Editable preview** — Edit all generated fields before downloading
- **Word export** — Download as `.doc` (opens in Microsoft Word / LibreOffice)
- **Dual AI provider support** — Use either Anthropic Claude or Google Gemini (free tier available)

---

## 🚀 How to Use

### Option 1 — Live (GitHub Pages)
Visit the hosted version directly in your browser:
> `https://<your-username>.github.io/<repo-name>/`

No installation required. Just bring your own API key.

### Option 2 — Local
1. Download `index.html`
2. Open it in any modern browser (Chrome or Edge recommended)
3. Paste your API key in the **AI Provider & API Key** section
4. Select grade, term, and week — topic and objectives auto-fill
5. Click **Generate**, edit the output, then download as Word

---

## 🔑 API Keys

This app calls AI APIs directly from your browser. You need one of the following:

| Provider | Model | Cost | Get Key |
|---|---|---|---|
| **Anthropic Claude** | claude-sonnet-4 | Pay-per-use | [platform.anthropic.com/api-keys](https://platform.anthropic.com/api-keys) |
| **Google Gemini** | gemini-2.0-flash | Free tier available | [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey) |

> **Privacy note:** Your API key is stored in session storage only (cleared when you close the tab). It is never sent anywhere except to the AI provider's official API endpoint.

---

## 🏫 School Information

| Field | Value |
|---|---|
| School | Naga City Science High School |
| Address | Leon SA Aureus St., Gimenez Park Subd., Balatas, Naga City |
| Division | Schools Division of Camarines Sur |
| Region | Region V — Bicol Region |
| Teacher | Seth G. Trinidad, Teacher III |
| Subject | Edukasyon sa Pagpapakatao (EsP) |

---

## 📋 Curriculum Coverage

| Grade | Term 1 | Term 2 | Term 3 |
|---|---|---|---|
| **Grade 8** | Ang Sarili | Ang Kapuwa | Lipunan at Kalikasan |
| **Grade 9** | Moralidad at Birtud | Relasyon at Responsibilidad | Bansa, Kultura at Kalikasan |
| **Grade 10** | Likas na Batas Moral | Paghubog ng Konsensiya | Dignidad, Katarungan, at Kapakanan ng Lahat |

> ⚠️ Curriculum data is based on the MATATAG framework and may not exactly match the official Budget of Work. Always verify against your official DepEd documents before use.

---

## 🛠 Technical Notes

- Pure HTML/CSS/JS — no frameworks, no build tools, no dependencies
- All AI calls go directly from the browser to the AI provider API
- Word export uses HTML-to-Word blob (`.doc` format, opens natively in Word)
- Works offline except for the AI generation step

---

## 📄 License

For educational use at Naga City Science High School. Built with the assistance of Claude (Anthropic).
