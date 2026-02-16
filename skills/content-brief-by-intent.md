# SEO v2 — Content Brief by Search Intent

## Sector Context
**SaaS / Conversational AI / Customer Support Automation**
Central Entity: "Soporte Autónomo con Agentes IA"

## Brief Templates by Intent

### Informational
**Goal**: Educate, build authority, win featured snippets
**Tone**: Educational, authoritative, data-driven
**Word count**: avg competitor + 30%, min 2500
**Structure**: Qué es → Cómo funciona → Tipos → Beneficios → Casos de uso → Implementación → FAQ
**CTA**: Soft — newsletter, whitepaper, guide
**Schema**: Article + FAQPage + BreadcrumbList + HowTo
**Contextual Vector**: "es", "permite", "se utiliza en" — items 1-2 in first 300 words
**Microsemantics**: fact_terms dominant ("es", "son", "consiste en")

### Commercial
**Goal**: Win consideration, differentiate product
**Tone**: Analytical, objective, comparison-driven
**Word count**: avg competitor + 15%, min 2000
**Structure**: Verdict first → Context A → Context B → Comparison table → Pricing → Pros/Cons → Recommendation → FAQ
**CTA**: Medium — free trial, product demo
**Schema**: Article + FAQPage + Product + BreadcrumbList
**MANDATORY**: Comparison table (5+ features × 2+ products), pros/cons, verdict, pricing
**Contextual Vector**: "compara", "destaca por", "cuesta" — item 1 in first 100 words
**Microsemantics**: "ofrece", "incluye", "cuesta" (objective), "según nuestra experiencia" (hedged opinions)

### Transactional
**Goal**: Convert visitor into lead/customer
**Tone**: Benefit-driven, trust-building, action-oriented
**Word count**: match competitor avg, min 1000 (CONCISE)
**Structure**: Elevator pitch → Features/Benefits → Pricing → How to start (3 steps) → Social proof → FAQ
**CTA**: Hard — pricing, demo, free trial (3× minimum placements)
**Schema**: Product + Offer + AggregateRating + Organization + FAQPage + BreadcrumbList
**MANDATORY**: Pricing above fold, testimonials (min 2), trust badges, 3-step process
**Contextual Vector**: "permite", "cuesta", "se implementa en" — items 1-2 in first 150 words
**Microsemantics**: confident ("incluye", "garantiza"), NEVER hedge

## Intent-Specific Internal Linking
- **From Informational**: → 1-2 commercial. NEVER → transactional
- **From Commercial**: → 1-2 transactional + informational for context
- **From Transactional**: minimal. Only trust pages. NEVER → informational

## Rules
1. EVERY brief MUST specify primary_intent
2. Informational: definition in first 100 words or audit fails
3. Commercial: comparison table is MANDATORY
4. Transactional: CTA above fold is MANDATORY
5. CTA: soft (info) → medium (commercial) → hard (transactional)
6. Word count: informational > commercial > transactional
7. Schema MUST match intent
8. Links flow DOWN funnel: info → commercial → transactional
9. NEVER link UP from transactional
10. FAQ on ALL intents, questions differ by type
