# Tax Filing with AI

An experiment in filing US taxes (Form 1040 and supporting schedules) directly using Claude — no TurboTax, no paid software.

## How it works

All the work is driven by prompts in [`prompt.md`](./prompt.md). Feed them to Claude with your own tax documents and it will:

1. Analyze your W-2s, 1099s, and other documents
2. Compute your income, deductions, credits, and refund
3. Generate a Python script (`fill_forms.py`) that fills the IRS PDF forms directly by patching the XFA datasets stream
4. Produce filled, print-ready PDFs in `filled/`

## Repo contents

| Path | Description |
|---|---|
| `prompt.md` | The prompts — start here |
| `forms/` | Blank IRS fillable PDFs downloaded from irs.gov |
| `fill_forms.py` | Generated script that fills the forms _(not committed — contains personal data)_ |
| `filled/` | Filled PDF output _(not committed — contains personal data)_ |
| `tax-filing-steps.md` | Step-by-step filing checklist with computed values _(not committed — contains personal data)_ |

## Forms included

- Form 1040 (main return)
- Schedule 1 (additional income / adjustments)
- Schedule D (capital gains and losses)
- Form 8949 (individual transactions)
- Form 8962 (Premium Tax Credit reconciliation)
- Form 2441 (child and dependent care)
- Form 8889 (Health Savings Account)

## Try it yourself

The prompts in `prompt.md` are designed to be run in **[Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview)** — Anthropic's AI coding assistant. You can install it with:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

If you don't have a Claude subscription, similar results should be achievable with other AI coding tools (Gemini CLI, Cursor, GitHub Copilot, etc.) using the same prompts.

1. Gather your tax documents (W-2, 1099-INT, 1099-DIV, 1099-B, 1095-A, etc.)
2. Open a Claude Code session in this directory and follow the prompts in `prompt.md`
3. The generated `fill_forms.py` requires `pypdf`:
   ```bash
   pip install pypdf
   python fill_forms.py
   ```
4. Open the filled PDFs in Adobe Reader to verify, sign, and submit

## Technical notes

IRS PDF forms use XFA (XML Forms Architecture) for rendering — standard AcroForm field writes are ignored. The generated script patches the XFA `datasets` stream directly using an incremental PDF update (append-only), which preserves the original file structure and keeps the xref table valid.
