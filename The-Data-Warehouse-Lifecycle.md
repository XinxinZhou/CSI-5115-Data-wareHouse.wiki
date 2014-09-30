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
It is the simplest style of data mart schema. The star schema consists of one or more fact tables referencing any number of dimension tables.星型模式之所以广泛被使用，在于针对各个维作了大量的预处理，如按照维进行预先的统计、分类、排序等。通过这些预处理，能够极大的提升数据仓库的处理能力。

Four-Step Method to Designing an Individual Dimensional Model

* Business Requirements
*  Step 1: Choose the Business Process to Model 
*  Step 2: Declare the Grain
*  Step 3: Choose the (Conformed) Dimensions
*  Step 4: Choose the Facts
* Data realities

Step1.Choose the Business Process:
 Choose one with most impact, Initially use a single operational source
 Easy and fast to build, low risk or failure

Step2.Declare the Grain
ALWAYS choose the LOWEST possible (and of course meaningful) grain of each dimension.(means more detail)

Step 3: Choose the Dimensions
Add all possibly relevant dimensions and many describe attribute values (discrete, text-like attributes)

Step 4: Choose the Facts
Percentages and ratios: Also store numerator and denominator

Data mart:
数据集市(Data Mart) ，也叫数据市场，是一个从操作的数据和其他的为某个特殊的专业人员团体服务的数据源中收集数据的仓库。从范围上来说，数据集市是从企业范围的数据库、数据仓库，或者是更加专业的数据仓库中抽取出来的。数据集市，是数据仓库（Data Warehouse）的一种特殊形式。资料超市的创建是在有具体的、预先定义好了的对被选数据分组并配置的需求基础之上的。
A data mart is the access layer of the data warehouse environment that is used to get data out to the users. The data mart is a subset of the data warehouse that is usually oriented to a specific business line or team. 

How do we model them together????
 DW Bus Architecture Matrix Approach
