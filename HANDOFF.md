# HANDOFF: Mirror / Global Unity site

Recovery report, written December 26, 2026. It describes `main` at commit `d7d0b42`.
Nothing on the site was changed to make this report. This file is the only addition.

**How it was checked**
- All 660 commits were listed and every non-merge title was read. All 162 pull requests were listed. All are merged.
- All 28 HTML pages and all 191 Truth Library chart blocks were read.
- All 34 Truth Library sections were opened with real clicks in a browser, at desktop and phone size.
- Every internal link was checked by script.
- The two federal rules were checked at federalregister.gov.
- The numbers inside the chart text were **not** fact-checked. See section 9.

---

## 1. What this project is

A public website that compares what government agencies and leaders **said** with what the **record shows**. It uses charts, plain words and public sources.

| Item | Fact |
|---|---|
| Repo | `avysier18-jpg/global-unity-site` (public) |
| Built with | Plain HTML, CSS and JavaScript. No frameworks. No build step. |
| Names | The site was "Global Unity" and was rebranded "Mirror" in January 2026. Both names still appear. |
| Hosting | Was on Netlify, from `main`. `global-unity.netlify.app` returned **404 "Not Found"** on December 26, 2026. |
| GitHub Pages | Off |
| Netlify config files | None in the repo (no `netlify.toml`, no `_redirects`) |

**Main parts**
- **Truth Library** (`truth-library.html`): 7 rooms, 34 sections, 191 chart blocks
- **Mirror** (`/mirror/`): 4 agencies, law vs. words vs. record
- **You Asked for Proof** (`/you-asked-for-proof/`): 6 layers of explanation
- **Transparency & Evidence** (`transparency-evidence.html`): the way into the documents. **This is where work stopped.**

---

## 2. Timeline

| Month | Commits | What was built |
|---|---|---|
| Nov 2025 | 139 | First upload on Nov 20. Main pages, the story form, `/docs/` folders, the first Room 1 charts and evidence pages. |
| Dec 2025 | 0 | No commits |
| Jan 2026 | 226 | You Asked for Proof, layers 1 to 5 and 1.5. The first four agency Mirror pages. The rebrand to "Mirror". The new `/mirror/` page. |
| Feb 2026 | 256 | Mega menu on all pages. Chart uploads for all rooms. The old gallery pop-ups. The Truth Library redesign. Scroll modals for Rooms 1 to 6. "Follow the Money" added. The Feb 25 revert and same-day restore. |
| Mar 2026 | 39 | Rest of Room 6. All four Room 7 sections. Transparency & Evidence rebuilt and moved to the right. Last site commit: Mar 25 UTC (Mar 24 US Eastern). |

---

## 3. Every page and its status

### Main pages

| Page | What it does | Status |
|---|---|---|
| `index.html` | Home | Works. Story counter is typed in by hand as 0. Says the site launched Nov 20, 2023. |
| `truth-library.html` | 7 rooms of charts | Works. 3 chart images missing. Holds 31 old pop-ups that nothing opens. |
| `transparency-evidence.html` | Links to evidence | Design finished. **All 15 links go to folders with no page.** |
| `mirror/index.html` | 4 agencies compared | Works. NHTSA and DOL facts are out of date. |
| `rising-together.html` | Topics that lead to the form | Works. Each link picks the right category on the form. |
| `add-your-voice.html` | Story form | Page works. Sending needs Netlify. |
| `about.html` | About and safety | Works. Missing the "methods" section that footers link to. |
| `updates.html` | News | Stale. Only two entries, both dated Nov 2023. |
| `our-actions.html` | Actions and timeline | Partly placeholder. The page says its timeline dates are placeholders. Its `/docs/` tiles go to folders with no page. |
| `officials-media.html` | Press contact | **Placeholder email** (`press@placeholder-globalunity.com`). Links to `/docs/`, which has no page. |
| `thank-you.html` | Shown after the form | Works |
| `success-gemini-is-gaslighting.html` | Exact copy of `thank-you.html` | Leftover |

### You Asked for Proof

| Page | Status |
|---|---|
| Layer 1 `/you-asked-for-proof/` | Works. Still says "Mirror system on the right (coming soon)". One empty heading. DOL pop-up is out of date. |
| Layer 1.5 `/layer-1-5/` | Works |
| Layer 2 `/layer-2/` | Works |
| Layer 3 `/layer-3/` | Works. Leftover chat text on line 317: "But Claude is right about one thing". It is titled "Proof Links" but no proof links were found. NHTSA pop-up is out of date and cites the wrong page number. |
| Layer 4 `/layer-4/` | Works. Arguments 41 and 42 cover a topic (the military) that the page's main text does not. |
| Layer 5 `/layer-5/` | **Unfinished.** All 5 image tabs are placeholders. |

### Older Mirror pages (`/truth-library/mirror/`)

The index, `nhtsa-map21/`, `dol-secure2/`, `hhs-publication/` and `treasury-fsoc/` all load. They are older and longer than `/mirror/`. Proof Layer 1 still links to them. The NHTSA and DOL pages are out of date.

### Room 1 evidence pages (`docs/room1/`)

`incentive-machine.html`, `power-loops.html`, `stories-that-steer-us.html`, `systems-vs-individuals.html`, `your-place-in-the-loop.html`. All load. **No page links to them.**

---

## 4. Every room

Folders are inside `docs/roomN/`. To find a modal in the code, search for `scroll-modal-` plus the modal ID.

### Room 1: How It Works (47 blocks)
| Section name | Folder | Modal ID | Blocks |
|---|---|---|---|
| Who benefits — and how | `incentive-machine` | `incentive-machine-scroll` | 9 (1 image missing) |
| How influence circulates | `power-loops` | `power-loops-scroll` | 7 |
| How narratives shape decisions | `stories-that-steer-us` | `stories-steer-scroll` | 15 |
| Structure vs. intent | `systems-vs-individuals` | `systems-individuals-scroll` | 13 |
| Where you connect to the system | `your-place-in-the-loop` | `your-place-loop-scroll` | 3 |

### Room 2: Money & Debt (38 blocks)
| Section name | Folder | Modal ID | Blocks |
|---|---|---|---|
| Why prices outrun paychecks | `inflation-vs-wages` | `inflation-wages-scroll` | 8 |
| What the Fed actually does | `the-feds-real-job` | `feds-real-job-scroll` | 8 |
| Where money comes from | `who-actually-created-money` | `money-creation-scroll` | 6 (2 images missing) |
| Why housing swallows your income | `why-housing-eats-everything` | `housing-eats-scroll` | 8 |
| Who the rules actually protect | `winners-losers-neutral-rules` | `rules-protect-scroll` | 8 |

### Room 3: Congress Over Time (30 blocks)
| Section name | Folder | Modal ID | Blocks |
|---|---|---|---|
| Who Sets the Agenda | `flip-script` | `agenda-scroll` | 8 |
| Majority and Minority | `majority-vs-minority` | `majority-minority-scroll` | 5 |
| Oversight | `oversight` | `oversight-scroll` | 7 |
| What the Bills Do | `reading-between` | `bills-scroll` | 5 |
| Patterns Over Time | `safe-targets` | `patterns-scroll` | 5 |

### Room 4: How Agencies Work (20 blocks)
| Section name | Folder | Modal ID | Blocks |
|---|---|---|---|
| Who Does What | `agencies-do-what` | `who-does-what-scroll` | 4 |
| How Agencies Protect Themselves | `bureaucracies-protect-themselves` | `agencies-protect-scroll` | 4 |
| Good People, Same Results | `good-people` | `good-people-scroll` | 4 |
| Why Things Move Slow | `red-tape` | `red-tape-scroll` | 4 |
| Changing the Rules | `rules-to-change-rules` | `changing-rules-scroll` | 4 |

### Room 5: The Data (20 blocks)
| Section name | Folder | Modal ID | Blocks |
|---|---|---|---|
| Household Debt | `debt-and-household` | `debt-household-scroll` | 4 |
| Where Prices Rise | `inflation-breakdown` | `inflation-breakdown-scroll` | 4 |
| Public Money | `public-money-private-benefit` | `public-money-scroll` | 4 |
| Wages vs Profits | `wages-vs-profits` | `wages-profits-scroll` | 4 |
| Where You Fit | `who-are-you` | `where-you-fit-scroll` | 4 |

### Room 6: The Human Cost (20 blocks)
| Section name | Folder | Modal ID | Blocks |
|---|---|---|---|
| Middle Class Squeeze | `communities-in-middle` | `middle-class-squeeze-scroll` | 4 |
| Family Pressure | `families-under-strain` | `family-pressure-scroll` | 4 |
| Mental Stress | `mental-load` | `mental-stress-scroll` | 4 |
| Working and Behind | `working-and-behind` | `working-behind-scroll` | 4 |
| What Can Change | `turning-pain-into-power` | `turning-pain-into-power-scroll` | 4 |

### Room 7: The Mirror (16 blocks)
| Section name | Folder | Modal ID | Blocks |
|---|---|---|---|
| Promises vs Results | `before-and-after` | `before-and-after-scroll` | 4 (8 images: a chart and a table each) |
| What the Record Shows | `between-words` | `between-words` | 4 |
| What the Law Required | `from-blame-to-diagnosis` | `from-blame-to-diagnosis` | 4 |
| Pattern Across Agencies | `recognizing` | `recognizing` | 4 |

**Total: 34 sections, 191 blocks.**

---

## 5. What broke, what was reverted, what was lost

### The February 25 revert
Commit `b5d137e` undid a large merge. Commit `9216557`, the same day, put the Room 1 to 6 page work back. **Four images never came back:**

| Lost file | Effect today |
|---|---|
| `docs/room1/incentive-machine/median_household_income_2000_2024.png` | Broken image in Room 1 |
| `docs/room2/who-actually-created-money/chart1mN.png` | Broken image in Room 2 |
| `docs/room2/who-actually-created-money/chart5mN.png` | Broken image in Room 2 |
| `docs/room1/incentive-machine/pharma_lobbying_roi.png` | No visible effect. No live section uses it. |

All four are safe in git history at `b5d137e^`. The commit also removed five empty `.gitkeep` files, which does not matter.

To restore the three broken ones later (**not done yet**):
```
git checkout b5d137e^ -- docs/room1/incentive-machine/median_household_income_2000_2024.png docs/room2/who-actually-created-money/chart1mN.png docs/room2/who-actually-created-money/chart5mN.png
```

### Other reverts
| Date | Commit | What happened |
|---|---|---|
| Jan 28 | `1d07d46` | Put back Mirror links that had been removed |
| Feb 2 | `1b69ec0` | Mega menu undone, then added again |
| Feb 2 | `80f2246` | Put back sections removed from the Mirror page |
| Feb 15 | `4e8290e` | One Truth Library redesign undone |
| Mar 24 | `f3936cc` | One Transparency & Evidence version undone, then replaced by `e331c35` |

### Other facts
- **Blank dark screens:** `73a07ff` (Mar 20) fixed how Room 7 modals display. None of the 34 sections is blank now.
- **Branches:** 8 `claude/` branches exist besides `main`. None holds work that is missing from `main`.
- **Old session logs:** none. The only log on this machine is the session that wrote this file.

---

## 6. Broken things, most important first

1. **The site is offline.** The Netlify address returns 404. The story form also needs Netlify to work.
2. **The NHTSA facts are wrong in 3 places.** They say no final rule exists. One came out January 3, 2025. See finding 13.
   - `mirror/index.html`, `truth-library/mirror/nhtsa-map21/index.html`, `you-asked-for-proof/layer-3/index.html`
3. **The DOL facts are out of date in 3 places.** The proposed rule is public. See finding 14.
   - `mirror/index.html`, `truth-library/mirror/dol-secure2/index.html`, `you-asked-for-proof/index.html`
4. **All 15 Transparency & Evidence links lead to folders with no page.** Many PDFs do exist, but in folders with other names (list below).
5. **3 broken chart images** in Rooms 1 and 2. Easy to restore.
6. **Some chart text disagrees with itself or its chart.** See section 9.
7. **Placeholder press email** on `officials-media.html`.
8. **Leftover chat text** in Proof Layer 3, line 317.
9. **Proof Layer 5** has 5 placeholder image tabs.
10. **Phone headings run together** in Truth Library and Transparency & Evidence, such as "HUMANIMPACT" and "HOW ITWORKS". The phone style hides the line break and leaves no space.
11. **"Methods & Sources" footer links** on 15 pages go to `about.html#methods`, which does not exist.
12. **`our-actions.html`** has placeholder dates and links to folders with no page.
13. **Dates do not match:** footer years, and the 2023 launch date.
14. **Links that start with `/`** would break on GitHub Pages.
15. **Clean-up only:** 31 old pop-ups, the duplicate thank-you page, 6 duplicate charts in the main folder (`chart1m.png` to `chart6m.png`), a `.DS_Store` file, and an outdated `AGENTS.md`.

**Where the evidence PDFs really are**

| The page links to | Files are in |
|---|---|
| `/docs/congress/flip-tables/` | `docs/congress/senate-flips-tables/` |
| `/docs/congress/heatmaps/` | `docs/congress/narrative-heatmaps/` |
| `/docs/congress/scripts/` | `docs/congress/script-soundbite/` |
| `/docs/human-impact/testimonies/` | `docs/human-impact/cost-of-living/` |
| `/docs/human-impact/case-studies/` | `docs/human-impact/case-studies-stories/` |
| `/docs/human-impact/health/` (does not exist) | `docs/human-impact/stress-health-stability/` |
| `/docs/agencies/profiles/` | `docs/agencies/agency-power/` |
| `/docs/agencies/apa-filings/` | `docs/agencies/apa-records/` |
| `/docs/agencies/program-outcomes/` | `docs/agencies/pogram-outcomes/` (the folder name has a typo) |
| `/docs/meta/methods/` | `docs/meta/methodology-notes/` |

These pairs were matched by folder and file name. The owner should confirm them.

---

### The 14 findings

| # | Result | Details |
|---|---|---|
| 1 | **Confirmed** | 7 rooms, 34 sections, 191 blocks. All 34 opened and closed with real clicks on desktop and phone. |
| 2 | **Confirmed** | All 191 blocks have all four parts. |
| 3 | **Confirmed** | All four Room 7 names match those folders. |
| 4 | **Confirmed** | `/mirror/` covers all four agencies. Older copies are in `/truth-library/mirror/`. |
| 5 | **Confirmed** | All six layers exist. Layer 5 is unfinished. |
| 6 | **Confirmed** | Same style as Truth Library. The five sections sit on the right. The top title is centered. |
| 7 | **Confirmed** | All four files were deleted by `b5d137e` and exist in `b5d137e^`. **The page does not show the old pharma chart.** `C3_Pharma_ROI_Chart.png` is only in an old pop-up nothing opens, and on an evidence page nothing links to. |
| 8 | **Confirmed in code** | All 14 other folders exist but have no `index.html`. `/docs/human-impact/health/` does not exist. The live 404 could not be tested because the site is offline. |
| 9 | **Confirmed** | 31 old pop-ups, and nothing opens them. **Before deleting:** the Civic Pathways guide (complaints, FOIA, public comments) and 25 charts can only be seen there on this page. |
| 10 | **Confirmed** | The two files are identical. |
| 11 | **Confirmed** | 2023: About, Updates. 2026: Truth Library, Transparency & Evidence, all Proof layers. 2025: all other pages with a footer year. The 2023 launch date is also on the home page. The repo starts Nov 20, 2025. |
| 12 | **Confirmed, with one detail** | Room 7 images do not start with `/`. Images in Rooms 1 to 6 do. The form uses Netlify Forms. |
| 13 | **Confirmed: the site is out of date** | See below. |
| 14 | **Confirmed, with one correction** | "Not yet public" is on the older DOL page and in Proof Layer 1. The main `/mirror/` page says only that the proposed rule was sent to OMB. All three need an update. |

**Finding 13, NHTSA rear seat belt reminders (from federalregister.gov)**
- Proposed rule: September 7, 2023, **88 FR 61674**. The site says "August 2023", and Layer 3 cites "88 Fed. Reg. 57603". Neither matches.
- **Final rule: January 3, 2025, 90 FR 390**
- Effective date moved to March 20, 2025: 90 FR 9610
- **Interim final rule: April 6, 2026, 91 FR 17144.** It moves the compliance date to September 1, 2028, with one more year for some makers. Comments closed May 21, 2026.
- Still true: the final rule came more than nine years after the October 2015 deadline shown on the site.

**Finding 14, DOL paper statements (from federalregister.gov)**
- Request for information: August 11, 2023, 88 FR 54511. The site is right about this.
- **Proposed rule: February 25, 2026, 91 FR 9213** (RIN 1210-AC27). Comments closed **April 27, 2026**.
- No final rule was listed under that number on December 26, 2026.

---

## 7. Where we stopped, and the next 5 steps

**Place:** Transparency & Evidence > 01 Monetary & Economic > Inflation vs Wages Data

- 8 charts are in `docs/monetary/inflation-wages-data/`. No page uses them.
- 8 charts are in `docs/monetary/housing-burden/`. No page uses them. Four of them (2, 4, 7 and 8) include local North Carolina data.
- The dropdown item now links to `/docs/monetary/`, which has no page.
- The written text for this section is **not in the repo**. The owner has it.

### Warning: the chart numbers in the plan do not match the files
Each file was opened and its title read. Only chart1 and chart5 match the plan.

| Order | Topic in the plan | Number in the plan | **Correct file** |
|---|---|---|---|
| 1 | Borrowing rates | chart1 | **chart1.png** |
| 2 | Housing affordability | chart3 | **chart7.png** |
| 3 | Student loans | chart2 | **chart8.png** |
| 4 | Debt service | chart8 | **chart2.png** |
| 5 | Interest vs income | chart7 | **chart3.png** |
| 6 | Fed balance sheet | chart6 | **chart4.png** |
| 7 | Reverse repo | chart5 | **chart5.png** |
| 8 | Treasury account | chart4 | **chart6.png** |

Match each piece of text to its **chart title**, not its number.

Two more things to know:
- `chart3.png` (interest vs income) is hard to read. Interest and the ratio look like flat lines next to income.
- The two folders disagree on housing affordability. For mid-2022, one chart shows about 105 and the other about 98.

**Housing-burden charts:** 1 rent-to-income, 2 rent index, 3 income needed vs actual, 4 home price index, 5 housing affordability, 6 years of income to buy a home, 7 rent growth, 8 investor ownership.

### Next 5 steps
1. **Get the site online again.** Check the Netlify account, or choose a new host. The owner must do this.
2. **Restore the 3 missing images** (command in section 5).
3. **Fix the NHTSA and DOL facts** on all the pages listed in section 6.
4. **Build the Inflation vs Wages Data modal.** Paste the text, match it to the table above, recheck every number, copy a working Truth Library modal, and test it in a browser.
5. **Do the housing-burden charts next**, then the other dropdown items, one at a time.

---

## 8. Work rules and design rules

### Work rules
- One section at a time, in order.
- Check every number with a federal or peer-reviewed source **before** writing.
- 5th grade reading level. Neutral tone. Let the data talk.
- People should know where to click without being told.
- Folder names are **not** display names.
- Copy a working section and adapt it. Do not invent new styles.
- Test modals in a real browser before pushing.
- Never push to `main`. Use a branch and a pull request, and always give the PR link.
- The repo is public. No personal information, legal case details or passwords.

### Design rules
| Use | Color |
|---|---|
| Background | `#0a192f` |
| Second background | `#112240` |
| Accent (teal) | `#64ffda` |
| Text | `#ccd6f6` |
| Muted text | `#8892b0` |

Plain HTML, CSS and JavaScript only.

### How a scroll modal works
- The dropdown button calls `openScrollModal('ID')`.
- That opens the element whose id is `scroll-modal-ID`.
- Each `.chart-block` holds, in order: `chart-hook`, `chart-image`, "What You're Seeing" (`chart-explanation`), "Why It Matters" (`chart-connection`), "Follow the Money" (`chart-follow-money`).
- Blocks start faded and get the class `visible` as you scroll. If that script does not run, the modal looks dim or blank.
- CLOSE and the Escape key both close it.
- `transparency-evidence.html` has **no modal code yet**. Its styles and script must be copied from `truth-library.html`.

`AGENTS.md` is outdated. It describes the old pop-ups and pages that do not exist. Trust the code.

---

## 9. NOT CONFIRMED

### Questions for the owner
1. Is the Netlify site deleted, paused or renamed? Is there a new address?
2. Did the site really launch in November 2023, before this repo existed?
3. What is the real press email?
4. Should the public name be "Mirror", "Global Unity" or both?
5. Should Civic Pathways and the 25 hidden charts come back, or can they go?
6. Are the PDF folder matches in section 6 right?
7. For the new modal, do you want the plan's topic order with the corrected files?
8. Were stories sent through the form saved anywhere outside Netlify?

### Could not be checked
- The live site, live 404 pages and form sending, because the site is offline.
- Whether any stories were received.
- HHS and Treasury facts on the Mirror pages. They were read but not checked against sources.
- **All numbers in the 191 chart blocks.** They were read but not checked against sources.
- The numbers in the 16 unused charts.
- The contents of the PDFs in `/docs/`.

### Chart text that needs a second look
These were found by reading. The correct numbers are NOT CONFIRMED.

| Where | Problem |
|---|---|
| Rooms 1, 2 and 7 | Investor share of home buying is given as about 20%, 13% and 25%. |
| Room 1 | Small-donor share is given as 16%, about 20% and 23%. |
| Room 1, food benefits block | The percentages add up to more than 100%. |
| Room 1, How influence circulates, block 5 | The hook "A lie reaches 1,500 people 6 times faster" is unclear. |
| Room 2, Why prices outrun paychecks, block 1 | The chart shows wages above overall prices. The section name says the opposite. |
| Room 2, housing permits block | The text says its own chart does not match Census data. |
| Room 2, Where money comes from | The text says real figures differ from the charts. |
| Room 3, What the Bills Do, blocks 4 and 5 | The text says the chart numbers are wrong or least accurate. |
| Room 3, Patterns Over Time, block 2 | The text says drug company and bank numbers are too low on the chart. |
| Rooms 3 and 4 | Failed Pentagon audits are given as both 7 and 8 in a row. |
| Room 4, How Agencies Protect Themselves, block 3 | OSHA silica rule: 19 years in the hook, 10 years in the chart text. |
| Room 4 | Medicare Advantage denial appeals: 1% and 75% in one block, 10% and 82% in another. |
| Room 4, Changing the Rules, block 1 | Industry sent 81% of comments. That comes from one study of EPA air rules, but the hook says "major regulations". |
| Room 5, Household Debt, block 3 | The hook says "exceed $3.5 trillion". The three numbers in the text add up to about $3.48 trillion. |
| Room 5, Public Money, block 1 | "Four companies", but the first bar is five companies together. |
| Room 5, Where You Fit, block 4 | $234,769 divided by $18,855 is about 12, but the text gives a ratio of 5.8. |
| Room 6, Family Pressure, block 3 | The hook says student debt is more than credit cards and auto loans together. Room 5 lists $1.21 and $1.66 trillion for those, which is more than $1.77 trillion. |
| Room 6, Working and Behind, block 2 | The hook says "over $3,500 a month". The text says over $4,000. |
| Room 7, What the Record Shows, block 3 | The text says 46 to 53 percent cost overruns mean "nearly twice" the price. They mean about one and a half times. |

**Tone:** some lines are not neutral, such as "Outrage is not a bug. It is the product." and "Keeping people sick is more profitable than keeping people healthy."

**Sources:** only 7 sections have a separate "Sources" line: all of Room 7, plus Mental Stress, Working and Behind, and What Can Change. The rest name sources in the text or not at all.

---

## 10. Paste this into a new chat

```
I'm continuing work on my website. Read HANDOFF.md in the repo first. If it
is not on main yet, look for it in the open pull request.

Repo: avysier18-jpg/global-unity-site (public). Plain HTML, CSS, JS. No frameworks.
The site compares what agencies said with what the record shows.

Working: Truth Library (7 rooms, 34 sections, 191 chart blocks), Mirror page
(NHTSA, DOL, HHS, Treasury), You Asked for Proof (layers 1, 1.5, 2, 3, 4, 5).

Fix first:
1. The site is offline. global-unity.netlify.app returned 404 on Dec 26, 2026.
2. Restore 3 lost chart images from commit b5d137e^ (command in HANDOFF.md).
3. NHTSA is out of date: final rule Jan 3, 2025 (90 FR 390), interim final
   rule Apr 6, 2026 (91 FR 17144).
4. DOL is out of date: proposed rule Feb 25, 2026 (91 FR 9213), comments
   closed Apr 27, 2026.

Where we stopped: Transparency & Evidence > 01 Monetary & Economic >
Inflation vs Wages Data. Build a scroll modal like Truth Library. Correct
files, in order: chart1 borrowing rates, chart7 housing affordability,
chart8 student loans, chart2 debt service, chart3 interest vs income,
chart4 Fed balance sheet, chart5 reverse repo, chart6 Treasury account.
I will paste the text. Recheck every number first.

Rules: one section at a time. Verify numbers with federal or peer-reviewed
sources before writing. 5th grade reading level. Neutral tone. Copy a working
section, don't invent styles. Colors: #0a192f, #64ffda, #ccd6f6. Test modals
in a real browser. Never push to main. Always give me the PR link. If you
can't confirm something, say so and ask me.
```
