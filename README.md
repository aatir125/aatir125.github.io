# Free US Calculators — GitHub Pages site

Site: https://aatir125.github.io
Repo: `aatir125.github.io` (public)

## Files
- `index.html` — home page with links to all 5 tools
- `styles.css` — shared stylesheet
- `salary-after-tax.html` — US salary after tax (2026 federal brackets, single + married filing jointly, FICA, optional state rate)
- `mortgage-calculator.html` — monthly payment + total interest + yearly payoff schedule
- `dog-age-calculator.html` — dog years to human years by size
- `hourly-to-salary.html` — hourly wage to annual / monthly / weekly pay
- `compound-interest.html` — compound growth with monthly contributions

All tools are plain HTML + CSS + JavaScript. No build step, no server, no tracking, no sign-up.

## How to publish (only after Aria approves)
1. On GitHub, create a **public** repository named exactly `aatir125.github.io`.
2. Upload all files in this folder to the repository's `main` branch (root of the repo, not a subfolder).
3. Go to repo **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main → /(root) → Save**.
4. Wait a few minutes — the site goes live at https://aatir125.github.io

## Notes
- Salary calculator uses 2026 IRS federal brackets and standard deductions
  (single $16,100; married filing jointly $32,200), Social Security wage base
  $184,500, Medicare 1.45% + 0.9% additional over $200k single / $250k MFJ.
  State tax is an optional manual rate — state rules vary too much to hard-code.
- Every page carries a "for education only, not financial or tax advice" note.
