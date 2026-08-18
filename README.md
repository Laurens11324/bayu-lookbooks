# Bayu The Label — wholesale lookbooks

Static hosting for the discounted wholesale offers we send to retail partners.

Everything under `site/` is published to GitHub Pages. Pages carry `noindex,nofollow` and
`robots.txt` disallows crawling, so an offer is only reachable by its direct link — but this
repository is **public**, so treat anything here as disclosable. Never put cost prices,
margins, supplier terms or customer contact details in it.

**Do not edit `site/` by hand.** The lookbooks are generated from the private vault
(`2nd-brain`, `02-projects/wholesale-lookbooks/`) by `build-lookbook.py` and pushed here by
`publish.sh`. Editing here just gets overwritten on the next publish.

| Lookbook | Live at | Shows |
|---|---|---|
| Wholesale Collection | `/collection/` | Photos and sizes only — no prices, no stock figures |
| TISA Fashion, Bonaire | `/tisa-fashion/` | Priced clearance offer with an order form |
