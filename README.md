---
purpose: Overview of the SealedIn chat site and how it is deployed on GitHub Pages
---

# SealedIn chat

Browser chat for the SealedIn API at `chat.sealedin.ai`. Plain static site in `site/`, no build step, no analytics or third-party scripts.

Preview: `python3 -m http.server 4174 --directory site`.

Deploy: `.github/workflows/pages.yml` publishes `site/` on push to `main`.

## License

MIT (`LICENSE`).
