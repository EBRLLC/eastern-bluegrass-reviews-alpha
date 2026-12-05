# Eastern Bluegrass Reviews

Independent Kentucky coverage of cars, trucks, SUVs, side-by-sides, ATVs, motorcycles, tractors, boats, RVs, and other equipment — everything that moves.

- **Live site:** https://www.easternbluegrassreviews.com
- **Repository:** [EBRLLC/eastern-bluegrass-reviews-alpha](https://github.com/EBRLLC/eastern-bluegrass-reviews-alpha)

The site is a Jekyll 3.10 project, built with the [`github-pages`](https://github.com/github/pages-gem) gem and published on GitHub Pages.

## Run it locally

You need Ruby (CI uses 3.2) and Bundler.

```bash
git clone https://github.com/EBRLLC/eastern-bluegrass-reviews-alpha.git
cd eastern-bluegrass-reviews-alpha
bundle install
bundle exec jekyll serve
```

Then open http://127.0.0.1:4000/.

A production-style build, matching CI and `netlify.toml`, is:

```bash
JEKYLL_ENV=production bundle exec jekyll build
```

The compiled site is written to `_site/`.

## Publish an article

Day-to-day publishing uses [Decap CMS](https://decapcms.org/) at https://www.easternbluegrassreviews.com/admin. The CMS config lives in `admin/config.yml`. New blog posts are saved as Markdown in `_posts/` and appear at `/articles/:title/`.

You can also add or edit a file in `_posts/` directly, using the Jekyll filename format `YYYY-MM-DD-slug.md`, then commit to `main`.

## Project layout

- `_config.yml` — site settings, plugins (`jekyll-feed`, `jekyll-seo-tag`, `jekyll-sitemap`), and collections
- `_posts/` — published articles
- `_layouts/` — `default`, `post`, and `review` layouts
- `assets/` — CSS, JS, the site logo and cover image, and CMS media uploads
- `admin/` — Decap CMS app and configuration
- `about.html` and `articles/` — standalone editorial pages
- `CNAME` — custom domain for GitHub Pages
- `.github/workflows/validate-site.yml` — build check on pull requests and on `main`

Do not add a `.nojekyll` file; GitHub Pages needs to run Jekyll for this site.
