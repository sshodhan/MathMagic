# MathMagic

Marketing site for Math Magic, published at https://mathmagicfun.info.

## Domains and hosting

| Address | Serves | Hosted on | DNS managed in |
|---|---|---|---|
| `mathmagicfun.info` (and `www`) | This marketing site | Netlify, deploys `main` | Netlify DNS |
| `app.mathmagicfun.info` | The web app (`sshodhan/v0-math-app-for-kids`) | Vercel | Netlify DNS, `CNAME app → cf975da5d938aaea.vercel-dns-017.com` |
| `sshodhan.vercel.app` | Same web app, original address | Vercel | Vercel |
| `app.mathmagicfun.com` | Same web app, second address | Vercel | GoDaddy DNS, `CNAME app → cf975da5d938aaea.vercel-dns-017.com` |
| `mathmagicfun.com` | Forwards to `mathmagicfun.info` | GoDaddy forwarding | GoDaddy |

- Every Try Free / app link on this site points at `https://app.mathmagicfun.info/`.
- `sshodhan.vercel.app` still serves the app and is **not** redirected: players'
  progress and sign-in are stored in the browser per address, and the Android
  beta loads that address. `js/attribution.js` tags links to both hosts.
- To add another app address, add it to the Vercel project first, then add its
  DNS record. In Netlify, add it as a DNS record, never as a domain alias (an
  alias would serve this site instead of the app).

Full details, including why there is no redirect: `docs/DOMAINS_AND_HOSTING.md`
in the app repo.
