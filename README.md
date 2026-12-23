# Bayu The Label — wholesale lookbooks

## What puts something live (checked 23 December 2026)

**A push or merge to `main` publishes automatically** if it changes anything under `site/` or
the file `.github/workflows/pages.yml`. The workflow then deploys the `site/` folder to GitHub
Pages. It can also be started by hand (`workflow_dispatch`).

A change that touches neither path, such as a README-only change, does not start a deploy.

This is based on the workflow file in this repository. GitHub settings (Pages source, branch
protection, environment rules) were not verified.

Static hosting for the discounted wholesale offers we send to retail partners.

Everything under `site/` is published to GitHub Pages. Pages carry `noindex,nofollow` and
`robots.txt` disallows crawling, so an offer is only reachable by its direct link — but this
repository is **public**, so treat anything here as disclosable. Never put cost prices,
margins, supplier terms or customer contact details in it.

> Note, 23 December 2026: `noindex,nofollow` and `robots.txt` do not restrict access. Anyone
> with the address can open a page.

**Do not edit `site/` by hand.** The lookbooks are generated and published from elsewhere, so
manual edits here may be overwritten on the next publish.

| Lookbook | Live at | Shows |
|---|---|---|
| Wholesale Collection | `/collection/` | Photos and sizes only — no prices, no stock figures |
| Partner offer | Not listed here | Priced offer with an order form |

> Note, 23 December 2026: "no prices" in the first row is outdated.
> `site/collection/index.html` now shows retail prices and an order form, and marks some sizes
> as made to order.

## What this repository is for

It holds static web pages (lookbooks) and the workflow that publishes them with GitHub Pages.

## Architecture and key folders

| Path | Contents |
|---|---|
| `site/` | Everything that gets published |
| `site/index.html` | Landing page; it does not list the lookbooks |
| `site/*/index.html` | One lookbook per subfolder |
| `site/robots.txt` | Asks crawlers not to crawl the site |
| `.github/workflows/pages.yml` | The deploy workflow |

The pages are plain HTML with inline CSS and JavaScript. In the lookbooks, the order file is
built in the visitor's browser, and sending it is done by email.

## Local setup and commands

The repository has no package manifest, build step or tests. To look at a page locally, open
its `index.html` in a browser. Some product images are loaded from an external host, so they
need a network connection.

## Live rules and guardrails

- Treat a merge to `main` that changes `site/` as a publication. Review the pages before merging.
- This repository is public, and `noindex` and `robots.txt` do not restrict access. Anything
  committed here should be considered disclosed, including in the Git history.
- Never commit passwords, tokens, API keys, customer data or personal data.
- Follow the editing rule for `site/` given above.

## More documentation

This README is the only documentation file in the repository. For deploy behaviour, read
[`.github/workflows/pages.yml`](.github/workflows/pages.yml).
