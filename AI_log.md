# AI-use log — Sociology HW "Religion in Europe, 2036"

**Student:** Kateryna Voloshchenko (Волощенко Катерина)
**Country analysed:** Netherlands
**Data:** EVS Trend File 1981-2017, GESIS ZA7503 v3.0.0 (not included in this repository; licence terms)

## Summary of AI use

| Item | Detail |
|---|---|
| Tool | Claude (Anthropic) in the claude.ai chat interface |
| Tier | [FILL IN: Free / Pro] |
| Dates | 1 December 2026 and 2 December 2026 (Kyiv time) |
| Time stamps I can document | Colab run finished and was on screen at 23:59 on 1 Dec; results, files and SCENARIO.md checked in Colab at 00:14 on 2 Dec (screenshots in the conversation) |
| Other tools | [FILL IN: none / Gemini free, with dates and prompts if used] |
| Total working time with the AI | [FILL IN: e.g. about X hours, from HH:MM on 1 Dec to HH:MM on 2 Dec] |

## Timing of my own steps

| Step | Date / time (Kyiv) |
|---|---|
| Wrote and committed MY_FORECAST.md (first commit of my own work) | [FILL IN: date and time, copy it from the commit on GitHub] |
| First opened any AI tool for this assignment | 1 Dec 2026, [FILL IN: HH:MM] |
| First opened the data | 1 Dec 2026, [FILL IN: HH:MM] |
| Colab code ran to completion (cohort tables, forecast, back-cast) | 1 Dec 2026, by 23:59 |
| Checked results and files in Colab | 2 Dec 2026, 00:14 |
| Uploaded files to GitHub | [FILL IN] |
| Sent the email to tbrik@kse.org.ua | [FILL IN] |

[FILL IN, one honest sentence: whether MY_FORECAST.md was committed before I first used any AI tool or opened the data. If not, say what I had already seen or asked before writing it.]

---

## Entry 1 — Claude: understanding the assignment and GitHub steps (1 Dec 2026)

- **Tool, tier, date:** Claude, [tier], 1 Dec 2026
- **Exact prompts, verbatim:**
  1. `поясни покроково як виконати це завдання дуже детально вплоть до того куди тикать які кнопочкки:` (I pasted the full assignment email from the lecturer with this prompt)
  2. `поясни крок 0.3`
- **What I did with the output and why:** I used the step-by-step plan as a checklist (GitHub repository, MY_FORECAST.md, Colab, files, email). I used the explanation of step 0.3 only for the mechanics of creating and committing a file on GitHub. The forecast itself I wrote in my own words. [FILL IN: confirm or correct this.]
- **Claim checked against a named source:** Claude said the assignment requires the forecast file to be committed first and not edited. I checked this in the lecturer's email (item 5, "YOUR OWN FORECAST — FIRST"). Confirmed.

## Entry 2 — Claude: choosing the country and the dataset (1 Dec 2026)

- **Tool, tier, date:** Claude, [tier], 1 Dec 2026
- **Exact prompts, verbatim:**
  1. `ось codebook` (I uploaded `Countries_in_the_WVS_time_series_1981-2022 - Sheet1.csv`)
  2. `я обрала нідерланди`
  3. `допоможи написати код для цього файлу` (I uploaded `WVS_Cross-National_Wave_7_inverted_csv_v6_0.csv`)
  4. `який з цих файлів підійде:` (screenshot of the GESIS page "Building the IVS 1981-2022")
  5. `що з цього завантажити:` (screenshot of the GESIS download page for ZA7503)
- **What I did with the output and why:**
  - The first file was not a codebook but a table of survey sizes per country and wave. Claude pointed this out; I used it only to compare countries.
  - I chose the Netherlands. In that WVS-only table the Netherlands has two waves, so I did not rely on it; Claude suggested that the EVS waves would add more, and I checked this in the data (see the claim below).
  - I rejected the WVS Wave 7 file (one wave, 2022, no attendance or belief-in-God variables in that export), rejected the IVS merge syntax (needs SPSS or Stata), and downloaded the EVS Trend File ZA7503 (.dta) with its codebook.
- **Claim checked against a named source:** Claude said from memory that the Netherlands is in EVS in 1981, 1990, 1999, 2008 and 2017 (so at least three waves). I checked this in the data file `ZA7503_v3-0-0.dta` (country code S009 = "NL", year S020): it contains 1,221 / 1,017 / 1,003 / 1,554 / 2,404 respondents in those five years. Confirmed.

## Entry 3 — Claude: the code (1 Dec 2026)

- **Tool, tier, date:** Claude, [tier], 1 Dec 2026
- **Exact prompts, verbatim:**
  1. `напиши код до цих файлів для google colab` (I uploaded `ZA7503_cdb.pdf`, `ZA7503_v3-0-0.dta`, `ZA7503_v3-0-0_missing.do`)
  2. `зроби одним кодомм`
- **What I did with the output and why:**
  - I ran the final single block of code in Google Colab (`religion_2036.ipynb`). It produces: believing, belonging and practice by birth cohort and wave; a 2036 forecast under three scenarios with a 5-95% bootstrap range; a back-cast of 2017 using only waves up to 2008; and charts.
  - Definitions used: believing = F050 (believes in God, yes); belonging = F024 (belongs to a religious denomination, yes); practice = F028 codes 1-3 (attends services at least once a month). Missing codes (-1, -2, -5) are excluded. Cohorts are birth decades, with everyone born before 1940 merged because the 2017 wave recodes everyone born before 1937 to 1937.
  - Method limits I accept: the age distribution in 2036 is assumed to equal 2017; migration and crises are not modelled; age and cohort effects are not fully separable. [FILL IN: anything I changed in the code, or "I did not change the code".]
- **Claim checked against a named source:** Claude said F028 codes 1, 2, 3 are "more than once a week", "once a week" and "once a month". I checked this in the EVS Trend File codebook (`ZA7503_cdb.pdf`, variable F028, page 49). [FILL IN after opening the PDF yourself: Confirmed / not confirmed.]

## Entry 4 — Claude: reading the results and writing SCENARIO.md (1-2 Dec 2026)

- **Tool, tier, date:** Claude, [tier], 1 Dec 2026 (late evening) and 2 Dec 2026
- **Exact prompts, verbatim:**
  1. `що тут тепер робити детально` (screenshot of Colab output, 23:59 on 1 Dec)
  2. `напиши SCENARIO.md сам так треба по завданню щоб ти написа`
  3. `куди мені натискати:` (screenshot of Colab results, 00:14 on 2 Dec)
- **What I did with the output and why:**
  - I let Claude draft SCENARIO.md, because the assignment allows AI use as long as it is logged. I compared every number in it with my own Colab output (2036 central estimates about 34% believing, 29% belonging, 12% practice; back-cast mean absolute error 5.7 percentage points). They matched. [FILL IN: what I edited or rewrote myself.]
  - The back-cast overshot 2017 for all three measures and the actual value fell outside the range; I kept this result and reported it in the scenario rather than tuning the model to look better.
- **Claim checked against a named source:** Claude's scenario states that belief in God fell from 72% (1981) to 44% (2017). I checked this against my own table (printed by the notebook and saved as `table_wave_cohort.csv`, computed from ZA7503 variable F050, weighted by S017). Confirmed.

## Entry 5 — Claude: submission steps (2 Dec 2026)

- **Tool, tier, date:** Claude, [tier], 2 Dec 2026
- **Exact prompts, verbatim:**
  1. `поясни як зробити крок 5`
  2. `створи повний лог з моїми ініціалами: Волощенко Катерина та часом виконання`
- **What I did with the output and why:** I followed the instructions for uploading files to GitHub, updating the README and sending the email. Claude drafted this log from the conversation; I filled in the fields in square brackets from my own records (GitHub commit times, my tier, my own edits). [FILL IN]
- **Claim checked against a named source:** Claude said the email subject must be exactly `Sociology HW Religion 2036 – First name Last name` with a new message (not a reply) to tbrik@kse.org.ua. I checked this in the lecturer's email ("HOW TO SUBMIT"). Confirmed.

---

## Corrections of AI errors I noticed

- Claude first suggested the Netherlands, France and Italy as safe choices; then, using the WVS-only table, said they had too few waves; then, after I downloaded the EVS Trend File, it was confirmed that the Netherlands has five waves there. I relied only on the final data check.
- Claude's first description of the "codebook" file was wrong until it opened the file; the file turned out to be a table of country-wave sample sizes.
