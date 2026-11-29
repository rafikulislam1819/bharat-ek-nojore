# 🇮🇳 Bharat Ek Nojore (ভারত এক নজরে)

An independent, offline-ready **Progressive Web App (PWA)** providing a structured educational and general-knowledge reference for India — covering all **28 States and 8 Union Territories**, governance, economy, history, global rankings, safety awareness, and interactive quizzes.

🔗 **Live App:** [https://rafikulislam1819.github.io/bharat-ek-nojore/](https://rafikulislam1819.github.io/bharat-ek-nojore/)  
🔒 **Privacy Policy:** [Privacy Policy](https://rafikulislam1819.github.io/bharat-ek-nojore/privacy-policy.html)

---

## ✨ Key Features

- **🗺️ Interactive India Map & State Directory:** Explore detailed profiles of all 28 States and 8 Union Territories, including capitals, districts, demographics, politics, economy, education, culture, and travel highlights.
- **⚖️ State-vs-State Comparison:** Compare any two Indian states or UTs side by side across key indicators.
- **🌐 Global Indices & Rankings:** Curated overview of India's standing across major international indices (HDI, Happiness, Hunger, Innovation, Competitiveness, Rule of Law, Peace, Press Freedom, Climate & Environment, and more).
- **🏛️ Politics, Cabinet & History:** Up-to-date constitutional offices, Chief Ministers, Union Council of Ministers, electoral data, and a concise Indian historical timeline.
- **🌦️ Live Weather & Market Rates:** Real-time weather and daily automated market rate updates via GitHub Actions.
- **🛡️ Life Safety & Civic Duties:** 50 practical disaster & personal safety tips alongside 50 civic duties and ethics guides.
- **🧠 Interactive Quiz:** Category-wise general knowledge quizzes to test and build awareness.
- **🗣️ Multilingual Support:** Designed primarily in Bengali, Hindi, and English with broad Indian language accessibility.
- **📱 Installable PWA:** Works smoothly on mobile and desktop with offline caching via Service Worker (`sw.js`).

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (Single-file PWA architecture)
- **PWA & Offline Support:** Web App Manifest (`manifest.json`), Service Worker (`sw.js`)
- **Hosting & Automation:** GitHub Pages & GitHub Actions
- **Android Packaging:** Trusted Web Activity (TWA) via PWABuilder

---

## 📁 Project Structure

```text
bharat-ek-nojore/
├── index.html                  # Main PWA application
├── manifest.json               # Web App Manifest
├── sw.js                       # Service Worker for caching & auto-updates
├── privacy-policy.html         # Privacy Policy page
├── icon-192.png                # App icon (192x192)
├── icon-512.png                # App icon (512x512)
├── icon-maskable-512.png       # Maskable icon for Android
├── .well-known/assetlinks.json # Digital Asset Links for TWA verification
├── scripts/                    # Automation scripts
└── .github/workflows/          # Scheduled GitHub Actions workflows
```

---

## ⚠️ Disclaimer

**Bharat Ek Nojore** is an **independent educational project** built solely for general knowledge and awareness. It is **not affiliated with, endorsed by, or representing the Government of India** or any state government agency. Publicly available data is compiled from official and international reference sources for informational purposes only.

---

## 👤 Author

**Rafikul Islam**  
GitHub: [@rafikulislam1819](https://github.com/rafikulislam1819)
