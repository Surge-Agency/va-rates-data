# va-rates-data

VA disability compensation rates for the **Surge Kit Add-on | VA Disabilities Calculator**.

Every site running the calculator downloads `rates.json` from this repo (daily from November to January, weekly otherwise), so updating it here updates every site within a day. Nothing else needs to change on the sites.

| File | What it is |
|---|---|
| `rates.json` | **The current rates.** The only file sites read. |
| `years/YYYY.json` | A copy of each rate year, kept as the track record. Never edited after the year is over. |

Each rate year also has a tag, `rates-YYYY`, marking the commit that put it live.

## Rate years

VA changes the rates every **December 1**. The `year` in the file is the year the rates are *for*: the rates effective December 1, 2026 are the **2027** rates.

## Yearly update (each December)

1. Open VA's table: <https://www.va.gov/disability/compensation-rates/veteran-rates/>. Wait until the page says the new year and "Effective December 1".
2. Copy every amount into a new `years/YYYY.json` (start from last year's file so the keys stay the same). **Copy VA's amounts; don't add the cost-of-living percentage yourself**, because VA rounds each amount on its own.
3. Check it: compare each amount with last year (they should all rise by about the COLA, small whole-dollar amounts vary a little from rounding), and check that each parent adds the same amount in every row.
4. Copy the new year's file over `rates.json`.
5. Commit, push, and tag: `git tag rates-YYYY && git push origin main rates-YYYY`.
6. Add a line to the log below.
7. On a site: Settings → VA Calculator → **Check rates** should show the site, GitHub and VA.gov matching (after the site's next download, or straight away with Check rates).

### Keys

- `bottom`: 0%, 10% and 20% (flat amounts, no dependents).
- `noChild` / `withChild`, for 30%–100%: `alone`, `withSpouse`, `withSpouseAndOneParent`, `withSpouseAndTwoParent`, `withOneParent`, `withTwoParent` (VA's "Basic monthly rates" rows; in `withChild` each already includes one child), plus the "Added amounts": `minorChild` (each additional child under 18, `withChild` only), `adultChild` (each additional child over 18 in school) and `spouseAid` (spouse receiving Aid and Attendance).

The plugin refuses a file with a missing or non-numeric amount and keeps the last good copy.

## Log

| Rate year | Effective | Updated | Notes |
|---|---|---|---|
| 2027 | December 1, 2026 | December 10, 2026 | 3.6% COLA. VA.gov lists $2,383.83 for 80% with 1 parent (no spouse or children); every other row adds $146 per parent, which would make it $2,323.83. Used VA's published amount; change it if VA corrects the page. |
| 2026 | December 1, 2025 | March 19, 2026 | First version of this file. |
