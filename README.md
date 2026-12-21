# Bernardo Alekhine Personal Portfolio Website

Welcome! This is the repository for my personal portfolio website, designed and built to showcase my work in software
development, user interface design, and commercial visual identity.

## About the Project

I built this portfolio to serve as a fast, accessible, and visual hub for both local clients and recruiters. My goal was
to create a site that reflects my hybrid approach: combining structured computational logic with clean graphic design.

### Key Highlights

- **Performance First:** Lightweight static output with fast loading times.
- **Hybrid Focus:** Structured sections highlighting both full-stack code projects and visual design assets.
- **Responsive Layout:** Fluid containers and custom breakpoints optimized across mobile, tablet, and ultra-wide displays.

## 🛠️ Tech Stack & Tools

- **Framework:** [Astro](https://astro.build/)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/)
- **Language:** TypeScript / JavaScript
- **Design & Assets:** Affinity, Figma
- **Deployment:** Vercel

## 📁 Project Structure

```text
.
├── 📁 .github/          # GitHub Actions workflows and repository configuration
├── 📁 .husky/           # Git Hooks
├── 📁 public/           # Static media, icons, and branding assets
├── 📁 src /
│   ├── 📁 assets/       # Profile media, static images, and visual components
│   ├── 📁 components/   # Reusable UI components (Container, Buttons, Skill Grids)
│   ├── 📁 content/      # Markdown content files for content collection (project cards, project page, etc)
│   ├── 📁 data/         # Typescript content files for specific sections of website (work experience, education, etc)
│   ├── 📁 layouts/      # Base HTML page structures
│   ├── 📁 pages/        # Route pages (Home, About, Projects)
│   └── 📁 styles/       # Global CSS imports and Tailwind @theme variables
├── 📄 .gitignore
├── 📄 .prettierignore
├── 📄 .prettierrc.mjs
├── 📄 astro.config.mjs
├── 📄 eslint.config.js
├── 📄 LICENSE
├── 📄 package-lock.json
├── 📄 package.json
├── 📄 README.md
└── 📄 tsconfig.json
```

## ⚙ Development setup

### 📋 Prerequisites

- Node.js
- npm

### 📥 Installation

Clone the repository and install its dependencies:

```bash
git clone https://github.com/bernardo-alekhine/bernardo-alekhine-portfolio
cd bernardo-alekhine-portfolio
npm install
```

### 🚀 Development server

Start the local development server:

```bash
npm run dev
```

### 📦 Production build

Generate an optimized production build:

```bash
npm run build
```

### 🔍 Preview

Preview the production build locally:

```bash
npm run preview
```
