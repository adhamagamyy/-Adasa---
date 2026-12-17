# 📷 عدسة (Adasa) — Photography Blog

An Arabic, right-to-left photography blog built with **React**, **Vite**, **React Router** and **Tailwind CSS**. It features 28 articles about lighting, portraits, techniques, equipment and landscapes, with search, category filtering and pagination.

![React](https://img.shields.io/badge/React-18-61dafb?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-6-646cff?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-38bdf8?style=for-the-badge&logo=tailwindcss&logoColor=white)

<!-- Add your deployed link and screenshots here:
🌐 **Live demo:** https://your-app.vercel.app
-->

## ✨ Features

- **Home page** with featured articles, topic exploration and the latest articles.
- **Blog page** with search, category filter (synced to the URL), grid and list views, and pagination (6 articles per page).
- **Article page** at `/details/:slug`, plus an About page and a custom 404 page.
- **RTL layout** with the Tajawal font (`lang="ar" dir="rtl"`).
- Scroll-to-top on navigation and reusable components (`Navbar`, `Footer`, `PostCard`, `Pagination`).
- Content loaded from a local JSON file (`src/data/posts.json`), so no backend is needed.

## 🛠️ Tech stack

React · Vite · React Router · Tailwind CSS · Lucide React

## 📂 Project structure

```
src/
├── components/   # Navbar, Footer, PostCard, Pagination, ScrollToTop
├── data/         # posts.json (articles)
├── pages/        # Home, Blog, BlogDetails, About, NotFound
├── App.jsx       # Routes
└── main.jsx
```

## 🚀 Getting started

```bash
git clone https://github.com/adhamagamyy/-Adasa---.git adasa
cd adasa
npm install
npm run dev
```

Other scripts: `npm run build` and `npm run preview`.

## 👤 Author

**Adham Agamy** — Frontend Developer · [GitHub](https://github.com/adhamagamyy) · [LinkedIn](https://linkedin.com/in/adham-agamyy-19805b311)
