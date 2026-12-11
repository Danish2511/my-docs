# TechVault

Personal technical knowledge base built with [Material for MkDocs](https://squidfunnel.github.io/mkdocs-material/) and hosted on Vercel: https://my-documentation-two.vercel.app/

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
mkdocs serve                     # http://127.0.0.1:8000
mkdocs build --strict            # must pass before you push
```

## Structure

```
docs/
  index.md                 homepage (cards per technology)
  <Technology>/index.md    overview page listing its topics
  <Technology>/N-Title.md  numbered topic pages, images in <Technology>/images/
mkdocs.yml                 navigation, theme, redirects
```

Top-level tabs: **Messaging & Integration**, **Java & Spring Boot**, **Cloud & DevOps**, **APIs & Identity**.

## Adding or editing a page

1. Create `docs/<Technology>/N-Short-Title.md` (hyphens, no spaces, no `&`, no parentheses).
2. Start the file with a single `# Title` heading.
3. Add it to `nav:` in `mkdocs.yml` and to the technology's `index.md`.
4. If you rename or move a page, add the old path to `redirect_maps` so old links keep working.
5. Run `mkdocs build --strict`; it fails on broken links and nav mistakes.

## Secrets

Never commit real credentials. `docs/ELK-Stack/Code/.env` is git-ignored; copy `.env.example` to `.env` and set your own values.
