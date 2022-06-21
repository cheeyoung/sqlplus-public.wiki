```
SQL> execute dbms_stats.gather_table_stats( ownname => 'SH' , tabname => 'COUNTRIES' , method_opt => 'FOR COLUMNS COUNTRY_SUBREGION_ID' ) ;
```
Maximum number of 
|buckets||
|-:|-|
|2048|12.1|
|254|11.2|
### References
[4.105 ALL_TAB_COL_STATISTICS](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/ALL_TAB_COL_STATISTICS.html)  
[4.110 ALL_TAB_HISTOGRAMS](https://docs.oracle.com/en/database/oracle/oracle-database/21/refrn/ALL_TAB_HISTOGRAMS.html) 21c
```
HYBRID  
FREQUENCY 
TOP FREQUENCY
HEIGHT BALANCED 
NONE
```
[11 Histograms](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/histograms.html) 21c  
[11.1 Purpose of Histograms](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/histograms.html#GUID-8C41E2C8-5097-4D1A-97B2-4338F1B168B7)
> By default the optimizer assumes a uniform distribution of rows across the distinct values in a column.
  
> For columns that contain [data skew](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/glossary.html#GUID-D20523EE-FDDA-4C69-95CB-52EFC512616B) (a nonuniform distribution of data within the column), a histogram enables the optimizer to generate accurate [cardinality](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/glossary.html#GUID-FE541AF8-DCAB-4B00-8015-04BDCB295A85) estimates for filter and join predicates that involve these columns.
  
> For example, a California-based book store ships 95% of the books to California, 4% to Oregon, and 1% to Nevada. The book orders table has 300,000 rows. A table column stores the state to which orders are shipped. A user queries the number of books shipped to Oregon. Without a histogram, the optimizer assumes an even distribution of 300000/3 (the NDV is 3), estimating cardinality at 100,000 rows. With this estimate, the optimizer chooses a [full table scan](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/glossary.html#GUID-DCAD1CDB-8714-4900-9CB3-8C26802D3B63). With a histogram, the optimizer calculates that 4% of the books are shipped to Oregon, and chooses an index scan.
  
[11.2 When Oracle Database Creates Histograms](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/histograms.html#GUID-92C94E9C-AE31-4135-86A0-3BE1A541BB36)
> If DBMS_STATS gathers statistics for a table, and if queries have referenced the columns in this table, then Oracle Database creates histograms automatically as needed according to the previous query workload.
  
[11.3 How Oracle Database Chooses the Histogram Type](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/histograms.html#GUID-FFA0C0AF-3761-4829-995E-9AFA524F96CE)
  
[11.4 Cardinality Algorithms When Using Histograms](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/histograms.html#GUID-F02DAAC5-31F9-477B-9C25-AE33E21DB350)  
[11.4.1 Endpoint Numbers and Values](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/histograms.html)

[11.4.2 Popular and Nonpopular Values](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/histograms.html#GUID-894C65FC-17A7-4893-8F09-A04B54E41EDE)
* Popular values
* Nonpopular values<p>Any value that is not popular is a nonpopular value. The optimizer calculates the cardinality estimates for nonpopular values using the following formula:</p>
```
cardinality of nonpopular value = (num of rows in table) * density
```
The optimizer calculates density using an internal algorithm based on factors such as the number of buckets and the NDV. Density is expressed as a decimal number between 0 and 1. Values close to 1 indicate that the optimizer expects many rows to be returned by a query referencing this column in its predicate list. Values close to 0 indicate that the optimizer expects few rows to be returned.
  
[11.4.3 Bucket Compression](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgsql/histograms.html#GUID-75F48CB8-BD9C-4BAC-BD55-E137945B8112)
  
11.5 Frequency Histogram  
11.6 Top Frequency Histogram  
11.7 Height Balanced Histogram  
11.8 Hybrid Histogram  
Frequency + Height Balanced  

[Cumulative histogram](https://en.wikipedia.org/wiki/Histogram#Cumulative_histogram)