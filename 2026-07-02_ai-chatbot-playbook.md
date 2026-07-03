# AI Chatbot Playbook — Build & Deploy Custom AI Chatbots for Client Businesses

**Version:** 1.0  
**Date:** 2026-07-02  
**Format:** Markdown Guide + Prompt Pack  
**Price (Standalone):** $17  
**Price (Bundle):** $37 (AI Revenue Toolkit — 36% off $58)  
**Target Audience:** AI automation agencies, freelance chatbot builders, digital agencies  

---

## Overview

The AI Chatbot Playbook is a comprehensive 5-module guide with 15 battle-tested prompts that takes you from strategy through deployment and optimization of custom AI chatbots for client businesses. Every prompt is framework-backed and production-proven across real client engagements.

---

## Module 1: Chatbot Strategy & Discovery

### Framework: C.L.E.A.R. Discovery
**C**ontext — **L**ead — **E**ngage — **A**ssist — **R**etain

#### Prompt 1 — ICP & Use Case Identifier
```
You are a chatbot strategy consultant. I need to identify the best chatbot use case for a business. Ask me these questions one at a time and refine your recommendation after each answer:

1. What does this business sell? (product/service, B2B/B2C)
2. What's the single most common question their support team receives?
3. What's their biggest bottleneck in customer acquisition?
4. What's their average deal size and sales cycle length?
5. What channels do they already have (website, WhatsApp, Slack, etc.)?

After collecting all answers, provide:
- Top 3 chatbot use cases ranked by ROI impact
- For each: estimated time savings/week, implementation complexity (1-5), and integration requirements
- Recommended starting point with justification
```

#### Prompt 2 — Conversation Flow Designer
```
Design a conversation flow for a [INDUSTRY] business chatbot. The bot should handle [USE CASE - e.g., lead qualification, customer support, booking].

Requirements:
- Max 3 branching levels before human handoff
- Include at least one personalization data capture point
- Design a fallback path for unrecognized inputs
- Include an escalation trigger (when to transfer to human)

Output format:
1. Opening message (2-3 options with rationale)
2. Decision tree (ASCII or Mermaid flowchart)
3. Data capture fields and their placement
4. Handoff triggers and messages
5. Closing/conversion prompts
```

#### Prompt 3 — ROI Calculator Script
```
Calculate the ROI of implementing a chatbot for [INDUSTRY] company with [NUMBER] employees, [MONTHLY_SUPPORT_TICKETS] monthly support tickets, and [AVERAGE_TICKET_TIME] minutes average resolution time. Assume:

- Chatbot can handle 65% of tier-1 support tickets
- Average human support agent cost: $25/hour
- Chatbot implementation cost: $X (one-time) + $Y/month (hosting)
- Ticket deflection saves 40% of agent time on handled tickets

Provide: monthly savings, break-even point, 12-month projected ROI, and a recommendation for scaling.
```

---

## Module 2: Knowledge Base Architecture

### Framework: P.I.L.L.A.R.
**P**repare — **I**ngest — **L**abel — **L**ink — **A**udit — **R**efine

#### Prompt 4 — Knowledge Base Content Audit
```
You are building a knowledge base for [COMPANY_NAME]'s AI chatbot. Below is a list of their existing content sources. For each source, rate its importance to the chatbot (Critical/High/Medium/Low) and suggest how to extract the key information:

[PASTE CONTENT SOURCES HERE — FAQ pages, help docs, product pages, knowledge base articles, support transcripts]

For each source, provide:
- Extraction priority (1-5)
- Key data points to extract (list)
- Formatting recommendations (Q&A pair, step-by-step, reference table)
- Update frequency needed (daily/weekly/monthly/static)
```

#### Prompt 5 — FAQ Engineering System
```
Transform the following raw support data into optimized chatbot Q&A pairs.

Rules:
- Each Q&A pair must be self-contained (no context from previous pairs)
- Answers must be under 75 words
- Include 2-3 alternate phrasings for each question
- Tag each pair with: category, priority (1-3), sentiment (positive/neutral/negative)

Raw data:
[PASTE SUPPORT TRANSCRIPTS OR FAQ CONTENT HERE]

Output format:
| Q# | Category | User Question | Alternate Phrasings | Answer | Priority | Sentiment |
```

#### Prompt 6 — Chunking Strategy Designer
```
Design a chunking strategy for the chatbot knowledge base. Given the following content types:

1. [CONTENT_TYPE_1 — e.g., Product documentation, avg 2000 words per page]
2. [CONTENT_TYPE_2 — e.g., Support ticket resolutions, avg 150 words each]
3. [CONTENT_TYPE_3 — e.g., API documentation, technical and structured]

For each content type, specify:
- Optimal chunk size (in tokens/words)
- Overlap percentage between chunks
- Metadata to attach to each chunk
- Embedding model recommendation
- Retrieval strategy (top-k, similarity threshold, hybrid)
```

---

## Module 3: Conversation Design & Prompt Engineering

### Framework: P.E.R.S.O.N.A.
**P**urpose — **E**mpathy — **R**ole — **S**tyle — **O**utput — **N**uance — **A**ctions

#### Prompt 7 — System Prompt Generator
```
Generate a system prompt for a [INDUSTRY] chatbot that handles [PRIMARY_USE_CASE]. The brand voice is [BRAND_VOICE_DESCRIPTION — e.g., "professional but approachable, uses industry jargon when appropriate"].

The system prompt must include:
1. Role definition ("You are...")
2. Core capabilities (bullet points of exactly what the bot can do)
3. Constraints (what the bot MUST NOT do or say)
4. Personality guidelines (tone, formality, humor level)
5. Escalation protocol (when and how to hand off to human)
6. Data handling rules (what to collect, what to avoid)
7. Fallback behavior (how to handle unknown questions)

Output the complete system prompt ready to paste into ChatGPT, Claude, or a custom fine-tune.
```

#### Prompt 8 — Guardrail & Safety Prompt
```
Create guardrail prompts for a customer-facing AI chatbot in [INDUSTRY] that [USE_CASE]. The guardrails must prevent:

1. Hallucination (claiming features/prices the company doesn't offer)
2. Offensive or biased responses
3. Sharing competitors' information
4. Making legally binding commitments on behalf of the company
5. Collecting PII unnecessarily

For each guardrail, provide:
- A "system-level" instruction (for the model's system prompt)
- A "runtime" check script (pseudo-code or Python for post-processing responses)
- A "human override" message (what the bot says when unsure)

Include at least 5 test inputs that should trigger each guardrail, and what the correct response should be.
```

#### Prompt 9 — Personality Tuning Matrix
```
I need to tune the personality of a chatbot for [INDUSTRY]. The target user demographic is [DEMOGRAPHIC — e.g., "busy professionals aged 30-55, not technical"].

Create a personality tuning matrix with these sliders (0-10 scale):

1. Formality (1=casual/emojis, 10=formal/business)
2. Length (1=terse/one-liners, 10=verbose/detailed)
3. Proactiveness (1=answers only, 10=suggests next steps unprompted)
4. Empathy (1=direct/factual, 10=warm/empathetic)
5. Humor (1=strictly serious, 10=playful/witty)

For each slider value, give:
- An example response to "How much does this cost?"
- An example response to "I'm frustrated with your service"
- When this setting is appropriate vs. counterproductive
```

---

## Module 4: Deployment & Integration

### Framework: D.E.P.L.O.Y.
**D**esign — **E**nvironment — **P**latform — **L**aunch — **O**bserve — **Y**ield

#### Prompt 10 — Platform Selection Guide
```
Recommend the best chatbot platform/deployment option for a [INDUSTRY] business with these constraints:

- Monthly budget: $[AMOUNT]
- Technical skill level: [BEGINNER/INTERMEDIATE/ADVANCED]
- Required channels: [WEBSITE/SLACK/WHATSAPP/MESSENGER/etc.]
- Expected traffic: [VOLUME] conversations/month
- Data privacy requirements: [STANDARD/SOC2/HIPAA/GDPR]
- Existing tech stack: [CRM, WEBSITE PLATFORM, HELP DESK]

Evaluate these options:
1. Custom GPT (OpenAI Assistants API)
2. Anthropic Claude API + custom frontend
3. Botpress
4. Voiceflow
5. Tidio
6. Zendesk Answer Bot
7. Custom RAG pipeline (LangChain/Llamaindex)

For each: pros/cons, estimated monthly cost, setup complexity, customization level, and best-fit scenarios.
```

#### Prompt 11 — API Integration Blueprint
```
Generate an integration blueprint for a [DEPLOYMENT_PLATFORM] chatbot that needs to connect to:

1. [CRM_NAME] — to create/update contacts and log conversations
2. [CALENDAR_TOOL] — to check availability and book appointments
3. [KNOWLEDGE_BASE] — to retrieve product/FAQ information

Provide for each integration:
- Authentication method (API key, OAuth, webhook)
- Endpoints needed (with example requests/responses)
- Error handling strategy
- Rate limiting considerations
- Data mapping (chatbot fields → external system fields)
- Testing checklist (5-7 test cases per integration)
```

#### Prompt 12 — Website Embed Code Generator
```
Generate production-ready embed code for a chatbot widget to be installed on a [WEBSITE_PLATFORM — WordPress/Squarespace/Webflow/Custom HTML] website.

Requirements:
- Floating widget button (bottom-right corner)
- Brand color customization
- Mobile-responsive (collapses on screens < 768px)
- Opens with a greeting message after 5-second delay
- Collects visitor email before starting conversation (optional gate)
- Supports dark mode detection

Provide:
1. Complete HTML/CSS/JS code block
2. Platform-specific installation instructions
3. Customization variables (colors, text, timing)
4. Analytics event tracking hooks
```

---

## Module 5: Analytics, Optimization & Client Operations

### Framework: O.P.T.I.M.I.Z.E.
**O**bserve — **P**attern — **T**est — **I**terate — **M**easure — **I**mprove — **Z**ero-in — **E**xpand

#### Prompt 13 — Chatbot Analytics Dashboard Builder
```
Design a chatbot analytics dashboard for tracking [CHATBOT_USE_CASE] performance. Include:

KPIs to track:
- Conversation completion rate (target: >80%)
- Human handoff rate (target: <15%)
- Average conversation length (messages)
- First-response time (target: <3 seconds)
- User satisfaction score (CSAT, target: >4.2/5)
- Deflection rate (target: >60%)

For each KPI, provide:
- Calculation formula
- Industry benchmark range
- Alert threshold (when to notify the team)
- Recommended optimization action if below target

Also design a weekly report template (in markdown) that can be auto-generated and sent to clients.
```

#### Prompt 14 — A/B Testing Framework
```
Design an A/B testing framework for a live chatbot. Test dimensions to cover:

1. Opening message variations (formal vs. casual, Q vs. statement)
2. Response length (short answers vs. comprehensive)
3. Personalization depth (name only vs. browsing context)
4. CTA placement (early in conversation vs. after qualification)
5. Handoff triggers (based on sentiment vs. keyword vs. repetition)

For each test:
- Formulate null and alternative hypotheses
- Calculate minimum sample size (assume 95% confidence, 80% power)
- Design the variant messages
- Specify success metrics
- Determine test duration in days

Include a tracking spreadsheet template structure.
```

#### Prompt 15 — Client Handoff & Maintenance SOP
```
Create a Standard Operating Procedure for handing over a completed chatbot to a client and maintaining it post-launch.

The SOP must include:

PHASE 1 — Handoff (Week 1):
- Documentation checklist (architecture, prompts, integrations, test cases)
- Training session agenda (2 sessions, 60 min each)
- Admin console walkthrough
- Escalation matrix creation

PHASE 2 — Monitoring (Week 2-4):
- Daily review checklist (10 things to check)
- Weekly performance report template
- Threshold-based alert configuration
- Log review protocol

PHASE 3 — Optimization (Month 2+):
- Monthly prompt refinement checklist
- Quarterly knowledge base update procedure
- Version control approach for prompts
- Client business review cadence

Include template checklists for each phase and a handoff email template.
```

---

## Pricing

| Tier | What You Get | Price |
|------|-------------|-------|
| **Standalone** | AI Chatbot Playbook (PDF/Markdown) + 15 prompts | **$17** |
| **AI Revenue Toolkit Bundle** | Chatbot Playbook + Cold Email Swipe File PRO + Agency Proposal Builder + ROI Calculator + Prompt Bundle + more | **$37** (36% off $58) |
| **Wholesale (50+)** | Per-seat licensing for agency resale | **$7/seat** |

## Bundle Value Breakdown

| Product | Standalone Price |
|---------|-----------------|
| AI Chatbot Playbook | $17 |
| Cold Email Swipe File PRO | $19 |
| Agency Proposal Builder | $17 |
| AI Automation ROI Calculator | $15 |
| AI Prompt Bundle (200+ prompts) | $17 |
| Client Discovery Prompt Pack | $14 |
| **Total** | **$99** |
| **Bundle Price** | **$37** — **63% off** |

---

## File Structure

```
ai-chatbot-playbook/
├── 2026-07-02_ai-chatbot-playbook.md   ← This file (complete guide + all 15 prompts)
├── product.json                          ← Product metadata
├── index.html                           ← Landing page (single-file HTML)
└── .nojekyll                            ← GitHub Pages config
```

**Manifest Status:** See `product.json` for full metadata.
