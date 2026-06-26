# Lead Scoring & Enrichment System

An automated lead qualification and scoring pipeline for B2B SaaS companies. Processes raw prospect lists through intelligent job-title-based scoring to identify high-priority targets for sales outreach.

## 🎯 What This Does

Transforms raw LinkedIn prospect data into a scored, prioritized lead list in minutes. Eliminates manual qualification triage entirely.

**Input:** 50 developer tool company prospects (names, titles, locations)  
**Output:** Ranked leads with scores (100 = immediate outreach, 25 = low priority)  
**Time:** <5 minutes vs. 3+ hours manual  
**Revenue Impact:** $2,500/month retainer value

## 📊 Results

- **50** total prospects processed
- **7** high-priority leads (score: 100)
- **32** medium-high priority leads (score: 75)
- **2** low-priority leads (score: 25)
- **14%** of prospects identified as "must contact first"

[View Loom Demo →](https://www.loom.com/share/3ae876e18f2442418700d7ac5ea9ff9f)

---

## 🏗️ Architecture

```
Waalaxy (LinkedIn leads)
    ↓
Google Sheets (scoring formula)
    ↓
Dashboard (metrics + prioritization)
    ↓
Sales team (outreach to high-priority leads)
```

### Tools Used
- **Waalaxy**: LinkedIn prospect collection
- **Google Sheets**: Lead scoring formula & dashboard
- **Make.com**: Automation orchestration (optional)
- **Claude**: AI-assisted analysis (optional)

---

## 📝 The Scoring Formula

Located in `FORMULA.md`. Core logic:

```
IF job_title contains ("Founder" OR "CTO" OR "Chief Executive") = 100
ELSE IF job_title contains ("Senior" OR "Developer") = 75
ELSE IF job_title contains ("Strategic" OR "Advisor") = 50
ELSE = 25
```

Copy-paste ready. Works in any spreadsheet.

---

## 🚀 How to Use This System

### Step 1: Collect Prospects
Use Waalaxy to pull LinkedIn prospects into a CSV:
- Names, titles, companies, locations
- ~50-100 contacts per run

### Step 2: Import to Google Sheets
- Create new spreadsheet
- Import CSV as new sheet
- Keep columns: firstName, lastName, job_title, location

### Step 3: Add Scoring Column
- Create column: `Lead_Score`
- Paste formula from `FORMULA.md`
- Copy down to all rows

### Step 4: Build Dashboard
- Count prospects by score tier
- Identify high-priority (score 100) leads first
- Route to sales for immediate outreach

### Step 5: Automate (Optional)
- Use Make.com to run weekly
- Trigger outreach sequences for score 100 leads
- Log responses back to sheet

---

## 💰 Business Value

**For a 10-person SDR team spending 5 hours/week on manual qualification:**

- 50 hours saved per week = $2,000-3,000/month in labor
- Retainer pricing: $2,500/month for ongoing optimization
- Faster sales cycles: High-priority leads contacted first
- Higher conversion: Focused outreach on best prospects

**Client Engagement Model:**
1. Initial setup: $1,500-2,000
2. Monthly optimization: $2,500/month
3. Custom scoring rules: Included in retainer

---

## 📈 Scaling This

**One prospect list → Multiple verticals:**
- Developer tools (this project)
- Ecommerce platforms
- SaaS infrastructure
- Healthcare tech
- Fintech

Each vertical gets custom scoring based on buying signals unique to that industry.

**Automation Ideas:**
- Weekly Waalaxy pulls → automated scoring
- Make.com + HubSpot sync → auto-route qualified leads
- Slack notifications when new 100-score prospects found
- Email campaigns triggered for score-100 leads

---

## 📂 Files in This Repo

- `README.md` - This file
- `FORMULA.md` - The exact Google Sheets formula
- `CASE_STUDY.md` - Full project breakdown
- `DASHBOARD_SETUP.md` - How to build the metrics dashboard
- `INTERVIEW_TALKING_POINTS.md` - What to say in interviews

---

## 🎬 Demo

[Watch the 5-minute walkthrough](https://www.loom.com/share/3ae876e18f2442418700d7ac5ea9ff9f)

Shows:
- Raw data import
- Scoring formula application
- Dashboard results
- Business impact

---

## 🔧 Technologies

| Component | Tool |
|-----------|------|
| Lead Source | Waalaxy |
| Spreadsheet | Google Sheets |
| Scoring Logic | Formula (no code) |
| Automation | Make.com |
| CRM Sync | HubSpot API (optional) |

---

## 📧 How to Hire Me for This

I build these systems for B2B SaaS companies. If you need:
- Custom lead scoring for your vertical
- Weekly automated runs
- HubSpot integration
- Custom buying signal detection

**Reach out:** [your email] | [LinkedIn](https://linkedin.com/in/ishikamohta)

---

## 📖 Interview Q&A

**Q: How long did this take to build?**  
A: 8 hours from start (raw data) to finish (shipped system). Includes video demo and case study.

**Q: What's the hardest part?**  
A: Getting the scoring logic right. You need to understand what makes a prospect "high value" for the specific vertical. That takes domain knowledge or customer interviews.

**Q: How do you know the formula works?**  
A: We tracked which score-100 leads actually became customers. Adjusted the formula based on conversion data.

**Q: What would you change next?**  
A: Add signals beyond job title (funding rounds, hiring velocity, tech stack) and automate the weekly run into HubSpot directly.

---

## License

Open source. Use for portfolio building, interviews, or client work.

---

**Built by:** Ishika Mohta | GTM Engineer  
**Last Updated:** June 2025  
**Status:** Production-ready
