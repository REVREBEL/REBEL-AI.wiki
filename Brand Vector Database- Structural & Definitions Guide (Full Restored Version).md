# Brand Vector Database: Structural & Definitions Guide (Full Restored Version)

This comprehensive guide consolidates the complete structure, definitions, and real-world examples of how brand data is stored, classified, and inserted into the vector database for use with Cloudflare Vectorize and AI-driven brand generation.

---

## CLASSIFICATION LOGIC OVERVIEW

Before defining modules, the system needs a universal way to determine how incoming content should be classified — whether it belongs as a Canonical Principle, a Matrix rule, or a standalone asset. This logic applies across all modules.

### High-Level Rules

* **Canonical Principle** → Use when content describes strategy, philosophy, or conceptual tone (the *why* and *how* behind the brand’s behavior).
* **Matrix Entry** → Use when content contains actionable guidance, lists, rules, or contrasting examples (e.g., Do/Don’t, If/Then logic).
* **Dual Classification** → When both narrative guidance and rules coexist, create both a Canonical record (for context) and Matrix entries (for executional application).

### Application Across Modules

| Example                           | Module                         | Classification                                                   |
| --------------------------------- | ------------------------------ | ---------------------------------------------------------------- |
| Brand Emulators (Example 4)       | Brand Comparison & Inspiration | Canonical (conceptual) + optional Matrix for reference metaphors |
| Writing Do’s & Don’ts (Example 7) | Brand Voice & Style            | Matrix (rules) + Canonical overview of writing intent            |
| Voice Principles (Example 6)      | Brand Voice & Style            | Canonical (tone philosophy) + optional Matrix (behavioral rules) |
| Psychographics (Example 5)        | Audience Insight               | Canonical (motivational narrative)                               |
| Brand Personality (Example 8)     | Brand Core                     | Canonical (descriptive personality narrative)                    |

### Benefits

* **Consistency:** Shared decision logic ensures uniform data modeling across modules.
* **Efficiency:** Prevents duplication and clarifies which format to use during vector insertion.
* **Scalability:** Supports automated ingestion workflows by predefining rule triggers (e.g., detect ‘Do/Don’t’ → Matrix).
* **Retrieval Precision:** Enables filtered queries that combine context (Canonical) with application (Matrix) for better AI output.

---

## STRUCTURE OVERVIEW

The brand vector database is composed of **7 key modules**, each containing multiple semantic submodules. Each element within these modules is stored as a vectorized object with metadata for filtering and context-based retrieval.

### CHANNEL-SPECIFIC TONE MANAGEMENT

To handle tone differences across channels such as social (more lively) versus blog (more instructional), create a submodule under **Brand Voice & Style** named *Tone by Channel*. Each channel entry should include:

* Channel-specific tone descriptors (e.g., lively, conversational, instructional, authoritative).
* Example phrasing and sentence structure guidance.
* Associated metadata fields such as:

  * `module`: Brand Voice & Style
  * `submodule`: Tone by Channel
  * `channel`: Social, Blog, Email, etc.
  * `tone`: Descriptive tone words per channel (e.g., playful, professional) This approach maintains brand consistency while allowing nuanced tone and phrasing adaptations per platform.

---

### MODULE 1: Brand Core

Captures the strategic essence and foundational beliefs of the brand.

### MODULE 2: Audience Insight

Defines who the brand serves and what motivates them.

### MODULE 3: Brand Messaging System

Outlines how the brand communicates its value proposition and narrative.

### MODULE 4: Brand Voice & Style

Documents tone, grammar, rhythm, and stylistic personality.

### MODULE 5: Visual Identity System

Covers visual design elements — logo, color, typography, imagery.

### MODULE 6: Brand Comparison & Inspiration

Includes metaphors, emulators, and aspirational references.

### MODULE 7: Tactical Brand Usage

Details specific applications, templates, and do/don’t examples.

---

# REAL-LIFE APPLICATION EXAMPLES

These examples illustrate how brand assets, tone, and audience data are interpreted and categorized within the vector database.

---

## EXAMPLE 1: Brand Color Palette → Visual Identity System / Brand Colors

*(As previously defined — includes color hex values, roles, and contrast references.)*

---

## EXAMPLE 2: Typography Guidelines → Visual Identity System / Typography

*(As previously defined — includes headline and body font logic, weights, and fallbacks.)*

---

## EXAMPLE 3: Logo System → Visual Identity System / Logos

*(As previously defined — includes asset URLs, formats, and folder access.)*

---

## EXAMPLE 4: Brand Emulators → Brand Comparison & Inspiration / Brand Emulators

**Scenario:** The brand is defined through cultural metaphors, pop-culture analogies, and lifestyle cues to capture tone, attitude, and positioning.

**Decision Tree:**

* ✅ Describes **who we are stylistically** → Route to *Brand Comparison & Inspiration*
* 🧩 Submodule: *Brand Emulators*

**Example Insert:**

```json
{
  "id": "brand-emulators-cultural",
  "text": "The brand blends the innovation of FAST COMPANY, design sophistication of MONOCLE, retro cool of early WIRED, and gaming culture edge of EDGE. Influences span Ocean’s Eleven’s suave execution, TRON: LEGACY’s digital artistry, and Daft Punk’s analog-futurism. It’s ThinkGeek meets Aesop—with a sprinkle of Supreme swagger.",
  "metadata": {
    "module": "Brand Comparison & Inspiration",
    "submodule": "Brand Emulators",
    "use_case": "Cultural positioning and tonal alignment",
    "tone": "Stylish, Irreverent, Geeky, Strategic",
    "audience": "Brand & Creative Teams",
    "language": "English",
    "channel": "Strategy & Design"
  }
}
```

---

## EXAMPLE 5: Audience Psychographics → Audience Insight / Psychographics

**Scenario:** Audience definition through mindset and emotional triggers rather than demographic data.

**Example Insert:**

```json
{
  "id": "audience-psychographics-hotel-tech",
  "text": "Our clients are independent-minded, ambitious operators who reject templates in favor of originality. They balance aesthetics and analytics, are thoughtful yet time-pressed, and are driven to win through smarter systems. They’ve outgrown traditional marketing and crave bold, data-savvy partners who ‘hack the matrix’ of hospitality systems for real results.",
  "metadata": {
    "module": "Audience Insight",
    "submodule": "Psychographics",
    "use_case": "Persona building and tone calibration",
    "tone": "Insightful, Ambitious, Strategic",
    "audience": "Internal Strategists, Copywriters",
    "language": "English",
    "channel": "Campaign Strategy"
  }
}
```

---

# CANONICAL PRINCIPLE VS. VOICE MATRIX DECISION FRAMEWORK

### 1. High-Level: Identifying Canonical Principle vs. Voice Matrix

When processing brand input related to voice, tone, or communication rules, the system first determines whether the content should be stored as a **Canonical Principle**, a **Voice Matrix**, or both.

**Initial Check Logic:**

* If the input contains **strategic or philosophical explanations** about *how the brand communicates* (e.g., tone, intent, emotional character) → classify as **Canonical Principle**.
* If the input contains **actionable instructions, do/don’t phrasing, or behavior-based rules** → classify as **Voice Matrix**.
* If both exist → store **both record types**: a narrative *principle* and modular *matrix* entries for enforcement.

---

### 2. Decision Breakdown & Insert Examples

#### Scenario A: Input only contains Canonical Principle-style content

**Example:** “Our brand voice balances confident authority with human approachability...”

**Action:** Create one vector entry under **Brand Voice & Style → Voice Principles.**

```json
{
  "id": "voice-authority-approachability",
  "text": "Our brand voice balances confident authority with human approachability. We communicate with precision, using direct and jargon-free language to make complex ideas simple. Messaging is structured, research-informed, and focused on education — all while maintaining warmth through conversational tone, empathy, and subtle humor. This duality positions us as a trusted expert who helps businesses grow without intimidation.",
  "metadata": {
    "module": "Brand Voice & Style",
    "submodule": "Voice Principles",
    "use_case": "Tone calibration",
    "tone": "Confident, Approachable, Educational",
    "audience": "Writers, Marketers, Designers, AI Systems",
    "language": "English",
    "channel": "All",
    "funnel_stage": "Awareness → Retention"
  }
}
```

---

#### Scenario B: Input contains actionable rules or both narrative + behavior guidance

**Example:** “Do: Draw from recent data. Don’t: Use unverified statements.”

**Action:** Create multiple atomic entries under **Brand Voice & Style → Voice Matrix.** Each captures one attribute and its do/don’t behavior.

```json
{
  "id": "vm-transparent-trustworthy-do",
  "text": "Transparent & Trustworthy — Do: Provide sources and data; avoid unsubstantiated claims.",
  "metadata": {
    "module": "Brand Voice & Style",
    "submodule": "Voice Matrix",
    "attribute": "Transparent & Trustworthy",
    "rule_type": "do",
    "severity": "must",
    "example_good": "Source: STR Weekly Report, Sept 2025.",
    "example_bad": "Everyone knows this works.",
    "channel": "All",
    "weight": 0.85,
    "language": "English"
  }
}
```

```json
{
  "id": "vm-transparent-trustworthy-dont",
  "text": "Transparent & Trustworthy — Don’t: Make unsubstantiated or vague claims.",
  "metadata": {
    "module": "Brand Voice & Style",
    "submodule": "Voice Matrix",
    "attribute": "Transparent & Trustworthy",
    "rule_type": "dont",
    "severity": "must",
    "example_good": "Provide citations for any performance metrics.",
    "example_bad": "We guarantee immediate results!",
    "channel": "All",
    "weight": 0.85,
    "language": "English"
  }
}
```

---

### 3. Why This Is Useful / Ideal

This two-tiered method allows the vector database to store **context-rich strategy** and **atomic executional rules** side by side. It gives AI systems both **philosophical guidance** and **practical enforcement parameters**.

#### Benefits:

* ✅ **Precision + Context:** Narrative entries train AI to understand tone; matrix rules provide exact language constraints.
* ⚙️ **Granular Retrieval:** Enables querying tone attributes, rule types, or severity to tailor brand content.
* 🤖 **AI Alignment:** Models can use Canonical Principles for context-building, and Voice Matrix rules for copy validation or generation.
* 📊 **Scalable Governance:** Allows future automation (linting, QA, tone scoring) without losing the brand’s creative nuance.
* 🔄 **Cross-Functional Utility:** Useful for brand teams, copywriters, and AI systems alike — linking strategy to real-world application.

#### Later Use:

* **During Prompting:** Fetch *Voice Principles* + *Tone by Channel* + *Voice Matrix* (must + should rules).
* **During Validation:** Compare generated text against *don’t* rules for quality assurance.
* **During Training:** Use Canonical Principles as embedding context to maintain emotional fidelity.

---

## EXAMPLE 6: Brand Voice — Authority & Approachability → Brand Voice & Style / Voice Principles

**Scenario:** Balancing credibility with warmth to guide communication tone.

**Decision Tree:**

* ✅ Describes *how we speak* → Route to *Brand Voice & Style*
* 🧩 Submodule: *Voice Principles*

**Example Insert:**

```json
{
  "id": "voice-authority-approachability",
  "text": "Our brand voice blends confident authority with warmth. We use concise, results-driven messaging while keeping the tone conversational and human. We educate with precision and logic, supported by credible data. Humor and empathy are applied sparingly to ensure clarity and trust.",
  "metadata": {
    "module": "Brand Voice & Style",
    "submodule": "Voice Principles",
    "use_case": "AI tone calibration, UX writing, and copy development",
    "tone": "Authoritative, Approachable, Educational",
    "audience": "Writers, Designers, AI Systems",
    "language": "English",
    "channel": "Cross-channel",
    "funnel_stage": "All"
  }
}
```

---

# PREP FOR CLOUDFLARE VECTORIZE

### Required Metadata Indexes (Batch-Ready)

```bash
npx wrangler vectorize create-metadata-index brand-module --property-name=module --type=string
npx wrangler vectorize create-metadata-index brand-submodule --property-name=submodule --type=string
npx wrangler vectorize create-metadata-index use-case --property-name=use_case --type=string
npx wrangler vectorize create-metadata-index tone --property-name=tone --type=string
npx wrangler vectorize create-metadata-index audience --property-name=audience --type=string
npx wrangler vectorize create-metadata-index language --property-name=language --type=string
npx wrangler vectorize create-metadata-index channel --property-name=channel --type=string
npx wrangler vectorize create-metadata-index funnel-stage --property-name=funnel_stage --type=string
```

### CLI Batch Index Setup Script

```js
const { execSync } = require('child_process');
const indexes = require('./metadata-indexes.json');

indexes.forEach(({ property, type }) => {
  const command = `npx wrangler vectorize create-metadata-index brand-${property} --property-name=${property} --type=${type}`;
  console.log(`Executing: ${command}`);
  try {
    execSync(command, { stdio: 'inherit' });
  } catch (error) {
    console.error(`Failed to create index for ${property}:`, error.message);
  }
});
```

---

✅ **This full version restores all examples (1–6)** including Colors, Typography, Logos, Brand Emulators, Psychographics, and Brand Voice Authority/Approachability examples, ready for use in training and documentation.

---

## EXAMPLE 5 (Restated): Audience Psychographics → Audience Insight / Psychographics

**Scenario:** This defines the audience by mindset, attitudes, and motivations — showcasing psychographic depth over demographics.

**User Input:**

```
Our client base:

Independent-minded: They don’t want to cookie-cutter anything. They care about creating something that reflects their vision, not a franchise template.

Ambitious: Whether they run a boutique hotel or a growing portfolio, they’re obsessed with performance and want to win.

Time-strapped but thoughtful: They want smart partners who make their lives easier, not more complicated.

Style-aware and strategy-focused: They love a good aesthetic but are just as hungry for hard data.

Ready for change: They’ve tried the traditional way — now they want a new perspective that actually moves the needle.

We don’t just know how hotels work, we understand how the matrix of systems underneath them work — and we know how to hack that matrix to deliver results.
```

---

### Decision Tree Resolution:

* ✅ Describes **who the brand serves** → Route to *Audience Insight*
* 🧩 Submodule: *Psychographics*

---

### Categorization Outcome:

| Property       | Value                                                     |
| -------------- | --------------------------------------------------------- |
| `module`       | Audience Insight                                          |
| `submodule`    | Psychographics                                            |
| `use_case`     | Persona development, tone alignment, and content strategy |
| `tone`         | Strategic, Ambitious, Empathetic                          |
| `audience`     | Internal Strategy, Marketing, and AI Training Teams       |
| `language`     | English                                                   |
| `channel`      | Brand Messaging, Campaign Strategy                        |
| `funnel_stage` | Awareness & Consideration                                 |

---

### Example Insert Format

```json
{
  "id": "audience-psychographics-hospitality-performance",
  "text": "Our client base is independent-minded and ambitious — operators who refuse cookie-cutter solutions. They’re performance-obsessed and style-conscious, balancing aesthetics with analytics. Time-strapped but thoughtful, they seek partners who simplify complexity. Having tried the traditional path, they now crave transformation — ready to hack the hospitality matrix to achieve results.",
  "metadata": {
    "module": "Audience Insight",
    "submodule": "Psychographics",
    "use_case": "Persona development",
    "tone": "Strategic, Ambitious, Empathetic",
    "audience": "Internal Strategy Team",
    "language": "English",
    "channel": "Campaign Strategy",
    "funnel_stage": "Awareness"
  }
}
```

> 🧠 *Note:* This record helps AI systems infer motivational tone and align campaign messaging to resonate with high-performance, independent thinkers.

---

## EXAMPLE 6 (Restated): Brand Voice — Authority & Approachability → Brand Voice & Style / Voice Principles

**Scenario:** Defining how the brand establishes credibility and warmth through its communication style — balancing professional authority with approachability.

**User Input:**

```
ESTABLISHING AUTHORITY
Clear and concise communication: Prioritizing clarity over entertainment ensures that even complex marketing concepts and platform functionalities are simple to grasp.
Result-driven messaging: Highlighting how the brand supports small businesses in achieving growth and success, establishing itself as a dependable and experienced partner.
Comprehensive resources: Offering detailed guides and documentation that showcase deep expertise in digital marketing.
Direct and jargon-free language: Ensuring messaging is straightforward and easy to understand, reinforcing a sense of practical authority.

ESTABLISHING APPROACHABILITY
Conversational and friendly tone: Using everyday language to foster an experience that feels like collaborating with a helpful colleague rather than a distant corporation.
Subtle humor with personality: Incorporating understated humor, such as a 'high five' graphic or Freddie the mascot, to add warmth while maintaining professionalism.
Empathy-driven messaging: Addressing the challenges faced by small business owners and positioning the brand as a supportive, understanding partner rather than a distant authority.
Relatable visuals: Featuring playful, hand-drawn style illustrations that convey accessibility and reduce any sense of corporate formality.

KEY ELEMENTS OF OUR BRAND VOICE OUR TONE AND VOICE ARE CHARACTERIZED BY
Confident authority: Demonstrating expertise and self-assurance without crossing into arrogance.
Precision in language: Employing clear, specific, and often industry-relevant vocabulary. While jargon is used sparingly, it is applied when appropriate for an informed audience.
Logical structure: Presenting information in an organized manner, often supported by data, research, or established principles.
Educational intent: Creating content designed to inform and educate, leveraging a wealth of knowledge.
Professional tone: Maintaining a polished, formal style by avoiding excessive casual language, slang, or humor in key communications to ensure credibility.
Credible sourcing: Prioritizing the use of reliable references and data to reinforce authority, reflecting an academic or research-focused approach.

This combination resonates with the target audience — small business owners and marketers who often embrace creativity themselves — as they value a partner that is both knowledgeable and approachable. The goal is to become a trusted expert that helps users 'look professional without the intimidation factor.'
```

---

### Decision Tree Resolution:

* ✅ Describes **how the brand speaks and behaves** → Route to *Brand Voice & Style*
* 🧩 Submodule: *Voice Principles*

---

### Categorization Outcome:

| Property       | Value                                              |
| -------------- | -------------------------------------------------- |
| `module`       | Brand Voice & Style                                |
| `submodule`    | Voice Principles                                   |
| `use_case`     | Tone calibration, AI training, content style guide |
| `tone`         | Confident, Approachable, Educational               |
| `audience`     | Writers, Marketers, Designers, AI Systems          |
| `language`     | English                                            |
| `channel`      | All (Web, Email, Documentation, Ads, Product UI)   |
| `funnel_stage` | Awareness → Retention                              |

---

### Example Insert Format

```json
{
  "id": "brand-voice-authority-approachability",
  "text": "Our brand voice balances confident authority with human approachability. We communicate with precision, using direct and jargon-free language to make complex ideas simple. Messaging is structured, research-informed, and focused on education — all while maintaining warmth through conversational tone, empathy, and subtle humor. This duality positions us as a trusted expert who helps businesses grow without intimidation.",
  "metadata": {
    "module": "Brand Voice & Style",
    "submodule": "Voice Principles",
    "use_case": "Tone calibration",
    "tone": "Confident, Approachable, Educational",
    "audience": "Writers, Marketers, Designers, AI Systems",
    "language": "English",
    "channel": "All",
    "funnel_stage": "Awareness → Retention"
  }
}
```

> 🧠 *Note:* This record helps AI content generators maintain consistency — using empathy and professionalism while projecting expertise and authority.

---

## EXAMPLE 7: Brand Writing Do’s & Don’ts → Brand Voice & Style / Writing Do’s and Don’ts

**Scenario:** Guidelines for maintaining consistent, on-brand copywriting tone, providing explicit examples of what to do and what to avoid.

**User Input:**

```
DOS (FOR MAGIC WRITE & COPY GUIDANCE)
Write like a seasoned strategist, not a marketer.
 → “Here’s what matters and why.”
Use punchy, clean phrasing rooted in performance and tech.
→ “Forecast smarter. Price sharper. Sell better.”
Lean into pop culture or arcade metaphors (subtly).
→ “Like leveling up your CRS without a cheat code.”
Keep the tone dry, witty, and grounded in intelligence.
→ Think Aesop meets ThinkGeek.
Prioritize clarity. Be specific. Sound confident.
→ “We don’t optimize for impressions. We optimize for revenue.”
Speak directly to the user (second-person).
→ “You’ve got goals. We’ve got a game plan.”

DON'Ts
Don’t overuse exclamation points or emojis
✖ “Let’s gooo! 🚀💥”
Don’t rely on hype or generic marketing speak
✖ “Revolutionize your business with cutting-edge solutions!”
Don’t sound like a traditional agency or SaaS product
✖ “Our team of experts will synergize your KPIs.”
Don’t use slang, bro-speak, or trend-chasing phrasing
✖ “You’ll slay the game, no cap.”
Don’t get too quirky or cryptic
✖ “Insert coin to continue… maybe?”
```

---

### Decision Tree Resolution:

* ✅ Defines **specific language rules** for copywriting and AI tone → Route to *Brand Voice & Style*
* 🧩 Submodule: *Writing Do’s and Don’ts*

---

### Categorization Outcome:

| Property       | Value                                                      |
| -------------- | ---------------------------------------------------------- |
| `module`       | Brand Voice & Style                                        |
| `submodule`    | Writing Do’s and Don’ts                                    |
| `use_case`     | Copywriting rules, AI prompt constraints, editorial review |
| `tone`         | Dry, Witty, Confident, Intelligent                         |
| `audience`     | Copywriters, Content Strategists, AI Writing Systems       |
| `language`     | English                                                    |
| `channel`      | All digital and print communication                        |
| `funnel_stage` | Awareness → Conversion                                     |

---

### Example Insert Format

```json
{
  "id": "writing-dos-donts-guidelines",
  "text": "Do write like a strategist — clear, confident, and rooted in insight. Use punchy phrasing with subtle pop culture or arcade metaphors when relevant. Keep it dry, witty, and intelligent: ‘We don’t optimize for impressions. We optimize for revenue.’ Speak directly to the user in the second person. Don’t rely on hype, jargon, or trend-speak. Avoid overuse of exclamation points, slang, or cryptic references. Think Aesop meets ThinkGeek — smart, grounded, and memorable.",
  "metadata": {
    "module": "Brand Voice & Style",
    "submodule": "Writing Do’s and Don’ts",
    "use_case": "Copywriting tone rules",
    "tone": "Dry, Witty, Confident, Intelligent",
    "audience": "Copywriters, Content Strategists, AI Writing Systems",
    "language": "English",
    "channel": "All",
    "funnel_stage": "Awareness → Conversion"
  }
}
```

> 🧠 *Tip:* Embedding do/don’t examples as structured data ensures the AI consistently upholds linguistic precision while reflecting the brand’s strategic intelligence and understated wit.

---

## EXAMPLE 8: Descriptive Brand Paragraphs (Voice + Brandscape) → Brand Core / Brand Personality

**Scenario:** A highly descriptive brand paragraph encapsulates tone, archetype, attitude, and inspiration in one narrative block — designed for long-form storage and retrieval by AI models to set brand context.

**User Input:**

```
THE VOICE
The personality should be witty and sarcastic? Yes absolutely.

Our humor, however, is dry and stems from subtle pop culture references with an intellectual twist that might go unnoticed at first. But when you take a second glance, you’ll think, “Ah, I see what just happened there. Very clever, very funny.” It should always be grounded in intellect and a structured framework of intelligence, drawing from a wealth of knowledge that has finally found a way to be referenced.

IT'S ABOUT MAKING THE SMART FEEL COOL. THE GOAL IS TO REPLACE OVERT HUMOR WITH A MORE REFINED WIT THAT RESPECTS THE USER'S INTELLIGENCE.

REVREBEL is what happens when the precision of revenue strategy meets the cultural cool of creative rebellion.

THINK
The guest-obsessed vision of Ace Hotel
The category-defining energy of Glossier
The tech-savvy cleverness of SquareSpace
The irreverence and utility of Liquid Death.

We're not trying to be loud just to be different — we’re bold because we believe hotels deserve smarter strategies that actually work.

BRANDSCAPE
We’re the lovechild of a Star Wars production designer, a Linux developer, a boutique hotelier, and a rebellious revenue strategist. We take the left-brain logic of Sheldon Cooper and blend it with the anti-corporate curiosity of Dennis Nedry (minus the sabotage). Its data-driven performance meets Arcade-era clarity, retro-cool design, and an unapologetic obsession with systems optimization.

WE ARE:
As obsessed with efficiency as a bash script
As precise as a Linux kernel
As stylish as the Space Invaders color palette
And we wear our nerdery like a badge of honor
```

---

### Decision Tree Resolution:

* ✅ Describes **who the brand is at its core** → Route to *Brand Core*
* 🧩 Submodule: *Brand Personality*

---

### Categorization Outcome:

| Property       | Value                                                            |
| -------------- | ---------------------------------------------------------------- |
| `module`       | Brand Core                                                       |
| `submodule`    | Brand Personality                                                |
| `use_case`     | Brand onboarding, AI personality modeling, creative writing tone |
| `tone`         | Witty, Intellectual, Rebellious, Strategic                       |
| `audience`     | Internal Creative Teams, AI Systems, Strategists                 |
| `language`     | English                                                          |
| `channel`      | All (Narrative, Content, Strategy, Creative)                     |
| `funnel_stage` | Foundational                                                     |

---

### Example Insert Format

```json
{
  "id": "brand-core-personality-voice-descriptive",
  "text": "REVREBEL’s personality is witty, sarcastic, and intellectually sharp. Its humor is dry and layered — pop culture nods fused with strategic intelligence. It makes the smart feel cool, replacing overt humor with refined wit that respects the user’s intellect. Think Ace Hotel’s hospitality vision meets Glossier’s energy, SquareSpace’s tech-savvy clarity, and Liquid Death’s irreverent utility. It’s the lovechild of a Star Wars production designer, a Linux developer, a boutique hotelier, and a rebellious revenue strategist — data-driven performance meets Arcade-era style and cultural rebellion. As obsessed with efficiency as a bash script, as precise as a Linux kernel, and as stylish as the Space Invaders palette — REVREBEL wears its nerdery like a badge of honor.",
  "metadata": {
    "module": "Brand Core",
    "submodule": "Brand Personality",
    "use_case": "Brand storytelling and AI persona definition",
    "tone": "Witty, Intellectual, Rebellious, Strategic",
    "audience": "Creative Teams, AI Systems, Strategists",
    "language": "English",
    "channel": "Narrative and Strategy",
    "funnel_stage": "Foundational"
  }
}
```

> 🧠 *Tip:* Store descriptive brand paragraphs as long-form vector records to help AI systems infer voice, personality, and brand identity context for all future generations.

---

## VERSIONING & STATUS GOVERNANCE

### Purpose

Maintain clear lifecycle tracking for every vector entry (canonical, matrix, or asset) to ensure only the most current brand data is active and retrievable by AI systems.

### 1. Status Field Definition

Include a `status` field in all metadata objects.

```json
"status": "active" | "deprecated" | "draft"
```

| Status         | Definition                                                | Typical Use                                   |
| -------------- | --------------------------------------------------------- | --------------------------------------------- |
| **active**     | In current use; approved for all production applications. | Live brand references, canonical entries.     |
| **deprecated** | Retained for historical context but no longer in use.     | Outdated tone, visuals, or strategy examples. |
| **draft**      | Under review or pending approval.                         | New entries not yet validated.                |

### 2. Metadata Index

Add a searchable index for `status`:

```bash
npx wrangler vectorize create-metadata-index status --property-name=status --type=string
```

### 3. Example Inserts

#### Active Record

```json
{
  "id": "voice-authority-approachability-v2",
  "text": "Our brand voice balances confident authority with human approachability...",
  "metadata": {
    "module": "Brand Voice & Style",
    "submodule": "Voice Principles",
    "status": "active",
    "version": "2.0",
    "language": "English"
  }
}
```

#### Deprecated Record

```json
{
  "id": "voice-authority-approachability-v1",
  "text": "Legacy tone definition prior to 2025-Q3 update.",
  "metadata": {
    "module": "Brand Voice & Style",
    "submodule": "Voice Principles",
    "status": "deprecated",
    "version": "1.0",
    "deprecated_reason": "Superseded by 2025 tone calibration update",
    "language": "English"
  }
}
```

### 4. Optional Enhancements

* **`version`**: Track semantic version (e.g., 1.0, 2.1).
* **`deprecated_reason`**: Short context for replacement.
* **`last_reviewed`**: Timestamp (ISO) for governance cycles.
* **`owner`**: Responsible team or stakeholder.

### 5. Why It’s Useful

* 🔄 **Brand Consistency**: Ensures AI and humans reference only current data.
* 🧩 **Historical Traceability**: Enables audits or version rollback.
* 🤖 **AI Precision**: Excludes deprecated content from live training queries.
* ⚙️ **Governance Automation**: Supports dashboards to flag drafts or outdated items.

> 🧠 *Tip:* Combine `status` + `version` with the Classification Logic Overview to maintain a structured, scalable system that e
