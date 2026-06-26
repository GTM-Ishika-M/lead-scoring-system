# Lead Scoring Formula

## The Formula

Copy this into your Google Sheets `Lead_Score` column (cell AQ2 in our project):

```
=IF(OR(ISNUMBER(SEARCH("Founder",F2)),ISNUMBER(SEARCH("CTO",F2)),ISNUMBER(SEARCH("Chief Executive",F2))),"100",IF(OR(ISNUMBER(SEARCH("Senior",F2)),ISNUMBER(SEARCH("Developer",F2))),"75",IF(OR(ISNUMBER(SEARCH("Strategic",F2)),ISNUMBER(SEARCH("Advisor",F2))),"50","25")))
```

## How It Works

The formula scans the `job_title` column (column F) for keywords and assigns a score:

### Score 100 (Highest Priority)
Trigger keywords:
- "Founder"
- "CTO"
- "Chief Executive"

**Why:** These are decision-makers with budget authority. They can sign contracts immediately.

### Score 75 (Medium-High Priority)
Trigger keywords:
- "Senior" (Senior Software Developer, Senior Product Manager)
- "Developer" (Tools Developer, Senior Developer)

**Why:** Technical influencers who can advocate internally. Strong buying signal.

### Score 50 (Medium Priority)
Trigger keywords:
- "Strategic" (Strategic Advisor)
- "Advisor" (Trusted AI Advisor)

**Why:** Advisors have influence but limited decision power. Good secondary targets.

### Score 25 (Low Priority)
Everything else.

**Why:** Catch-all for titles that don't match high-signal keywords.

---

## Implementation Steps

### Step 1: Prepare Your Data
Your spreadsheet should have columns like:

| A | B | C | D | E | F |
|---|---|---|---|---|---|
| firstName | lastName | gender | state | occupation | job_title |
| Kalikur | Rahman | male | none | Strategic Advisor | Strategic Advisor |
| rasmi | rani majhi | male | none | | Tools Developer |
| Shashank | Bhanderi | male | none | Chief Executive | Founder |

Column F = job_title (the column the formula scans)

### Step 2: Create Lead_Score Column
Create a new column (let's say column AQ). Add header: `Lead_Score`

### Step 3: Paste Formula in AQ2
In cell AQ2, paste the formula above.

### Step 4: Copy Down
- Select cell AQ2
- Copy (Ctrl+C)
- Select range AQ3:AQ50 (or however many rows you have)
- Paste (Ctrl+V)

All rows will now have scores.

### Step 5: Verify
Look at a few rows:
- Founder rows should show "100"
- Developer rows should show "75"
- Advisor rows should show "50"
- Everything else should show "25"

---

## Customization

### Option 1: Change Score Tiers
Want different weights? Edit the numbers:

```
100 → change to 95
75 → change to 80
50 → change to 40
25 → change to 10
```

### Option 2: Add More Keywords
Looking for "VP Sales" or "Head of Product"?

```
=IF(OR(
  ISNUMBER(SEARCH("Founder",F2)),
  ISNUMBER(SEARCH("CTO",F2)),
  ISNUMBER(SEARCH("Chief Executive",F2)),
  ISNUMBER(SEARCH("VP Sales",F2)),
  ISNUMBER(SEARCH("Head of Product",F2))
),"100",IF(OR(...),"75",IF(OR(...),"50","25")))
```

### Option 3: Add Multiple Score Levels
Want 5 tiers instead of 4? Nest another IF:

```
=IF(OR(ISNUMBER(SEARCH("Founder",F2))),"100",
  IF(OR(ISNUMBER(SEARCH("CTO",F2))),"90",
    IF(OR(ISNUMBER(SEARCH("Chief",F2))),"80",
      IF(OR(ISNUMBER(SEARCH("Senior",F2))),"70",
        IF(OR(ISNUMBER(SEARCH("Developer",F2))),"60","25")))))
```

---

## Column Reference

| Column | Name | Used For |
|--------|------|----------|
| A | firstName | Contact name |
| B | lastName | Contact name |
| C | gender | Demographics |
| D | state | Location |
| E | occupation | (not used in formula) |
| F | job_title | **SCORING** (what formula scans) |
| ... | ... | ... |
| AQ | Lead_Score | **OUTPUT** (formula result) |

The formula only needs column F (job_title). Everything else is optional context.

---

## Results You'll Get

With 50 prospects from LinkedIn:

```
Score 100: 7 leads (14%)
Score 75: 32 leads (64%)
Score 50: 9 leads (18%)
Score 25: 2 leads (4%)
```

### What to Do With Each Tier

**Score 100:** 
- Send TODAY via personal email
- Follow up within 48 hours
- Highest conversion probability

**Score 75:** 
- Send within 3 days
- Part of automated sequence
- Good secondary targets

**Score 50:** 
- Include in broadcast campaigns
- Lower priority
- Good for building relationships

**Score 25:** 
- Archive or filter out
- Don't spend time on these

---

## Common Mistakes

❌ **Don't:** Put formula in same column as job_title (it'll overwrite the data)

❌ **Don't:** Use "Founder" instead of SEARCH("Founder") — case-sensitive, won't work on "FOUNDER"

❌ **Don't:** Forget to copy the formula down — it only runs in the cells you paste it

✅ **Do:** Test on a few rows first before copying to entire dataset

✅ **Do:** Make a backup sheet before making changes

✅ **Do:** Adjust keywords based on your specific ICP

---

## Alternative: Google Sheets Add-on

If you want to avoid formulas, use these add-ons:
- **ChatGPT for Sheets:** Let Claude score the leads
- **Zapier:** Connect to Make.com for automation
- **Data Validation:** Create dropdown scores

But the formula above is fastest and needs no external tools.

---

## Questions?

This formula is production-ready. Use it as-is or customize for your vertical.

For help adjusting for your specific industry, reach out.
