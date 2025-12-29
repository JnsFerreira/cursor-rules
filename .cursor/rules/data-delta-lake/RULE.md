# Delta Lake Best Practices

## Core Principles

Delta Lake provides ACID transactions, schema enforcement, and time travel capabilities for data lakes. Follow these best practices to maximize performance and reliability.

## Table Design

### Partitioning Strategy

#### Choose the Right Partition Column
- **Low to Moderate Cardinality**: Partition columns should have low to moderate cardinality
- **Common Patterns**: Date columns (`date`, `year`, `month`) are excellent choices
- **Partition Size**: Aim for at least 1 GB of data per partition
- **Avoid High Cardinality**: Don't partition on columns with too many unique values (e.g., user_id, transaction_id)

```python
# Good: Partition by date
df.write.format("delta").partitionBy("date").save("/path/to/table")

# Good: Partition by year and month
df.write.format("delta").partitionBy("year", "month").save("/path/to/table")

# Bad: Partition by high cardinality column
df.write.format("delta").partitionBy("user_id").save("/path/to/table")  # ❌
```

### Z-Ordering (Multi-Dimensional Clustering)

Use Z-ordering to co-locate related data in the same files:
- **High-Cardinality Columns**: Z-order columns used frequently in WHERE clauses
- **Multiple Columns**: Z-order multiple columns together for better data skipping
- **Query Patterns**: Analyze query patterns to determine which columns to Z-order

```python
# Z-order by columns frequently used in filters
spark.sql("""
    OPTIMIZE delta.`/path/to/table`
    ZORDER BY (customer_id, product_id)
""")
```

## File Management

### Compact Small Files

Frequent small writes create many small files, degrading read performance:

```python
# Compact small files regularly
spark.sql("""
    OPTIMIZE delta.`/path/to/table`
""")
```

**Best Practices:**
- Run OPTIMIZE after batch writes
- Monitor file count and size
- Set up automated compaction jobs
- Target file sizes: 128 MB to 1 GB

### File Size Guidelines
- **Minimum**: 128 MB per file
- **Optimal**: 256 MB to 512 MB per file
- **Maximum**: 1 GB per file (for very large clusters)

### Vacuum Old Files

Remove obsolete files to free up storage:

```python
# Vacuum files older than retention period (default 7 days)
spark.sql("""
    VACUUM delta.`/path/to/table`
    RETAIN 168 HOURS
""")
```

**Best Practices:**
- Set appropriate retention period (typically 7-30 days)
- Run VACUUM regularly (daily or weekly)
- Be careful: files older than retention cannot be time-traveled
- Consider longer retention for critical tables

## Schema Management

### Schema Enforcement

Enable schema enforcement to prevent data corruption:

```python
# Write with schema enforcement (default)
df.write.format("delta").mode("append").save("/path/to/table")

# Explicit schema enforcement
df.write.format("delta") \
    .option("mergeSchema", "false") \
    .mode("append") \
    .save("/path/to/table")
```

### Schema Evolution

Allow schema to evolve when needed:

```python
# Allow schema evolution
df.write.format("delta") \
    .option("mergeSchema", "true") \
    .mode("append") \
    .save("/path/to/table")
```

**Best Practices:**
- Use `mergeSchema=true` for development
- Use strict schema enforcement in production
- Document schema changes
- Version your schemas

### Data Type Considerations
- Use appropriate data types (avoid strings for dates/numbers)
- Use nullable columns when appropriate
- Avoid overly complex nested structures
- Document schema in table comments

## Data Quality

### Constraints

Define constraints to ensure data quality:

```python
# Add check constraint
spark.sql("""
    ALTER TABLE delta.`/path/to/table`
    ADD CONSTRAINT valid_amount CHECK (amount > 0)
""")

# Add not null constraint
spark.sql("""
    ALTER TABLE delta.`/path/to/table`
    ALTER COLUMN customer_id SET NOT NULL
""")
```

**Best Practices:**
- Add constraints for business rules
- Validate data before writing
- Use constraints to catch data quality issues early
- Document constraint violations

### Data Expectations

Use Delta Live Tables expectations for data quality:

```python
@dlt.table
@dlt.expect("valid_email", "email IS NOT NULL AND email LIKE '%@%'")
@dlt.expect_or_drop("positive_amount", "amount > 0")
def cleaned_transactions():
    return spark.read.format("delta").load("/raw/transactions")
```

## Write Operations

### Batch Writes

**Best Practices:**
- Write in batches (not row-by-row)
- Use `coalesce()` or `repartition()` to control file count
- Use `overwrite` mode carefully (consider `overwriteSchema`)
- Use `merge` for upserts instead of delete + insert

```python
# Good: Batch write with controlled partitions
df.coalesce(10).write.format("delta") \
    .mode("append") \
    .partitionBy("date") \
    .save("/path/to/table")

# Good: Merge for upserts
delta_table.alias("target").merge(
    source_df.alias("source"),
    "target.id = source.id"
).whenMatchedUpdateAll() \
 .whenNotMatchedInsertAll() \
 .execute()
```

### Streaming Writes

**Best Practices:**
- Use checkpointing for exactly-once semantics
- Set appropriate trigger intervals
- Monitor streaming query progress
- Handle late-arriving data appropriately

```python
# Streaming write with checkpointing
streaming_df.writeStream \
    .format("delta") \
    .outputMode("append") \
    .option("checkpointLocation", "/checkpoints/stream") \
    .partitionBy("date") \
    .start("/path/to/table")
```

## Read Operations

### Data Skipping

Delta Lake automatically collects statistics for data skipping:
- **Automatic**: Min/max statistics collected automatically
- **Effective Filtering**: Use filters in WHERE clauses
- **Partition Pruning**: Partition columns enable automatic pruning

```python
# Good: Filter on partition column
spark.read.format("delta").load("/path/to/table") \
    .filter("date = '2024-01-01'") \
    .show()

# Good: Filter on Z-ordered columns
spark.read.format("delta").load("/path/to/table") \
    .filter("customer_id = 12345") \
    .show()
```

### Time Travel

Use time travel for data versioning and recovery:

```python
# Read specific version
spark.read.format("delta") \
    .option("versionAsOf", 5) \
    .load("/path/to/table")

# Read specific timestamp
spark.read.format("delta") \
    .option("timestampAsOf", "2024-01-01") \
    .load("/path/to/table")
```

**Best Practices:**
- Use time travel for debugging
- Use time travel for point-in-time recovery
- Document important versions
- Be aware of retention periods

## Performance Optimization

### Optimize Command

Run OPTIMIZE regularly to improve query performance:

```python
# Optimize table
spark.sql("""
    OPTIMIZE delta.`/path/to/table`
""")

# Optimize with Z-ordering
spark.sql("""
    OPTIMIZE delta.`/path/to/table`
    ZORDER BY (customer_id, product_id)
""")
```

**Best Practices:**
- Run OPTIMIZE after large writes
- Schedule OPTIMIZE jobs regularly
- Monitor optimization metrics
- Consider incremental optimization for large tables

### Delta Cache

Enable Delta Cache for faster repeated reads:

```python
# Enable Delta Cache
spark.conf.set("spark.databricks.io.cache.enabled", "true")
```

### Bloom Filters

Use bloom filters for high-cardinality lookups:

```python
# Create bloom filter index
spark.sql("""
    CREATE BLOOMFILTER INDEX
    ON TABLE delta.`/path/to/table`
    FOR COLUMNS(customer_id OPTIONS (fpp=0.1, numItems=1000000))
""")
```

## Monitoring and Maintenance

### Table Metrics

Monitor table health:

```python
# Get table details
spark.sql("DESCRIBE DETAIL delta.`/path/to/table`").show()

# Get table history
spark.sql("DESCRIBE HISTORY delta.`/path/to/table`").show()
```

### Key Metrics to Monitor
- **File Count**: Number of files in table
- **File Size**: Average and distribution of file sizes
- **Partition Count**: Number of partitions
- **Table Size**: Total table size
- **Query Performance**: Query execution times

### Maintenance Schedule

**Daily:**
- Monitor table metrics
- Check for failed writes
- Review query performance

**Weekly:**
- Run OPTIMIZE on frequently queried tables
- Run VACUUM on tables with high churn
- Review and update statistics

**Monthly:**
- Review partition strategy
- Analyze query patterns for Z-ordering opportunities
- Review and update constraints
- Archive old data if needed

## Best Practices Summary

### Do's ✅
- Partition by date or low-cardinality columns
- Compact small files regularly with OPTIMIZE
- Use Z-ordering for high-cardinality filter columns
- Enable schema enforcement in production
- Use constraints for data quality
- Write in batches, not row-by-row
- Use merge for upserts
- Monitor table metrics regularly
- Vacuum old files with appropriate retention

### Don'ts ❌
- Don't partition by high-cardinality columns
- Don't let small files accumulate
- Don't disable schema enforcement without good reason
- Don't write row-by-row
- Don't use delete + insert for upserts
- Don't vacuum with very short retention
- Don't ignore table metrics
- Don't skip optimization for frequently queried tables

## Final Thoughts

> "Delta Lake transforms your data lake into a reliable, performant data warehouse."

Remember:
- **Partitioning** is about query performance, not storage
- **Optimization** is an ongoing process, not a one-time task
- **Schema enforcement** prevents data quality issues
- **Monitoring** enables proactive maintenance
- **File management** directly impacts query performance

Build Delta Lake tables that are fast, reliable, and maintainable.
