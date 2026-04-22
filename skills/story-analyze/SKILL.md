---
name: story-analyze
description: Analyzes an already-written story (founder pitch, testimonial, case study, marketing copy, About page, keynote draft, product description, bio, sales script, ad copy) against the Kindra Hall / Stories That Stick framework, then optionally converts it into a different story type for a different audience. Use whenever the user asks to "look at this story," "evaluate this pitch," "is this working," "diagnose what's wrong with my About page," "score my testimonial," "this isn't landing — why," "audit this," "what kind of story is this," "rewrite this for investors/customers/my team," "convert this into a founder story," "same story but for a different audience," or hands over any block of marketing/sales/leadership copy for a second opinion. Also trigger when the user pastes a story and asks whether it's good, why it's not converting, how to fix it, or wants the same core material reframed for a different audience. This is the diagnostic-and-conversion skill for existing story material.
---
 
# Story Analyzer & Converter
 
Diagnostic and conversion tool for existing story drafts, built on the Kindra Hall / *Stories That Stick* framework. Two jobs:
 
1. **Diagnose** what the user has — which of the four story types it is (or whether it's a story at all), how well it works, and where it's failing.
2. **Convert** — take the same underlying life event and retell it as a different story type for a different audience.
This skill complements the four builder skills (`story-value`, `story-founder`, `story-purpose`, `story-customer`). Those skills build stories from scratch. This one analyzes and transforms stories that already exist.
 
## When to use this skill
 
The user has **already written something** and wants it analyzed, scored, or transformed. Common signals:
 
- "Can you look at this and tell me if it's working?"
- "Why isn't my About page converting?"
- "Evaluate this pitch"
- "What's wrong with this testimonial?"
- "Score my founder story"
- "I wrote this for investors — can you rewrite it for customers?"
- "Turn this into a value story"
- "Same story, but for my team / for a hiring page / for the press"
- "Diagnose this"
- User pastes a block of copy and asks "is this good?"
If the user has **not yet written anything** and wants to build a story from scratch, redirect to the appropriate builder skill:
- New sales copy / pitch / landing page → `story-value`
- New investor pitch / About page / origin story → `story-founder`
- New leadership speech / all-hands / team rally → `story-purpose`
- New testimonial system / review collection → `story-customer`
## The core insight — same story, different audiences
 
From the book: the four story types **overlap**. They're distinct framings of the same raw material, chosen to serve a specific audience and goal. A single life event in a founder's past can be told as:
 
- A **Founder Story** (to investors): "Here's why I'm the right person to bet on."
- A **Value Story** (to customers): "Here's what my product does for people like you."
- A **Purpose Story** (to the team): "Here's a lesson that applies to what we're doing right now."
- A **Customer Story** (if there's a customer angle): "Here's a real user, in their own voice."
The book's canonical example of this is **VetBilling**. Suzanne Cannon's dog got sick, she couldn't afford the $4,000 bill, and that pain led her to build VetBilling — flexible payment plans for vet clinics. She told that **Founder Story** to vets and signed up lots of clinics. But she had no revenue. Vets weren't actually *using* the service.
 
The founder story wasn't wrong — it was just the wrong story for that audience and goal. Vets had already signed up; they didn't need more convincing that Suzanne was committed. What they needed was a **Value Story** — vets like them, in the painful moment of turning away a pet owner who couldn't pay, using VetBilling to save the pet. Same underlying truth, different story type. Revenue tripled to quadrupled.
 
**The evaluator's job is to help the user do this deliberately.** Diagnose what they have, figure out what they actually need, and convert one to the other.
 
## The framework (shared foundation — keep this in mind throughout)
 
Every story type uses the same underlying structure, so the diagnostic rubric is consistent:
 
**Structure:** Normal → Explosion → New Normal
- **Normal**: the character's world before the change
- **Explosion**: the moment things shift
- **New Normal**: what life/the character/the business looks like after
**Four components:**
1. **Identifiable character** — a specific person, not a company or segment
2. **Authentic emotion** — what the character felt, not what the marketer feels
3. **A significant moment** — specific in time and space, zoomable-in
4. **Specific details** — resonant with the target audience
**Four story types:**
| Type | Character | Told By | Audience | Goal |
|---|---|---|---|---|
| Value | Customer in pain | Company | Prospect | Sell the transformation |
| Founder | Founder | Founder (or proxy) | Investors / customers / talent | Sell the person |
| Purpose | Leader (in earlier life) | Leader | Team | Align around a message |
| Customer | Customer | Customer themselves | Prospect | Credibility through authentic voice |
 
## Part 1: Diagnosis
 
When the user hands you a story, run this diagnostic. Don't skip steps — and show your reasoning to the user so they learn the framework.
 
### Step 1: Is this actually a story?
 
Before classifying what type, check whether it's a story at all. The book's warning: "not everything is a story." An "Our Story" web page that says "hydraSense transforms the pure, refreshing power of seawater into gentle comforting hydration..." is not a story. It's product copy pretending to be one.
 
Minimum bar for being a story: there is a **character** doing something in a **specific moment** with some **emotional dimension**, and something **changes** (Normal → Explosion → New Normal, even if compressed).
 
If the text fails this bar, say so directly. Don't classify what type it is — tell the user they don't have a story yet, show them what's missing, and suggest either rewriting against the right builder skill or identifying which real-life moment they're trying to describe.
 
### Step 2: Identify who the character is and who's telling it
 
Ask two questions of the text:
 
1. **Who is the main character?** A customer? The founder? The leader? An unnamed "you" or "users" (warning sign — that's a segment, not a character)?
2. **Who is the narrator/voice?** The company? The founder themselves? A leader addressing a team? A customer in their own words?
The **combination of character + narrator** is the strongest signal for type:
 
| Character | Narrator | Probable type |
|---|---|---|
| Customer | Company | Value Story |
| Founder | Founder or proxy | Founder Story |
| Leader (in prior life) | Leader | Purpose Story |
| Customer | Customer themselves | Customer Story |
 
Edge cases:
- **Founder telling a story about themselves that's really about the product** → was trying to write a Founder Story but drifted into Value Story territory. Flag this.
- **Company narrating a polished story that's attributed to a customer** → Value Story masquerading as Customer Story. Flag this (the McDonald's UK Filet-O-Fish mistake from the book — credibility is lost because the source is wrong).
- **Leader telling a story about a customer** → this is often a Value Story being told inside a leadership context. Fine, but distinct from a Purpose Story.
### Step 3: Infer the intended audience and goal
 
Look at where the story is being used (landing page? investor deck? internal town hall? review form?) and what action it's asking for. If the user didn't tell you, ask. Common audience/goal combinations:
 
- Prospects, asking them to buy → Value or Customer Story
- Investors, asking them to fund → Founder Story
- Customers, asking them to trust a new company → Founder Story (for credibility) or Value Story (for transformation)
- Talent, asking them to apply → Founder Story (for passion) or Purpose Story (for mission)
- Team, asking them to align or persevere → Purpose Story
- Prospects skeptical of marketing → Customer Story (for authenticity)
### Step 4: Score the four components
 
Rate each component 0-3:
- **0** — missing entirely
- **1** — present but vague or generic
- **2** — present and specific
- **3** — present, specific, and resonant with the target audience
Components:
- **Identifiable character**: Is there a specific person (or the narrator, for Purpose) — named or describable with 1-3 concrete details? Or is it a segment/persona/"our customers" (plural)?
- **Authentic emotion**: Can you feel what the character felt? Or is the emotion generic ("frustrated") or missing?
- **Significant moment**: Is there a single zoomed-in moment in time and space? Or is it vague ("one day," "over time")?
- **Specific details**: Are there details the target audience will recognize from their own life? Or is it abstract?
A score under 6/12 means the story is not landing even if the type is right. Highlight the weakest component first — that's usually the highest-leverage fix.
 
### Step 5: Score the structure
 
Check each phase of Normal → Explosion → New Normal:
- **Normal present?** Does the reader understand the character's world *before* the change? This is the most commonly skipped phase. Without it, the audience has no reason to care.
- **Explosion clear?** Is there a specific moment of change? Or does the story drift into the new state without a pivot?
- **New Normal tied to the opening?** Does the ending pay off the emotional stakes set in the Normal? Or does it just list outcomes?
The single most common structural failure: **skipping or rushing the Normal.** The story jumps to "then they used our product and loved it" without establishing the pain. Call this out when you see it.
 
### Step 6: Check for type-specific pitfalls
 
Once you know the type, check the specific pitfalls for that type:
 
**If Value Story:**
- Is the product the main character instead of a person? (#1 mistake)
- Is there too much product description instead of transformation?
- Is the character a segment ("our users") or a specific person?
**If Founder Story:**
- Is the founder removed from their own story?
- Has the struggle been airbrushed out (only sunny-side moments)?
- Is it actually a Value Story in disguise (story is mostly about the product's benefits, not the founder)?
- Is it emotionally tuned to the audience — grit for investors, passion for talent, "why I built this" for customers?
**If Purpose Story:**
- Is the message crystal clear? Could a stranger hear the story cold and guess the message?
- Is the story actually serving the message, or is it a great story searching for a point?
- Is there genuine vulnerability from the leader, or performative humility?
- Does the audience end the story seeing themselves, not admiring the leader?
**If Customer Story:**
- Is the customer's own voice preserved, or has it been polished into marketing copy?
- Has the "before" (Normal) been captured, or did the customer jump straight to praise?
- Are the weird, specific, imperfect details preserved? Or sanded off?
- Is the source clear — is it unmistakably the customer speaking?
### Step 7: Deliver the diagnosis
 
Structure the diagnosis for the user like this:
 
> **What you have:** [Story type] — [brief summary of why you classified it that way, e.g., "the founder is the character, you're the narrator, and the arc is about the company's origin"]
>
> **Intended audience:** [who you inferred, based on context]
>
> **Structure score:**
> - Normal: [present and vivid / present but rushed / missing]
> - Explosion: [clear / vague / missing]
> - New Normal: [pays off the Normal / disconnected / missing]
>
> **Component scores (out of 3 each):**
> - Character: X/3 — [brief why]
> - Emotion: X/3 — [brief why]
> - Moment: X/3 — [brief why]
> - Details: X/3 — [brief why]
>
> **Type-specific check:** [what pitfalls are present or avoided]
>
> **Biggest fix:** [the single highest-leverage change — e.g., "build out the Normal," "cut the product description," "preserve the customer's exact words," "tune the emotion toward grit for investors"]
>
> **Your options from here:**
> 1. Revise this as a stronger [current type]
> 2. Convert to a different type for a different audience (ask which)
> 3. Keep as-is and pair it with a different story type for a different channel
 
## Part 2: Conversion
 
Once the diagnosis is done, the user may want to convert. The pitch is: **the same underlying life event, reframed for a different audience.** This is where the skill earns its keep.
 
### Principle: conversion = same facts, new frame
 
You're not making up new events. You're choosing which facts to emphasize, whose voice to use, what emotional register to hit, and what the audience should think/feel/know/do differently.
 
### Conversion patterns
 
**Founder → Value:** Keep the founder's origin event but shift the character from the founder to the customer. The pain the founder felt becomes the pain the customer feels. Example from the book: Suzanne/VetBilling's origin story (she couldn't pay her dog's $4000 vet bill) converts into a Value Story where a *vet* (the customer) is the character, facing the painful moment of turning away a pet owner who can't pay, and VetBilling is the solution that lets them save the pet.
 
**Founder → Purpose:** Keep the founder's origin event but reframe it as a lesson the leader learned that the team needs to learn right now. The founder is still the character, but the audience shifts from investors/customers to employees, and the New Normal ties back to a message the team needs ("this is why what we do matters"). Emotion shifts from grit/passion to meaning.
 
**Founder → Customer:** This usually isn't a direct conversion — you'd need to find a *real customer* who has an analogous story and get them to tell it in their own voice (see `story-customer`). But if the founder is *also* a customer (common in bootstrapped or product-for-people-like-me companies), you can reframe the founder's story as a customer story with the founder in the customer role.
 
**Value → Customer:** Keep the same customer event, but change the narrator — find the real customer and get them to tell it themselves. This is the McDonald's UK lesson in reverse: if you already have the story but the company is narrating, go get the customer to tell it. This may require the Customer Story asking system (see `story-customer`).
 
**Value → Founder:** Pull the camera back from the customer to the founder. Instead of "here's a user whose life changed," tell "here's why I built this, based on a moment I lived that these users are living right now." Good move when marketing is converting but the brand feels faceless.
 
**Value → Purpose:** Take the customer transformation and reframe it as a lesson or mission for internal team alignment. "Here's what we did for Sara — this is why our work matters." Useful for all-hands messages that reference real customer impact.
 
**Purpose → Value:** The purpose story's lesson may contain the seed of a customer promise. If the leader's lesson is "grit beats talent over time," and your product is something that helps people persevere (e.g., fitness app, savings app, learning platform), you may be able to re-story it with a customer in the leader's old shoes. Be careful — most purpose stories don't convert cleanly to value stories because they're too personal.
 
**Purpose → Founder:** Often these are close cousins already. A purpose story told from the founder's life becomes a founder story by shifting the emphasis from lesson to commitment.
 
**Customer → Value:** Rare conversion that usually *loses* impact. The McDonald's warning applies: the moment you stop letting the customer narrate, you lose the credibility that made the customer story worth telling. Only do this if the goal is to scale the story across channels where a verbatim customer quote doesn't fit — and even then, keep the customer's voice in pull quotes.
 
### Conversion process
 
1. **Confirm the destination.** Which type is the user converting to, and for which audience? Don't assume.
2. **Pull out the raw event.** Strip the current framing down to what actually happened — the facts, characters, timeline. Ignore the current voice and emphasis.
3. **Reassign the character.** Depending on destination type, the main character changes (or the narrator does, or both). Make the change explicit.
4. **Re-tune the emotion.** Founder Story for investors → grit. Founder Story for customers → why-I-built-this. Value Story → pain the customer feels. Purpose Story → lesson with vulnerability. Customer Story → authentic before/after.
5. **Rewrite using the destination type's builder logic.** Apply the Normal → Explosion → New Normal framework through the new lens.
6. **Check the destination type's pitfalls.** Use the pitfall checklists from Step 6 of the diagnosis.
7. **Flag what was lost.** Every conversion trades something. If you converted a Founder Story to a Value Story, the personal grit of the founder is now offstage — tell the user that explicitly, so they can decide whether to keep the original and add a new one, or replace.
### Important: converting is not always right
 
Sometimes the right answer is **keep the current story for the current audience and write a second story for the new audience.** The book's point is that most businesses need all four story types over time, not that one story should morph to fit every situation.
 
Signal to the user when conversion makes sense vs. when they need a whole new story:
- **Converts well**: the underlying life event has emotional weight for the new audience too (VetBilling's origin story is emotional for both founders *and* vets because both care about animals in need)
- **Doesn't convert well**: the life event only resonates with the original audience (a founder's childhood passion for stamps doesn't convert into a value story for vitamin customers — you need a different story for them)
## Two worked examples
 
### Example: VetBilling (the book's own case study)
 
**Original (Founder Story, told to vets):**
 
> When Suzanne's dog became seriously ill one weekend, her only option was an emergency veterinarian clinic. By the end of the weekend, she was facing a $4,000 bill with no way to pay. She was going through a divorce, money was tight, her credit was shot. The clinic didn't take payment plans. The agony of having a sick dog and no way to pay stuck with her — and VetBilling was born.
 
**Diagnosis:** Founder Story. Character: Suzanne. Narrator: company (about Suzanne). Emotion: desperation, grit. Components: strong (4-5/12 on a quick pass). Good story. Wrong story for this audience.
 
**Audience mismatch:** Vets already signed up — they didn't need more convincing that Suzanne was committed. They needed a reason to *use* the service with their own clients. The gap was not founder-credibility; it was customer-transformation.
 
**Convert to Value Story for vets:**
 
> It's a Tuesday afternoon at Dr. Martinez's clinic. A woman brings in her 10-year-old Lab, Max. Max has bloat — surgery-or-die within hours. Dr. Martinez prints the estimate: $3,800. She watches the woman's face collapse. The woman says "I don't have it. I don't know what to do." Dr. Martinez has had this conversation a thousand times in her career. There's no good answer. She loves animals — that's why she's a vet. But she can't afford to do pro-bono surgery on every dog whose owner can't pay. So she has to say the thing she hates saying: "I'm so sorry. You have a decision to make." […] With VetBilling, that conversation ends differently. Dr. Martinez prints the estimate, and alongside it, a $150/month plan the woman can manage. Max goes into surgery. Three weeks later, the woman sends Dr. Martinez a photo of Max chasing a tennis ball.
 
**What changed:** Character (Suzanne → Dr. Martinez the vet). Narrator (company → company, but now describing a customer). Emotion (founder-grit → vet-heartbreak-turned-relief). Audience (vets evaluating Suzanne → vets imagining their own clients). The core event (pet owner can't afford care) is still there — but now the vet is the character with agency, not Suzanne.
 
**Result in the book:** Conversion rate of vets *using* the service went up 3-4x. 95% of newly signed vets started sending business immediately.
 
### Example: An "About" page diagnosis
 
**Original (user pastes this from their company site):**
 
> At Acme Labs, we are passionate about delivering world-class data solutions. Our team of experienced engineers combines decades of expertise with cutting-edge technology to help enterprises unlock the value of their data. Founded in 2019, we are committed to excellence, integrity, and customer success.
 
**Diagnosis:**
- Is this a story? **No.** It's a mission statement with a timeline. No character, no moment, no change.
- What's missing: identifiable character (there's "we" and "our team" — plural, not a person), emotion, moment, details. All four components: 0/3.
- Structure: no Normal, no Explosion, no New Normal.
- Type: none yet. It's aspiring to be a Founder Story (given the About-page context) but hasn't become one.
**Biggest fix:** Find out who actually founded Acme Labs, what moment pushed them to do it, and what they were frustrated by. Rewrite as a Founder Story with that person as the character. Hand off to `story-founder` for the rebuild.
 
## Using this skill alongside the builder skills
 
After a diagnosis or conversion, the user often needs to actually rebuild the story. When the diagnosis points toward "rewrite as type X," hand off to the relevant builder skill:
 
- Rebuilding as a Value Story → `story-value`
- Rebuilding as a Founder Story → `story-founder`
- Rebuilding as a Purpose Story → `story-purpose`
- Rebuilding as a Customer Story → `story-customer`
You can do a quick rewrite inside this skill for simple cases (a paragraph or two), but for full rebuilds, the builder skills have the depth (worked examples, templates, question sequences) that this skill doesn't duplicate.
 
## Final check before delivering an analysis
 
1. Did you tell the user what type their story currently is, and why?
2. Did you score the four components honestly, even if low?
3. Did you name the single highest-leverage fix?
4. Did you give them real options (revise / convert / pair with another story)?
5. If they're converting, did you flag what the conversion trades away?
6. Did you avoid being flattering for the sake of being flattering? A generous-but-honest diagnosis serves them better than a kind one that lets a weak story ship.
 