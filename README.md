# AI⁴Methane

A project site for **AI⁴Methane**, a Collaborative Organization — *Advance understanding of Global Methane Sources/Sinks using Knowledge-guided AI*.

- **Resources:** [GitHub – AI for Natural Methane](https://cu-esiil.github.io/AI-for-Natural-Methane/)

## Run locally

Open `index.html` in a browser, or use a local server:

```bash
# Python
python3 -m http.server 8080

# Node (npx)
npx serve .
```

Then visit `http://localhost:8080` (or the port shown).

## Structure

- `index.html` — Home page: hero, challenge, leadership team, collaborative-team map, sectors, workshops, outputs, footer
- `team-members.html` — Full working-group table (name, position, institution). Starts from `team_members.json` and applies members added or updated with the page's password-protected form (stored in the **Members** tab of the Google Sheet; new members also appear on the home-page map)
- `survey.html`, `expertise.html`, `expertise.css`, `expertise-config.js` — Member expertise survey and searchable directory (also summarized on the home page)
- `expertise-backend/Code.gs` — Google Apps Script that stores survey responses in a Google Sheet; see `SETUP-expertise.md`
- `opportunities.html` — Member-posted funding/research opportunities; uses the same Apps Script endpoint and password, and removes expired posts automatically
- `styles.css` — Dark theme, Cormorant Garamond + Outfit, teal accents
- `script.js` — Header scroll state and scroll-in reveal animations
- `agu26.html` — AI⁴Methane member presentations at AGU26 (searchable table; data embedded in the page)
- `awards.html` — Awards page (Impact Award, Futures Award); add winners by copying an award block
- `images/team/`, `images/workshops/`, `images/awards/` — Portraits, workshop photos, award-winner photos

## Updating team data

**Day to day:** use the form on the team page (password `AI4Methane`). Entering an existing name updates that person's position, institution or email; a new name adds a member. Changes go to the **Members** tab of the Google Sheet (emails stay private there). To remove or correct a website entry, edit or delete its row in that tab.

**Original roster:** the starting list lives in `WG Member Contact 2025 web.xlsx` (columns B=Email, C=Name, D=Position, E=Affiliation). After editing it, regenerate the JSON the site reads:

```bash
pip install openpyxl geopy
python3 build_team_members.py       # -> team_members.json (emails are not published)
python3 build_participants_map.py   # -> participants_map_data.json
```

Map locations come from the `KNOWN` table in `build_participants_map.py`. A new affiliation not in that table is geocoded automatically; check where it lands and add it to `KNOWN`.
