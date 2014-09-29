Also called Business Dimensional Lifecycle by the author.

What is a data warehouse?
Data warehouse is a system used for reporting and data analysis. Integrating data from one or more disparate sources creates a central repository of data, a data warehouse (DW). The Characteristics of Data warehouse are Integrated, Subject‐oriented, Time‐Variant, Non‐Volatile(不变动).DW is used for decision support.

***

Dimensional Model Components
* FACT table: Primary table where numeric performance measures for a business process are stored.
* Dimensional tables
* >  -Contains textual description of business
* >  -MANY dimensional attributes
* >  -Used to specify query constraints

The Star Join Schema.
It is the simplest style of data mart schema. The star schema consists of one or more fact tables referencing any number of dimension tables.