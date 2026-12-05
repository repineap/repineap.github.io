# repineap.github.io

Andrew Repine's site on GitHub Pages. `main` is a single "Under construction"
page. The previous Vue portfolio is kept on the `portfolio` branch.

## Invariants

- Use pnpm. Do not use npm or yarn. Do not commit `package-lock.json`.
- Use `make dev`, `make build`, `make preview` to run the project.
- The whole site is `index.html`, with its styles inline.
- The site deploys to GitHub Pages from `main` via
  `.github/workflows/deploy.yml`. This is a user site, so it serves from `/`.
- `dist/404.html` is a copy of `dist/index.html`, so old portfolio URLs show
  the same page. Keep the copy step in the build script.
