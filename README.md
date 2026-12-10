<div align="center">

# NebulaDocs

### A cosmic documentation experience built with Astro and Starlight

[![NebulaDocs animated banner](https://capsule-render.vercel.app/api?type=waving&color=0:020617,35:1e1b4b,70:312e81,100:0891b2&height=210&section=header&text=NebulaDocs&fontSize=58&fontColor=f8fafc&animation=twinkling&fontAlignY=38&desc=Explore%20knowledge%20beyond%20the%20ordinary&descAlignY=62&descSize=18)](https://github.com/saravanavel07/My-project-4)

[![Built with Starlight](https://astro.badges.dev/built-with-starlight.svg)](https://starlight.astro.build/)
[![Astro 5](https://img.shields.io/badge/Astro-5-BC52EE?logo=astro&logoColor=white)](https://astro.build/)
[![TypeScript](https://img.shields.io/badge/TypeScript-configured-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Markdown & MDX](https://img.shields.io/badge/Content-Markdown%20%2B%20MDX-111827?logo=markdown&logoColor=white)](https://mdxjs.com/)

</div>

---

## ✨ About NebulaDocs

NebulaDocs is a clean, responsive documentation foundation for publishing guides, tutorials, and reference material. It launches from the [Astro Starlight](https://starlight.astro.build/) ecosystem and includes a splash-style welcome page, an example guide, and an example reference page—ready to become your own knowledge universe.

## 🧊 Technology stack

<div align="center">

[![Astro, JavaScript, TypeScript, Markdown](https://skillicons.dev/icons?i=astro,js,ts,md&perline=4)](https://skillicons.dev)

</div>

| Technology | Role in NebulaDocs |
| --- | --- |
| [Astro 5](https://astro.build/) | Static-site framework and development/build tooling. |
| [Starlight](https://starlight.astro.build/) | Documentation theme, layouts, navigation, search-ready structure, and built-in documentation features. |
| Markdown + MDX | Page authoring formats; MDX supports JSX components such as `Card` and `CardGrid`. |
| TypeScript | Powers the Starlight content-collection configuration. |
| [Sharp](https://sharp.pixelplumbing.com/) | Image-processing dependency used by Astro. |

## 📁 Project structure

| Path | Purpose |
| --- | --- |
| `src/content/docs/index.mdx` | Splash-style NebulaDocs welcome page with Starlight cards. |
| `src/content/docs/guides/` | Task-oriented documentation pages. |
| `src/content/docs/reference/` | Concise reference documentation. |
| `src/content.config.ts` | Registers the documentation collection, loader, and schema. |
| `src/assets/` | Source images and assets used within pages. |
| `public/` | Static files served directly, including the favicon. |
| `astro.config.mjs` | Site title, sidebar, navigation, and Starlight configuration. |
| `package.json` | Project scripts and dependencies. |
| `tsconfig.json` | TypeScript configuration. |

## 🚀 Get started

### Requirements

- [Node.js](https://nodejs.org/) (a current supported LTS release is recommended)
- npm

### Install dependencies

```sh
npm install
```

### Start development

```sh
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

Create `.md` or `.mdx` pages under `src/content/docs/`. Starlight converts them into documentation routes:

```text
src/content/docs/
├── index.mdx
├── guides/
│   └── getting-started.md
└── reference/
    └── configuration.md
```

Update `astro.config.mjs` when adding or reorganizing navigation. Put imported images in `src/assets/` and directly served files in `public/`.

## 📚 Learn more

- [Astro documentation](https://docs.astro.build/)
- [Starlight documentation](https://starlight.astro.build/)
- [MDX documentation](https://mdxjs.com/)
- [Markdown guide](https://www.markdownguide.org/)

## License

No license is currently specified. Add a `LICENSE` file if you want to make reuse terms explicit.

---

<div align="center">

**NebulaDocs** · Built with Astro + Starlight · [View the repository](https://github.com/saravanavel07/My-project-4)

</div>

> **Display note:** GitHub README rendering cannot execute custom CSS or JavaScript. This README uses an animated external banner and original technology logos while remaining fully compatible with GitHub Markdown.
