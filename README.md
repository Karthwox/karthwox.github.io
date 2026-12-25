# karthwox.github.io

[![Deploy site](https://github.com/Karthwox/karthwox.github.io/actions/workflows/deploy.yml/badge.svg)](https://github.com/Karthwox/karthwox.github.io/actions/workflows/deploy.yml)

Source for my personal site, live at **[karthwox.github.io](https://karthwox.github.io)**.

I'm Karthik Annadurai, a Computer Science student at IIIT Bangalore. I build software and run small experiments on LLMs and coding agents. The site has my research, my projects, and write-ups of quick research pilots, including the ones I dropped.

## What's on the site

| Section                                              | What's there                                                            | Source                            |
| ---------------------------------------------------- | ----------------------------------------------------------------------- | --------------------------------- |
| [About](https://karthwox.github.io/)                 | Short intro, news and latest posts                                      | `_pages/about.md`, `_news/`       |
| [Research](https://karthwox.github.io/publications/) | Papers and preprints                                                    | `_bibliography/papers.bib`        |
| [Pilot Notes](https://karthwox.github.io/blog/)      | What each pilot tested, what I found, and why I kept going or stopped   | `_posts/`                         |
| [Projects](https://karthwox.github.io/projects/)     | Agent tooling, open-source work, web apps, LLM apps and ML case studies | `_projects/`                      |
| [Resume](https://karthwox.github.io/resume/)         | Education, research, projects and activities, with a PDF version        | `_pages/resume.md`, `assets/pdf/` |

## Running it locally

With Docker:

```bash
docker compose up
```

The site is then at <http://localhost:8080>.

With Ruby 3.3 and ImageMagick installed:

```bash
bundle install
bundle exec jekyll serve
```

This serves it at <http://localhost:4000>.

## Making changes

- To add a pilot note, copy `_drafts/pilot-note-template.md` into `_posts/` as `YYYY-MM-DD-short-name.md` and fill it in.
- The resume exists as a web page and a PDF, so update both together.
- Site settings are in `_config.yml`, and the custom styling is in `assets/css/main.scss`.
- Run `npm ci` once, then `npx prettier . --write` before pushing to fix formatting.

Pushing site changes to `main` triggers the [deploy workflow](.github/workflows/deploy.yml), which builds the site and publishes it to the `gh-pages` branch.

## Credits

Built with [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme, which is under the [MIT License](LICENSE). The guides in [`docs/`](docs/) come from al-folio and cover the theme in more depth.
