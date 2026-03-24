# 2025 Personal Income Tax Filing Plan

**Tax Year:** 2025 (Jan 1 - Dec 31, 2025)
**Filing Deadline:** April 15, 2026
**Extension Deadline:** October 15, 2026 (must request before April 15; payment still due April 15)
**Primary Form:** Form 1040 (U.S. Individual Income Tax Return)

---

## Phase 1: Determine Filing Requirements

- [ ] Confirm filing status (Single, Married Filing Jointly, Married Filing Separately, Head of Household, Qualifying Surviving Spouse)
- [ ] Verify whether you meet the income threshold requiring a return
- [ ] Obtain or verify your Taxpayer Identification Number (SSN or ITIN)

## Phase 2: Gather Documents

### Income Documents (collect by late January / early February)
- [ ] **W-2** — from each employer (wages, salary, tips)
- [ ] **1099-NEC / 1099-MISC** — freelance, contract, or gig income
- [ ] **1099-INT** — bank interest income
- [ ] **1099-DIV** — dividend income
- [ ] **1099-B** — stock/crypto sales and capital gains
- [ ] **1099-R** — retirement account distributions
- [ ] **1099-G** — unemployment compensation or state tax refunds
- [ ] **1099-SSA** — Social Security benefits (if applicable)
- [ ] **Schedule K-1** — income from partnerships, S-corps, trusts
- [ ] **1099-SA / 1099-HSA** — HSA distributions
- [ ] Any other income documentation (rental income, royalties, etc.)

### Deduction & Credit Documents
- [ ] **1098** — mortgage interest statement
- [ ] **1098-T** — tuition statement (education credits)
- [ ] **1098-E** — student loan interest
- [ ] Property tax records
- [ ] State/local income tax or sales tax records
- [ ] Charitable donation receipts
- [ ] Medical expense records (those exceeding 7.5% of AGI)
- [ ] Childcare expense receipts (Child and Dependent Care Credit)
- [ ] IRA / HSA contribution records
- [ ] Health insurance marketplace Form 1095-A (Premium Tax Credit)
- [ ] Clean vehicle purchase documentation (if applicable)
- [ ] Home energy improvement receipts (if applicable)

### Personal Information
- [ ] SSN for yourself (and spouse/dependents)
- [ ] Bank routing and account numbers (for direct deposit refund)
- [ ] Prior year AGI (needed for e-filing identity verification)
- [ ] Identity Protection PIN (IP PIN) if issued by IRS

## Phase 3: Identify Deductions Strategy

### 2025 Standard Deduction Amounts
| Filing Status | Amount |
|---|---|
| Single / Married Filing Separately | $15,750 |
| Married Filing Jointly / Qualifying Surviving Spouse | $31,500 |
| Head of Household | $23,625 |

*Additional amounts apply if age 65+ or blind.*

### Decision: Standard vs. Itemized
- [ ] Total up potential itemized deductions (mortgage interest, state/local taxes up to $10,000 SALT cap, charitable contributions, medical expenses above 7.5% AGI)
- [ ] Compare total to your standard deduction amount
- [ ] Choose whichever is greater

### Above-the-Line Deductions (available regardless of standard/itemized)
- Student loan interest (up to $2,500)
- IRA contributions
- HSA contributions
- Educator expenses (up to $300)
- Self-employment tax (50%)
- Health insurance premiums (self-employed)

## Phase 4: Identify Applicable Credits

- [ ] **Earned Income Tax Credit (EITC)** — lower/moderate income
- [ ] **Child Tax Credit** — per qualifying child
- [ ] **Child and Dependent Care Credit** — daycare/childcare expenses
- [ ] **American Opportunity Credit** — first 4 years of higher education
- [ ] **Lifetime Learning Credit** — education expenses
- [ ] **Saver's Credit** — retirement contributions (lower income)
- [ ] **Premium Tax Credit** — marketplace health insurance
- [ ] **Clean Vehicle Credit** — qualifying EV purchase
- [ ] **Residential Energy Credit** — home energy improvements
- [ ] **Foreign Tax Credit** — taxes paid to foreign governments

## Phase 5: Choose Filing Method

| Method | Eligibility | Cost |
|---|---|---|
| **IRS Free File** | AGI $89,000 or less | Free |
| **IRS Direct File** | Select states, simpler returns | Free |
| **IRS-certified volunteers (VITA/TCE)** | Income $69,000 or less / age 60+ | Free |
| **Commercial tax software** | Anyone | Varies |
| **Tax professional (CPA/EA)** | Anyone | Varies |
| **Paper filing (mail)** | Anyone | Free (slower) |

- [ ] Determine eligibility for free options
- [ ] Select filing method

## Phase 6: Prepare and File Return

- [ ] Complete Form 1040 (or 1040-SR if age 65+)
- [ ] Attach required schedules:
  - Schedule A (itemized deductions)
  - Schedule B (interest/dividends over $1,500)
  - Schedule C (self-employment income)
  - Schedule D (capital gains/losses)
  - Schedule E (rental/partnership income)
  - Schedule SE (self-employment tax)
- [ ] Review return for accuracy
- [ ] E-file or mail the return
- [ ] Save confirmation number and copy of filed return

## Phase 7: Post-Filing

- [ ] Track refund status at irs.gov/refunds or IRS2Go app
- [ ] Record your exact refund amount and AGI for next year's filing
- [ ] Adjust W-4 withholding if needed for 2026
- [ ] File amended return (Form 1040-X) if errors found later
- [ ] Retain tax records for at least 3 years (6 years if income underreported by 25%+)

---

## Claude Code + Playwright CLI Automation Plan

### Purpose
Use Claude Code with [playwright-cli](https://github.com/microsoft/playwright-cli) to automate web-based tax filing tasks — navigating IRS tools, filling forms in tax software, and extracting data from financial portals.

### Setup

```bash
# Install playwright-cli globally
npm install -g @playwright/cli@latest

# Install browser binaries
playwright-cli install

# Enable agent skills integration
playwright-cli install --skills
```

### Automation Workflows

#### 1. Document Collection Assistance
- Navigate to employer/bank/brokerage portals to download W-2s, 1099s
- Screenshot and extract data from financial statements
- Organize downloaded documents into `./documents/` folder

```bash
# Example: navigate to a portal and screenshot
playwright-cli open https://example-bank.com/tax-documents
playwright-cli screenshot ./documents/bank-1099-int.png
```

#### 2. IRS Free File / Direct File Navigation
- Open IRS Free File tool and determine eligibility
- Navigate through the guided tax software
- Fill form fields with collected tax data

```bash
# Open IRS Free File in a browser session
playwright-cli -s=tax open https://www.irs.gov/filing/free-file-do-your-federal-taxes-for-free
playwright-cli -s=tax click "Start Free File"
```

#### 3. Form Field Population
- Claude Code reads your collected documents and extracts figures
- Playwright CLI fills corresponding fields in tax software
- Claude Code verifies entries match source documents

```bash
# Fill a field in tax software
playwright-cli -s=tax fill "#wages-input" "50000"
playwright-cli -s=tax fill "#federal-tax-withheld" "7500"
```

#### 4. Calculation Verification
- Screenshot completed sections for Claude Code to review
- Cross-check calculated totals against manual calculations
- Flag discrepancies before submission

```bash
# Capture summary page for review
playwright-cli -s=tax screenshot ./review/tax-summary.png
```

#### 5. Live Monitoring
- Use the visual dashboard to watch automation in real-time

```bash
# Open the live session viewer
playwright-cli show
```

### Workflow: Step-by-Step with Claude Code

```
Step 1: User provides tax documents (upload PDFs/images to ./documents/)
Step 2: Claude Code reads and extracts data from documents
Step 3: Claude Code opens tax filing software via playwright-cli
Step 4: Claude Code fills forms using extracted data
Step 5: User reviews each section on the playwright-cli dashboard
Step 6: User confirms and submits the return
```

### Directory Structure

```
TaxFile2025/
  tax-filing-plan-2025.md      # This plan
  documents/                    # Raw tax documents (W-2s, 1099s, etc.)
    w2/
    1099/
    receipts/
  extracted/                    # Data extracted from documents
  review/                       # Screenshots for verification
  filed/                        # Copy of filed return and confirmation
```

### Security Notes

- Never store SSN or sensitive data in plain text files — use environment variables or encrypted storage
- Review all auto-filled fields before submission
- Keep the playwright-cli session local (do not expose remotely)
- Delete screenshots containing sensitive info after filing is complete

---

## Key IRS Resources

- File your taxes step by step: https://www.irs.gov/filing/individuals/how-to-file
- Credits and deductions: https://www.irs.gov/credits-deductions-for-individuals
- Check refund status: https://www.irs.gov/refunds
- IRS Free File: https://www.irs.gov/filing/free-file-do-your-federal-taxes-for-free
- Get an IP PIN: https://www.irs.gov/identity-theft-fraud-scams/get-an-identity-protection-pin
- Tax withholding estimator: https://www.irs.gov/individuals/tax-withholding-estimator
- Online account: https://www.irs.gov/payments/your-online-account
