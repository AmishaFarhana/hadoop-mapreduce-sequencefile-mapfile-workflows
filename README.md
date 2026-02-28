# Hadoop MapReduce Workflows: SequenceFiles, MapFiles & Streaming Jobs

> Implemented advanced Hadoop MapReduce workflows including SequenceFile creation, MapFile indexing, distributed sorting, and Python-based streaming jobs on a Hadoop cluster.

**Author:** Amisha Farhana Shaik  
**Project Type:** Big Data Engineering | Hadoop | MapReduce | Distributed Data Processing  

---

## Project Overview

This project demonstrates hands-on implementation of distributed data processing workflows using Hadoop on a cluster environment.

The objectives were to:

- Create and index MapFiles in HDFS
- Generate and sort SequenceFiles
- Execute Hadoop JAR-based MapReduce jobs
- Implement Python-based Hadoop streaming jobs
- Validate distributed file structure and indexing
- Manage large-scale file operations in HDFS

---

## Part 1: MapFile Creation & Indexing (Example 4-16)

### Objective

Build and inspect a Hadoop MapFile, including:

- Data file creation
- Index generation
- HDFS inspection

### Workflow

- Transfer Java files to Hadoop cluster via SCP
- Compile against Hadoop libraries
- Package classes into a JAR
- Execute MapFile writer job
- Validate output directory structure
- Inspect:
  - `/data`
  - `/index`

### What This Demonstrates

- MapFile internal structure (data + index)
- Key-value storage in distributed systems
- HDFS directory inspection
- Java + Hadoop integration
- JAR execution within cluster

---

## Part 2: SequenceFile Generation & Sorting (Example 4-17)

### Objective

Create a SequenceFile and convert it into a properly structured MapFile using distributed sorting.

### Workflow

1. Compile SequenceFile writer.
2. Generate `numbers.seq`.
3. Use Hadoop MapReduce `sort` job to create sorted output.
4. Rename `part-r-00000` to `data`.
5. Run `MapFileFixer` to generate index.
6. Validate final directory structure in HDFS.

### What This Demonstrates

- SequenceFile as binary key-value storage format
- Distributed sorting in Hadoop
- Output directory restructuring
- Manual MapFile construction
- Understanding Hadoop file internals

---

## Part 3: MapReduce in Python (Streaming API)

Rewrote Java MapReduce examples in Python:

### Example 1 – Mapper (Maximum Temperature)

- Extract year and temperature from weather dataset
- Emit (year, temperature)

### Example 2 – Reducer

- Aggregate maximum temperature per year
- Track current year and max value

### Example 3 – Streaming Job

- Executed Hadoop streaming job
- Passed mapper & reducer scripts
- Managed input/output paths via CLI

### What This Demonstrates

- Hadoop Streaming framework
- Python-based MapReduce
- Distributed text processing
- Large-scale log analysis pattern

---

## Key Concepts Covered

- HDFS operations (`copyFromLocal`, `ls`, `text`, `mv`)
- Classpath configuration
- Hadoop JAR execution
- MapFile architecture (data + index)
- SequenceFile binary storage
- Distributed sorting
- MapReduce programming model
- Hadoop Streaming with Python
- Cluster-based execution debugging

---

## Technical Skills Demonstrated

- Hadoop Ecosystem
- MapReduce Architecture
- Distributed File Formats
- Java + Hadoop Compilation
- Python Streaming Jobs
- Command-Line Big Data Operations
- Cluster-Based Data Engineering
- Indexing & Key-Value File Structures

---

## Why This Matters

Understanding SequenceFiles and MapFiles is critical for:

- Large-scale data pipelines
- Efficient key-based retrieval
- Distributed indexing systems
- Performance optimization in big data systems
- Foundation for Spark and modern distributed frameworks

---

This project demonstrates applications in:

Distributed Systems | Data Engineering | Hadoop Infrastructure | MapReduce Programming | Scalable Data Processing
