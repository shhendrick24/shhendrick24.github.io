# Design Portfolio

Jekyll site using the [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) theme (v4.28.1), hosted on GitHub Pages.

## Structure

| File | What it is |
|---|---|
| `_config.yml` | Site title, your info, theme skin, social links |
| `_data/navigation.yml` | Top menu |
| `index.md` | Homepage: hero + 4 sprint cards |
| `_projects/sprint-1..4.md` | One page per Design Sprint (Medium link + summary) |
| `_pages/sprints.md` | Grid of all sprints |
| `_pages/manifesto.md` | Design Manifesto (headings only — write here) |
| `_pages/about.md` | About Me |
| `assets/images/` | Placeholder images — replace with your own |

## Deploy to GitHub Pages

1. Create a repo named `yourusername.github.io` (or any name; then set `baseurl: "/repo-name"` in `_config.yml`).
2. Push these files to the `main` branch.
3. On GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / root**.
4. Wait a minute or two, then visit `https://yourusername.github.io`.

## Preview locally (optional)

```bash
bundle install
bundle exec jekyll serve --livereload
```
Then open http://localhost:4000.

## Customizing

- **Skin:** change `minimal_mistakes_skin` in `_config.yml`.
- **Colors/fonts:** create `assets/css/main.scss` with:
  ```scss
  ---
  ---
  @charset "utf-8";
  // variable overrides go here, e.g.
  // $primary-color: #3b5b92;
  // $sans-serif: "Inter", -apple-system, sans-serif;
  @import "minimal-mistakes/skins/{{ site.minimal_mistakes_skin | default: 'default' }}";
  @import "minimal-mistakes";
  // custom CSS rules go here
  ```
- **Fonts:** load Google Fonts by copying the theme's `_includes/head/custom.html` into your repo and adding a `<link>` tag.
- Theme docs: https://mmistakes.github.io/minimal-mistakes/docs/configuration/
