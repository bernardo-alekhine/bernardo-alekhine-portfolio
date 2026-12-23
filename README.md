# Bernardo Alekhine — Personal Portfolio

Welcome! This repository contains the source code for my personal portfolio website, built to showcase my work in software development, UI/UX design, and visual identity.

**Live Website:** [View my portfolio](https://www.bernardo-alekhine-portfolio.vercel.app)

## About the Project

The portfolio serves as a central hub for presenting my projects, technical skills, and design work. It combines a lightweight, responsive web experience with a visual identity that reflects my skills in software development and graphic design.

### Key Highlights

- **Performance:** Static site generation and optimized assets for fast loading.
- **Hybrid Focus:** Dedicated sections for software development projects and visual design work.
- **Responsive Design:** Layouts adapted to mobile, tablet, and desktop displays.

## Tech Stack & Tools

- **Framework:** [Astro](https://astro.build/)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/)
- **Languages:** TypeScript, JavaScript
- **Content:** MDX
- **Design:** Affinity, Figma
- **Deployment:** [Vercel](https://vercel.com/)

## Project Structure

```text
.
├── .github/          # GitHub Actions workflows and repository configuration
├── .husky/           # Git hooks
├── docs/             # Project documentation
├── public/           # Static media, icons, and branding assets
├── src/
│   ├── assets/       # Images, fonts, and other imported assets
│   ├── components/   # Reusable UI components
│   ├── content/      # Project case studies managed through Astro content collections
│   ├── data/         # TypeScript data files for website sections
│   ├── layouts/      # Shared page layouts
│   ├── pages/        # Application routes
│   └── styles/       # Global styles and Tailwind theme configuration
├── .gitignore
├── .prettierignore
├── .prettierrc.mjs
├── astro.config.mjs
├── eslint.config.js
├── LICENSE
├── package-lock.json
├── package.json
├── README.md
└── tsconfig.json
```

## Development Setup

### Prerequisites

- Node.js
- npm

### Installation

Clone the repository and install its dependencies:

```bash
git clone https://github.com/bernardo-alekhine/bernardo-alekhine-portfolio
cd bernardo-alekhine-portfolio
npm ci
```

### Development Server

Start the local development server:

```bash
npm run dev
```

### Production Build

Generate an optimized production build:

```bash
npm run build
```

### Preview

Preview the production build locally:

```bash
npm run preview
```

## License

The source code in this repository is licensed under the [MIT License](LICENSE) file for details.

Original visual assets, branding, logos, and portfolio content are excluded from this license and remain protected by their respective copyrights, unless otherwise stated. Third-party materials are subject to their respective licenses.
