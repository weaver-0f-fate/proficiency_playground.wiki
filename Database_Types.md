## How to choose 
1. What do we want to achieve with the database?
1. Do we need analytical access to the database?
2. Do we need to write or read in real-time?
3. How many tables/records do we want to store?
4. What level of availability do we need?
5. Do we need columns?
6. Will we be able to access tables filtered by columns or rows?

## Relational databases (oracleDB, MySQL, PostgreSQL)
* Storing data in relational tables with defined columns of one type.
* Good for normalization and joining

**advantages**
* SQL support
* ACID transactions (atomicity, consistency, isolation, durability)
* Indexing & partitioning support

**disadvantages**
* Poor support for unstructured data or complex types
* Poor optimization for event processing
* Complex & expensive scaling

## Document-oriented databases (MongoDB)
* Storing records in JSON format
* Complex values can be created for any key, including the entire data structure in one record.

**advantages**
* No schema binding
* No need to always write all fields in each record.
* Good support for complex types.
* Suitable for OLTP (online transaction processing)

**disadvantages**
* Poor transaction support
* Weak analytical support
* Complex & expensive scaling

## Graph databases (Neo4j)
* used when tasks require working with graphs (social media connections between people)

**advantages**
* Graph data structure
* Managed relationships between entities
* Flexible structures

**disadvantages**
* special query language
* difficult to scale

## Columnar databases (Vertica, ClickHouse)
* Quick access to data using columns
* Utilizes batch writing
* Batch insertion allows for preparing data for quick column-based reading

**advantages**
* Fast column-by-column reading
* Good analytical support
* Good scalability

**disadvantages**
* Suitable only for batch inserts (multiple data records are inserted into the database at once, as a single batch operation)

## Search Engine (Elastic)
* Access data using filters for any value and even any word in a column
* Indexes every word in columns and allows for full-text search
* Ideal for storing and analyzing logs or large text values

**advantages**
* Fast access to any word
* Good scalability

**disadvantages**
* Suitable only for batch inserts
* Poor analytical support

## Wide column store databases (cassandra, HBase)
* Store data in key-value format on HDD/SSD
* Designed for scalability to manage data across thousands of shared servers in a distributed system
* Represent an SSTable architecture
* Use-cases: fast key access, fast writing with high availability

**advantages**
* Fast row-wise writing
* Fast key-based reading
* Good scalability
* High availability

**disadvantages**
* Key-value format
* Lack of analytical support

## In-Memory Databases (Redis, Tarantool, Apache Ignite)
* Provide real-time responses for selecting and inserting specific records
* Most store data in RAM, while some offer storage on HDD, SSD
* Some work with key-value pairs (document-oriented)
* Some work with columns (secondary indexing of tables)
* Using RAM allows for fast data processing but makes it more volatile and costly

**advantages**
* Fast writing & reading

**disadvantages**
* Hard-to-reach reliability
* Expensive scaling