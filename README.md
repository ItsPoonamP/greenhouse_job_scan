# Greenhouse Job Matcher

A single JavaScript file you paste into your browser console on a Greenhouse page. It reads the jobs on the page, scores each one against your profile, and shows a ranked list with clickable links. You then apply however you like.

- No install, no build step, no API keys.
- Does **not** log in, click "Apply", or submit anything.
- Your profile never leaves your browser. The only network requests go to Greenhouse's public job-board API or to pages on the site you are already viewing.

> The default profile is an example (entry-level ML / data / AI roles, India locations). Edit the `CONFIG` section to make it yours. See [Customize](#customize).

## What it works on

| Page | How it reads jobs |
|---|---|
| `my.greenhouse.io/jobs...` (job-seeker portal search page) | Reads the job cards on screen, ranks them by title, then fetches full descriptions for the best matches |
| `boards.greenhouse.io/<company>` and `job-boards.greenhouse.io/<company>` (company boards) | Pulls every job from Greenhouse's public job-board API. If the page blocks that request, it reads the page's job links instead |

## Quick start

1. Open a Greenhouse page from the table above.
   - On `my.greenhouse.io`, use the **job search** page (not the dashboard), apply your filters (keywords, location), and **scroll to load more results**. Only cards that are loaded on screen are seen.
2. Open DevTools: `F12` (or `Cmd+Option+I` on macOS) and go to the **Console** tab.
3. Make sure the context dropdown at the top-left of the Console says **top**.
4. Open `jobmatch-greenhouse.js`, copy all of it, paste it into the Console, and press Enter.
   - Chrome and Firefox may block pasting at first. Type `allow pasting` and press Enter, then paste again.
5. A panel appears in the top-right of the page with ranked jobs. The same results are printed as a table in the console and saved in `window.__jobMatches`. Use **Copy CSV** in the panel to export them.

Run it once per search term (for example "machine learning", then "data scientist").

> **Security:** only paste console code you have read and understand. This file is plain, readable JavaScript with no obfuscation and no external services. Read it first.

## How the score works (0-100)

| Part | Max | What it looks at |
|---|---|---|
| Title fit | 35 | Target role keywords in the job title (ML, AI, data scientist, NLP, ...) |
| Skill overlap | 40 | Weighted skills from your profile found in the description. Common requirements you *don't* have (Kubernetes, Java, AWS, ...) lower the score slightly and are shown as "Missing" |
| Seniority fit | 15 | Years of experience required, entry-level wording, and title level |
| Location | 10 | Your preferred cities, or remote roles that are open to your country |
| Penalties | | Deal-breakers (for example "security clearance", "US citizen") and "PhD required" |

Roles that ask for more experience than you have are capped: 3 years, 70; 4 years, 55; 5+ years or a senior title, 35.

### Experience parsing

The script looks for every "N years" mention and works out which ones are real candidate requirements:

- Understands digits and words (`3`, `three`), ranges (`3-5`, `1 to 3`), `3+`, `yrs`, "minimum", "at least".
- Ignores company history ("for over 10 years"), equity vesting, "founded 8 years ago", and "up to 3 years".
- Treats mentions under "Preferred qualifications", "nice to have", or "is a plus" as optional.
- Uses the strictest *required* figure, so "5+ years in software, 2+ years in ML" counts as 5.
- Treats titles like "Engineer III/IV" as 4+ years and "II" as 2+ years.

Each result shows the parsed **Experience** value and the snippet it came from, so you can check the parsing at a glance.

## Customize

Everything you are likely to change is between `// ===== CONFIG START =====` and `// ===== CONFIG END =====` at the top of the script:

| Setting | What it does |
|---|---|
| `CONFIG.TOP_N`, `CONFIG.MIN_SCORE` | How many results to show, and the lowest score to display |
| `CONFIG.DETAIL_MAX` | `my.greenhouse.io` only: how many full descriptions to fetch (keep it modest) |
| `SKILLS` | Your skills as `[label, weight, regex]`. Higher weight means it matters more |
| `GAPS` | Common requirements you don't have. They lower the score slightly |
| `TITLE_STRONG`, `TITLE_MEDIUM`, `TITLE_NEGATIVE` | Target role keywords, weaker matches, and titles to penalize |
| `SENIOR_TITLE`, `ENTRY_TITLE`, `ENTRY_TEXT` | Seniority and entry-level wording |
| `LOC_HOME`, `LOC_INDIA_OTHER`, `NON_INDIA` | Preferred cities, other acceptable regions, and regions that make "remote" ineligible. Change these for your own country |
| `DEAL_BREAKERS`, `PHD_REQUIRED` | Phrases that push a job down |

The scoring logic is pure JavaScript between `// ===== SCORING START =====` and `// ===== SCORING END =====`, so you can copy it into Node to test it.

## Troubleshooting

| Message | What it means / fix |
|---|---|
| `You are running inside an embedded frame` | Set the Console context dropdown (top-left) to **top** and paste again |
| `No job cards found` (my.greenhouse.io) | Open the job **search** page (not the dashboard), let results load, scroll, and run again. If cards are still not found, the page layout may have changed. Open an issue and include the HTML of one job card (right-click a card, Inspect, copy outer HTML) |
| `Connecting to ... violates the following Content Security Policy` | The page blocks requests to the job-feed API. On company boards the script falls back to reading page links automatically. On `my.greenhouse.io` it only talks to the page you are on, so this should not occur |
| `This version only works on Greenhouse pages` | Open a Greenhouse page first |
| Panel doesn't appear | Check the console table and `window.__jobMatches`. Some pages restrict injected styling |
| Scores look off | Check the Experience value and the skills listed, then tune `SKILLS`, `GAPS` and the title lists |

## Limitations

- **Keyword and rule-based scoring.** It is good for shortlisting, but it is not real language understanding and will miss subtle context.
- **Page layouts change.** The `my.greenhouse.io` card detection is heuristic and may need small selector fixes if Greenhouse changes its markup.
- **Only what's loaded.** On the search page it only sees the cards currently loaded. Scroll or paginate first.
- **Some descriptions can't be read.** If a job's description can't be fetched, that job is scored on its title and card text only.
- **Be considerate.** It reads pages at a gentle pace. Keep `DETAIL_MAX` modest, and respect the terms of the sites you use.

## Project layout

```
jobmatch-greenhouse.js   # the script you paste into the console
README.md
```

## Contributing

Issues and pull requests are welcome, especially fixes for changed page layouts and better title and skill lists for other fields. Please don't include personal details such as resumes or contact info in issues.

## License

Add a license of your choice (for example MIT) before publishing.
