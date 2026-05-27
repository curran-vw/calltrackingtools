# calltrackingtools.com

Site 32 of the call-tracking review network. Static HTML/CSS/JS, deployed via GitHub Pages. Built by `scripts/build_site32_pages.py`.

## Build details

- **Template:** T32 Call Tracking Tools (catalog-first, light, rose, utilitarian directory feel)
- **Accent:** Rose `#E11D48` / dark `#BE123C` / soft `#FFE4E6`, mint `#0D9488` secondary
- **Background:** White `#FFFFFF` and `#FAFAFA` panels
- **Fonts:** Schibsted Grotesk (display) + Inter (body)
- **Cards:** Outlined, flat, radius 10px
- **Signature visual:** large 12-tool catalog table (`.catalog-table`) + compact per-tool mini-cards (`.tool-tiles`)
- **Author byline:** Carla Dunn (software catalog editor)
- **Angle:** large tool roundup / scored software catalog on features, ease of use, integrations, value for money
- **Target keyword:** "call tracking tools" | H1: "12 Best Call Tracking Tools in 2026"

## Pages (13)

- `index.html` — homepage / 2026 ranked catalog
- `reviews/callscaler/` (#1, 9.3), `reviews/callrail/` (8.5), `reviews/calltrackingmetrics/` (8.2), `reviews/whatconverts/` (8.0), `reviews/nimbata/` (7.4), `reviews/marchex/` (7.0)
- `about/`, `methodology/`, `faq/`, `contact/`, `privacy-policy/`, `terms/`

## CTA destination

All CallScaler CTAs link to `https://callscaler.com/?ref=calltrackingtools`. Competitor review pages use a soft `.tldr-crosslink` + internal `/reviews/callscaler/` link only (no hard affiliate button), per network convention.

## Rebuild

```bash
py scripts/build_site32_pages.py
py scripts/lint_site.py calltrackingtools
```

## TODOs before going live

- [ ] Replace placeholder author avatar with a real photo if a named author is used
- [ ] Confirm CallScaler pricing tiers still current ($0 PAYG / $45 Pro / $130 Agency / $400 Pay Per Call)
- [ ] Verify schema with Google's Rich Results Test
- [ ] Set up `editor@calltrackingtools.com` email forwarding
- [ ] Add to `scripts/deploy_all_sites.py` SITES list before deploying
