# PySpark Best Practices

## Core Principles

PySpark enables distributed data processing at scale. Follow these best practices to maximize performance and reliability.

## DataFrame vs RDD

### Always Prefer DataFrames

**Why:**
- Catalyst optimizer provides query optimization
- Tungsten execution engine offers better performance
- Type safety and schema enforcement
- Easier to read and maintain

```python
# Good: Use DataFrames
df = spark.read.parquet("/path/to/data")
df.filter(df.age > 18).groupBy("city").agg({"salary": "avg"})

# Avoid: RDDs (unless absolutely necessary)
rdd = spark.sparkContext.textFile("/path/to/data")
rdd.map(lambda x: x.split(",")).filter(lambda x: int(x[1]) > 18)  # ❌
```

## Built-in Functions

### Use Built-in Functions Over UDFs

Built-in functions are optimized and run on the JVM:

```python
# Good: Built-in functions
from pyspark.sql import functions as F

df.select(
    F.upper(F.col("name")),
    F.date_format(F.col("date"), "yyyy-MM-dd"),
    F.when(F.col("age") > 18, "adult").otherwise("child")
)

# Avoid: UDFs when built-in functions exist
from pyspark.sql.types import StringType
from pyspark.sql.functions import udf

upper_udf = udf(lambda x: x.upper(), StringType())  # ❌
df.select(upper_udf(F.col("name")))
```

### When to Use UDFs
- Only when built-in functions don't exist
- For complex business logic
- Use Pandas UDFs (vectorized) for better performance

```python
# Good: Pandas UDF (vectorized)
from pyspark.sql.functions import pandas_udf
from pyspark.sql.types import DoubleType

@pandas_udf(returnType=DoubleType())
def complex_calculation(series: pd.Series) -> pd.Series:
    # Vectorized operation on pandas Series
    return series * 2 + 1
```

## Joins

### Optimize Joins

**Broadcast Join for Small Tables:**
```python
# Good: Broadcast small table (< 2GB)
from pyspark.sql.functions import broadcast

large_df.join(
    broadcast(small_df),
    on="id",
    how="inner"
)
```

**Join Key Considerations:**
- Ensure join keys are properly partitioned
- Avoid data skew in join keys
- Use appropriate join types (inner, left, right, full)

**Best Practices:**
- Broadcast tables < 2GB
- Ensure join keys are not null
- Filter before joining when possible
- Use broadcast hints explicitly

## Caching and Persistence

### When to Cache

Cache DataFrames that are:
- Used multiple times in the same job
- Expensive to compute
- Used in iterative algorithms

```python
# Good: Cache when reused
df = spark.read.parquet("/path/to/data")
df_filtered = df.filter(df.status == "active").cache()

# Use multiple times
result1 = df_filtered.groupBy("category").count()
result2 = df_filtered.groupBy("region").count()

# Unpersist when done
df_filtered.unpersist()
```

### Persistence Levels

Choose appropriate storage level:

```python
from pyspark import StorageLevel

# Memory only (fastest, but lost on failure)
df.persist(StorageLevel.MEMORY_ONLY)

# Memory and disk (slower, but survives failures)
df.persist(StorageLevel.MEMORY_AND_DISK)

# Memory and disk, serialized (more memory efficient)
df.persist(StorageLevel.MEMORY_AND_DISK_SER)

# Disk only (slowest, but most reliable)
df.persist(StorageLevel.DISK_ONLY)
```

**Best Practices:**
- Use `MEMORY_ONLY` for small DataFrames
- Use `MEMORY_AND_DISK` for large DataFrames
- Always unpersist when done
- Don't cache everything

## Partitioning

### Data Partitioning

**Increase Partitions for Large Datasets:**
```python
# Good: Repartition for better parallelism
df = df.repartition(200)  # Based on cluster size

# Good: Repartition by column
df = df.repartition("date", "region")

# Good: Coalesce to reduce partitions
df = df.coalesce(10)  # Reduces shuffle overhead
```

**Partition Guidelines:**
- Target 128-256 MB per partition
- Number of partitions ≈ 2-3x number of cores
- Use `coalesce()` to reduce partitions (no shuffle)
- Use `repartition()` to increase partitions (shuffle)

### Avoid Skewed Partitions

```python
# Bad: Skewed partition key
df.repartition("user_id")  # ❌ If user_id is highly skewed

# Good: Use salting for skewed keys
from pyspark.sql.functions import col, rand

df_salted = df.withColumn("salt", (rand() * 100).cast("int"))
df_repartitioned = df_salted.repartition("user_id", "salt")
```

## Minimize Shuffling

### Shuffling is Expensive

Operations that cause shuffling:
- `groupBy()`, `orderBy()`, `distinct()`
- `join()` (unless broadcast)
- `repartition()`, `coalesce()` with different partition keys

**Best Practices:**
- Filter early to reduce data volume
- Use broadcast joins when possible
- Avoid unnecessary `distinct()` operations
- Minimize `orderBy()` operations

```python
# Good: Filter early
df.filter(df.date >= "2024-01-01") \
  .filter(df.status == "active") \
  .groupBy("category") \
  .agg({"amount": "sum"})

# Bad: Filter after expensive operations
df.groupBy("category") \
  .agg({"amount": "sum"}) \
  .filter(F.col("sum(amount)") > 1000)  # ❌
```

## File Formats

### Use Efficient File Formats

**Parquet (Recommended):**
- Columnar format
- Excellent compression
- Schema evolution support
- Predicate pushdown

```python
# Good: Parquet format
df.write.format("parquet").mode("overwrite").save("/path/to/data")

# Good: With compression
df.write.format("parquet") \
    .option("compression", "snappy") \
    .mode("overwrite") \
    .save("/path/to/data")
```

**Delta Lake (Best for Data Lakes):**
- ACID transactions
- Time travel
- Schema enforcement
- Optimized file layout

```python
# Best: Delta Lake
df.write.format("delta").mode("overwrite").save("/path/to/data")
```

## Memory Management

### Spark Configuration

```python
# Good: Configure memory appropriately
spark.conf.set("spark.executor.memory", "8g")
spark.conf.set("spark.executor.memoryFraction", "0.8")
spark.conf.set("spark.driver.memory", "4g")
spark.conf.set("spark.sql.shuffle.partitions", "200")
```

**Key Settings:**
- `spark.executor.memory`: Memory per executor
- `spark.executor.cores`: Cores per executor
- `spark.sql.shuffle.partitions`: Default partitions for shuffles
- `spark.memory.fraction`: Fraction of memory for execution and storage

### Memory Best Practices
- Don't allocate all memory to Spark
- Leave memory for OS and other processes
- Monitor memory usage with Spark UI
- Tune based on workload characteristics

## Code Organization

### Project Structure

```
project/
├── src/
│   ├── extractors/
│   ├── transformers/
│   ├── loaders/
│   └── utils/
├── tests/
├── config/
│   └── spark_config.py
└── requirements.txt
```

### Spark Session Management

```python
# Good: Reusable Spark session builder
from pyspark.sql import SparkSession

def create_spark_session(app_name: str, config: dict = None):
    builder = SparkSession.builder.appName(app_name)
    
    if config:
        for key, value in config.items():
            builder = builder.config(key, value)
    
    return builder.getOrCreate()

# Use in application
spark = create_spark_session("my_app", {
    "spark.sql.shuffle.partitions": "200",
    "spark.executor.memory": "8g"
})
```

## Error Handling

### Robust Error Handling

```python
# Good: Handle errors gracefully
try:
    df = spark.read.parquet("/path/to/data")
    result = df.groupBy("category").agg({"amount": "sum"})
    result.write.parquet("/path/to/output")
except Exception as e:
    logger.error(f"Processing failed: {e}", exc_info=True)
    # Handle error appropriately
    raise
```

### Data Quality Checks

```python
# Good: Validate data before processing
def validate_data(df, expected_schema, min_rows=0):
    # Check schema
    if df.schema != expected_schema:
        raise ValueError("Schema mismatch")
    
    # Check row count
    if df.count() < min_rows:
        raise ValueError(f"Expected at least {min_rows} rows")
    
    # Check for nulls in critical columns
    null_counts = df.select([F.sum(F.col(c).isNull().cast("int")).alias(c) 
                             for c in df.columns]).collect()[0]
    
    return df
```

## Testing

### Unit Testing

```python
# Good: Test transformations
def test_filter_active_users(spark):
    data = [("user1", "active"), ("user2", "inactive")]
    df = spark.createDataFrame(data, ["user_id", "status"])
    
    result = df.filter(df.status == "active")
    
    assert result.count() == 1
    assert result.collect()[0]["user_id"] == "user1"
```

### Integration Testing
- Test with realistic data volumes
- Test error handling
- Test edge cases
- Use test fixtures

## Performance Monitoring

### Use Spark UI

Monitor:
- Job execution time
- Stage details
- Task distribution
- Shuffle read/write
- Memory usage
- Garbage collection

### Logging

```python
import logging

logger = logging.getLogger(__name__)

# Log job start
logger.info(f"Starting job: {job_name}")

# Log metrics
logger.info(f"Processed {df.count()} rows")

# Log completion
logger.info(f"Job completed successfully")
```

## Best Practices Summary

### Do's ✅
- Use DataFrames over RDDs
- Use built-in functions over UDFs
- Broadcast small tables in joins
- Cache DataFrames used multiple times
- Filter data early in pipeline
- Use Parquet or Delta Lake format
- Repartition appropriately
- Monitor performance with Spark UI
- Unpersist cached DataFrames when done

### Don'ts ❌
- Don't use RDDs unless necessary
- Don't use UDFs when built-in functions exist
- Don't cache everything
- Don't forget to unpersist
- Don't shuffle unnecessarily
- Don't use `SELECT *` in production
- Don't ignore data skew
- Don't process more data than needed
- Don't skip error handling

## Final Thoughts

> "PySpark performance comes from understanding how Spark works, not from writing clever code."

Remember:
- **DataFrames** are optimized, RDDs are not
- **Shuffling** is expensive, minimize it
- **Caching** helps, but use it wisely
- **Partitioning** affects performance significantly
- **Monitoring** helps identify bottlenecks

Write PySpark code that is fast, reliable, and maintainable.
