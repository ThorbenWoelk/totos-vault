---
created: 2023-04-02
last_edited: 2023-04-02
tags:
- "data-platform-design"
connections:
- "[[001 Knowledge Base/Data/Data Platform Design/02 Dimensional Modeling Kimball]]"
- "[[001 Knowledge Base/Data/Data Platform Design/dbt Repository Structure|dbt Repository Structure]]"
ai_generated: false
human_approved: false
category:
- "001 Knowledge Base"
- "Data"
- "Data Platform Design"
---
## Notes

The term fact represents a business measure.

Each row in a fact table corresponds to a measurement event. The data on each row is at a specific level of detail, referred to as the grain, such as one row per product sold on a sales transaction. 

Additivity: One of the core tenets of dimensional modeling is that all the measurement rows in a fact table must be at the same grain

Semi-additive facts, such as account balances, cannot be summed across the time dimension. Non-additive facts, such as unit prices, can never be added.

You should not store redundant textual information in fact tables. Unless the text is unique for every row in the fact table, it belongs in the dimension table.

Fact tables tend to be deep in terms of the number of rows, but narrow in terms of the number of columns.

When all the keys in the fact table correctly match their respective primary keys in the corresponding dimension tables, the tables satisfy referential integrity

The fact table generally has its own primary key composed of a subset of the foreign keys. This key is often called a composite key

Attributes should consist of real words rather than cryptic abbreviations.
You should make standard decodes for the operational codes available as dimension attributes to provide consistent labeling on queries, reports, and BI applications. The decode values should never be buried in the reporting applications where inconsistency is inevitable.

You should resist the perhaps habitual urge to normalize data by storing only the brand code in the product dimension and creating a separate brand lookup table, and likewise for the category description in a separate category lookup table. This normalization is called snowflaking. Instead of third normal form, dimension tables typically are highly denormalized with flattened many-to-one relationships within a single dimension table

## Related notes

[[001 Knowledge Base/Data/Data Platform Design/02 Dimensional Modeling Kimball]]

## Verbindungen

[[001 Knowledge Base/Data/Data Platform Design/dbt Repository Structure|dbt Repository Structure]]

