# Prism Marketing

Static marketing site for **prism-business.com**, served via GitHub Pages.

## Routes
- `/` — landing page (root index.html)
- `/trial-started` — post-checkout success page
- `/privacy` — privacy policy
- `/terms` — terms of service
- `/404` — fallback (served on any unknown path)

## Deploy
Push to `main` → GH Pages auto-deploys in ~30 seconds. No copy-paste.

## DNS
Custom domain via GH Pages CNAME file. Point `prism-business.com`
A records to:
  - 185.199.108.153
  - 185.199.109.153
  - 185.199.110.153
  - 185.199.111.153

Optional `www.prism-business.com` CNAME → `r4mizbiz-max.github.io`.

## Source
The canonical source lives in `r4mizbiz-max/prism-business` under
`pages/ghl/`. Files here are the deployed copy.
