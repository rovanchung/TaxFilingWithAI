# Tax Filing Prompts

A sequence of prompts to file your US taxes with Claude Code — no TurboTax required.
Run these in order in a Claude Code session inside this directory. I used both Opus 4.6 and Sonnet 4.6. Sonnet 4.6 made many mistakes so I suggest use Opus 4.6 for all works.

---

## Step 1 — Make a plan

> **Model:** Opus 4.6
> **Note:** Don't add any docs yet so Claude Code can focus on making a general plan.

**Prompt:**
```
I want to file tax for my personal income 2025. Please check
https://www.irs.gov/individual-tax-filing and sections under Individuals
to write a plan to a file for my tax filing cooperated with Claude Code.
I will need you to download the tax filing forms and fill up without
TurboTax or any other tax filing aid app.
```

---

## Step 2 — Tailor the plan to your documents

> **Model:** Sonnet 4.6
> **Note:** Put your tax docs in the repo and update the file paths below before running.

**Prompt:**
```
Review my 2024 tax filing form @Tax2024/TaxReturnForm24.pdf. There are
related files in the same folder. Also review files @Tax2025 for my 2025
tax filing. Tailor my tax filing plan in another file based on my docs
and @tax-filing-plan-2025.md.
```

---

## Step 3 — Iterate on the tailored plan

> **Model:** Sonnet 4.6
> **Note:** Keep refining until the plan accurately reflects your income, deductions, and credits.

**Prompt:**
```
<review the tailored plan and update it with any corrections or missing details>
```

---

## Step 4 — Fill the forms

> **Model:** Sonnet 4.6
> **Note:** IRS PDFs are dual-layer: XFA datasets XML + AcroForm widgets.
> Different viewers read different layers (e.g. VSCode reads XFA, Adobe Reader
> reads AcroForm). Claude Code must update **both** layers for universal
> compatibility. It will produce `fill_forms.py` with all field-to-value
> mappings and generate filled PDFs in `filled/`.

**Prompt:**
```
Write down steps in a file for tax filing steps. Make sure everything is
ready. Then get started without TurboTax or any other tax filing aid app.

CRITICAL — IRS PDFs are dual-layer (XFA + AcroForm). Different PDF viewers
read different layers. To ensure forms display correctly everywhere, you
must update BOTH layers via incremental PDF update:

1. XFA datasets XML: decompress, modify field values, recompress, and
   write as a new stream object.
2. AcroForm widget annotations: for each filled field, clone the widget
   dict and set /V (and /AS for checkboxes) to the correct value.
   Checkboxes: /V and /AS must both be set to the PDF on-state name
   (found in /AP/N keys, NOT just "1" or "true").
   Text fields: /V must be a TextStringObject.
3. AcroForm dict: set /NeedAppearances true so Adobe Reader regenerates
   visual appearances from /V values.
4. Assemble all modified objects into one incremental update appended
   after the original %%EOF.

Verify the output in Adobe Reader (not just VSCode) — they render
different layers.
```

**Example output from Claude Code:**

```
Forms downloaded from IRS and filled directly (no TurboTax):

┌────────────┬────────────────────────────────┬──────────────────┐
│    Form    │            Purpose             │    Key Number    │
├────────────┼────────────────────────────────┼──────────────────┤
│ Form 1040  │ Main return                    │ Refund $XXX      │
├────────────┼────────────────────────────────┼──────────────────┤
│ Schedule D │ Capital gains summary          │ Net gain $XXX    │
├────────────┼────────────────────────────────┼──────────────────┤
│ Form 8949  │ Transactions (Box A/B/E)       │                  │
│ × 3        │                                │                  │
├────────────┼────────────────────────────────┼──────────────────┤
│ Form 8962  │ PTC reconciliation             │ Repayment $XXX   │
├────────────┼────────────────────────────────┼──────────────────┤
│ Form 2441  │ Childcare / FSA                │ FSA $XXX taxable │
├────────────┼────────────────────────────────┼──────────────────┤
│ Form 8889  │ HSA                            │ $XXX taxable     │
└────────────┴────────────────────────────────┴──────────────────┘

All 9 filled PDFs are in filled/. To regenerate at any time:
  python fill_forms.py

Next steps:
  1. Open each PDF in filled/ and visually verify the numbers
  2. Print Form 1040 and sign (both you and spouse)
  3. Mail to IRS or e-file via freefilefillableforms.com
```

---

## Step 5 — Save the summary

> **Model:** Sonnet 4.6

**Prompt:**
```
Add the summary and commands to a file.
```

---

## Step 6 — Verify and fix

> **Model:** Opus 4.6
> **Note:** Use Opus for PDF review — it handles visual form verification better,
> though it is more token-intensive. You may need more iterations for review and fix.

**Prompt:**
```
The social security numbers in the 1040 form don't fit the format in the
fields. Fix it. Also review all the filled docs @filled/ to make sure
everything is filled correctly and the blank fields are valid.

For MFJ filers: attached schedules and forms with a single "Name(s) shown
on return" field should include both spouses (e.g. "name1 &
name2").
```
