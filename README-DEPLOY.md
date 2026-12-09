# ZK-KYA website — GitHub Pages + GoDaddy

This is a fully static website (HTML/CSS/JS). No Node build, database or backend needed. It includes Home, About, Docs, FAQ and Contact. All download/docs actions link to the public `garyyang-finchip/kya-standard` GitHub repository.

## Fastest deployment (recommended: separate website repository)

1. Sign in to GitHub and create a **public** repository named `zkkya-website` (or any name).
2. Upload **the contents of this folder**, not the outer `zkkya-site` folder. Be sure `index.html`, `.nojekyll`, `assets/`, `about/`, `docs/`, `contact/` are at repository root. GitHub's web uploader may not support an empty `.nojekyll`; it is optional here.
3. Open repository **Settings → Pages → Build and deployment**, select **Deploy from a branch**, branch **main**, folder **/(root)**, then Save.
4. Your site is initially at `https://YOUR-GITHUB-USERNAME.github.io/zkkya-website/`. Links are written as relative paths so this works before you add a domain.
5. In **Settings → Pages → Custom domain**, enter `zkkya.ai` and Save. This will create a `CNAME` file in the repository. Do not create a different CNAME manually.
6. In GoDaddy → `zkkya.ai` → DNS, configure these records for the apex/root `@`:

   | Type | Name | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | YOUR-GITHUB-USERNAME.github.io |

7. Remove any *conflicting* A / AAAA records for `@` and conflicting CNAME/A records for `www`. **Do not delete email-related MX, SPF, DKIM or DMARC records.** If you have other website records, check what they serve before deleting.
8. Wait for GitHub to confirm the domain and for DNS to propagate. Then select **Enforce HTTPS** in the Pages settings once available.
9. Verify both `https://zkkya.ai` and `https://www.zkkya.ai`. GitHub Pages normally redirects one to your configured primary domain.

**Important**: This is only a public documentation/marketing website. It does not deploy the KYA contracts or run a ZK prover in the browser. The “try” buttons point to reference code. The source repository itself remains unchanged.

## Edit

- Home: `index.html`
- Other pages: `about/index.html`, `docs/index.html`, `contact/index.html`
- Style: `assets/styles.css`
- Mobile menu and Copy: `assets/site.js`

To preview locally, double-click `index.html`, or from this folder run `python3 -m http.server 8000` and open http://localhost:8000.

## Technical notes

GitHub Pages supports custom domains and TLS, but deployment may require a GitHub verification process for domain ownership. Refer to GitHub's current Pages and DNS documentation if you see an error. Do not point the domain to a repository preview/CI URL.
