Cassandra
Cassandra achieves per-row column flexibility by storing each row as a map of columns, allowing columns to be added or omitted dynamically.
The row key (e.g., user_id) identifies the row.

Rows as Maps and Columns as Key-Value Pairs.

Primary Indexing:
The partition key is always indexed, and lookups using the partition key are the fastest and most efficient.

Secondary Indexing (2i):
Allows you to create indexes on non-partition columns, including clustering columns, static columns, and collection types (lists, sets, maps). These indexes are stored in separate, hidden tables (column families) on each node. After creating an index, you can query using that column, but the performance is best when used in conjunction with the partition key. Secondary indexes are local to each node and not globally distributed, so queries may need to contact all nodes, which can impact performance for high-cardinality columns or large clusters.

Storage-Attached Indexing (SAI):
SAI is a newer, more flexible indexing method that attaches index data directly to SSTables, supporting a wide range of data types and enabling efficient queries on non-partition columns.

