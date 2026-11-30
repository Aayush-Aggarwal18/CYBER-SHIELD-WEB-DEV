
# 🛡️ Cyber Shield

An interactive web app that teaches everyday users how to protect themselves online. Built as a web development capstone project using **HTML, CSS and vanilla JavaScript** (no frameworks, no backend).

![Cyber Shield screenshot](screenshot.png)

**Live demo:** _add your GitHub Pages link here_

---

## 📌 Purpose

Most people get hacked through weak passwords, phishing links and lack of awareness rather than advanced attacks. Cyber Shield lets users test their own habits and learn from instant feedback.

## ✨ Features

| Module | What it does |
|---|---|
| **Dashboard** | Simulated live threat feed with counters, attack-type bars and a shield-integrity meter |
| **Password Lab** | Checks password strength, estimates crack time and generates secure passwords |
| **Link Scanner** | Detects common phishing warning signs in a URL and gives a risk score |
| **Quiz** | Five scenario-based questions with explanations and a final score |
| **Safety Tips** | A practical checklist for staying safe online |

> **Note:** The dashboard events are randomly generated for demonstration only. No real network traffic is monitored.

## 🛠️ Technologies Used

- **HTML5**: page structure
- **CSS3**: responsive layout, CSS variables, light/dark theme support
- **JavaScript (ES6)**: DOM manipulation, regular expressions, URL API, timers, `crypto.getRandomValues`

## 🚀 Getting Started

1. Clone the repository
   ```bash
   git clone https://github.com/Aayush-Aggarwal18/cyber-shield.git
   ```
2. Open the project folder
   ```bash
   cd cyber-shield
   ```
3. Open `cyber-shield.html` (or `index.html` if you rename it) in any modern browser. No installation or build step is needed.

### Deploy with GitHub Pages
1. Rename `cyber-shield.html` to `index.html`.
2. Go to **Settings → Pages**.
3. Choose the `main` branch and the root folder, then save.
4. Your site will be live at `https://Aayush-Aggarwal18.github.io/cyber-shield/`.

## 📁 Project Structure

```
cyber-shield/
├── cyber-shield.html   # App markup, styles and scripts (single file)
├── screenshot.png      # Preview image used in this README
└── README.md
```

## 🔒 Privacy and Security Notes

- Passwords typed into the checker are analysed **only in your browser** and are never stored or sent anywhere.
- The Link Scanner **never opens** the URL. It checks the text of the link only.
- The scanner uses simple heuristics, so it **cannot guarantee** that a website is safe. Always stay cautious.

## 🔮 Future Improvements

- Larger quiz question bank with difficulty levels
- Data-breach awareness page
- Saving quiz scores and progress
- Split code into separate `index.html`, `style.css` and `script.js` files
- Dark/light theme toggle button

## 👤 Author

**Your Name**
GitHub: [@your-username](https://github.com/your-username)

## 📄 License

This project is licensed under the MIT License. Feel free to use and modify it for learning purposes.
