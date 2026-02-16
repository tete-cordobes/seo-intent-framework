# SEO v2 — Internal Linking by Search Intent

## Sector Context
**SaaS / Conversational AI / Customer Support Automation**

## Intent Funnel Link Architecture
```
INFORMATIONAL → COMMERCIAL → TRANSACTIONAL (traffic flows down)
TRANSACTIONAL ← COMMERCIAL ← INFORMATIONAL (authority flows up)
```

## Link Rules by Source Intent

### From Informational
| Link to | Allowed | Style |
|---------|:---:|-------|
| Other Informational | Yes (2-3) | Semantic |
| Commercial | Yes (1-2) | Contextual |
| Transactional | **NO** | — |
| Hub (parent) | ALWAYS | Partial match |

### From Commercial
| Link to | Allowed | Style |
|---------|:---:|-------|
| Informational | Yes (1-2) | Semantic |
| Other Commercial | Yes (1-2) | Partial match |
| Transactional | Yes (1-2) | CTA-style |
| Hub (parent) | ALWAYS | Partial match |

### From Transactional
| Link to | Allowed | Style |
|---------|:---:|-------|
| Informational | **NO** | — |
| Commercial | **NO** | — |
| Other Transactional | Maybe (1) | Upsell |
| Trust pages | Yes (1-2) | Contextual |

## Link Density
| Metric | Info | Comm | Trans |
|--------|:---:|:---:|:---:|
| Total links | 8-12 | 5-8 | 2-4 |
| Links/1000 words | 3-4 | 3-5 | 2-3 |
| Min words between | 15+ | 10+ | 20+ |

## Anchor Distribution (Koray rules)
| Type | Target % |
|------|:---:|
| Exact Match | 10-15% |
| Partial Match | 25-30% |
| Semantic | 30-40% |
| Contextual | 20-30% |

## Funnel Leak Detection
```
LEAK: transactional → informational
LEAK: transactional → commercial
DEAD END: informational with 0 commercial links
NO PATH: commercial with 0 transactional links
```

## SaaS Patterns
- Every commercial comparison → link to free trial
- Every informational how-to → link to product feature
- Case studies → link to pricing
- NEVER link to competitor websites

## Rules
1. NEVER link transactional → informational (funnel leak)
2. EVERY informational → 1+ commercial
3. EVERY commercial → 1+ transactional
4. Transactional: max 4 links total
5. Hubs EXEMPT from intent restrictions
6. For SaaS: "prueba gratis" link on ALL commercial pages
7. NEVER generic anchors ("clic aquí", "leer más")
8. Funnel health check after matrix build — 0 leaks
