<div align="center">

# 🧑‍💻 Portfolio

**My personal portfolio and project showcase → [portfolio-seven-gamma-71.vercel.app](https://portfolio-seven-gamma-71.vercel.app)**

![Next.js](https://img.shields.io/badge/Next.js%2016-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React%2019-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS%204-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer%20Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

</div>

A bilingual (Czech / English) portfolio built with the Next.js App Router and Tailwind CSS. It presents my projects and background through an animated single-page shell, with dedicated detail pages for every project.

## ✨ Features

- **Home, Projects, About, and Contact** sections with animated transitions and scroll effects
- **Project detail pages** for each project (`/projects/<slug>`) with screenshots, tags, and write-ups
- **Czech / English language toggle** and **light / dark theme**, both persisted in `localStorage`
- **Blog** index page with search and category filtering (articles come from the `BLOG_DATA` array)
- **AI Usage** page documenting which generative-AI tools were used while building the site
- **Contact form** powered by [Web3Forms](https://web3forms.com/)
- Fully responsive layout and static export support

## 🧰 Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19 |
| Styling | Tailwind CSS 4 |
| Animation & icons | Framer Motion, lucide-react |
| Contact form | Web3Forms |
| Deployment | Vercel (static export) |

## 🚀 Getting started

```sh
npm install
npm run dev
```

Open <http://localhost:3000>.

### Build and preview the static export

A production build exports a fully static site to `out/`:

```sh
npm run build
npx serve out
```

`next.config.ts` enables `output: 'export'` and `trailingSlash` only in production, so development keeps fast refresh and normal Next.js routing.

### Deploy

The repo is linked to Vercel at [portfolio-seven-gamma-71.vercel.app](https://portfolio-seven-gamma-71.vercel.app). Pushing to `main` triggers a new deployment; the same `out/` folder can be hosted on any static host (Netlify, GitHub Pages, Cloudflare Pages, …).

## 📁 Project structure

```text
app/
├── page.tsx                 # Main single-page shell (hash navigation)
├── layout.tsx               # Metadata and theme bootstrapping
├── data/projects.js         # Project list, descriptions, tags, images
├── components/              # HomePage, ProjectsPage, AboutPage, ContactPage, Footer, …
├── components/projects/     # Per-project detail views
├── projects/<slug>/page.jsx # Static routes for project detail pages
├── blog/page.jsx            # Blog index
└── aiusage/page.jsx         # AI usage disclosure page
public/images/               # Project screenshots, photos, certificates
```

## 📝 Notes

- Add or edit a project in `app/data/projects.js`; pinned projects are sorted first.
- To reuse the contact form, replace the Web3Forms `access_key` in `app/components/ContactPage.jsx` with your own.
- The `drizzle-orm` and `@libsql/client` packages are listed in `package.json` for future database-backed features; the current site is fully static.
- Older static exports are kept in the repository root (`8.3/`, `out*.zip`) for reference.
