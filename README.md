# Seif El Islam Issaadi — Portfolio

A personal portfolio website for Seif El Islam Issaadi, a frontend developer based in Setif, Algeria, focused on creating interactive digital experiences on the web.

## Tech Stack

- [Vite](https://vitejs.dev/) — build tool and dev server
- [GSAP](https://gsap.com/) — animations and scroll triggers
- [LoconativeScroll](https://github.com/nicegoodthings/loconative-scroll) — smooth scrolling
- SCSS — styling
- [Cheerio](https://cheerio.js.org/) — build-time HTML generation

## Getting Started

```bash
yarn
yarn dev
```

The dev server runs at `http://localhost:3000`.

### Using npm instead

If you don't have yarn installed, delete the `yarn.lock` file and install via npm:

```bash
npm install
npm run dev
```

### Install yarn globally

```bash
npm install --global yarn
```

## Available Scripts

| Script        | Description                                             |
| ------------- | ------------------------------------------------------- |
| `yarn dev`    | Start the dev server on port `3000`                     |
| `yarn build`  | Build the production bundle into `dist/`                |
| `yarn preview`| Preview the production build locally                    |

The `predev` and `prebuild` hooks run `scripts/predev.js`, which injects project data from `src/public/project-data.json` into the projects sections of `src/index.html` before serving or building.

## Project Structure

```
src/
  index.html            # HTML entry point (projects injected at build time)
  vite.config.js        # Vite configuration (root: src, outDir: dist)
  js/                   # JavaScript (animations, components, utils)
  scss/                 # SCSS styles (base, components, pages, shared, utils)
  public/
    project-data.json   # Project data used to generate the projects sections
  fonts/                # Local fonts
  vendor/               # Vendored libraries
scripts/
  predev.js             # Build-time HTML generation entry
  build-projects.js     # Renders project sections from project-data.json
dist/                   # Production build output
```

## Editing Projects

To add, remove, or reorder projects, edit `src/public/project-data.json`. The build script (`scripts/build-projects.js`) regenerates the projects sections of `index.html` automatically whenever `dev` or `build` runs.
