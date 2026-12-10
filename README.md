<div align="center">

# My Project 4

### A polished documentation starter built with Astro and Starlight

[![Animated project banner](https://capsule-render.vercel.app/api?type=waving&color=0:111827,45:312e81,100:0891b2&height=190&section=header&text=My%20Project%204&fontSize=48&fontColor=f8fafc&animation=fadeIn&fontAlignY=38&desc=Guides%20%E2%80%A2%20Reference%20%E2%80%A2%20Documentation&descAlignY=60&descSize=16)](https://github.com/saravanavel07/My-project-4)

[![Built with Starlight](https://astro.badges.dev/built-with-starlight.svg)](https://starlight.astro.build/)
[![Astro 5](https://img.shields.io/badge/Astro-5-BC52EE?logo=astro&logoColor=white)](https://astro.build/)
[![TypeScript](https://img.shields.io/badge/TypeScript-configured-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Markdown & MDX](https://img.shields.io/badge/Content-Markdown%20%2B%20MDX-111827?logo=markdown&logoColor=white)](https://mdxjs.com/)

</div>

---

## ✨ About the project

A clean, responsive foundation for publishing guides and reference material. This repository starts from the [Astro Starlight](https://starlight.astro.build/) template and includes a splash-style welcome page, an example guide, and an example reference page—ready for your own documentation.

## 🧊 Technology stack

<div align="center">

[![Astro, JavaScript, TypeScript, Markdown](https://skillicons.dev/icons?i=astro,js,ts,md&perline=4)](https://skillicons.dev)

</div>

| Technology | Role in this project |
| --- | --- |
| [Astro 5](https://astro.build/) | Static-site framework and development/build tooling. |
| [Starlight](https://starlight.astro.build/) | Documentation theme, layouts, navigation, and built-in documentation features. |
| Markdown + MDX | Authoring formats; MDX also supports JSX components such as Starlight's `Card` and `CardGrid`. |
| TypeScript | Used by the Starlight content-collection configuration. |
| [Sharp](https://sharp.pixelplumbing.com/) | Image-processing dependency used by Astro. |

## 📁 Project structure

| Path | Purpose |
| --- | --- |
| `src/content/docs/index.mdx` | Splash-style welcome page, with Starlight cards. |
| `src/content/docs/guides/` | Task-oriented documentation pages. |
| `src/content/docs/reference/` | Concise reference documentation. |
| `src/content.config.ts` | Registers the docs collection, loader, and schema. |
| `src/assets/` | Source assets used within pages. |
| `public/` | Static files served as-is, including the site favicon. |
| `astro.config.mjs` | Site title, sidebar groups, navigation, and Starlight configuration. |
| `package.json` | Project scripts and dependencies. |
| `tsconfig.json` | TypeScript configuration. |

## 🚀 Get started

### Requirements

- [Node.js](https://nodejs.org/) (a current supported LTS release is recommended)
- npm

### Install and run

```sh
npm install
npm run dev
```

Open the local URL printed by Astro, typically `http://localhost:4321`.

### Build and preview

```sh
npm run build
npm run preview
```

The production site is generated in `dist/`.

## 🛠️ Available commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the local development server. |
| `npm run start` | Alias for `npm run dev`. |
| `npm run build` | Build the production site. |
| `npm run preview` | Preview the production build locally. |
| `npm run astro -- <command>` | Run an Astro CLI command. |

## 📝 Add documentation

Create `.md` or `.mdx` pages under `src/content/docs/`. Starlight turns these files into documentation routes. For example:

```text
src/content/docs/
├── index.mdx
├── guides/
│   └── getting-started.md
└── reference/
    └── configuration.md
```

Update the sidebar in `astro.config.mjs` when adding or reorganizing navigation. Put imported images in `src/assets/`; place files that should be served directly in `public/`.

## 📚 Learn more

- [Astro documentation](https://docs.astro.build/)
- [Starlight documentation](https://starlight.astro.build/)
- [Markdown guide](https://www.markdownguide.org/)

## License

No license is currently specified. Add a `LICENSE` file if you want to make reuse terms explicit.

---

<div align="center">

Made with **Astro + Starlight** · [View the repository](https://github.com/saravanavel07/My-project-4)

</div>

> **Animation note:** GitHub README rendering does not run custom CSS or JavaScript, so true live particle effects and glass-blur styling cannot be applied directly to the page. This README uses an animated banner and original technology logos for a lively, glossy-inspired presentation instead.
