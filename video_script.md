# COS10022 Assignment 2 – Video Script (KNIME-only version)

**Target length:** about 7 minutes (the brief sets no limit). Speaking at about 130 words per minute, that's roughly 900 words.
**Where to film:** the whole video stays inside KNIME. You never need to leave the workflow; every segment says which section box, node dialog or output table to open.
**How to open a node:** right-click → **Configure…** shows the settings; right-click → the last output port option (e.g. "Joined table") shows the result table.

The brief asks for three things, and each has its own clearly named segment:
1. **Chain of thought:** Segment 2
2. **Challenges and solutions:** Segments 3–8
3. **Takeaways:** Segment 10

> Brief (p.1): "One (1) video introducing the chain of thought in which you used to complete the task, the challenge and the solutions you come up with for this assignment, and the takeaway points of what you learned in this assignment." No video = zero for the whole assignment.

**Tip:** treat the narration as notes, not lines to read out. Say it in your own words. The numbers are the part to get exactly right.

---

## Workflow map (what's on the canvas)

| Box | What it does |
|---|---|
| Title box (top) | Assignment, your name and ID, "sections follow the questions in order" |
| **Q1a** – Clean dataset 1 (residents) | Read → fix names → fix ages → fix dates → map education → convert to numbers → write; a profile row of the raw problems |
| **Q1b** – Clean dataset 2 (customers) | Read → fix dates → numbers → **Item S check** (Column Combiner + Rule Engine) → rebuild Item S → re-check → write |
| **Q2** – Integrate | Two Column Combiner keys (d2 age + 2) → full outer Joiner → join checks → test joins (name only / DoB only) → drop 5 columns → final order → write |
| **Q3** – Association rules | Basket text → Cell Splitter (set) → Association Rule Learner (itemsets, rules) → sort → write |
| **Q4** – Chi-square | Rule Engine income band → Crosstab → write statistics |
| **Q5a** – Prepare | Column Filter (23 inputs + Income) → education as numbers → Partitioning (linear, 90/10) → Normalizer (fitted on training rows) |
| **Q5b** – Train | RProp MLP 1×10, MLP 2×10, Linear Regression, training mean (GroupBy) |
| **Q5c** – Predict & score | Predictors → Denormalizer → Numeric Scorers → training-mean baseline → comparison table |

---

## Script

| # | Time | On screen (in KNIME) | Narration – say it your way |
|---|---|---|---|
| 1 | 0:00–0:30 | **Whole workflow, zoomed out** (title box and all eight boxes visible). | "Hi, I'm Tran Cao Tri, student number 106214726, and this is my video for COS10022 Assignment 2. I had two CSV files about the same 1,000 people: a resident register and a customer shopping record collected two years earlier. In KNIME I cleaned both, joined them into one table, and then ran association rules, a chi-square test and an MLP. I'll go through my chain of thought, the challenges and how I solved them, and my takeaways." |
| 2 | 0:30–1:30 | **"1. Chain of thought."** Pan slowly left to right across the boxes: Q1a → Q1b → Q2 → Q3/Q4 → Q5a–c. Open the **CSV Reader of d1 → output table** for a moment so the dirty names and ages are visible. | "My chain of thought. The brief says observation is key, so before building anything I read the raw data column by column, and almost every column had something wrong with it. So: one, clean each file on its own, one problem per node, so every fix is visible. Two, work out what actually links the two files, because there's no clean shared ID. Three, join and prove the join is right: 1,000 rows, 37 columns, nothing missing. Only then, four, analyse. The boxes on the canvas follow exactly that order." |
| 3 | 1:30–2:10 | **"2. Challenges and solutions."** Box **Q1a**: open the **String Manipulation (names)** dialog, then the **String Manipulation (age)** dialog; then the **profile GroupBy output** (name problems 10 / 10, age problems 143). | "First challenge: dirty text. Ten names start with an apostrophe and ten end with a literal backslash-s. A regular expression removes both, and distinct names drop from 509 to 499, the same as in the other file, which confirms it worked. Ages were worse: 143 values had underscores, trailing dot or point-zero, and 50 were negative. One regex strips everything that isn't a digit, including the minus sign, then String to Number converts it with fail-on-error, so any value I missed would stop the workflow instead of slipping through." |
| 4 | 2:10–2:45 | Still **Q1a**: **String to Date&Time** dialog (`yyyy-M-d`); then in **Q1b** the same node (`d-M-yyyy`). Back in **Q1a**, the **Rule Engine (education)** dialog. | "Dates mixed dashes and slashes with no leading zeros, and the two files use opposite orders: year-month-day in one, day-month-year in the other. I confirmed which is which by looking for values above 12. Education had nine different spellings mapped onto the six required levels. A small trap: the brief says 'postgraduate by course', but the data actually says 'postgrade by course', so I matched what's really in the data." |
| 5 | 2:45–3:45 | Box **Q1b**: open (a) the **Column Combiner** dialog (Item A–U, delimiter `,`), (b) the **Rule Engine (item check)** dialog, (c) the **item-check GroupBy output**: 651 match / 349 mismatch, S = T in all 1,000 rows, 0 mismatches after the fix; (d) the **Rule Engine that rebuilds Item S**. | "The most interesting challenge was hidden. Nothing looked wrong by eye. But the basket is stored three times: 21 item columns, an Item List and a Shopping List. So I used the Column Combiner to glue Item A to U into one string and compared it with the Item List. They disagreed in 349 rows, always at Item S. It turned out Item S was an exact copy of Item T in all 1,000 rows. If I'd left it, the association rules would show fake 100%-confidence rules like S implies T, and the MLP would get a duplicate input. I rebuilt Item S from the Shopping List and re-ran the same check: zero mismatches." |
| 6 | 3:45–4:45 | Box **Q2**: the **Math Formula (Age + 2)**, the **Column Combiner key** dialog, the **Joiner** dialog (full outer), then the **test joins** output (name only 3,134 rows, DoB only 1,068) and the **join-checks GroupBy output** (1,000 rows, 1,000 distinct IDs on each side, 0 missing in all 37 columns). | "Next, choosing the join key. The two ID systems are unrelated. Names aren't unique, only 499 names for 1,000 people. Joining on name alone gives 3,134 rows, and on date of birth alone 1,068. The key insight was the time gap: the shopping data is two years older, so age in file two plus two equals age in file one for every person. So my key combines name, date of birth, age plus two, education and city. I used a full outer join on purpose, because any record that failed to match would show up as a row with gaps. The result: exactly 1,000 rows, 37 columns, every ID appears once on each side, and zero missing values. That's my proof the join is right. Then I drop the five duplicate columns and put the final 32 in the required order." |
| 7 | 4:45–5:10 | Box **Q3**: the **Cell Splitter** dialog (output as set), then the **Association Rule Learner** dialog (support 0.3, confidence 0.5). | "A KNIME challenge in Q3: the Association Rule Learner doesn't accept 21 separate 0-1 columns. It needs one collection column per customer. So I turned each basket into text, then used the Cell Splitter to make it a set, with spaces removed so an item with a stray space still counts as the same item. With support 0.3 and confidence 0.5, it finds 235 frequent itemsets and 432 rules." |
| 8 | 5:10–5:50 | Box **Q5a**: the **Rule Engine (education as numbers)**, the **Partitioning** dialog (linear, 90%), the **Normalizer** dialog (min-max). Box **Q5c**: the **Denormalizer**. | "For the MLP, the challenge was preparation. Education is text, so I turned it into ordered numbers from 1 to 6. The network needs inputs between 0 and 1, so I used min-max normalisation, fitted on the training rows only, so the test rows don't leak in. The split is linear sampling, 90/10, and linear doesn't mean the last 10%: KNIME takes evenly spaced rows, so the result depends on row order, which is why the table is sorted first. Predictions come out between 0 and 1, so the Denormalizer turns them back into dollars before scoring." |
| 9 | 5:50–6:30 | **Results.** Q3: **rules output table** sorted by confidence (Item J visible). Q4: **Crosstab → statistics** (χ² 0.286, p 0.593). Q5c: the **model comparison table** (MLP 1×10, MLP 2×10, linear regression, training mean). | "Quick results. Association rules: Item J is the hub, bought by about 56% of customers, so it shows up on the right-hand side of the strongest rules, with confidence up to about 0.82. Chi-square: income between 200 and 300 thousand against buying Item D gives 0.286, p 0.593, well under the critical 3.841, so no significant relationship. MLP: the main 1-by-10 network gets an R-squared of about minus 0.1 on the test rows, MAE around 146 thousand dollars. The deeper 2-by-10 network is about minus 0.03, linear regression about plus 0.01, and simply predicting the training average, built with a GroupBy, a Cross Joiner and a Numeric Scorer, gives an MAE of about 144 thousand. So no model meaningfully beats the average. Age, education and purchases just don't explain income here." |
| 10 | 6:30–7:10 | **"3. Takeaways."** Back to the **whole workflow, zoomed out**. | "My takeaways. One: observe before you build. The problems that mattered, like Item S, were invisible until I went looking. Two: make every step prove itself, with checks like the item comparison and the row count after the join. Three: integration exposes problems cleaning can't, and a good join key uses everything you can trust, including the two-year age shift. Four: know your tool's limits, like the input format for association rules and how linear sampling picks rows. And five: no relationship, or an R-squared near zero, isn't a failure. It's the answer, and being honest about it matters more than forcing a nice-looking model." |
| 11 | 7:10–7:25 | Whole workflow. | "So that's my workflow: observe, clean, find the key, join, verify, analyse. Everything's in the zip, and the numbers in my report match the KNIME output. Thanks for watching." |

---

## Before you record

- [ ] Import the workflow: **File → Import KNIME Workflow…** → choose `COS10022_A2.knwf` → give it a **new name** if KNIME says one already exists. It opens already executed (all green), so there's nothing to run on camera.
- [ ] If any node shows yellow, choose **Execute All** (Shift+F7) and wait until everything is green **before** recording.
- [ ] Quick test: open each dialog and table in the order above once, so you know where they are.
- [ ] Zoom: the whole workflow should be readable at 1080p; zoom in (Ctrl/Cmd + scroll) when showing a box. Close the side panels you don't need.
- [ ] Recorder: macOS **Cmd+Shift+5 → Record Entire Screen**, or QuickTime → New Screen Recording; choose your microphone under Options. Do a 10-second test and play it back.
- [ ] Turn on **Do Not Disturb**. Close Chrome and other apps.
- [ ] Say the three signposts clearly: "chain of thought", "challenges and solutions", "takeaways".
- [ ] Short takes per segment are fine; you can trim and join them in QuickTime (Edit → Add Clip to End) or iMovie.
- [ ] Export as **.mp4**, play it back start to finish with sound, and name it e.g. `COS10022_A2_Video_106214726.mp4`.

## Numbers to have handy

| Fact | Value |
|---|---|
| Name problems | 10 leading `'`, 10 trailing `\s`; 509 → 499 distinct names |
| Age problems | 143 not plain digits, including 50 negative; cleaned ages 14–53 |
| Item S | 349 mismatches, S = T in all 1,000 rows, 0 after the fix |
| Join | name only 3,134 rows; DoB only 1,068; full key 1,000 × 37, 0 missing |
| Q3 | 235 itemsets, 432 rules, confidence up to 0.82, Item J ≈ 56% |
| Q4 | χ² = 0.286, p = 0.593, critical value 3.841 (df 1, α 0.05) |
| Q5 test | MLP 1×10 R² ≈ −0.10, MAE ≈ 145,736; MLP 2×10 R² ≈ −0.03, MAE ≈ 142,548; linear regression R² ≈ 0.012, MAE ≈ 141,261; training mean (310,123) MAE ≈ 144,367 |
