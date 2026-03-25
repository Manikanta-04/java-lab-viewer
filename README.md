<div align="center">

<img src="https://img.shields.io/badge/Java%20Lab%20Viewer-Advanced%20Java%20Record-f89820?style=for-the-badge&logo=java&logoColor=white" alt="Java Lab Viewer Banner"/>

# ☕ Java Lab Viewer

### *Digital Laboratory Record — Advanced Java Programming*

<br/>

[![Live Demo](https://img.shields.io/badge/🌐%20Live%20Demo-Visit%20Now-f89820?style=for-the-badge)](https://java-lab-viewer.vercel.app)

<br/>

[![React](https://img.shields.io/badge/React-Vite-61DAFB?style=flat-square&logo=react)](https://react.dev)
[![Vercel](https://img.shields.io/badge/Deployed-Vercel-000000?style=flat-square&logo=vercel)](https://vercel.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)
[![Status](https://img.shields.io/badge/Status-Live-brightgreen?style=flat-square)]()

</div>

---

## 🚀 Live Demo

| Service | URL |
|---|---|
| 🌐 **Java Lab Viewer** | [java-lab-viewer.vercel.app](https://java-lab-viewer.vercel.app) |

> 💡 Browse all 12 weeks of Advanced Java lab records — view and download each week's lab document directly from the browser.

---

## 🎥 Demo Video

> 📽️ *(Add a Loom / YouTube demo walkthrough here)*
>
> [![Watch Demo](https://img.shields.io/badge/▶%20Watch%20Demo-YouTube-red?style=for-the-badge&logo=youtube)](https://youtube.com)

---

## 🧠 Problem Statement

College lab records are traditionally maintained as physical notebooks or scattered Word/PDF files on local drives. This creates several problems:

- 📁 Lab files lost or inaccessible when needed during exams or viva
- 🖨️ Printing and submitting physical records is time-consuming
- 🔍 No way to quickly search or navigate between weekly experiments
- 📵 Lab records not accessible outside college — no remote viewing
- 🗂️ No organized, week-wise structure for 12 weeks of experiments

**Students need a clean, always-accessible digital home for their lab records.**

---

## 💡 Solution

**Java Lab Viewer** is a React + Vite web application that digitizes the entire 12-week Advanced Java laboratory record into a clean, navigable web interface. Each week's lab document is viewable inline and downloadable — accessible from any device, anytime.

> *"Your lab record. Always online. Always organized."*

---

## 🖼️ Screenshots

| Home — Student Profile | Week 1 Lab Record |
|---|---|
| ![Home](screenshots/home.png) | ![Week1](screenshots/week1.png) |

| Weekly Navigation Sidebar | Document Viewer |
|---|---|
| ![Sidebar](screenshots/sidebar.png) | ![Viewer](screenshots/viewer.png) |

> 📌 *(Replace with actual screenshots from your deployed app)*

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────┐
│                      CLIENT LAYER                         │
│              React 18 + Vite + React Router               │
│   Student Profile | Week Sidebar | PDF/Doc Viewer         │
│              Hosted on Vercel CDN                         │
└───────────────────────────┬──────────────────────────────┘
                            │  Static file serving
                            ▼
┌──────────────────────────────────────────────────────────┐
│                    STATIC ASSET LAYER                     │
│              public/ folder on Vercel CDN                 │
│   Week 1–12 lab documents (PDF / DOCX)                    │
│   Served directly — no backend required                   │
└──────────────────────────────────────────────────────────┘
```

> ⚡ Zero backend. Zero database. Pure static React app — fast, free, always-on.

---

## ⚙️ Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend** | React 18, Vite | UI components & routing |
| **Routing** | React Router | Week-by-week navigation |
| **Document Viewer** | Browser-native / iframe | Inline PDF/DOCX rendering |
| **Styling** | CSS3 | Clean lab record UI |
| **Build Tool** | Vite | Fast dev server + optimized build |
| **Linting** | ESLint | Code quality |
| **Deployment** | Vercel | Static hosting, CDN delivery |

---

## ✨ Features

### 📋 12-Week Lab Record Navigation
- Sidebar with **Week 1 through Week 12** entries
- Click any week to instantly load that week's lab document
- Clean, college-record-style document presentation

### 👤 Student Profile Display
- Name: **N. MANIKANTA**
- Roll Number: **238W1A12A7**
- Profile photo with online status indicator

### 📄 Inline Document Viewer
- Lab records rendered **inline in the browser** — no download required to read
- Shows page number (e.g. *Week 1 of 12*)
- Zoom in/out, rotate, print controls

### ⬇️ Download Support
- **Download button** on every week's document
- Students can save individual week records locally

### 📱 Responsive Design
- Works on desktop, tablet, and mobile browsers
- Sidebar collapses cleanly on smaller screens

---

## 📊 System Design

```
App Structure:

[java-lab-viewer.vercel.app]
         │
         ▼
[React App loads]
         │
         ├── Student profile rendered (name, roll, photo)
         ├── Sidebar renders Week 1–12 navigation links
         │
         ▼
[User clicks Week N]
         │
         ▼
[React Router navigates to /week/N]
         │
         ▼
[Document viewer iframe loads public/week-N.pdf (or .docx)]
         │
         ▼
[Document renders inline + Download button available]
```

**Document Organization:**

```
public/
├── week-1.pdf    (or .docx)   →  Advanced Java Week 1 Lab Record
├── week-2.pdf                 →  Advanced Java Week 2 Lab Record
├── ...
└── week-12.pdf                →  Advanced Java Week 12 Lab Record
```

---

## 🔄 Workflow

```
1. Student opens java-lab-viewer.vercel.app
2. Profile card loads (Name, Roll Number, Photo)
3. Sidebar shows all 12 weeks
4. Student clicks desired week
5. Lab document renders inline in the viewer panel
6. Student reads the experiment, code, and output
7. Student clicks Download to save locally if needed
```

---

## 📈 Performance & Metrics

| Metric | Value |
|---|---|
| Weeks covered | 12 |
| Lab subject | Advanced Java Programming |
| Roll Number | 238W1A12A7 |
| Frontend bundle size | < 500KB (Vite optimized) |
| Backend servers | 0 |
| Time to load | < 2s (Vercel CDN) |
| Deployment | Auto-deploy on every GitHub push |

---

## 🧪 Testing

```bash
# Open the live app
open https://java-lab-viewer.vercel.app

# Run locally
npm run dev
# Opens at http://localhost:5173

# Build for production
npm run build

# Preview production build locally
npm run preview

# Lint check
npm run lint

# Manual test checklist:
# ✅ Click each week (1–12) → document loads correctly
# ✅ Download button works on each week
# ✅ Profile card shows correct name + roll number
# ✅ Sidebar highlights active week
# ✅ Works on mobile screen sizes
```

---

## 📁 Project Structure

```
java-lab-viewer/
│
├── public/                         # Static lab documents
│   ├── week-1.pdf                  # Week 1 lab record
│   ├── week-2.pdf                  # Week 2 lab record
│   ├── ...
│   └── week-12.pdf                 # Week 12 lab record
│
├── src/                            # React source code
│   ├── components/
│   │   ├── Sidebar.jsx             # Week 1–12 navigation links
│   │   ├── ProfileCard.jsx         # Student name, roll, photo
│   │   ├── DocumentViewer.jsx      # Inline PDF/DOCX viewer
│   │   └── DownloadButton.jsx      # Per-week download trigger
│   ├── pages/
│   │   ├── Home.jsx                # Landing page with profile
│   │   └── WeekPage.jsx            # Individual week document view
│   ├── App.jsx                     # Root component + routing
│   └── main.jsx                    # Vite entry point
│
├── index.html                      # HTML entry point
├── vite.config.js                  # Vite configuration
├── eslint.config.js                # ESLint rules
├── package.json                    # Dependencies
├── .gitignore
└── README.md
```

---

## 🔐 Security

- **No user data collected** — fully static, no forms or logins
- **No backend** — zero server-side attack surface
- **Public documents only** — lab records are academic, not sensitive
- **Vercel HTTPS** — all traffic served over SSL by default

---

## ⚙️ Local Development Setup

### Prerequisites

- Node.js `v18+`
- npm or yarn

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Manikanta-04/java-lab-viewer.git
cd java-lab-viewer
```

### 2️⃣ Install Dependencies

```bash
npm install
```

### 3️⃣ Run Development Server

```bash
npm run dev
# Opens at http://localhost:5173
```

### 4️⃣ Build for Production

```bash
npm run build
```

### 5️⃣ Preview Production Build

```bash
npm run preview
```

---

## 🔑 Environment Variables

This is a fully static app — **no environment variables required.**

---

## 🚀 Deployment

### Deploy on Vercel *(Recommended)*

| Setting | Value |
|---|---|
| Framework | Vite |
| Root Directory | `./` |
| Build Command | `npm run build` |
| Output Directory | `dist` |

Push to GitHub → Vercel auto-deploys on every commit. ✅

---

## 📚 Lab Content Coverage

| Week | Topic |
|---|---|
| Week 1 | Install JDBC & Create Basic Connection to MySQL |
| Week 2 | JDBC CRUD Operations |
| Week 3 | Servlets — Hello World & Form Handling |
| Week 4 | JSP Basics & Directives |
| Week 5 | Session Management |
| Week 6 | MVC Architecture with Servlets + JSP |
| Week 7 | Hibernate — ORM Basics |
| Week 8 | Hibernate — Associations & Queries |
| Week 9 | Spring Core — IoC & DI |
| Week 10 | Spring MVC |
| Week 11 | Spring Boot — REST API |
| Week 12 | Spring Boot — Full Stack Mini Project |

> 📌 *(Update topics above to match your actual weekly experiments)*

---

## 🔮 Future Improvements

- [ ] 🔍 Search across all 12 weeks by keyword or experiment name
- [ ] 🌙 Dark / light mode toggle
- [ ] 📝 Add notes/comments per week for revision
- [ ] 🔗 Shareable direct links to individual weeks
- [ ] 📱 PWA support — install as mobile app
- [ ] 🖨️ Print all weeks at once
- [ ] 🎓 Expand to other subjects (Python Lab, DBMS Lab, etc.)

---

## 🤝 Contributing

Contributions are welcome!

```bash
# 1. Fork this repository
# 2. Create your feature branch
git checkout -b feature/your-feature-name

# 3. Commit with conventional commits
git commit -m "feat: describe your change"

# 4. Push and open a Pull Request
git push origin feature/your-feature-name
```

---

## 👨‍💻 Author

**N. Manikanta** — Full Stack Developer
**Roll No:** 238W1A12A7 | VRSEC

[![GitHub](https://img.shields.io/badge/GitHub-Manikanta--04-181717?style=flat-square&logo=github)](https://github.com/Manikanta-04)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Manikanta%20Naripeddi-0077b5?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/manikanta-naripeddi-4326232a5/)

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🙌 Acknowledgements

- [React](https://react.dev/) — Frontend framework
- [Vite](https://vitejs.dev/) — Fast build tool
- [Vercel](https://vercel.com/) — Free static hosting
- **VRSEC CSE Department** — Advanced Java Laboratory curriculum

---

<div align="center">

**Built with ❤️ for organized, always-accessible lab records**

⭐ **Star this repo** if it helped you!

[![GitHub Stars](https://img.shields.io/github/stars/Manikanta-04/java-lab-viewer?style=social)](https://github.com/Manikanta-04/java-lab-viewer)

---

*☕ Your lab record. Always online. Always organized.*

</div>
