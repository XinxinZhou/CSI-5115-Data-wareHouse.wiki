High-Level Data Staging Plan

![](http://c1.staticflickr.com/9/8619/16508618617_ec4e655c2c_c.jpg)


***

Summary of ETL Process

National Collision Dimensions
1.	Import the source data into SQL Server 2008 as data staging table.
2.	Create new tables for target dimension tables [Collision, Vehicle and Passenger].
3.	Extract the data from data staging table and remove the duplicate data and load into target dimension tables.
4.	Generate Surrogate keys for dimension tables [Collision, Vehicle and Passenger].
5.	Perform Null value processing.
6.	Create lookup table, consisting of the descriptions for metadata.


Date Dimension
1.	Load the Kimball date data (2000-2020) into SQL Server 2008 as date staging table.
2.	Insert the Date data of the year 1999 into the date staging table.
3.	Modify the date staging table, remove the date of month column and remove duplicate rows by detecting duplicates in day of week.
4.	Create target date dimension table and load the data.
5.	Generate Surrogate keys and replace the natural keys.


Weather Dimension
1.	Load the weather data (Ottawa, Vancouver and Halifax) into SQL Server 2008 as weather dimension table.
2.	Generate Surrogate keys and process Null value.


Collision Fact Table
1.	Load the source data into SQL Server 2008 as staging table.
2.	Generate Natural keys.
3.	Create Surrogate key mapping tables.
4.	Remove irrelevant columns.
5.	Replace the natural key with surrogate key using mapping table.
6.	Load the data into target fact table.


***

Application Template Design

 ![](http://c1.staticflickr.com/9/8617/16528658240_ffdfbe6a06_n.jpg)


***

Application Navigation Framework

![](http://c1.staticflickr.com/9/8619/16093771304_2401178c12_b.jpg)


***

GUI Implementation

Technology: JSP, HTML, CSS, JavaScript
Environment: Eclipse.
Front-end framework: Bootstrap.
Data visualization: E-chart JavaScript plugin
Description:
We apply Bootstrap to establish our HTML based GUI framework. Besides, JSP is employed to retrieve data from SQL server and populate the data to GUI. In addition, we use E-chart, a JavaScript plugin to implement interactive data visualization.

