# Portfolio

My personal portfolio and project showcase → [portfolio-seven-gamma-71.vercel.app](https://portfolio-seven-gamma-71.vercel.app)

![Next.js](https://img.shields.io/badge/Next.js%2016-202020?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React%2019-202020?style=flat-square&logo=react&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS%204-202020?style=flat-square&logo=tailwindcss&logoColor=white)

A bilingual (Czech / English) portfolio built with the Next.js App Router and Tailwind CSS. It presents my projects and background through an animated single-page shell, with dedicated detail pages for every project.

## Features

- **Home, Projects, About, and Contact** sections with animated transitions and scroll effects
- **Project detail pages** for each project (`/projects/<slug>`) with screenshots, tags, and write-ups
- **Czech / English language toggle** and **light / dark theme**, both persisted in `localStorage`
- **Blog** index page with search and category filtering (articles come from the `BLOG_DATA` array)
- **AI Usage** page documenting which generative-AI tools were used while building the site
- **Contact form** powered by [Web3Forms](https://web3forms.com/)
- Fully responsive layout and static export support

## Stack

## Getting started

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

## Project structure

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

## Notes

- Add or edit a project in `app/data/projects.js`; pinned projects are sorted first.
- To reuse the contact form, replace the Web3Forms `access_key` in `app/components/ContactPage.jsx` with your own.
- The `drizzle-orm` and `@libsql/client` packages are listed in `package.json` but are not used by the site yet.
- Older static exports are kept in the repository root (`8.3/`, `out*.zip`) for reference.
