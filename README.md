# 🎨 AI Color Palette Agent

> Describe a mood. Get a beautiful color palette — powered by Claude AI.

![Claude AI](https://img.shields.io/badge/Claude%20AI-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## ✨ What It Does

This project upgrades a simple random hex color generator into a full **AI agentic tool**. Instead of random colors, you describe a mood or vibe in plain English and Claude AI generates a cohesive 5-color palette that matches your feeling — complete with poetic color names and a mood description.

**Example inputs:**
- `calm rainy morning`
- `80s neon city at night`
- `cozy autumn cabin`
- `energetic tropical beach`

## 🚀 How to Use

1. Open `index.html` in your browser (no server needed!)
2. Enter your [Claude API key](https://console.anthropic.com) *(free to get)*
3. Type a mood or vibe
4. Click **Generate Palette**
5. Click any color swatch to copy its hex code

## 🤖 What Makes This "Agentic"?

This is a great intro to agentic AI because the app:
- Takes a natural language **goal** ("I want calm ocean colors")
- **Reasons** about what colors fit that mood
- **Acts** by returning structured data (hex codes + names)
- Produces a result that required **real creative judgment**, not just lookup

That's the core loop of any AI agent: *observe → reason → act.*

## 🛠️ Tech Stack

- Plain HTML, CSS, and JavaScript — no frameworks, no build tools
- [Claude API](https://www.anthropic.com) (`claude-haiku-4-5`) for color generation
- Works entirely in the browser — your API key never leaves your device

## 📁 Files

```
randomhexcolor/
├── index.html   ← The entire app (single file!)
└── README.md    ← You're reading it
```

## 🌱 Part of My AI Learning Journey

This project is part of my series of beginner AI projects. See my [GitHub profile](https://github.com/spccwgurl) for more!

---

*Built with ❤️ + Claude AI by [@spccwgurl](https://github.com/spccwgurl)*
