# SEO Intent Framework — Claude Code Project Config

## Project Overview
SEO v2 skills reorganized by search intent (informational, commercial, transactional, navigational) for the SaaS/AI customer support sector. Based on Koray Tugberk Gübür's Semantic SEO methodology.

## Sector
- **Industry**: SaaS / Conversational AI / Customer Support Automation
- **Central Entity**: Soporte Autónomo con Agentes IA
- **Market**: Spain & LATAM (B2B, Spanish-speaking)
- **Audience**: Managers/directors 35-44, ROI-focused
- **Language**: es (Spanish)

## Skills (Auto-load based on context)

| Context                                  | Read this file                              |
| ---------------------------------------- | ------------------------------------------- |
| KWR by search intent, intent priority    | `skills/kwr-by-intent.md`                  |
| SERP audit by intent, SERP features      | `skills/serp-audit-by-intent.md`           |
| Topical map by intent, funnel mapping    | `skills/topical-map-by-intent.md`          |
| Content brief by intent, CTA strategy    | `skills/content-brief-by-intent.md`        |
| Content audit by intent, scoring weights | `skills/content-audit-by-intent.md`        |
| Internal linking by intent, funnel flow  | `skills/internal-linking-by-intent.md`     |
| Publishing by intent, schema per intent  | `skills/publisher-by-intent.md`            |
| Performance by intent, TSS per intent    | `skills/performance-by-intent.md`          |

## How to Use
1. Detect context from user request or current task
2. Read the relevant skill file(s) BEFORE writing content or making decisions
3. Apply ALL intent-specific rules from the skill
4. Multiple skills can apply simultaneously (e.g., brief + linking + audit)

## Key Differences from v1 (Generic Skills)
- **v1**: Phase-based (KWR → SERP → Brief → Audit → Publish)
- **v2**: Each phase is CROSSED with search intent (informational, commercial, transactional, navigational)
- **v2 adds**: Intent-specific scoring weights, CTA strategies, link flow rules, schema per intent, publishing priority by intent
- **v2 sector**: Tailored to SaaS/AI customer support (keyword patterns, competitor landscape, funnel structure)

## Pipeline Directories
```
pipeline/
├── phase1/          # KWR data (kwr_{slug}.json)
├── phase2/          # SERP data (serp_{slug}.json)
├── phase3/          # Audit data (audit_{slug}.json)
├── phase4/          # Content briefs (brief_{slug}.json)
├── phase5/          # Content articles (content_{slug}.md)
├── phase6/          # Publish log (publish_log.json)
topical_map/         # topical_map.json
linking/             # link_matrix_v2.json
performance/         # tracking.db, reports/
```
