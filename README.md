<div align="center">

<img src="./assets/crisp-launch-gate.png" alt="Rocket launching between a waitlist priority queue and a VIP pass" width="700" />

# 🚀 Crisp Launch Gate

**Electric cyan early access product drop and startup waitlist priority queue portal featuring multi-step screening and VIP pass generation.**

![HTML](https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/deploy-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

[🌐 Open the App](https://handlevault-official.github.io/crisp-launch-gate/) · [☕ Support on Ko-fi](https://ko-fi.com/handlevaultofficial)


</div>

---

## 📖 About

Part of the **Crisp Suite** ecosystem.

## 🏗️ Architecture & Design

| Layer | File | Role |
| --- | --- | --- |
| UI Structure | `index.html` | Renders the launch sequence interface, operational status windows, and success confirmation cards with inline bindings. |
| Logic Layer | `repo.js` | Manages launch parameters, mission windows, and unique status codes (`CRISP-LAUNCH-*`). |
| Deployment | `.github/workflows/deploy.yml` | Fully automated via GitHub Actions directly to GitHub Pages. |

## 🚀 Quick Start / Local Development

1. Clone the repository:

   ```bash
   git clone https://github.com/handlevault-official/crisp-launch-gate.git
   ```

2. Open the project folder:

   ```bash
   cd crisp-launch-gate
   ```

3. Open `index.html` in your browser.

---

<div align="center">

Part of the **Crisp Suite** by **HandleVault**

</div>
