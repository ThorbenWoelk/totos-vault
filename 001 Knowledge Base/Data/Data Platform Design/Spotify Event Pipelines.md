---
created: 2021-08-06
last_edited: 2021-08-06
tags:
- "data-platform-design"
connections:
- "[[001 Knowledge Base/Data/Architecture/Data Platform Architecture|Data Platform Architecture]]"
ai_generated: false
human_approved: false
category:
- "001 Knowledge Base"
- "Data"
- "Data Platform Design"
---
## Notes

Learn from Spotify:
- prioritize event (name, schema, metadata) types and isolate streams
- architecture: event service - pub sub - ETL - storage
- hourly buckets
- use ALL the tools: "The ETL is built on Compute Engine (GCE) instances (a cluster per Event Type, using Regional Managed Instance Groups), CloudSQL for metadata, and Dataproc for deduplication. We use Dataflow jobs for encryption of sensitive data in events. We use BigQuery for data warehousing, and this tool has become a favourite for data engineers, data scientists, analysts, product managers, and most who wish to interact with event data."
- build you own? "building our own extensions and libraries for many of the managed services. Overtime these extensions became obsolete..."
-  evolve schemas of the Event Type  (we use Apache Avro), in a backwards compatible way (thus no backfilling needed)
-  "All of this automated infrastructure is managed by a centralized composer for the cloud resources needed." (Currently runtime service but meant to become declarative config in next iteration)
-  cost saving sprints

## Verbindungen

[[001 Knowledge Base/Data/Architecture/Data Platform Architecture|Data Platform Architecture]]

