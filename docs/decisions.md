# Decisions

Durable choices that shape this project. Implementation details live in the code; rationale for anything here is in `AGENTS.md`.

## Platform

- **Hugo 0.169.0 (Extended, with deploy)** is the project baseline. Version compatibility is a hard requirement; CI pins the exact version.
- **`hugo.yaml`** is the configuration format. No TOML, no JSON.
- **Custom first-party layouts.** No third-party theme. Templates follow the Hugo 0.146+ template system (`layouts/` root, `_partials/`, no `_default/`).
- **Tailwind CSS v4** via the npm CLI, wired through Hugo's `css.TailwindCSS` and the documented build-stats pipeline.
- **Dependency patches:** npm `overrides` force `postcss-selector-parser` 6.1.5 for `@tailwindcss/typography`, which still pins the vulnerable 6.0.10. Drop the override once the plugin ships a patched pin.

## Identity

- **nazprime is a personal corner of the internet**: a workshop, laboratory, and notebook. It is intentionally not a developer portfolio, résumé, or personal brand site.
- **Technologies are contextual metadata** on individual projects and experiments ("built with …"), never a site-level skills inventory. No invented accomplishments, employment, or claims.

## Infrastructure

- **Canonical domain:** `https://nazprime.com/`
- **Deployment:** GitHub Pages through GitHub Actions (`.github/workflows/hugo.yaml`), with a custom domain configured in Pages settings (no committed `CNAME` file; Actions-based publishing ignores it).
- **Git:** primary remote is `origin` over SSH (`git@github.com:nishad-prime/nazprime.git`). Generated output (`public/`, `resources/`, `hugo_stats.json`) is never committed.
- **Content-driven visibility:** collection sections (Projects, Lab, Notes) and their navigation/homepage areas appear only when they contain published content. Standalone pages (Now, About) are always visible. No manual toggles; see `docs/adding-content.md`.
