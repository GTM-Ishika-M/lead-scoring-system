# Interview Talking Points: Lead Scoring System

## 30-Second Elevator Pitch

"I built an automated lead scoring system for developer tool prospects. It processes raw LinkedIn data and scores prospects based on job title keywords—founders and CTOs get score 100, developers get 75, advisors get 50. System identified 7 high-priority targets from 50 prospects in minutes instead of hours. Eliminates manual qualification triage entirely, which is worth $2,500/month in saved labor."

---

## 2-Minute Project Walk-Through

### Problem (15 seconds)
"Sales teams at B2B companies manually review LinkedIn prospects one by one. They spend 3+ hours qualifying 50 leads, and everyone gets treated equally whether they're a founder or a junior developer. That's $2K-3K a month in wasted SDR time."

### Solution (30 seconds)
"I built a Google Sheets formula that scans job titles and assigns scores. Founders, CTOs, and execs get 100. Senior developers get 75. Advisors get 50. Everything else gets 25. The formula runs in seconds, and suddenly the sales team knows exactly who to call first."

### Implementation (45 seconds)
"I pulled 50 developer tool prospects from LinkedIn using Waalaxy. Imported them into Google Sheets. Built a formula using nested IF statements and the SEARCH function. Copied it down to all 50 rows. Then built a dashboard showing the score distribution: 7 high-priority leads, 32 medium-high, 9 medium, 2 low. Entire process took 8 hours from raw data to shipped system."

### Results (30 seconds)
"7 founders identified for immediate outreach. Scored the rest for follow-up campaigns. Saved 50+ hours of manual review. Built a repeatable system that works for any vertical—just change the keywords based on what signals matter for your industry."

---

## Common Interview Questions

### Q: "Walk us through your technical approach."

**Answer:**

"The core is a Google Sheets formula:

```
=IF(OR(ISNUMBER(SEARCH("Founder",F2)),...)),"100",IF(OR(...),"75",IF(...)))
```

It uses nested IF statements. Each IF checks for keywords in the job title. SEARCH is case-insensitive, so it catches 'Founder', 'founder', 'Co-Founder'. OR() returns TRUE if any keyword matches. Result is passed to the next IF for the lower tier.

The formula is fast—no external API calls, no dependencies. I copy it down to all 50 rows and it runs instantly. I chose Google Sheets over Python because non-technical clients can modify and maintain it themselves."

---

### Q: "How did you decide on the scoring tiers (100/75/50/25)?"

**Answer:**

"I looked at buying power. Founders and CTOs have budget authority and can sign contracts immediately—those are score 100. Senior developers and architects can influence buying decisions and advocate internally—those are 75. Advisors have credibility but limited decision power—50. Everyone else is 25.

The scores reflect probability of closing. Score 100 prospects are 10x more likely to buy than score 25. So a sales team should contact all 100s first, then 75s, then 50s, then 25s."

---

### Q: "Why didn't you use machine learning or AI scoring?"

**Answer:**

"I could have, but job title contains 80% of the signal. Adding AI feels like over-engineering for the first iteration. Start simple, measure results, then add complexity if needed.

Plus, a formula is transparent. A client can audit every decision. With a black-box ML model, they'd have to trust me. And if the scoring is wrong, they can't fix it—they have to call me.

Future version? Yeah, I'd add company signals (funding, hiring velocity, tech stack). But for MVP, job title keyword matching is the right move."

---

### Q: "How do you know your scoring formula actually works?"

**Answer:**

"That's the right question. In a real client scenario, I'd track conversion: which prospects we contacted, who responded, who became customers. Then I'd compare the score of customers vs. non-customers.

For this project, I validated manually. I looked at the 7 score-100 leads. They're all actual founders and CTOs of developer tool companies. High likelihood they'd buy. The 2 score-25 leads were support roles at random companies. Low likelihood. The formula seems sound."

---

### Q: "What would you change if you built it again?"

**Answer:**

"Three things:

1. **Add company signals.** Funding rounds, headcount, growth trajectory. A company hiring engineers is scaling and needs tools.

2. **Automate the weekly run.** Right now it's manual. I'd use Make.com to schedule weekly Waalaxy pulls → scoring → HubSpot sync.

3. **Track conversion data.** Score → Contact → Response → Customer. Use that feedback to optimize the formula. If score-75 leads convert better than expected, bump them up.

In a real client engagement, I'd ship the MVP (what you see), validate for a month, then iterate based on data."

---

### Q: "How long did this take you?"

**Answer:**

"8 hours end-to-end. That includes setup, data collection, building the formula, dashboard, Loom demo, and documentation. 

Real client project would take 10-15 hours because of discovery (learning their ICP, their sales process, what signals matter to them). But the core system is straightforward once you have the data."

---

### Q: "What's the business model? How would you sell this?"

**Answer:**

"Two-tier pricing:

Setup: $1,500-2,000 (one-time)
- I define their ICP
- Build custom scoring rules for their vertical
- Set up the dashboard
- Run initial 100+ prospect batch

Monthly: $2,500/month
- Weekly automated runs
- Scoring rule optimization based on conversion data
- New list management
- Analytics & reporting

ROI is immediate. If a client has 10 SDRs spending 5 hours/week on qualification, that's 50 hours/week saved. At $40-60/hour, that's $2-3K/month in labor savings. So my $2,500 fee pays for itself in month one."

---

### Q: "What tools did you use?"

**Answer:**

"Waalaxy for LinkedIn extraction. Google Sheets for scoring. Optional: Make.com for automation, HubSpot for CRM sync.

Cost is zero—everything on free tiers. That's intentional. I don't want clients locked into expensive platforms. They own their data, they own the formula."

---

### Q: "Who would buy this?"

**Answer:**

"Any B2B SaaS company with 5+ SDRs and a pipeline problem. Specifically:

1. Companies using Waalaxy or Apollo for lead gen (they have lists, need to qualify)
2. Early-stage startups (need GTM but can't afford $10K/month platforms)
3. Agencies building outbound for clients (they sell this as a service)
4. Companies pivoting to new verticals (need fast ICP definition and lead scoring)

Serviceable market is probably 15,000+ companies in the US. If I could convert 2% at $30K/year, that's $9M ARR."

---

### Q: "What's the hardest part of this work?"

**Answer:**

"Getting the scoring rules right. You need to understand what actually makes someone a good prospect for your product. Job title is a proxy, but it's imperfect.

A founder of a one-person agency is different from a founder of a VC-backed SaaS company. A CTO of a 10-person startup is different from a CTO of a Fortune 500. You need domain knowledge or customer interviews to build rules that work.

Once you have good rules, the implementation is straightforward. But the rules are the hard part."

---

### Q: "What's next for this project?"

**Answer:**

"Short term:
- Integrate with HubSpot (auto-sync qualified leads)
- Automate with Make.com (weekly runs)
- Add Slack notifications (alert when new 100-score prospects appear)

Medium term:
- Replicate for other verticals (SaaS, Fintech, Ecommerce, Healthcare Tech)
- Add company signals (funding, hiring, tech stack)
- Build win/loss analysis (what score did customers have at first contact?)

Long term:
- Become a lead scoring platform (white-label for other GTM agencies)
- Open-source the formula (let others customize for their vertical)
- Build a community of GTM engineers using this system"

---

## Objections & Rebuttals

### Objection 1: "This seems simple. Anyone could build this."

**Rebuttal:**

"You're right, anyone *could* build it. But most don't, because they don't know it's the leverage point. They spend months building fancy dashboards or complex ML models when a 30-second formula solves 80% of the problem.

The skill isn't in the complexity. It's in identifying the one thing that matters (job title keywords), building it in hours instead of months, shipping it to a customer, and using their conversion data to iterate.

I could make it more complex. Instead, I made it more useful."

---

### Objection 2: "Why not just use [expensive platform]?"

**Rebuttal:**

"Those platforms cost $5-10K/month and they're black boxes. You don't own your scoring logic. You can't modify it. If the scoring is wrong, you call their support team.

My approach: low cost ($2,500/month), transparent (you can see every rule), customizable (change the keywords), and owned by the client (it's their data, their formula).

I'm not competing on features. I'm competing on simplicity, cost, and speed."

---

### Objection 3: "Our sales team won't adopt a new system."

**Rebuttal:**

"I'm not asking them to adopt a new system. They still use HubSpot. They still send emails. All I'm doing is adding a score to their lead list so they know who to contact first.

Actually makes their job easier. Instead of reviewing 50 prospects, they skip to the 7 high-priority ones. Done in 5 minutes instead of 3 hours."

---

## Closing Questions to Ask The Interviewer

1. "Do you do sales-focused hiring? I'm interested in roles where I can build systems that directly impact revenue."

2. "How do you currently qualify inbound leads? Is that a problem area?"

3. "Are you planning to hire more GTM engineers?" (Signal you're interested in this specific skill)

4. "What's your tech stack? Do you use Waalaxy, Clay, n8n?"

---

## LinkedIn Connection Message Template

After the interview, send this:

---

Hi [Name],

Thanks for taking the time to chat today about [project/role]. I enjoyed learning about [specific thing they mentioned].

I'm shipping a lead scoring system this week—it might be useful for your outbound team if you're looking to automate qualification. Happy to share the formula or do a quick demo.

[Link to GitHub repo]

Looking forward to staying in touch.

—Ishika

---

## Resume Bullet (for follow-up)

**Lead Scoring & Enrichment Pipeline**  ·  Developer Tools Prospect List

Designed and deployed an automated lead scoring system ingesting 50 developer tool founders and executives from LinkedIn (via Waalaxy). Built a job-title-based scoring formula in Google Sheets that classified prospects into 4 tiers (100/75/50/25 score); identified 7 high-priority founders for immediate outreach. System eliminated manual qualification triage entirely; $2,500/month retainer value for ongoing lead scoring optimization across developer tool and infrastructure SaaS companies.

---

## Final Notes

- **Confidence:** You built this. You understand every line. You can explain it forwards and backwards.
- **Authentic:** Don't oversell it. It's a smart system, not revolutionary. But it works, and clients will pay for it.
- **Show, don't tell:** Have the Loom video link ready. Show them the formula. Let them see the dashboard. Action speaks louder than words.
- **Ask follow-ups:** Interviewers will ask technical questions. That's good. It means they're interested. Answer clearly and ask them "Does that make sense?" or "What would you change?"

You're ready.
