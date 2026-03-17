# OC-Lead-Orchestrator — Examples

## Example 1: Cold-to-Client Funnel for AI Automation Consulting

**Input:**
"Design a complete lead gen funnel for my AI automation consulting. Target: agency owners. Starting from cold paid traffic."

**Funnel Map:**

```
STAGE 1 — Awareness Ad
Arriving Trust Level: 0
Asset: Facebook/Instagram video ad (30–60 sec)
Target Action: Click to landing page
Ask Appropriateness: MATCH — asking for attention and a click only
Leak Point: Don't click → retargeting pool
Skill Applied: Awareness-Sentinel (Stage 2 — problem aware) + Wizard-Creative
Copy Direction: Lead with the 11pm email pain. No product mention. CTA: "See how 3 agency owners fixed this."

STAGE 2 — Lead Magnet Landing Page
Arriving Trust Level: 1
Asset: Landing page + lead magnet: "The Agency Automation Audit: 10 Questions to Find the Work That Shouldn't Require You"
Target Action: Email opt-in
Ask Appropriateness: MATCH — email for a useful free tool is a fair exchange at trust level 1
Leak Point: Land but don't opt-in → exit intent popup with social proof; then retarget
Skill Applied: Offer-Architect (audit as offer with value equation framing) + Wizard-Creative (page copy)

STAGE 3 — Nurture Sequence (5 emails, 7 days)
Arriving Trust Level: 2
Email 1 (Day 0): Welcome + deliver audit. Job: Trust establishment. CTA: None.
Email 2 (Day 2): "The 20% of your work that doesn't need you." Job: Mechanism intro. CTA: Read case study link.
Email 3 (Day 4): Case study — agency owner who removed 11 hours/week. Job: Proof. CTA: None.
Email 4 (Day 6): "The objection I hear most." Job: Handle "I don't have time to implement." CTA: Soft — "reply if you want to talk through your situation."
Email 5 (Day 8): The offer. Job: Convert interest to discovery call. CTA: Book a 30-min audit call.
Skill Applied: Awareness-Sentinel (Stage 3 by email 2, Stage 4 by email 5) + Wizard-Creative per email

STAGE 4 — Discovery Call Booking Page
Arriving Trust Level: 3
Asset: Simple booking page with offer preview and testimonials
Target Action: Book a 30-min call
Ask Appropriateness: MATCH — 30 minutes is proportional to trust level 3
Leak Point: Visit page but don't book → follow-up email day 10
Skill Applied: Offer-Architect (risk reversal, proof elements)

STAGE 5 — Discovery Call → Proposal
Arriving Trust Level: 4
Asset: Call + follow-up proposal email
Target Action: Sign engagement agreement
Skill Applied: Offer-Architect (close objections, value stack, guarantee)
```

---

## Example 2: Evergreen Email Funnel Audit — Leak Diagnosis

**Input:**
"My email funnel has 800 subscribers. 45% open rate on email 1, drops to 12% by email 4, and almost no one books a call from email 5."

**Leak Diagnosis:**

```
Stage 1 (Ad → Opt-in): Not reported as a problem.

Stage 2 (Email 1 open rate 45%): HEALTHY. Strong. Sender trust and subject line working.

Stage 3 (Email 4 open rate 12%): LEAK HERE.
Likely Cause: Emails 2 and 3 are not building forward momentum — they may be pure value-delivery without a connecting thread that makes email 4 feel like the natural next thing to read. Or subject lines in emails 2–4 are generic ("Value tip #2").
Fix: Audit email 2 and 3 subject lines. Introduce open loops at the end of each email that the next email closes ("I'll show you the actual system in Wednesday's email"). Apply Wizard-Creative to body copy for specificity.

Stage 4 (Email 5 call booking): LEAK HERE.
Likely Cause: Email 5 is hitting a prospect who hasn't been warmed to Stage 4 awareness yet — because emails 2–4 leaked. Also possible: the offer in email 5 isn't concrete (no specific outcome, no risk reversal, no urgency).
Fix: Run Offer-Architect on the discovery call offer. Add a specific promise to the call ("In 30 minutes we'll identify the top 3 tasks in your business that don't require you"). Add testimonial from a call that produced results. Consider adding email 6 as a second offer attempt 3 days after email 5 for non-openers.
```

**Priority fixes in order:**
1. Rewrite email 2 and 3 subject lines + add open loops
2. Apply Offer-Architect to the discovery call ask in email 5
3. Add email 6 as a case study / final attempt for non-bookers

---

## Example 3: Product Launch Sequence — 7-Day Open Cart

**Input:**
"I'm launching a $497 course on AI prompt engineering for marketers. List size: 2,200. Build the launch sequence."

**Pre-Launch (starts 10 days out):**

| Day | Email Job | Subject Direction | CTA |
|-----|-----------|-----------------|-----|
| -10 | Problem seeding | "The gap between marketers who use AI and those who get AI to work" | None |
| -7 | Mechanism preview | "Why prompt templates fail (and what works instead)" | Read linked post |
| -4 | Social proof + case study | "How [Name] cut their content production time by 60%" | None |
| -1 | Cart open announcement | "Tomorrow: [Course Name] opens — what's inside" | Watch for tomorrow |

**Open Cart (7 days):**

| Day | Email Job | Subject Direction | CTA |
|-----|-----------|-----------------|-----|
| 1 | Full offer reveal | "It's open: [Course Name] — everything inside" | Buy |
| 2 | Objection: "I'm not technical enough" | "You don't need to be technical — here's why" | Buy |
| 3 | Case study / result story | "[Name] shipped 3 campaigns in a week using this" | Buy |
| 5 | Objection: "Is this worth $497?" | "The math on what this is actually worth" | Buy |
| 6 | Reminder — closes tomorrow | "Last day — [Course Name] closes at midnight" | Buy |
| 7 AM | Final call | "Closes tonight" | Buy |
| 7 PM | Last hours | "4 hours left" | Buy |

**Notes:**
- Day 5 and 6 urgency is legitimate only if cart actually closes. Do not fake it.
- Day 3 case study should be a real result. If you don't have one, substitute a beta tester outcome or a detailed walkthrough of the mechanism producing a result.
- Post-close: Non-buyer gets a one-question feedback email: "We closed the cart — mind if I ask why it wasn't the right fit?" Responses feed next launch.
