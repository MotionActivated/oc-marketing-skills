# OC-Blue-Ocean-Meta — Examples

## Example 1: AI Security Tool in a Crowded Market

**Input:**
"AI security is getting crowded. Lakera, Rebuff, Prompt Shield, NeMo Guardrails are all in the space. How do we compete?"

**Red Ocean Diagnosis:**
All named competitors compete on: output detection, content filtering, prompt injection detection at the rule/pattern level, compliance reporting. The value curve is converging — everyone has similar features, positioned around "detect and block."

**ERRC Grid:**

```
ERRC GRID
---------
Eliminate: Real-time content scanning as the primary mechanism
  → Scanning outputs tells you what happened, not who instructed it. Detection-after-the-fact is the wrong abstraction layer.

Eliminate: Generic "jailbreak" defense framing
  → Jailbreaks are a user problem. The enterprise threat is agent hijacking via trusted content channels — a different threat model entirely.

Reduce: Compliance reporting depth (table stakes, not differentiator)
  → Reduce investment in compliance dashboard features to what's minimally needed; competitors own that space.

Reduce: Breadth of threat coverage
  → Narrowing to the specific threat (instruction provenance) creates depth competitors can't match without rebuilding from scratch.

Raise: Cryptographic certainty of instruction origin
  → Raise to the level where every agent action can be traced to a verified instruction source — a standard no current tool meets.

Raise: Deterministic enforcement vs. probabilistic detection
  → Current tools are probability-based ("this looks like an injection"). Sentinel is deterministic ("this instruction cannot be verified as originating from an authorized source — block.").

Create: Semantic provenance enforcement — the Instruction Chain of Custody
  → No current tool in the market enforces who gave the instruction, only what the instruction said. This is an entirely new utility dimension.
```

**Buyer Utility Map Audit:**

```
Current industry focus: Use stage (detecting bad outputs during operation). Purchase stage (compliance-friendly positioning).

Underserved cells:
  - Delivery/Setup: No competitor makes agent security architecture decisions easy at deployment time — most require extensive post-deployment tuning.
  - Maintenance: Ongoing provenance auditing and forensics when something does go wrong. Who do you call when an agent did something wrong and you need to prove it wasn't instructed by you?

Blue Ocean opportunity: Delivery stage × Risk Reduction — make the security architecture decision at deployment time rather than patching it during operation. And Maintenance stage × Accountability — give enterprises a forensic trail that holds up in a post-incident review.
```

**Non-Customer Analysis:**

```
Tier 1 (Reluctant buyers): DevSecOps teams who've tried guardrail tools and found them too noisy (false positives blocking legitimate operations). Currently buying reluctantly or building internal solutions.
  → What makes them reluctant: Pattern-based detection creates unacceptable false-positive rates in production. Deterministic provenance enforcement eliminates this objection.

Tier 2 (Refusers): AI governance and legal teams who've assessed AI security tools and decided "they're not mature enough." Currently managing risk through policy, not tooling.
  → What they rejected: Probabilistic tools that create liability ambiguity rather than resolving it. A cryptographic chain of custody gives them what policy documents cannot — proof.

Tier 3 (Unexplored): Enterprise AI program managers who don't think of their problem as "security" — they think of it as "agent reliability" and "audit readiness." They're buying workflow tools. They'd buy Sentinel if positioned as infrastructure, not security.
```

**Blue Ocean Strategy Brief:**

```
BLUE OCEAN STRATEGY BRIEF
-------------------------
Current Red Ocean Position: Guardrail/detection tool competing with Lakera and others on output-layer threat detection.

Strategic Move: Exit the detection layer entirely. Compete on instruction provenance — the layer below detection. Not "did the agent do something bad?" but "was the agent authorized to do what it was told to do?"

New Value Curve: Zero overlap with detection-layer competitors on the primary mechanism. The only tool enforcing cryptographic instruction lineage vs. output pattern scanning.

Target Non-Customer Tier: Tier 2 — enterprise governance and legal teams who rejected probabilistic security tools. Sentinel provides forensic certainty, not probabilistic detection.

Competitive Protection: Rebuilding around provenance enforcement requires competitors to scrap and rearchitect from the model layer — not a feature update. 12–18 month structural moat minimum.

Downstream Implications:
  Big Idea: "You gave it rules. Someone else gave it orders." — The threat isn't misalignment, it's recruitment.
  Offer Architecture: Lead with the forensic audit capability and the chain-of-custody guarantee. Price to the value of incident avoidance, not per-call pricing.
  Awareness Targeting: Tier 2 non-customers (governance teams) are Problem Aware but Solution Unaware — Stage 2 to 3. Don't open with "AI security tool." Open with the threat model they haven't named yet.
  Funnel Design: Thought leadership content establishing the provenance threat model first, then position Sentinel as the infrastructure layer that solves it.
```

---

## Example 2: Freelance Copywriting Course in a Red Ocean

**Input:**
"There are hundreds of copywriting courses. I can't compete on price or celebrity instructors. What's the Blue Ocean move?"

**Red Ocean Audit:**
Competitors compete on: instructor credentials, content volume (number of modules/lessons), frameworks taught, price points. The entire category assumes the same thing — more knowledge = better outcomes. Every course teaches copy. Nobody teaches the transition from learning to earning.

**ERRC Grid:**

```
Eliminate: Comprehensive curriculum design
  → Breadth is the red ocean. Students don't fail because they lack knowledge. They fail because they never deploy.

Eliminate: Celebrity instructor positioning
  → Can't win that game as a solo operator. And it's a distraction — the student's result doesn't depend on who they learned from.

Reduce: Content volume significantly
  → More lessons = more time before deployment. Cut everything not essential to landing client 1.

Reduce: Production quality / polish
  → High production signals prestige but not outcome. Students learning from raw screen recordings from someone making $20k/month outperforms polished video from someone who made it once.

Raise: Speed to first client result
  → Raise dramatically. Every module should have a deployment task, not just a learning task.

Raise: Accountability and action forcing
  → Weekly live calls, built-in peer accountability. The gap in the market is not information — it's momentum.

Create: The "First Client Guarantee" as course architecture
  → The entire course is structured to produce one outcome: your first paying client. If you complete the actions and don't land one in 60 days, refund. No other course does this because no other course is built around action vs. knowledge.
```

**Non-Customer Tier 2 (Key Insight):**
Who refuses to buy copywriting courses? People who've already bought one and got nothing from it. This is the largest segment. They didn't fail because the course was bad — they failed because the course was built for knowledge transfer, not outcome delivery.

The Blue Ocean positioning: not a better copywriting course. A client acquisition system with copywriting as the mechanism.

---

## Example 3: When Blue Ocean Isn't Needed — Skip Criteria

**Input:**
"I have a validated offer converting at 4% on my sales page. Help me improve the copy."

**Blue Ocean Skip Assessment:**
- Position is defined and converting — not a positioning problem
- User is asking for copy optimization — execution layer task
- No evidence of red ocean competition issue or strategic confusion

**Verdict:** Skip OC-Blue-Ocean-Meta. Proceed directly to Offer-Architect (audit the 4% conversion bottleneck) and Wizard-Creative (improve copy execution).

Blue Ocean applies when strategy is the problem. When execution is the problem, execution skills apply. Misapplying Blue Ocean to a copy optimization task wastes time and produces irrelevant output.

---

## Example 4: BOI Index — Killing an Idea Fast

**Input:**
"I'm thinking of building a Telegram bot that gives daily AI prompts to marketers. Thoughts?"

**BOI Index Triage:**

```
BOI INDEX TRIAGE
----------------
Idea: Daily AI prompt delivery bot for marketers via Telegram

Utility: KILL — "Daily AI prompts" is a commodity. There are hundreds of prompt newsletters, databases, and tools. A Telegram bot adds a delivery mechanism but not differentiated value. The buyer's status quo (Google, Reddit, existing newsletters) is adequate. No 10x case.

Price: KILL (downstream of Utility failure) — If utility is weak, no price point makes this a no-brainer. Could potentially charge $5–10/mo but churn would be immediate once novelty fades.

Cost: PASS — A Telegram bot is low build cost. Delivery is automatable. Operationally feasible.

Adoption: PASS — Telegram opt-in is low friction. First-use barrier is minimal.

Verdict: KILL
Revise path: The delivery mechanism (Telegram bot) and cost structure are fine. The utility is the failure. If the bot delivered something genuinely differentiated — e.g., prompts trained on your specific industry's top-performing copy, with weekly A/B test results — the utility case becomes defensible. That's a different product.
```

---

## Example 5: PMS Portfolio Map — Solo Founder with Parallel Projects

**Input:**
"I'm running: an AI agent security protocol (Sentinel), a skills marketplace for agents, a job application automation tool (ProApply), and an auction platform (BidYear). Help me figure out where to focus."

**PMS Portfolio Map:**

```
PMS PORTFOLIO MAP
-----------------
Sentinel Protocol → PIONEER
  Evidence: Cryptographic instruction provenance enforcement for AI agents. No direct competitor at this abstraction layer. Category-defining if executed. Structural moat via patent-pending architecture.
  Action: Invest — this is the asymmetric bet. Protect IP aggressively. Whitepaper and positioning are the near-term leverage points.

Agent Skills Marketplace → MIGRATOR
  Evidence: Above-market concept (structured .md skill format, agent-agnostic) but the marketplace category has precedents (GPT Store, etc.). Differentiated by format and governance layer, not yet Pioneer.
  Action: ERRC candidate — the Pioneer move is building the governance and provenance layer INTO the marketplace so skills have verified lineage. That would be category-defining. Without it, it's a better GPT store.

ProApply AI → SETTLER
  Evidence: Job application automation is a crowded category. Multiple competitors with similar positioning. Competes on execution quality, not structural differentiation.
  Action: Minimize. Use for cash flow if generating revenue. Do not invest in feature development. Consider whether an ERRC move exists — if not, this is a managed decline asset.

BidYear → SETTLER
  Evidence: Auction platform is a mature category. No Blue Ocean signal in the description.
  Action: Minimize or sunset if not generating material revenue. Capital and attention belong with Pioneer assets.

Portfolio Health:
  Pioneer count: 1 (Sentinel)
  Migrator count: 1 (Skills Marketplace)
  Settler count: 2 (ProApply, BidYear)
  Time allocation to Settlers: Unknown — but if > 20%, rebalance immediately
  Recommended shift: Sentinel gets primary focus. Skills Marketplace gets ERRC analysis to find the Pioneer move. Settlers get minimized or sunseted.
```
