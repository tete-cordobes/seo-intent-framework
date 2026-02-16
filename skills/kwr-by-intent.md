# SEO v2 — Keyword Research by Search Intent

## Sector Context
**SaaS / Conversational AI / Customer Support Automation**
Central Entity: "Soporte Autónomo con Agentes IA"
Market: Spain & LATAM (B2B, Spanish-speaking)
Audience: Managers/directors 35-44, ROI-focused

## Intent Classification for SaaS/AI Sector

### Informational (Top-of-Funnel)
**User goal**: Learn, understand, explore
**Keyword patterns**:
- "qué es {concept}" → "qué es un agente ia", "qué es customer success"
- "cómo funciona {technology}" → "cómo funciona un chatbot"
- "guía de {topic}" → "guía de automatización soporte"
- "{concept} significado" / "{concept} definición"
- "tipos de {category}" → "tipos de chatbot", "tipos de crm"
- "diferencia entre {A} y {B}"
- "{concept} ejemplos"

**SaaS-specific modifiers**: qué es, cómo, guía, tutorial, ejemplo, definición, tipos, beneficios, ventajas
**Volume range**: 500-10,000+ | **KD sweet spot**: < 45

---

### Commercial / Investigation (Middle-of-Funnel)
**User goal**: Evaluate, compare, decide
**Keyword patterns**:
- "mejor {product_category}" → "mejor software soporte cliente"
- "{product A} vs {product B}" → "zendesk vs intercom"
- "alternativas a {competitor}" → "alternativas zendesk"
- "{category} para {use_case}" → "chatbot para ecommerce"
- "comparativa {category}"
- "{product} opiniones / review"
- "top {N} {category}"

**SaaS-specific modifiers**: mejor, comparativa, vs, alternativa, opiniones, review, top, ranking, para empresas
**Volume range**: 50-2,000 | **KD sweet spot**: < 55

---

### Transactional (Bottom-of-Funnel)
**User goal**: Buy, hire, sign up, get demo
**Keyword patterns**:
- "{product} precio / pricing"
- "contratar {service}"
- "{product} demo / prueba gratis"
- "{product} plan / planes"
- "comprar {product}" / "implementar {solution}"

**SaaS-specific modifiers**: precio, demo, prueba gratis, contratar, implementar, plan, planes, comprar, descuento
**Volume range**: 10-500 | **KD sweet spot**: Any (these convert)

---

### Navigational (Brand-Aware)
**User goal**: Find specific brand/product page
**Priority**: LOW for content strategy (serve with product pages)

## Keyword Research Workflow by Intent

### Phase 1A: Expansion (3 IN PARALLEL per hub)
1. `dataforseo_labs_google_keyword_suggestions`
2. `dataforseo_labs_google_keyword_ideas`
3. `dataforseo_labs_google_related_keywords`

### Phase 1B: Intent Classification (BULK)
4. `dataforseo_labs_search_intent` — Classify ALL discovered keywords

### Phase 1C: Enrichment by Intent Group
5. `dataforseo_labs_google_keyword_overview` — Volume, CPC, competition
6. `dataforseo_labs_bulk_keyword_difficulty` — KD score

### Phase 1D: Competitor Intelligence by Intent
7. `dataforseo_labs_google_ranked_keywords`
8. `dataforseo_labs_google_domain_intersection`

## Prioritization Matrix

### Opportunity Score
```
score = (volume_normalized × 0.25) + (inverse_kd × 0.20) + (intent_weight × 0.35) + (trend_score × 0.20)
```

### Intent Weights (SaaS)
| Intent | Weight | Rationale |
|--------|--------|----------|
| Transactional | 1.0 | Direct revenue |
| Commercial | 0.85 | High conversion potential |
| Informational | 0.50 | Authority building |
| Navigational | 0.20 | Served by product pages |

### Priority Tiers
| Tier | Criteria | Action |
|------|----------|--------|
| P0 - NOW | Transactional + KD < 40 + any volume | Write immediately |
| P1 - URGENT | Commercial + volume > 100 + KD < 55 | Write within 2 weeks |
| P2 - HIGH | Informational + volume > 1000 + KD < 45 | Write within 1 month |
| P3 - MEDIUM | Informational + volume 100-1000 | Schedule in calendar |
| P4 - LOW | Navigational or volume < 50 | Only if supports linking |

## Rules
1. ALWAYS classify intent BEFORE enrichment
2. ALWAYS calculate opportunity_score with intent_weight
3. Transactional keywords get P0 regardless of volume
4. Commercial "vs" / "alternativas" = URGENT for SaaS
5. Informational > 1000 volume = authority plays — schedule, don't skip
6. NEVER ignore low-volume transactional keywords
7. "precio", "demo", "prueba gratis" = automatic P0
8. ALWAYS tag competitor brand keywords separately
9. Group "qué es" for hubs, "mejor/vs" for clusters, "precio/demo" for landing pages
10. ALWAYS include intent_distribution in KWR summary
