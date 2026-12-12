# hvimpact.com

Static marketing site for HV Impact (Huffnagle Ventures LLC). Plain HTML and CSS, no build step.

## Files
- `index.html`, `privacy.html`, `credits.html`, `404.html` and `styles.css`
- `assets/img`: photos (WebP, two sizes each) and client logos
- `assets/fonts`: self-hosted IBM Plex (SIL OFL), so no Google Fonts requests
- `CNAME`: the custom domain GitHub Pages serves (`hvimpact.com`)

## Preview locally
    python -m http.server 8000
then open http://localhost:8000

## Hosting (GitHub Pages + Porkbun)
1. Push this folder to a GitHub repo and turn on Pages: Settings > Pages > Deploy from branch `main`, folder `/`.
2. At Porkbun, DNS for hvimpact.com:
   - `A` records on the root: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - `AAAA` (optional): 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
   - `CNAME` for `www` to `<github-username>.github.io`
   - Remove Porkbun's default parking `ALIAS`/`CNAME` records first.
3. In Pages settings, enter `hvimpact.com` as the custom domain, wait for the DNS check, then tick Enforce HTTPS.
4. Optional: verify the domain under GitHub Settings > Pages > Verified domains (adds a TXT record at Porkbun) to prevent takeover.

## Before launch
- Client quotes (comments in `index.html` mark where they go)
- Confirm free-month terms, "two new organizations a month", reply-time promise, 12-month plan with 30 days' notice, published pricing
- Review `privacy.html` (written for a site with no forms, cookies or analytics)
