---
domain: 01-federal-economic
topic: category-draws-history
status: verified
last_verified: 2026-12-01
confidence: H
review_every_days: 30
sources:
  - https://www.canada.ca/en/immigration-refugees-citizenship/news/notices/express-entry-updates-top-researchers-continue-contributing-canada-innovation-ecosystem.html
  - https://www.canada.ca/en/immigration-refugees-citizenship/corporate/mandate/policies-operational-instructions-agreements/public-policies/remove-barriers-researchers-express-entry.html
  - https://www.canada.ca/en/immigration-refugees-citizenship/corporate/mandate/policies-operational-instructions-agreements/ministerial-instructions/express-entry-rounds.html
  - https://www.canada.ca/content/dam/ircc/documents/json/ee_rounds_123_en.json
  - https://www.canada.ca/en/immigration-refugees-citizenship/services/immigrate-canada/express-entry/rounds-invitations/category-based-selection.html
  - https://www.canada.ca/en/immigration-refugees-citizenship/news/2026/02/canada-prioritizes-top-talent-in-2026-immigration-express-entry-categories.html
  - https://www.canada.ca/en/immigration-refugees-citizenship/news/2026/02/attracting-the-worlds-best-talent-to-fill-canadas-labour-gaps-and-build-our-economy.html
---
# Category-based selection and draw history

## Must cover
- 2026 categories (new, renewed, removed) and 12-month experience rule
- Draw log 2025-2026: date, type, ITAs, minimum CRS
- Trends; post-Nov 3 cut-offs once observed

## Current rules

### 2026 categories (announced 2026-02-18)
| Category | Status 2026 | Experience rule |
|---|---|---|
| French-language proficiency | Renewed | NCLC 7 all four abilities |
| Healthcare and social services | Renewed | 12 months in an eligible occupation, last 3 yrs (Canada or abroad) |
| Trades | Renewed | 12 months, last 3 yrs |
| STEM | Renewed (first 2026 round #456 on 2026-11-26) | 12 months, last 3 yrs |
| Education | Renewed (no 2026 round held) | 12 months, last 3 yrs |
| Transport | **New** | 12 months, last 3 yrs |
| Physicians with Canadian work experience | **New** (announced Dec 2025) | 12 months **in Canada** |
| Senior managers with Canadian work experience | **New** | 12 months **in Canada** |
| Researchers with Canadian work experience | **New** (no round held) | 12 months **in Canada** |
| Skilled military recruits | **New** | CAF job offer; 10-yr foreign service record; 2-yr post-secondary |
- Renewed categories: experience requirement raised from **6 months to 12 months** (backgrounder).
- Healthcare page wording (IRCC 2026-10-16, read 2026-11-09): 12 months full-time or equivalent in the past 3 years, need not be continuous, **in a single listed occupation, no matter the primary occupation**, in Canada or abroad. Months across different NOCs don't combine.
- **STEM list (IRCC page 2026-10-16, read 2026-11-09) does not include 21231 or 21232:** only 20011, 21220, 21300, 21301, 21310, 21321, 21331, 22300, 22301, 22310, 63100. 21231 and 21232 sit in the 1.5x high-wage level (job offer +70). Education list includes 41220, 41221.
- **Agriculture and agri-food**: not in the 2026 list. Last agri-food round in the feed was 2024-02-16 (#285). Treat as dropped.
- No per-category targets published. All ITAs fall within the Levels Plan; extra categories don't add ITAs.

### 2026 category NOC lists (stored)
- Full list: `templates/ee/category-nocs.csv` (95 rows). Columns: category, noc, title, teer, note, page_modified, read_date.
- Source: IRCC category-based selection page, page details date **2026-10-16**, read **2026-11-17** (H). All categories are on that single page; IRCC has no separate per-category eligibility pages.
- Check a NOC: `python3 scripts/category_check.py NOC`

| Category (IRCC wording) | NOCs | Experience rule |
|---|---|---|
| Healthcare and social services occupations | 37 | 12 months, past 3 yrs, Canada or abroad |
| Science, Technology, Engineering and Math (STEM) occupations | 11 | 12 months, past 3 yrs, Canada or abroad |
| Trade occupations | 25 | 12 months, past 3 yrs, Canada or abroad |
| Education occupations | 5 | 12 months, past 3 yrs, Canada or abroad |
| Transport occupations | 4 | 12 months, past 3 yrs, Canada or abroad |
| Physicians with Canadian work experience | 3 (31100, 31101, 31102) | 12 months, past 3 yrs, **in Canada** |
| Senior managers with Canadian work experience | 4 (00012-00015) | 12 months, past 3 yrs, **in Canada** |
| Researchers with Canadian work experience | 1 (41200) since 2026-11-18; 41201 removed | 12 months, past 3 yrs, **in Canada** |
| Skilled military recruits | 3 (40042, 42102, 43204) | No experience test. FSMA with 10+ yrs continuous foreign service, a CAF offer of 3+ yrs, and a 2-yr+ post-secondary credential |
| French-language proficiency | none (1 placeholder row) | NCLC 7 in all four abilities; no NOC |
- **Researchers change (IRCC notice 2026-11-18) (H):** NOC 41201 (post-secondary teaching and research assistants) "will no longer be eligible" for the researchers category; only 41200 (university professors and lecturers) remains. Canadian 41200 experience and job offers paid by Canadian entities through stipends, grants, bursaries or scholarships now count toward CEC and FSW experience requirements and earn CRS points. No separate effective date (notice dated 2026-11-18), no transition wording, nothing on existing ITAs; IRCC tells candidates to update their profile. **Legal basis located 2026-12-01:** "Temporary public policy to remove barriers to permanent residence for researchers with work experience in Canada", dated 2026-11-17 on the IRCC public policies index (index modified 2026-11-18); policy text not yet read in full (H for existence). Unknown: whether the category page and the MI are amended yet, and how stipend-paid experience is proved (no instructions found).
- **Experience (since 2026-02-18; renewed categories went from 6 to 12 months):** 12 months full-time or equal part-time within the past 3 years, in **one** listed occupation. The IRCC page says the experience "does not need to be continuous", so don't describe it as "12 months continuous".
- STEM includes 63100 (Insurance agents and brokers, TEER 3). This was re-confirmed on 2026-11-17 and is not a data error. Trades includes 63201 (Butchers) and 22303 (Construction estimators). Transport is the four aviation/automotive NOCs only: 72404, 72600, 22313, 72410.
- Physicians: the page adds no licensing or practice-ready condition beyond "meet all requirements in the instructions for that round". Read the round's ministerial instructions.

### 2026 draw log (IRCC rounds JSON; #389-#456)
| # | Date | Type | ITAs | Min CRS |
|---|---|---|---|---|
| 456† | 2026-11-26 | STEM (2026-Version 3) | 600 | 547 |
| 455† | 2026-11-25 | French (2026-Version 2) | 6,000 | 401 |
| 454† | 2026-11-23 | PNP | 1,999 | 673 |
| 453 | 2026-10-28 | Transport | 150 | 477 |
| 452 | 2026-10-27 | French | 5,000 | 407 |
| 451 | 2026-10-26 | PNP | 792 | 761 |
| 450 | 2026-10-16 | French | 5,000 | 435 |
| 449 | 2026-10-15 | CEC | 2,500 | 519 |
| 448 | 2026-10-13 | PNP | 752 | 772 |
| 447 | 2026-10-01 | Trades | 3,500 | 476 |
| 446 | 2026-09-29 | CEC | 2,000 | 518 |
| 445 | 2026-09-28 | PNP | 733 | 725 |
| 444 | 2026-09-16 | Senior managers | 250 | 389 |
| 443 | 2026-09-15 | CEC | 2,000 | 519 |
| 442 | 2026-09-14 | PNP | 576 | 734 |
| 441 | 2026-09-04 | Healthcare | 3,500 | 475 |
| 440 | 2026-09-03 | Physicians | 229 | 198 |
| 439 | 2026-09-01 | CEC | 2,000 | 521 |
| 438 | 2026-08-31 | PNP | 562 | 697 |
| 437 | 2026-08-19 | French | 5,000 | 382 |
| 436 | 2026-08-18 | CEC | 1,000 | 523 |
| 435 | 2026-08-17 | PNP | 442 | 760 |
| 434 | 2026-08-07 | Transport | 300 | 470 |
| 433 | 2026-08-06 | French | 5,000 | 391 |
| 432 | 2026-08-05 | CEC | 3,000 | 516 |
| 431 | 2026-08-04 | PNP | 507 | 768 |
| 430 | 2026-07-23 | Skilled military | 4 | 368 |
| 429 | 2026-07-22 | French | 5,000 | 399 |
| 428 | 2026-07-21 | CEC | 2,000 | 516 |
| 427 | 2026-07-20 | PNP | 511 | 744 |
| 426 | 2026-07-10 | Senior managers | 500 | 392 |
| 425 | 2026-07-09 | French | 5,000 | 420 |
| 424 | 2026-07-07 | CEC | 2,000 | 517 |
| 423 | 2026-07-06 | PNP | 534 | 708 |
| 422 | 2026-06-25 | Healthcare | 4,000 | 475 |
| 421 | 2026-06-24 | Physicians | 271 | 223 |
| 420 | 2026-06-23 | CEC | 4,000 | 516 |
| 419 | 2026-06-22 | PNP | 955 | 730 |
| 418 | 2026-05-28 | French | 4,500 | 409 |
| 417 | 2026-05-27 | CEC | 3,000 | 518 |
| 416 | 2026-05-25 | PNP | 334 | 805 |
| 415 | 2026-05-11 | PNP | 380 | 798 |
| 414 | 2026-04-29 | French | 4,000 | 400 |
| 413 | 2026-04-28 | CEC | 2,000 | 514 |
| 412 | 2026-04-27 | PNP | 473 | 795 |
| 411 | 2026-04-15 | French | 4,000 | 419 |
| 410 | 2026-04-14 | CEC | 2,000 | 515 |
| 409 | 2026-04-13 | PNP | 324 | 786 |
| 408 | 2026-04-02 | Trades | 3,000 | 477 |
| 407 | 2026-03-31 | CEC | 2,250 | 509 |
| 406* | 2026-03-30 | PNP | 356 | 802 |
| 405* | 2026-03-18 | French | 4,000 | 393 |
| 404* | 2026-03-17 | CEC | 4,000 | 507 |
| 403* | 2026-03-16 | PNP | 362 | 742 |
| 402* | 2026-03-05 | Senior managers | 250 | 429 |
| 401* | 2026-03-04 | French | 5,500 | 397 |
| 400* | 2026-03-03 | CEC | 4,000 | 508 |
| 399* | 2026-03-02 | PNP | 264 | 710 |
| 398* | 2026-02-20 | Healthcare | 4,000 | 467 |
| 397* | 2026-02-19 | Physicians | 391 | 169 |
| 396* | 2026-02-17 | CEC | 6,000 | 508 |
| 395* | 2026-02-16 | PNP | 279 | 789 |
| 394* | 2026-02-06 | French | 8,500 | 400 |
| 393* | 2026-02-03 | PNP | 423 | 749 |
| 392* | 2026-01-21 | CEC | 6,000 | 509 |
| 391* | 2026-01-20 | PNP | 681 | 746 |
| 390* | 2026-01-07 | CEC | 8,000 | 511 |
| 389* | 2026-01-05 | PNP | 574 | 711 |
\* Rows #389-#406 re-verified directly against the IRCC JSON on 2026-11-07 (H). Tie-break timestamps are in the feed.
† **New CRS** (MI 2026-1, from 2026-11-03). Read from the IRCC JSON 2026-12-01 (H). Not comparable with the old-CRS rows below them.

**2026 summary (68 rounds):**
- Rounds by type: PNP 22, CEC 18, French 13, Healthcare 3, Physicians 3, Senior managers 3, Trades 2, Transport 2, STEM 1, Military 1. **No general (all-program) or FSW-only rounds.**
- Old-CRS min ranges (#389-#453): PNP 697-805; CEC 507-523; French 382-435; Healthcare 467-475; Trades 476-477; Transport 470-477; Senior managers 389-429; Physicians 169-223; Military 368.
- New-CRS cut-offs so far (#454-#456): PNP 673; French 401; STEM 547.

**2025 summary (58 rounds, #331-#388):**
- Rounds by type: PNP 24, CEC 15, French 9, Healthcare 7, Education 2, Trades 1
- Min CRS ranges: PNP 667-855; CEC 515-547; French 379-481; Healthcare 462-510; Education 462-479; Trades 505
- No STEM or agri-food rounds

### Post-Nov 3, 2026
- No rounds from 2026-10-29 to 2026-11-07 (recalculation pause of up to 2 weeks). **All cut-offs above are on the OLD CRS.** Don't compare post-Nov 3 scores directly, because job-offer and CWE points shift scores.
- **Checked 2026-11-08 (IRCC JSON, raw text):** latest round is still **#453 (2026-10-28)**, Transport, 150 ITAs, CRS 477. No round under the new CRS yet. The rounds page itself is dated 2026-10-16 and its latest-round block is script-filled, so use the JSON.

#### First rounds under the new CRS (from 2026-11-03)
- **Rounds restarted 2026-11-23** after a pause of almost 4 weeks (IRCC had said "up to 2 weeks"). IRCC rounds JSON, read 2026-12-01 (H). All three use the score distribution as of 2026-11-22.

| # | Date (UTC time) | Round (IRCC drawName) | ITAs | Min CRS | Tie-break (UTC) |
|---|---|---|---|---|---|
| 454 | 2026-11-23 12:52:16 | Provincial Nominee Program | 1,999 | 673 | 2026-07-31 03:50:44 |
| 455 | 2026-11-25 14:01:50 | French-Language proficiency 2026-Version 2 | 6,000 | 401 | 2026-09-12 21:59:55 |
| 456 | 2026-11-26 12:52:00 | STEM occupations, 2026-Version 3 | 600 | 547 | **2025-12-02 16:52:51 (needs confirmation)** |
- **#456 tie-break date needs confirmation:** the JSON gives 2025-12-02, almost a year before the round, unlike the other two. It may be a data error. Check the #456 round page before relying on it.
- First STEM round of 2025-2026 (none in the 2025 log). Still no CEC round under the new CRS. #454 is the largest PNP round of 2026 (1,999). Its 673 cut-off is not comparable with old-CRS PNP rounds (697-805).
- Earlier checks found no round after #453 (2026-11-07, -08, -13, -17, -20).

## Recent changes (2025-2027)
- 2026-02-18: 2026 categories announced. New: transport, physicians, senior managers, researchers, military. Renewed: French, healthcare, trades, STEM, education. 12-month experience rule (H)
- 2026-10-28: last round before rescoring (#453) (H)
- 2026-11-07: still no round after #453 (IRCC JSON checked) (H)
- 2026-11-08: still no round after #453 (IRCC JSON checked) (H)
- 2026-11-13: still no round after #453 (IRCC JSON checked) (H)
- 2026-11-17: still no round after #453 (IRCC JSON checked). Category NOC lists stored in templates/ee/category-nocs.csv (page 2026-10-16) (H)
- 2026-11-23 to 2026-11-26: first rounds under the new CRS: #454 PNP 1,999 / 673; #455 French 6,000 / 401; #456 STEM 600 / 547 (IRCC JSON read 2026-12-01) (H)

## Consultant pitfalls
- FSW-only candidates outside Canada with no French or PNP have had no realistic route in 2025-2026. CEC, French and PNP dominated. Advise PNP or French as levers.
- French is the lowest-cutoff large category (382-435). NCLC 7 in all four abilities is often the best single investment.
- The category experience must be in **one** listed occupation. Physicians, senior managers and researchers need it in Canada.
- Don't quote third-party draw trackers. They disagree with IRCC; use the JSON feed.
- STEM had one round (#456, 2026-11-26, 600 ITAs). Education is renewed but undrawn in 2026. Don't promise category draws there.
- Chefs (62200) and cooks (63200) are in no category. Butchers (63201) are the only food trade in Trades. Neither is on the high-wage list, and 62200 is not on the select TEER 2-3 list for spouse OWPs. Both remain FST-eligible NOC groups (IRCC pages read 2026-11-08) (H).

## Common refusal reasons
- Invited under a category without meeting it (experience not in the listed NOC or under 12 months), which leads to refusal at e-APR.

## Re-verify before advising
- Draw trackers disagree; use IRCC rounds page or JSON only
- Post-Nov 3 cut-offs (first round after rescoring)
- Researchers category first round
- New-CRS rounds: re-check the IRCC JSON for drawNumber > 456 (last checked 2026-12-01). Confirm the #456 tie-break date (JSON shows 2025-12-02). First CEC round under the new CRS: not yet held
- Category NOC lists: if the category-based selection page date moves past 2026-10-16, re-read it and refresh templates/ee/category-nocs.csv

## Sources
- IRCC rounds JSON (read 2026-12-01; latest #456): https://www.canada.ca/content/dam/ircc/documents/json/ee_rounds_123_en.json
- Rounds page: https://www.canada.ca/en/immigration-refugees-citizenship/corporate/mandate/policies-operational-instructions-agreements/ministerial-instructions/express-entry-rounds.html
- Researchers public policy (2026-11-17): https://www.canada.ca/en/immigration-refugees-citizenship/corporate/mandate/policies-operational-instructions-agreements/public-policies/remove-barriers-researchers-express-entry.html
- Category-based selection: https://www.canada.ca/en/immigration-refugees-citizenship/services/immigrate-canada/express-entry/rounds-invitations/category-based-selection.html
- News 2026-02-18: https://www.canada.ca/en/immigration-refugees-citizenship/news/2026/02/canada-prioritizes-top-talent-in-2026-immigration-express-entry-categories.html
- Backgrounder 2026-02-18: https://www.canada.ca/en/immigration-refugees-citizenship/news/2026/02/attracting-the-worlds-best-talent-to-fill-canadas-labour-gaps-and-build-our-economy.html
