# 🌿 NourishPlan — Weekly Meal Planner

A clean, fully client-side weekly meal planner web app. No backend, no sign-up — just open and start planning.

🔗 **[Live Demo →](https://salonit77.github.io/meal-planner)**

---

## ✨ Features

- **Smart Meal Plan Generator** — 7-day plan based on your calorie target, dietary preference, and cuisine mix
- **Recipe Library** — Save recipes with ingredients, instructions, calories, and tags
- **Cuisine Mix Sliders** — Control how often Indian, Mediterranean, Mexican, Thai, and American cuisines appear
- **Per-Day Regeneration** — Don't like a day? Regenerate it in one click
- **Grocery List** — Auto-compiled from your weekly plan with checkbox support and copy-to-clipboard
- **Dark Mode** — Respects your system preference automatically
- **Offline-ready** — All data stored in `localStorage`, no internet required after first load

---

## 🍽️ Supported Dietary Preferences

- No restriction
- Vegetarian
- Vegan
- High Protein
- Low Carb

---

## 🏗️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Vanilla HTML + CSS + JavaScript |
| Fonts | Google Fonts (Lora + DM Sans) |
| Storage | `localStorage` (browser-based) |
| Hosting | GitHub Pages |

Zero dependencies. Zero build step. Just one `index.html`.

---

## 🚀 Running Locally

```bash
git clone https://github.com/salonit77/meal-planner.git
cd meal-planner
# Open index.html in your browser — that's it!
open index.html
```

Or serve with any static server:

```bash
npx serve .
# or
python3 -m http.server 8080
```

---

## 📁 Project Structure

```
meal-planner/
└── index.html       # Complete app — HTML + CSS + JS in one file
└── README.md        # This file
```

---

## 🧠 Meal Plan Algorithm

The generator:
1. Filters recipes by dietary preference
2. Builds a weighted cuisine pool from your slider settings
3. For each of 7 days, picks meals slot-by-slot (breakfast → lunch → dinner → snack)
4. Prefers high-protein recipes for dinner
5. Avoids repeating the same recipe within recent days
6. Targets calories within ±30% per slot

---

## 📸 Screenshots

> Dashboard with cuisine mix controls and calorie settings

> Recipe library with filters by cuisine, diet, and meal type

> 7-day meal plan with per-day calorie progress bars

---

## 🤝 Contributing

PRs welcome! Ideas for future versions:
- [ ] Export meal plan to PDF
- [ ] Import recipes from URL
- [ ] Macro tracking (protein / carbs / fat)
- [ ] Sync via Firebase or Supabase

---

## 📄 License

MIT — free to use, modify, and share.

---

*Built with ❤️ as a portfolio project. Made for real people who want to eat better without the overwhelm.*
