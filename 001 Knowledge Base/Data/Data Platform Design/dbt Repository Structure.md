---
created: 2024-02-19
last_edited: 2024-03-19
tags:
- "data-platform-design"
connections:
- "[[001 Knowledge Base/Data/Architecture/Data Platform Architecture|Data Platform Architecture]]"
- "[[001 Knowledge Base/Data/Data Platform Design/Kimball Fact Tables and Dimensions|Kimball Fact Tables and Dimensions]]"
ai_generated: false
human_approved: false
category:
- "001 Knowledge Base"
- "Data"
- "Data Platform Design"
---
## Notes

Monorepo

Pro
- Repoweite Standards der Konfigurationen
    - CI
    - Linting
    - dbt project config
- Code kann über macros geteilt werden anstatt dupliziert 

Contra
- lange dbt compile Zeiten
- lange CI Zeiten
- PR Prozesse unübersichtlicher, mehr deployment Konflikte
- 

Split repos
Pro
- Getrennte GCP/BQ Projekte für jeden Tenant werden möglich. Das erhöht die Übersichtlichkeit der BQ für Analytics Nutzer der Tenants. 
- Kostenisolierung tenants
- Repo weniger überfordernd. Weniger Code der für Developer in der Regel unbekannt und irrelevant ist. 
- Makros können über dbt packages & dependencies entwickelt und geteilt werden

https://bednarzadrian.medium.com/dbt-repository-to-split-or-not-to-split-909d366d0998

## Verbindungen

[[001 Knowledge Base/Data/Architecture/Data Platform Architecture|Data Platform Architecture]] · [[001 Knowledge Base/Data/Data Platform Design/Kimball Fact Tables and Dimensions|Kimball Fact Tables and Dimensions]]

