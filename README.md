# Squid Game 2 — Paris Marketing Campaign Analytics

Interactive portfolio dashboard analysing public campaign metrics from Netflix's *Squid Game 2* Red Light, Green Light activation on the Champs-Élysées, Paris.

## Repository contents
- `index.html` — interactive dashboard (open directly in a browser; no build tools required)
- `data/campaign_metrics.csv` — source-attributed metric dataset
- `docs/methodology.md` — KPI calculations and data-quality decisions
- `docs/data_dictionary.md` — field definitions

## Run locally
Open `index.html` in Safari, Chrome, Firefox or Edge.

## Publish with GitHub Pages
1. Create a GitHub repository.
2. Upload the **contents** of this folder to the repository root. Ensure `index.html` is at the root.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose `main` and `/(root)`, then save.
6. Open the URL shown after GitHub Pages has deployed the site.

## Key findings
- 128M campaign impressions (Ubi Bene reported).
- 49,000 registrations in 24 hours (Ubi Bene reported).
- 909 selected participants from more than 50,000 applicants (Netflix reported); selection rate is therefore below 1.82%.
- Attendance estimates vary: 10,000 (Publicis Consultants), 20,000 (Netflix) and 24,000 (Ubi Bene).

## Data limitations
Publisher-specific metrics are preserved separately. Attendance estimates are not averaged, video metrics may have different scopes, and impression figures may overlap. Campaign spend and attributable revenue/subscription data are not available, so ROI and CPA are not calculated. The CSV stores 50,000 as the threshold for the applicant count, which the source reports as **more than** 50,000.

## Sources
- https://ubi.fr/en/project/netflix-red-light-green-light-on-the-champs-elysees/
- https://about.netflix.com/en/news/squid-game-season-2-top-10-worldwide-fan-activations-and-experiences-recap
- https://about.netflix.com/fr/news/netflix-and-le-comite-champs-elysees-proposent-un-1-2-3-soleil-legendaire
- https://www.publicis-consultants.fr/projet/netflix-squid-game/
