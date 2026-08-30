# Smayra Handa — Personal Portfolio Website

A clean, modern, responsive personal portfolio website for **Smayra Handa**, undergraduate Computer Science & Engineering (AI & ML Specialization) student at Lovely Professional University.

---

## 🌟 Highlights & Features

- **Hero & Identity**: Clean introduction, availability status, quick social cards, and key academic statistics.
- **About & Education**: Detailed academic milestone timeline highlighting **Lovely Professional University (CGPA 8.35)**, His Excellent Coaching Institute (92.2%), and St. Joseph's Convent School (81%).
- **Skills Matrix**: Categorized grid for Programming Languages (Python, C, C++, JavaScript), Web (HTML5, CSS3), Databases (MySQL), and Soft Skills.
- **Featured Repositories (Strictly 2 Repositories Fetched from GitHub)**:
  1. **Web-Based Calculator**: Pure HTML5, CSS3 Grid, and JavaScript featuring retro CRT scanline effects, dual-operand evaluation, and full arithmetic capabilities.  
     - 🚀 [Live Demo on GitHub Pages](https://smairah117-bit.github.io/calculator/)  
     - 💻 [GitHub Repository](https://github.com/smairah117-bit/calculator)
  2. **Excel Academy — School Website**: Responsive institutional portal with multi-section layout, courses directory, faculty spotlight, campus life, and inquiry form.  
     - 💻 [GitHub Repository](https://github.com/smairah117-bit/school-website)
- **Certifications & Training**: Verified Infosys Springboard certificates in **Python** and **Artificial Intelligence**, plus **Python Programming Online Training**.
- **Contact Hub**: One-click Copy-to-Clipboard for Email & Phone, direct LinkedIn & GitHub links, and an interactive contact form with instant feedback.
- **Modern UI & UX**:
  - Dark Mode (default) & Light Mode with persistent `localStorage` support.
  - Sticky glassmorphic navigation with scroll spy.
  - Responsive mobile drawer menu.
  - Interactive toast notifications.

---

## 📁 Project Structure

```
smayra-handa-portfolio/
├── index.html              # Main HTML markup
├── css/
│   └── style.css           # Styling, design tokens, light/dark themes, responsive layouts
├── js/
│   └── main.js             # Theme switcher, clipboard copy, mobile menu, scroll spy, toast
├── assets/
│   ├── favicon.svg         # SVG favicon
│   └── projects/           # Visual UI previews & SVGs
│       ├── calculator-preview.svg
│       └── school-preview.svg
└── README.md               # Documentation & deploy instructions
```

---

## 🚀 How to Run Locally

### Option 1: Double-click / Open in Browser
Simply double-click `index.html` in your file explorer to open it in any modern web browser (Chrome, Edge, Firefox, Safari).

### Option 2: Run with Python HTTP Server
Open PowerShell / Terminal in the project root directory and run:
```powershell
python -m http.server 8000
```
Then visit `http://localhost:8000` in your web browser.

---

## 🌐 How to Deploy to GitHub Pages

1. Create a repository on your GitHub account (e.g., `portfolio` or `smairah117-bit.github.io`).
2. Push the files into the repository:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio release"
   git branch -M main
   git remote add origin https://github.com/smairah117-bit/portfolio.git
   git push -u origin main
   ```
3. In your GitHub repository settings, go to **Pages** -> Select Branch `main` / root (`/`) -> Click **Save**.
4. Your portfolio will be live at `https://smairah117-bit.github.io/portfolio/`!

---

© 2026 Smayra Handa. Built with modern HTML5, CSS3, and JavaScript.
