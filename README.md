# 🛡️ YT Moderation AI Bot

### Keep the conversation good. Let AI handle the rest.

A polished, single-file landing page for AI-powered YouTube comment and live chat moderation. The page introduces the product, showcases its multilingual moderation features, and includes a live comment-testing experience.

<p align="center">
  <a href="https://moderateai.site"><strong>Visit the website</strong></a>
  ·
  <a href="https://moderateai.site/demo"><strong>Try the live demo</strong></a>
  ·
  <a href="mailto:ModerateAiSite@protonmail.com"><strong>Contact</strong></a>
</p>

> **Repository scope:** this repository contains the static landing page only. The moderation product backend is hosted separately and is not included here.

## ✨ What the page showcases

- **Context-aware moderation** designed to distinguish harmful abuse from ordinary criticism.
- **Multilingual coverage** advertised for up to 65 languages, including Telugu, Hindi, Tamil, English, Russian, Japanese, and Arabic.
- **Comment and live chat protection** for YouTube creators.
- **Interactive examples** to try moderation decisions in several languages.
- **Product plans and contact form** to help visitors learn more and get in touch.

## 🚀 Run locally

No build step or package installation is required.

1. Clone or download this repository.
2. Open `index.html` in a browser.

For a local HTTP server, run:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## 🌐 Deploy with GitHub Pages

1. Open the repository **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select `master` and the `/ (root)` folder, then save.

GitHub Pages will publish `index.html` as the site entry point.

## 🔌 External services

| Service | Used for | Notes |
| --- | --- | --- |
| [ModerateAI demo API](https://yt-moderation-bot.onrender.com/test-comment) | Classifying submitted example comments | Backend source is not part of this repository. The hosted service may take a little time to wake up. |
| [Formspree](https://formspree.io/) | Contact form submissions | The page uses form ID `mkoykren`. Set the receiving address in the Formspree dashboard. |
| [Google Fonts](https://fonts.google.com/) | Display typography | Fonts load from the network; system fallbacks are provided by the page. |

The live demo and contact form need an internet connection. If the demo API is unavailable, the rest of the landing page remains static.

## 🗂️ Project structure

```text
.
├── index.html   # Complete landing page: markup, styles, and browser-side interactions
└── README.md    # Project overview and setup instructions
```

## 📬 Contact

Questions or feedback? Email [ModerateAiSite@protonmail.com](mailto:ModerateAiSite@protonmail.com) or visit the [official website](https://moderateai.site).
