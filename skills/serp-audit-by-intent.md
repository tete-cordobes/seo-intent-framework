# SEO v2 — SERP Audit by Search Intent

## Sector Context
**SaaS / Conversational AI / Customer Support Automation**
Market: Spain & LATAM (B2B)

## SERP Features Expected by Intent

### Informational SERPs
- Featured Snippet (definition box) — **CRITICAL to win**
- People Also Ask (4-8 questions) — all become FAQ schema
- Knowledge Panel, Video carousel, Related searches
- Extract: H1 format, definition paragraph, word count, FAQ sections, Schema
- **SaaS pattern**: Dominated by HubSpot, Salesforce, Zendesk blogs

### Commercial SERPs
- Comparison tables in snippets, Review stars, Sitelinks
- Extract: Comparison table format, pros/cons, rating methodology, CTA placement
- **SaaS pattern**: G2/Capterra often rank. Win with YOUR comparison framework.

### Transactional SERPs
- Ads dominate top 3-4 positions, price comparison boxes
- Extract: Pricing structure, CTA copy, trust signals, page speed
- **SaaS pattern**: AD-HEAVY. Focus on Schema + rich results.

### Navigational SERPs
- Brand dominates. Monitor for competitor ads and review sites.

## Audit Workflow

### Step 1: Classify SERP Intent
```
3+ blog/educational results → Informational
3+ comparison/review pages → Commercial
3+ product/pricing pages → Transactional
Brand dominates 5+ positions → Navigational
```

### Step 2: Intent-Specific Extraction

**Informational**: first_paragraph, definition_present, faq_section, table_of_contents, video_embeds
**Commercial**: comparison_tables, pros_cons, rating_elements, cta_buttons, pricing_mentioned
**Transactional**: pricing_structure, trust_signals, form_present, urgency_elements, social_proof

### Step 3: Intent-Specific Benchmarks
- **Informational**: avg + 30%, min 6 H2, FAQ required, definition in first paragraph
- **Commercial**: avg + 15%, min 5 H2, comparison table + pros/cons required
- **Transactional**: match avg, min 3 H2, pricing + CTA above fold required

## Rules
1. ALWAYS classify SERP intent before extracting
2. Informational: prioritize definition + FAQ for featured snippets
3. Commercial: prioritize comparison tables + CTA patterns
4. Transactional: prioritize trust signals + pricing
5. Mixed intent → classify as COMMERCIAL (higher value)
6. G2/Capterra in SERP = commercial intent confirmed
7. ALWAYS note featured snippet holder and format
8. Schema gap analysis is MANDATORY
9. Extract competitor CTA copy for strategy
10. Track SERP feature changes over time
