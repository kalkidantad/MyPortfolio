# Academic portfolio (Hugo)

Hugo site for Kalkidan Tadesse’s academic portfolio. Deployed to GitHub Pages from this folder via GitHub Actions.

## Local development

```bash
# Hugo extended required (v0.148+ recommended)
hugo server -D
```

Site preview: `http://localhost:1313/MyPortfolio/` when `baseURL` includes the repo path. For a root-local preview:

```bash
hugo server -D --baseURL http://localhost:1313/ --appendPort=false
```

Or simply:

```bash
hugo server -D
```

Open **http://localhost:1313/MyPortfolio/** (matches the GitHub Pages path). A dev config sets this `baseURL` automatically.

## Deploy (GitHub Pages)

You do **not** need to rename the repository to `username.github.io`.

| Repo name | Site URL |
|-----------|----------|
| `kalkidantad.github.io` | `https://kalkidantad.github.io/` (user site) |
| `MyPortfolio` (current) | `https://kalkidantad.github.io/MyPortfolio/` (project site) |

After pushing this branch / merging to `main`:

1. Repo **Settings → Pages**
2. Source: **GitHub Actions**
3. Run the **Deploy Hugo academic portfolio** workflow

Update site fields in `config/_default/hugo.toml` before sharing publicly.
