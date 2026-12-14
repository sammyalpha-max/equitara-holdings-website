# Equitara Holdings — GitHub website package

A responsive, multi-page static website for Equitara Holdings (Pty) Ltd, using the supplied silver crest and the charcoal / ivory / platinum / champagne visual direction from the provided Canva-inspired package. This is a coded website implementation, not an editable Canva design export.

## Pages included
- Home
- Company overview
- Portfolio
- Investment approach
- Group structure
- Leadership model
- Acquisitions
- Governance
- Operational readiness
- Contact
- Draft legal notices (Privacy, PAIA, Website Terms and Cookies)

## Important content safeguards
This is a public-facing company website. It intentionally does not publish private shareholder identities, share percentages, internal launch status, unverified acquisition pricing/profit claims, or confidential due-diligence details. The group diagram is illustrative and does not establish legal subsidiary status or ownership. Executive portfolios are described as a proposed model, not confirmed appointments.

## Before publishing
1. Verify the exact registered company name, CIPC number, registered office and official contact details.
2. Confirm legal status and ownership of every brand or subsidiary before describing it as an operating subsidiary.
3. Confirm all director and executive appointments before publishing names or titles.
4. Complete and obtain South African legal review of the draft legal notices and privacy disclosures.
5. Replace the Unsplash image URLs with properly licensed, preferably self-hosted imagery before commercial launch.
6. Replace `YOUR-DOMAIN.example` in `robots.txt` and `sitemap.xml` with the final domain.
7. The contact page currently displays the known general email only; no contact form backend is configured.

## Preview locally
Run `python -m http.server 8000` from this folder and visit `http://localhost:8000`.

## Upload manually to GitHub
1. Download and extract the ZIP.
2. Open your GitHub repository in a browser.
3. Choose **Add file → Upload files**.
4. Upload the contents inside the `equitara-github-launch` folder (not the outer folder itself).
5. Commit the upload to your `main` branch.
6. In **Settings → Pages**, choose **GitHub Actions** as the deployment source. The included workflow deploys the site on pushes to `main`.

If the repository already contains a website, back it up before replacing files.
