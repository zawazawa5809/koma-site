# koma-site

Public site for [Koma](https://github.com/zawazawa5809/Koma), served by GitHub
Pages. It exists as a separate repository because the app's own repository is
private, and GitHub Pages on a private repository requires a paid plan.

Nothing here is built or generated — the two pages are plain, self-contained
HTML, so `git push` is the whole deploy step.

| File | Purpose |
|---|---|
| `privacy.html` | Privacy policy. **App Store Connect requires this URL** to create the app record. English first, Japanese below, one page so a single URL serves both. |
| `index.html` | Placeholder landing page. The fuller marketing copy drafted in the app repo's `docs/lp-copy.md` is meant to grow into this. |

## Contact address

`kakizsawa5809+koma@gmail.com` (Gmail plus-addressing, so it
filters into its own label). Note this does not conceal the base address —
stripping the tag reveals it — it is chosen for routing, not concealment.

## Setup (one time)

1. Create a **public** repository named `koma-site` under `zawazawa5809`.
2. Push this directory to it.
3. Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder
   `/ (root)`.

The privacy policy URL is then
`https://zawazawa5809.github.io/koma-site/privacy.html` — that is the value App
Store Connect asks for.
