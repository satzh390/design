# Designing Data-Intensive Applications — Detailed Revision Notes

> **Book:** *Designing Data-Intensive Applications* — Martin Kleppmann (first edition).
> **Coverage:** Chapters 1–11: Foundations; data models; storage and retrieval; encoding and evolution; replication; partitioning; transactions; distributed-systems trouble; consistency and consensus; batch processing; and stream processing.
> **Purpose:** Reconstruct the important ideas after reading. This is a revision guide, not a replacement for the book. It emphasizes mechanisms, execution flows, examples, trade-offs, and distinctions that are easy to confuse.
>
> **How to use:** Read a section, close it, explain the mechanism aloud, then use the recall questions at the end. Do not memorize isolated definitions; remember the problem each technique solves and the cost it introduces.

---

# 0. The mental model of the first eleven chapters

A data-intensive application is one where the central challenge is managing data: storing it, retrieving it, moving it, processing it, and keeping it correct as load and failures increase.

The first eleven chapters build a connected picture:

```text
Application requirements
        |
        v
Reliability, scalability, maintainability
        |
        v
Data model — what does the data mean?
        |
        v
Storage engine — how are bytes laid out and retrieved?
        |
        v
Encoding — how do processes exchange and evolve data?
        |
        v
Replication — how are copies kept up to date?
        |
        v
Partitioning — how is data spread across machines?
        |
        v
Transactions — how are concurrent changes kept correct?
        |
        v
Distributed systems — what happens when communication and timing fail?
        |
        v
Consistency and consensus — how do nodes agree on a history?
        |
        v
Batch processing — how are bounded datasets processed?
        |
        v
Stream processing — how are unbounded event flows processed?
```

Keep these questions separate:

| Concern | Main question |
|---|---|
| Data model | How should the application represent entities and relationships? |
| Storage engine | How are records, indexes, and updates physically stored? |
| Encoding | How can different processes and versions understand the same data? |
| Replication | How do multiple copies receive changes and handle divergence? |
| Partitioning | How is the dataset divided across nodes? |
| Transactions | How do related operations behave under failure and concurrency? |

A distributed database combines several of these concerns. Replication and partitioning are not substitutes for storage engines or transactions; they solve different dimensions of the problem.

---

# 1. Reliable, Scalable, and Maintainable Applications

## 1.1 Reliability: correct behavior despite faults

A system is reliable when it continues to provide the expected service, including when components fail.

Distinguish:

- **Fault:** one component deviates from its expected behavior.
- **Failure:** the system as a whole stops providing the required service.
- **Fault tolerance:** design that prevents a component fault from becoming a system-wide failure.

Typical fault sources:

- Hardware faults: disk, memory, power, network interface.
- Software faults: bugs, resource leaks, unexpected inputs.
- Process faults: crash, deadlock, out-of-memory termination.
- Human faults: incorrect configuration, accidental deletion, bad deployment.
- Dependency faults: unavailable database, slow downstream API, DNS or identity provider issue.
- Overload: the system receives more work than it can handle.

A fault-tolerant system does not assume faults can be eliminated. It limits their impact and recovers safely.

### Hardware faults vs software faults

Hardware faults are often handled through redundancy:

- RAID or replicated storage.
- Multiple machines.
- Redundant power and network paths.
- Replicas and failover.

Software faults are harder because the same bug may affect every replica. Running identical buggy software on five machines does not necessarily provide protection. Useful techniques include:

- Careful input validation.
- Process isolation.
- Monitoring and alerting.
- Rollbacks and staged deployments.
- Testing and property checking.
- Designing components to fail independently.

### Human errors

People are a major source of outages. Useful defenses include:

- Safe defaults.
- Preview/dry-run modes.
- Permission boundaries.
- Audit logs.
- Reversible operations.
- Backups and tested restoration.
- Staged rollouts and quick rollback.

### Reliability is not just uptime

A service may be reachable but return incorrect results. Correctness matters alongside availability.

A database that responds quickly with corrupted or stale data is not reliable for a workload that requires correct data.

## 1.2 Scalability: behavior as load grows

Scalability is not a single property or a claim that a system is “scalable.” It asks how the system behaves when a particular load parameter increases.

Describe load concretely:

- Requests per second.
- Read/write ratio.
- Number of active users.
- Number of concurrent connections.
- Payload size.
- Data growth per day.
- Cache hit ratio.
- Fan-out to downstream services.
- Background job or event rate.

A useful load description might be:

```text
Peak:             20,000 requests/sec
Read/write ratio:  9:1
New data:          300 GB/day
Concurrent users:  500,000
Target:            p99 < 250 ms
```

The point is not the particular numbers. The point is to make design decisions against a workload rather than vague scale claims.

### Latency, response time, and throughput

- **Latency:** time spent waiting for an operation or request to complete.
- **Response time:** what the client experiences end-to-end, including service time, queueing, network delays, and downstream work.
- **Throughput:** amount of work completed per unit time, such as requests/sec or MB/sec.

Latency and throughput are related but not interchangeable. A system can have high throughput and poor tail latency, or low latency at low load but collapse under high concurrency.

### Why averages are misleading

Averages hide the slowest requests. Use percentiles:

- p50: median; half the observations are at or below this value.
- p95: 95% are at or below this value.
- p99: 99% are at or below this value.
- p99.9: 99.9% are at or below this value.

Example:

```text
p50   = 25 ms
p95   = 90 ms
p99   = 400 ms
p99.9 = 2.5 s
```

The average may look acceptable while a meaningful fraction of users experiences seconds of delay.

For a simple sorted sample of N observations, one nearest-rank convention uses:

```text
rank = ceil(P × N)
```

where P is the percentile expressed as a fraction. Real monitoring systems may use interpolation, histograms, HDR histograms, t-digests, or other approximations, so exact results can differ.

**Tail latency and fan-out:** if one request waits for many downstream calls, the slowest dependency can dominate the overall response time. Even if each dependency is usually fast, the chance that at least one is slow increases with fan-out.

## 1.3 Load parameters and performance

A system should be described using the parameters that actually drive resource use.

Examples:

- A read-heavy workload may benefit from caching and read replicas.
- A write-heavy workload may stress log append, compaction, replication, and indexes.
- Large analytical scans need different storage and execution strategies from point lookups.
- High fan-out magnifies tail latency.
- Large payloads stress bandwidth, memory, serialization, and garbage collection.

A useful design process is:

1. Identify the workload.
2. Quantify its important parameters.
3. Identify the bottleneck resource.
4. Change the architecture or implementation.
5. Measure again under representative load.

## 1.4 Maintainability

Three concerns:

### Operability

Can the team keep the system healthy?

- Monitoring, logs, metrics, and tracing.
- Deployment and rollback.
- Backup and restore.
- Capacity planning.
- Debugging and incident response.
- Automation and predictable operations.

### Simplicity

Can engineers understand the system and reason about its behavior?

Good abstractions hide accidental complexity. They should not hide essential behavior or create layers that make failures harder to diagnose.

### Evolvability

Can the system adapt as requirements change?

- Modular design.
- Clear contracts.
- Schema evolution.
- Backward/forward compatibility.
- Automated tests.
- Small, reversible changes.

**Mental model:** reliability is about correct service under faults; scalability is about behavior under growing load; maintainability is about keeping the system understandable and changeable.

---

# 2. Data Models and Query Languages

The data model determines how the application represents entities, relationships, and the operations performed on them. It influences query shape, storage layout, consistency boundaries, and how easily requirements evolve.

## 2.1 Relational model

A relational database represents data as relations (commonly shown as tables), containing rows and columns.

Example:

```text
Customers
id | name
1  | Alice

Orders
id | customer_id | amount
9  | 1           | 100
```

The relationship is represented using a key, such as `Orders.customer_id` referring to `Customers.id`.

Strengths:

- Joins and many-to-many relationships.
- Declarative querying.
- Constraints and referential integrity.
- Transactions across multiple rows/tables.
- Flexible ad-hoc queries.

### SQL is declarative

A query describes **what result is required**, not the exact algorithm used to obtain it.

```sql
SELECT c.name, o.amount
FROM customers c
JOIN orders o ON o.customer_id = c.id
WHERE c.id = 1;
```

The database optimizer can choose a nested-loop join, hash join, sort-merge join, index access, or another execution plan.

### Joins: local vs distributed cost

Inside one database, the optimizer can use indexes, memory, and join algorithms.

In a distributed database, the two sides may be on different nodes:

```text
Node A: customer records
Node B: order records
          |
          v
   exchange / shuffle
          |
          v
         join
```

Moving large amounts of data over the network can dominate the cost. Distributed systems therefore often design data placement around known access patterns or deliberately denormalize.

### Normalization

Normalization reduces unnecessary duplication and update anomalies.

If customer details are copied into every order, changing the customer's address requires updating many records. A normalized model stores the customer once and references it.

### Denormalization

Denormalization deliberately duplicates or precomputes data to make reads cheaper.

Benefits:

- Fewer joins.
- Less runtime coordination.
- Faster read paths.
- Better locality for common access patterns.

Costs:

- More storage.
- More complicated writes.
- Multiple copies can disagree.
- Update propagation and repair become application concerns.

Do not treat normalization or denormalization as universally correct. Choose based on access patterns and consistency needs.

## 2.2 Document model

A document database stores an aggregate as a document, often JSON-like:

```json
{
  "customer_id": 1,
  "name": "Alice",
  "orders": [
    {"id": 9, "amount": 100}
  ]
}
```

The mental model is: store an object-shaped aggregate together when it is usually read and updated together.

Good fit when:

- Data naturally forms a tree or aggregate.
- Related information is commonly fetched together.
- The schema varies between records.
- Joins are not central to the workload.

Potential problems:

- Deeply nested structures can be awkward.
- Many-to-many relationships are less natural.
- Duplicated data can become inconsistent.
- Large documents can make small updates expensive.
- A document boundary may not match every business transaction boundary.

A document model does not mean relationships disappear; they may be represented by embedded objects or references.

## 2.3 Relational vs document: the real trade-off

| Dimension | Relational | Document |
|---|---|---|
| Relationships | Natural joins and foreign keys | Embedding or references |
| Data shape | Tables and relations | Nested aggregates |
| Schema | Usually explicit | Often flexible |
| Many-to-many | Natural | Often more awkward |
| Locality | Depends on joins/indexes | Embedded data is colocated |
| Transactions | Mature multi-row/table support | Depends on database and scope |
| Common fit | Connected data and ad-hoc queries | Aggregate-oriented access |

Neither model is universally superior. The important question is how the application reads, writes, and relates the data.

## 2.4 NoSQL is a family, not one model

Common categories include:

- Key-value.
- Document.
- Wide-column / column-family.
- Graph.

Common motivations:

- Specialized access patterns.
- Horizontal distribution.
- Flexible data representation.
- High throughput.
- Availability or geographic requirements.

“NoSQL” does not imply “no schema,” “no transactions,” or “automatically scalable.” Each database has specific guarantees and constraints.

## 2.5 Wide-column / column-family model

Cassandra- and Bigtable-style systems organize data around partition keys and ordered columns/rows. The model is designed for distributed access patterns.

For a Cassandra-style primary key:

```sql
PRIMARY KEY ((customer_id), order_date)
```

- **Partition key:** `customer_id`; determines the partition. Partition placement maps the partition to node(s).
- **Clustering key:** `order_date`; orders rows within the partition and supports efficient range access there.

Conceptually:

```text
customer_id = 10
  |
  +-- Jan 1 -> order A
  +-- Jan 5 -> order B
  +-- Feb 2 -> order C
```

A composite partition key can contain multiple fields:

```sql
PRIMARY KEY ((country, customer_id), order_date)
```

Here `(country, customer_id)` is the partition key and `order_date` is the clustering key.

**Query-driven modeling:** start with the queries, choose a partition key that distributes data and colocates the records needed together, then use clustering order to narrow scans within the partition.

A distributed database may not support arbitrary joins or global scans efficiently. Data models are therefore often designed around known query patterns.

**Important distinction:** wide-column is a distributed data model; column-oriented storage is a physical layout for analytical scans. The shared word “column” does not make them the same concept.

## 2.6 Graph model

A graph represents:

- Vertices/nodes: entities.
- Edges: relationships.
- Properties: information attached to nodes or edges.

Useful when relationships and traversal are central:

- Social networks.
- Recommendations.
- Fraud rings.
- Routing.
- Knowledge graphs.

The advantage is that traversing relationships is a first-class operation rather than reconstructing every path through repeated joins.

Graph data can be queried declaratively too; graph databases are not simply a different syntax for relational tables.

## 2.7 Declarative vs imperative languages

- **Declarative:** state what result is wanted; the engine chooses the execution plan.
- **Imperative:** specify the steps or algorithm used to produce the result.

SQL is primarily declarative. This separation allows the database optimizer to change the physical execution strategy without changing the query's intended result.

## 2.8 MapReduce

MapReduce is a batch-processing model:

```text
Input records
     |
     v
    Map
     |
     v
Shuffle / group by key
     |
     v
   Reduce
     |
     v
  Output
```

- Map transforms input records into key/value pairs.
- Shuffle groups values by key and moves data to the appropriate reducers.
- Reduce combines values for each key.

The shuffle is an important network and disk cost. MapReduce is suited to large batch jobs, but its rigid stages and materialized intermediate output can be less convenient for iterative or interactive processing.

## 2.9 Schema-on-write vs schema-on-read

- **Schema-on-write:** validate/transform data into a defined structure before storing it. Common in relational systems.
- **Schema-on-read:** store data with less upfront structural enforcement and interpret it when consumed. Common in data-lake and heterogeneous-data workflows.

Schema-on-read moves some complexity from ingestion to consumers; it does not eliminate schema decisions.

---

# 3. Storage and Retrieval

This chapter moves from logical data models to the physical structures used to find and update data.

The central question:

> How does a logical read/write become efficient disk and memory operations?

## 3.1 Two broad storage-engine families

```text
Storage engines
  |
  +-- Log-structured
  |     +-- append-only log
  |     +-- hash index
  |     +-- LSM tree / SSTables
  |
  +-- Page-oriented
        +-- B-tree
```

The categories emphasize different write strategies. Real engines can combine techniques.

## 3.2 Append-only log and hash index

A simple key-value store can append every update to a log:

```text
A=1
B=2
A=3
C=4
```

A hash index maps each key to the offset of its latest value:

```text
A -> offset of A=3
B -> offset of B=2
C -> offset of C=4
```

Benefits:

- Writes are sequential appends.
- Simple implementation.
- Fast point lookup when the index is in memory.

Limitations:

- The log grows indefinitely without cleanup.
- Hash indexes consume memory.
- Hash indexes do not efficiently support range scans.
- Large datasets may exceed memory for the complete index.

## 3.3 Compaction

Old values become obsolete when a key is updated:

```text
A=1
A=2
A=3
B=4
```

If only the latest value matters, compaction can produce:

```text
A=3
B=4
```

Compaction removes obsolete versions and reclaims space. It must preserve versions still needed by snapshots, transactions, or recovery rules.

## 3.4 SSTable

**SSTable = Sorted String Table.**

An SSTable is an immutable file containing key/value records sorted by key.

```text
A -> 10
B -> 20
C -> 30
D -> 40
```

Why sorted?

- Range scans can seek near the beginning of a range and scan forward.
- Files can be merged efficiently.
- Sparse indexes can point to approximate key positions.
- Compaction can use merge-sort-like processing.

Why immutable?

- Existing files are not modified in place.
- New data creates new files.
- Background compaction produces replacement files.
- Readers can safely use stable file contents.

An SSTable is a file/storage structure, not the entire LSM tree.

## 3.5 LSM tree

**Log-Structured Merge-Tree:** writes accumulate in memory, are flushed as immutable sorted files, and files are merged in the background.

### Write path

```text
Client write
    |
    v
WAL (durability / recovery)
    |
    v
Memtable (in memory, ordered)
    |
    | when full
    v
Immutable SSTable on disk
    |
    v
Background compaction
```

The WAL allows the database to reconstruct in-memory state after a crash. The memtable provides an ordered in-memory structure; when it reaches a threshold, it is flushed as an SSTable.

### Read path

A read may check:

1. The newest in-memory memtable.
2. Immutable memtables being flushed.
3. Relevant SSTables, usually newest to oldest or by level.
4. Index and filter metadata to avoid unnecessary file access.

The engine must choose the newest visible version and account for tombstones/deletions.

### Compaction

Because SSTables are sorted, the engine can merge them similarly to merge sort:

```text
SSTable 1: A=1, C=3, E=5
SSTable 2: B=2, C=30, D=4

                 |
                 v
Merged: A=1, B=2, C=30, D=4, E=5
```

The newer C=30 replaces C=3 when the engine can safely discard the older version.

### LSM trade-offs

- **Write amplification:** a record may be rewritten through multiple compactions.
- **Read amplification:** a lookup may inspect multiple files/levels.
- **Space amplification:** old and new versions can coexist temporarily.
- **Compaction resource use:** background work consumes disk bandwidth, CPU, and I/O budget.

LSM engines are often attractive for write-heavy workloads, but compaction strategy and read patterns matter.

## 3.6 Bloom filters

A Bloom filter is a probabilistic data structure used to test set membership.

Its answer is:

- **Definitely not present**, or
- **Possibly present**.

It can have false positives, but a correctly implemented Bloom filter has no false negatives for inserted elements.

```text
Bloom says NO  -> skip this SSTable
Bloom says YES -> check the SSTable; it may be a false positive
```

It reduces unnecessary disk reads. It does not return the value and does not prove that a key is present.

## 3.7 Compaction strategies

Two broad approaches:

- **Size-tiered:** merge files of similar sizes. Can reduce write cost in some workloads but may leave more files to check.
- **Leveled:** organize files into levels with controlled/non-overlapping key ranges within a level. Can improve read behavior but may rewrite data more frequently.

The exact trade-off depends on implementation and workload. Think in terms of read amplification, write amplification, space amplification, and compaction I/O.

## 3.8 B-trees

B-trees are page-oriented structures. Data is organized into fixed-size pages/blocks, and updates modify pages rather than creating only new sorted files.

```text
              Root page
              /       \
        Internal      Internal
         /   \          /   \
       Leaf  Leaf      Leaf  Leaf
```

A lookup traverses from root through internal pages to a leaf. High branching factor keeps tree height small.

Approximate lookup complexity is logarithmic in the number of records, with the branching factor determined by page size and key/pointer size.

B-tree characteristics:

- Efficient point lookups.
- Efficient range scans because leaves are ordered.
- Updates can modify pages in place.
- WAL or another recovery mechanism protects against partial page updates/crashes.
- Page splits/merges and maintaining indexes create write work.

## 3.9 B-tree vs LSM

| Dimension | B-tree | LSM |
|---|---|---|
| Main write idea | Modify pages | Append/flush sorted files, merge later |
| Read path | Tree traversal | Memtable plus relevant SSTables |
| Range scans | Ordered leaves | Sorted files and merge |
| Write amplification | Page/index updates and WAL | Compaction rewrites |
| Read amplification | Usually predictable | May inspect multiple files/levels |
| Background work | Page maintenance | Compaction is central |

Neither always wins. Workload, data size, read/write ratio, storage device, compaction, and latency requirements matter.

## 3.10 Transactions and storage-engine recovery

A storage engine needs to survive crashes during writes. A write-ahead log records intended changes before the corresponding data pages are safely updated.

```text
Write log record
       |
       v
Make log durable as required
       |
       v
Update data page / index
       |
       v
Checkpoint / recovery metadata
```

After a crash, recovery replays required log records and handles incomplete operations according to the engine's protocol.

## 3.11 WAL — Write-Ahead Log

The invariant is: the log record describing a change must be persisted before the corresponding data page is allowed to rely on that change being durable.

WAL supports:

- Crash recovery.
- Redo of committed changes.
- Undo/rollback where the engine uses undo information.
- Efficient sequential logging.

WAL is not the same as replication. A local WAL is primarily a recovery mechanism; a database may also ship log records to replicas.

## 3.12 Secondary indexes

A primary key identifies the main record. A secondary index supports lookups by another attribute.

Example:

```text
Primary key: user_id
Secondary index: email -> user_id / record location
```

Secondary indexes make additional query patterns efficient, but every relevant write may need to update each index. More indexes mean more write work, storage, and consistency/recovery bookkeeping.

## 3.13 Full-text search and inverted indexes

An inverted index maps terms to documents/records:

```text
"java"  -> doc1, doc4, doc9
"redis" -> doc2, doc4
```

This is different from a normal ordered index on one scalar field. It is designed to retrieve documents containing terms and may include tokenization, normalization, positions, and scoring metadata.

## 3.14 Column-oriented storage

Column-oriented storage is a physical layout that stores values from the same column together.

Row-oriented:

```text
row1: A1 B1 C1 D1
row2: A2 B2 C2 D2
row3: A3 B3 C3 D3
```

Column-oriented:

```text
A: A1 A2 A3
B: B1 B2 B3
C: C1 C2 C3
D: D1 D2 D3
```

If an analytical query needs only B and D from billions of rows, a column store can avoid reading A and C.

Benefits:

- Reads only required columns.
- Similar values often compress well.
- Efficient vectorized processing.
- Good for scans and aggregations.

Costs/limitations:

- Updating an entire row can be less natural.
- Reconstructing a full record can require reading multiple column files.
- Transactional point updates are not always the primary optimization target.

### OLTP vs OLAP

- **OLTP:** many small transactions, point lookups, inserts, updates, and low-latency record operations.
- **OLAP:** large scans, aggregations, grouping, and analytical queries.

Row-oriented storage is often a natural fit for OLTP; column-oriented storage is often a natural fit for OLAP.

**Do not confuse:** wide-column/column-family database model vs physical column-oriented analytical storage.

---

# 4. Encoding and Evolution

Data moves between processes and persists across software versions. In memory, an application may use objects, structs, and pointers; on disk or the network, data must be represented as bytes.

- **Encoding / serialization / marshalling:** structured values to bytes.
- **Decoding / deserialization / unmarshalling:** bytes back to structured values.

The format must answer: how are fields represented, how are types identified, how does a reader find boundaries, and what happens when writer and reader versions differ?

## 4.1 Character encoding is not data serialization

UTF-8 is a character encoding. It maps Unicode text to bytes. It does not describe objects, arrays, fields, numbers, or nested structure.

```text
Application object
       |
       v
JSON serialization
       |
       v
JSON text
       |
       v
UTF-8 character encoding
       |
       v
Bytes
```

JSON is a data format; UTF-8 is one way to encode its text as bytes.

UTF-8 uses leading-bit patterns to indicate whether a code point occupies 1, 2, 3, or 4 bytes. It does not prepend a separate length byte to every character.

## 4.2 JSON

JSON is self-describing text:

```json
{"name":"Alice","age":32,"active":true}
```

Field names and textual values are present in each document. This makes JSON easy to inspect and interoperable, but often verbose.

JSON parsers must interpret textual representations and infer/convert types according to the format and language's rules. Number precision and integer range can differ across languages and runtimes.

## 4.3 BSON

BSON is a binary document representation commonly associated with MongoDB.

Conceptually it contains:

```text
document length
[type][field name][encoded value]
[type][field name][encoded value]
...
terminator
```

BSON carries explicit type information and supports types such as integer widths, double, Decimal128, date, binary, and ObjectId.

It is not simply “compressed JSON.” It is a typed binary document format and still includes field names.

## 4.4 Numbers and precision

A number's textual appearance does not guarantee identical interpretation across languages.

- Binary floating point represents many decimal fractions approximately.
- Integer types have finite ranges.
- JavaScript's common Number type is IEEE 754 binary64 and cannot exactly represent every large integer.
- Decimal types such as Java BigDecimal represent decimal arithmetic differently.
- BSON Decimal128 is designed for decimal precision use cases.

When exchanging numbers, consider range, precision, scale, rounding, and how each language maps the wire value into its runtime type.

## 4.5 Schema-based binary formats

Formats such as Protocol Buffers and Thrift use schemas and compact field identifiers rather than repeating textual field names in each payload.

A conceptual Protobuf message:

```proto
message Person {
  string name = 1;
  int32 age = 2;
}
```

The wire payload uses field numbers and wire types. The reader needs the schema (or generated code based on it) to interpret those numbers correctly.

Benefits:

- Compact encoding.
- Explicit types.
- Generated code.
- Stronger contracts between services.

Costs:

- Schema management.
- Compatibility rules must be followed.
- Payload is not self-describing in the same way as JSON.
- Debugging raw bytes is less convenient.

## 4.6 Field numbers are identities

In Protobuf/Thrift-style formats, field identifiers are part of the contract.

Do not casually reuse a deleted field number for a different meaning. Old data may still contain that identifier and old/new readers may interpret it incorrectly.

Renaming a field while keeping its field number can be wire-compatible in formats where the numeric ID is the wire identity, but generated source APIs and JSON mappings may still be affected.

## 4.7 Avro

Avro is schema-driven and does not encode field names or type information in every record in the same way as JSON. The writer and reader schemas are important to decoding.

A key idea is **writer schema vs reader schema**:

```text
Writer schema
     |
     v
Serialized bytes
     |
     v
Reader schema + schema resolution
     |
     v
Reader's record
```

The reader resolves differences between the schema used to write the data and the schema expected by the reader.

This makes schema evolution explicit and central to the format.

## 4.8 Backward and forward compatibility

Suppose a system has old and new versions running simultaneously during a rolling deployment.

- **Backward compatibility:** new code can read data written by old code.
- **Forward compatibility:** old code can read data written by new code.

Compatibility is about readers and writers coexisting, not just whether a schema file parses.

Typical questions:

- What if a field is missing?
- What if a new field appears?
- Can an old reader ignore unknown fields?
- Is a default value defined?
- Can a type be promoted safely?
- Can a field be removed without breaking old stored data?

The exact rules differ by format. Do not assume every format handles unknown fields or defaults identically.

## 4.9 Schema evolution and database migrations

Schema changes are not instantaneous in a distributed application. Old and new application instances may run at the same time, and old data may remain stored for years.

A safe migration often follows an expand-and-contract approach:

1. Add a new field/representation while preserving the old one.
2. Deploy readers that understand both.
3. Deploy writers that populate the new representation.
4. Backfill old records if required.
5. Verify all consumers have migrated.
6. Remove the old representation only after it is no longer needed.

This is a deployment protocol, not merely a DDL statement.

## 4.10 Dataflow through databases

One process writes data and another reads it later:

```text
Application A -> database -> Application B
```

The stored representation becomes a contract between different software versions. A new writer may create data that an old reader still needs to understand.

## 4.11 Dataflow through services (REST/RPC)

One service sends data directly to another:

```text
Service A -> request/response protocol -> Service B
```

Both services may be deployed independently. Compatibility must be considered for request fields, response fields, types, errors, and behavior.

RPC can make a remote call look like a local function call, but remote calls have additional failure modes:

- Network delay and timeout.
- Partial failure.
- Retry ambiguity.
- Serialization/deserialization.
- Version mismatch.
- Authentication and authorization.
- Duplicate delivery or repeated execution.

A remote call is not equivalent to an in-process method call.

## 4.12 Dataflow through asynchronous messages

```text
Producer -> message broker -> consumer
```

The producer and consumer need not be online at the same time. Messages can be buffered and processed later.

The message format is a long-lived contract. A consumer may process messages produced by an older version of the service, so compatibility and schema evolution matter.

## 4.13 RPC and HTTP/2

RPC is a communication model, not a single wire protocol. gRPC commonly uses HTTP/2.

HTTP/2 supports multiplexing: multiple logical streams can share one established TCP connection.

```text
One TCP connection
  +-- stream A
  +-- stream B
  +-- stream C
```

This avoids opening a separate TCP connection for every concurrent RPC. It does not remove the initial connection establishment, and TCP-level loss can still affect streams sharing the connection.

## 4.14 Encoding is not compression

- **Encoding:** defines how values are represented.
- **Compression:** reduces the number of bytes required.

A compact binary format is not automatically a compression algorithm. A payload can be encoded using Protobuf and then compressed separately.

## 4.15 Format comparison

| Format | Field names in each payload? | External schema needed? | Main idea |
|---|---|---|---|
| JSON | Yes | No | Readable, self-describing text |
| BSON | Yes | No, for basic decoding | Typed binary document |
| Protobuf | No; field numbers | Yes | Compact tagged binary |
| Thrift | No; field IDs | Yes | Compact tagged binary |
| Avro | No | Yes | Schema-driven binary and writer/reader resolution |

---

# 5. Replication

Replication means keeping copies of the same data on multiple nodes.

Why replicate?

- Availability and fault tolerance.
- Read scalability.
- Geographic locality and lower read latency.
- Redundancy and recovery.

The trade-off is that copies can temporarily disagree. The system must define how updates propagate, which reads are allowed, and how conflicts are handled.

## 5.1 Three broad replication models

```text
Replication
  +-- Single-leader
  +-- Multi-leader
  +-- Leaderless
```

These differ primarily in who accepts writes and how replicas coordinate.

## 5.2 Single-leader replication

```text
             Client
                |
                v
              Leader
              /    \
             v      v
         Follower  Follower
```

Writes go to the leader. The leader sends changes to followers. Followers may serve reads depending on consistency requirements.

Benefits:

- One write authority simplifies ordering.
- Common and conceptually straightforward.
- Replication log can be applied by followers.

Costs:

- Leader can become a bottleneck.
- Failover is difficult.
- Asynchronous replication creates lag and possible data loss on failover.
- Reads from followers can be stale.

## 5.3 Synchronous vs asynchronous replication

**Synchronous:** leader waits for required replica acknowledgement(s) before acknowledging the write.

- Can strengthen durability and consistency, depending on what is acknowledged and how many replicas are required.
- Increases latency.
- Replica/network failure can block writes or reduce availability.

**Asynchronous:** leader acknowledges before followers necessarily catch up.

- Lower write latency.
- Leader can continue when followers are behind.
- Followers may serve stale data.
- A leader failure can lose writes not yet replicated.

Real systems often use hybrid policies rather than a simple all-sync/all-async choice.

## 5.4 Replication logs

A leader needs to transmit changes to followers. Common approaches include:

- Statement-based replication.
- Write-ahead-log shipping.
- Logical row-level changes.

The essential idea is an ordered stream of changes that followers can apply. The format and ordering semantics matter for correctness and recovery.

## 5.5 Replication lag

Example:

```text
Leader:    A B C D E F
Follower:  A B C
```

The follower has not applied D, E, F.

Consequences:

- Stale reads.
- Read-after-write anomalies.
- Different users seeing different states.
- Failover complexity if the most recent writes exist only on the old leader.

## 5.6 Read-after-write consistency

A user writes `x = 10`, then reads from a lagging follower and sees `x = 5`.

Possible strategies:

- Read the user's recently written data from the leader.
- Track a replication position/version and read from a replica that has caught up.
- Keep a short-lived session affinity policy.
- Use stronger coordination when the business operation requires it.

The guarantee is typically scoped to the user's own writes, not necessarily all writes by all users.

## 5.7 Monotonic reads

A client should not move backward in the version history.

Bad sequence:

```text
Read 1 -> version 10
Read 2 -> version 8
```

Once a client has observed a newer version, subsequent reads should not return an older version.

This may require session routing or version tracking.

## 5.8 Consistent prefix reads

If updates are causally ordered:

```text
A -> B -> C
```

A reader should not see B without seeing A first. The guarantee preserves a sensible prefix of the causal/logical order.

## 5.9 Follower failure and catch-up

A follower that temporarily fails can usually recover by obtaining the changes it missed, provided the leader retains enough history.

```text
Leader log:    A B C D E F
Follower had:  A B C
After catch-up: A B C D E F
```

If required log history has been discarded, the follower may need a fresh snapshot or full copy.

## 5.10 Leader failure and failover

Typical stages:

1. Detect the old leader is unavailable.
2. Select a new leader.
3. Reconfigure followers.
4. Redirect clients.
5. Fence or safely handle the old leader if it returns.

Hard questions:

- Which replica is most up to date?
- Were acknowledged writes replicated?
- Can two nodes believe they are leader?
- How do clients find the new leader?
- What happens to the old leader's divergent history?

Failover is a correctness problem, not merely a process restart.

## 5.11 Split brain and fencing

Split brain occurs when two nodes independently believe they are leader and both accept writes.

This can produce conflicting histories.

Defenses include:

- Consensus/coordination.
- Leases with carefully defined failure semantics.
- Fencing tokens or epochs.
- Ensuring stale leaders cannot continue issuing accepted writes.

A fencing token is a monotonically increasing generation/epoch. Downstream resources reject operations from an older generation, preventing a paused or partitioned former leader from acting after a new leader has been elected.

## 5.12 Multi-leader replication

Multiple nodes accept writes and replicate changes to each other.

Useful for:

- Multi-datacenter deployments.
- Geographically distributed writes.
- Offline clients.
- Collaborative applications.

Main challenge: two leaders can accept concurrent conflicting changes.

Example:

```text
Leader A: name = Alice
Leader B: name = Bob
```

Both writes may be locally valid. The system needs a conflict-resolution policy.

## 5.13 Conflict resolution

Possible approaches:

- Last-write-wins (LWW): select a value using timestamps/order. Simple, but can discard valid concurrent updates and depends on timestamp assumptions.
- Application-defined merge: business logic decides how to combine changes.
- Data-type-specific merge: data structures designed to merge concurrent updates deterministically.
- Preserve multiple versions and let a client/application resolve them.

CRDTs (Conflict-free Replicated Data Types) are data types with merge properties designed to make replicas converge under defined conditions. They do not make arbitrary business conflicts disappear.

## 5.14 Leaderless replication

No single leader accepts all writes. A client sends operations to multiple replicas and reads from multiple replicas.

Dynamo-style systems are a common mental model.

The system uses replica counts and acknowledgement/read thresholds, but quorum alone does not solve every conflict or ordering problem.

## 5.15 Quorum: N, W, R

- **N:** number of replicas for the data.
- **W:** number of replicas that must acknowledge a write.
- **R:** number of replicas consulted for a read.

A common overlap condition is:

```text
W + R > N
```

Example:

```text
N = 3
W = 2
R = 2
W + R = 4 > 3
```

For a fixed replica set, the read set and write set must overlap.

What quorum gives:

- A read can contact at least one replica that acknowledged the write, under the assumed replica-set and acknowledgement model.

What quorum does not automatically give:

- No concurrent writes.
- No conflicts.
- Linearizability.
- A globally ordered value.
- Latest-value reads under every failure and versioning scenario.

Quorum, versioning/causality, and conflict resolution are separate mechanisms.

## 5.16 Concurrent writes and versions

Two writes are concurrent when neither causally depends on the other.

A system may need to preserve multiple versions rather than immediately discarding one. The system must distinguish:

- One version superseding another.
- Two versions being concurrent.
- How concurrent versions are merged or resolved.

Quorum does not serialize concurrent writes.

## 5.17 Version vectors / vector clocks

A version vector tracks how much history from each replica a version has observed.

Example:

```text
V1 = [A:1, B:0]
A makes another update:
V2 = [A:2, B:0]
B observes V2 and updates:
V3 = [A:2, B:1]
```

V3 dominates V2 because it includes V2's history plus B's update.

Compare:

```text
V2 = [A:2, B:0]
V4 = [A:1, B:1]
```

Neither dominates the other; they are concurrent.

Version vectors help reason about causality. They do not decide the business meaning of how concurrent values should be merged.

Wall-clock timestamps are not a reliable substitute for causal history: a later timestamp does not prove that one operation observed another.

## 5.18 Eventual consistency

If updates stop and propagation continues, replicas eventually converge.

It does not mean every read immediately returns the latest value. It is a convergence guarantee under assumptions about continued communication and repair.

## 5.19 Read repair

During a read, the system may discover that one replica is stale:

```text
R1 -> V5
R2 -> V5
R3 -> V3
```

It can return the appropriate version and repair R3.

Read repair uses normal reads as an opportunity to synchronize replicas. A key that is never read may not be repaired through read repair alone.

## 5.20 Anti-entropy and Merkle trees

Anti-entropy is background synchronization between replicas. It does not require a client read.

Comparing every key is expensive. Merkle trees summarize groups of records using hashes:

- Matching subtree hashes mean that region can be skipped.
- Different subtree hashes mean the system descends into that region.
- Repeating this locates the differing ranges efficiently.

Mental model: Merkle tree = locate which parts differ without comparing every record individually.

## 5.21 Hinted handoff

If a replica is temporarily unavailable, another node may temporarily store a hint that an update belongs to that replica. When the replica returns, the hint is forwarded.

This improves availability during temporary failures, but is not a substitute for full anti-entropy or durable backup. Hints can expire or be insufficient for long outages, depending on implementation.

## 5.22 Consistency guarantees are distinct

- **Linearizability:** operations appear to take effect atomically in one real-time order.
- **Read-after-write:** a client's later read sees its own write or something newer.
- **Monotonic reads:** a client does not move backward in observed versions.
- **Consistent prefix:** a reader does not observe effects in an order that violates causal/logical ordering.
- **Eventual consistency:** replicas converge if updates stop and propagation continues.

Do not collapse these into one vague “strong vs weak consistency” label. Ask which guarantee the application needs.

---

# 6. Partitioning

Replication creates multiple copies of data. Partitioning (sharding) divides a dataset into smaller subsets and distributes those subsets across nodes.

The goal is to spread data and workload so one machine does not need to store or process everything.

## 6.1 Partitioning vs replication

- **Partitioning:** different nodes own different subsets of the data.
- **Replication:** multiple nodes store copies of the same data.

A distributed database commonly uses both:

```text
Dataset
  |
  +-- Partition 1 -> replicas on nodes A and B
  +-- Partition 2 -> replicas on nodes B and C
  +-- Partition 3 -> replicas on nodes C and D
```

Partitioning helps scale storage and throughput. Replication helps availability and read locality.

## 6.2 Why partition?

- Dataset exceeds one machine's storage.
- Read/write throughput exceeds one node.
- Workload can be parallelized.
- Data locality can reduce network traffic.

Partitioning introduces costs:

- Routing requests to the correct partition.
- Rebalancing as nodes are added/removed.
- Cross-partition queries.
- Cross-partition transactions.
- Skew and hot partitions.

## 6.3 Partitioning by key range

Assign contiguous ranges of keys to partitions.

```text
Partition 1: A ... F
Partition 2: G ... M
Partition 3: N ... Z
```

Advantages:

- Efficient range scans.
- Natural ordering by key.
- Nearby keys are colocated.

Disadvantages:

- Hotspots if access is concentrated in one range.
- Sequential or time-based keys can overload the newest range.
- Rebalancing ranges requires careful split/merge decisions.

## 6.4 Partitioning by hash of key

Apply a hash function to the key and distribute hash ranges across partitions.

```text
key -> hash(key) -> partition
```

Advantages:

- More even distribution for well-behaved hash functions.
- Reduces hotspots caused by naturally ordered keys.

Disadvantages:

- Range queries become difficult because adjacent keys hash to unrelated partitions.
- Hashing can destroy locality.
- A hot individual key remains hot even if the overall distribution is balanced.

## 6.5 Skew and hot spots

A partitioning scheme can be mathematically balanced but operationally uneven.

- **Skew:** some partitions hold or process much more data/work than others.
- **Hot key:** one key receives a disproportionate share of requests.
- **Hot partition:** one partition receives disproportionate traffic.

Possible mitigations:

- Better partition key.
- Split hot keys using controlled salting/sharding.
- Cache heavily read values.
- Replicate hot read data.
- Separate high-volume tenants.
- Rate-limit or queue hot writes.

Salting can distribute load, but complicates reads and aggregation because the application may need to query multiple salted keys and combine results.

## 6.6 Secondary indexes in partitioned databases

A secondary index can be organized in two broad ways.

### Local (document-partitioned) index

Each partition maintains an index over its own records.

A query by a non-partition key may need to contact every partition:

```text
Query
  +--> Partition 1 local index
  +--> Partition 2 local index
  +--> Partition 3 local index
  |
  v
Merge results
```

This is scatter/gather. It is simple to maintain locally but can be expensive for reads.

### Global (term-partitioned) index

The index itself is partitioned by indexed term/value.

A query can route to the partition responsible for the term, but writes may need to update a different partition from where the record lives.

This can make index maintenance distributed and potentially asynchronous.

Trade-off:

- Local index: write locality, potentially scatter/gather reads.
- Global index: targeted reads, more complicated distributed index writes/maintenance.

## 6.7 Rebalancing

Rebalancing moves partitions when:

- A node is added.
- A node is removed.
- Storage or traffic becomes uneven.
- A partition grows too large.

A good strategy aims to minimize data movement and avoid overloading the cluster during migration.

## 6.8 Rebalancing strategies

### Hash mod N

```text
partition = hash(key) mod N
```

Simple, but adding/removing a node changes many mappings because N changes.

### Fixed number of partitions

Create more logical partitions than physical nodes, then assign partitions to nodes. Adding a node means moving some partitions rather than remapping every key.

### Dynamic partitioning

Split partitions when they grow too large and merge when they become too small. Common in range-partitioned systems.

### Partitioning proportional to nodes

Some systems maintain a fixed number of partitions per node and redistribute when cluster membership changes.

Each strategy trades simplicity, movement, and balance.

## 6.9 Consistent hashing

Consistent hashing maps both keys and nodes into a hash space (often represented as a ring). A key is assigned to the next node clockwise, according to the scheme.

When a node is added or removed, only a subset of keys need to move in the idealized model, rather than almost all keys as with naive hash mod N.

Virtual nodes (vnodes) give each physical node multiple positions on the ring, improving distribution and making rebalancing more flexible.

Consistent hashing reduces movement; it does not automatically solve hot keys, data skew, replica placement, or cross-partition queries.

## 6.10 Request routing

A request must find the partition that owns the key.

Common approaches:

- Client knows the partitioning scheme.
- A routing/proxy layer knows the mapping.
- A coordinator/service discovers the owner.

The mapping must remain correct during rebalancing. Stale routing information needs redirects, retries, or metadata refresh.

## 6.11 Parallel query execution

Partitioning can allow scans and aggregations to run in parallel:

```text
Query
  |
  +--> Partition 1 -> partial result
  +--> Partition 2 -> partial result
  +--> Partition 3 -> partial result
                    |
                    v
                combine
                    |
                    v
                 result
```

The benefit depends on data distribution, query shape, network cost, and whether one partition dominates the work.

**Mental model:** partitioning spreads data and work; the hard parts are choosing the key, avoiding skew, routing requests, rebalancing safely, and managing operations that span partitions.

---

# 7. Transactions

Transactions group multiple reads and writes into one logical unit. They help applications handle partial failures and concurrent access without implementing every recovery and coordination mechanism themselves.

The central question:

> How do we make concurrent operations on shared data behave correctly, even when applications, databases, or machines fail?

## 7.1 Why transactions?

Consider a transfer of 100 from account A to account B:

```text
A = A - 100
B = B + 100
```

If the process crashes after debiting A but before crediting B, money disappears. A transaction makes both database updates atomic.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 'A';

UPDATE accounts
SET balance = balance + 100
WHERE id = 'B';

COMMIT;
```

Either both changes commit or neither does.

Transactions also address:

- Application crashes.
- Database crashes.
- Network failures during operations.
- Concurrent modifications.
- Mid-operation constraint or validation failures.

A local database transaction does not automatically include an external payment gateway, email service, or another database. Those require distributed workflows such as outbox/saga patterns and idempotency.

## 7.2 ACID

| Property | Meaning |
|---|---|
| Atomicity | All operations in the transaction happen, or none do |
| Consistency | A transaction preserves application-defined invariants |
| Isolation | Concurrent transactions do not interfere beyond the chosen isolation guarantees |
| Durability | Committed changes survive failures covered by the database's durability configuration |

### Atomicity

Atomicity is about partial failure. If one operation fails, the transaction should not leave earlier operations permanently applied.

Common mechanisms include WAL, undo information, redo information, and recovery procedures.

### Consistency

Consistency does not mean the database automatically understands all business rules.

If the invariant is `balance >= 0`, a database constraint can enforce it. More complex invariants may need application logic, locking, serializable isolation, or a data-model change.

Transactions help preserve invariants; developers must define them.

### Isolation

Isolation concerns concurrent transactions: what one transaction can observe while another transaction is executing.

### Durability

A commit should survive the failures covered by the database's guarantees. Actual durability depends on settings such as log flushing and replication acknowledgement. A system that acknowledges before data is safely persisted/replicated may provide weaker guarantees than expected.

## 7.3 Single-object vs multi-object transactions

A single-object operation modifies one row/document/key. Databases can often provide atomic operations for it.

Example:

```sql
UPDATE counters
SET value = value + 1
WHERE id = 'page_views';
```

The increment is performed atomically by the database.

Multi-object transactions modify several rows, tables, or documents together:

```text
Update account A
Update account B
Insert transfer history
Update transfer status
Commit
```

Atomicity across several objects is harder. Some NoSQL systems provide atomicity only within one document/key or a limited scope. Do not infer multi-object transaction support from single-object atomicity.

## 7.4 Concurrency anomalies

When transactions overlap, weak concurrency control can produce anomalies. Learn each by recognizing the schedule.

### Dirty read

Transaction B reads a value written by A before A commits.

```text
A: write balance = 500 (uncommitted)
B: read balance = 500
A: ROLLBACK
```

B observed a value that never became committed database state. B might make a decision based on a value that disappears.

### Dirty write

One transaction overwrites another transaction's uncommitted write.

```text
Initial X = 100
A: write X = 200 (uncommitted)
B: write X = 300
A: rollback
```

Dirty writes complicate rollback and recovery. Databases generally prevent them using write locks or equivalent mechanisms.

| Anomaly | Meaning |
|---|---|
| Dirty read | Read another transaction's uncommitted data |
| Dirty write | Overwrite another transaction's uncommitted data |

### Read skew / non-repeatable read

A transaction observes different committed versions during its execution.

Initial state:

```text
Account A = 500
Account B = 500
Total = 1000
```

Transaction A transfers 100:

```text
A = 400
B = 600
COMMIT
```

Transaction B reads A before the commit and B after it:

```text
B reads A = 500
A commits transfer
B reads B = 600
B observes total = 1100
```

The report combines values from different database states.

A **non-repeatable read** is the simpler case: a transaction reads the same row twice and gets different values because another transaction committed an update between the reads.

Read skew often involves multiple related records; non-repeatable read describes a repeated row read changing.

### Lost update

Two transactions read the same value, calculate independently, and overwrite each other's result.

```text
Initial counter = 10

A reads 10; calculates 11
B reads 10; calculates 11
A writes 11
B writes 11

Expected = 12
Actual   = 11
```

Common prevention techniques:

1. Atomic database operation, e.g. `SET value = value + 1`.
2. Explicit row lock before read-modify-write.
3. Optimistic compare-and-set using a version column.
4. Database conflict detection/abort.

Example optimistic update:

```sql
UPDATE accounts
SET balance = 900, version = 5
WHERE id = 'A' AND version = 4;
```

If zero rows are updated, the version changed and the application must handle the conflict.

Lost update is not the same as dirty write: both transactions can read committed data, yet one overwrites the other's intended result.

### Write skew

Two transactions read the same set of data, make decisions based on that shared snapshot, and write different rows. Since they do not write the same row, ordinary write-write conflict detection may not detect the logical conflict.

Example: at least one doctor must remain on call.

Initial:

```text
Doctor A: on_call = true
Doctor B: on_call = true
```

Concurrent execution:

```text
Transaction A reads A=true, B=true
Transaction B reads A=true, B=true

A decides B remains on call -> sets A=false
B decides A remains on call -> sets B=false

Both write different rows and commit
```

Final state has nobody on call. The invariant is violated.

| Lost update | Write skew |
|---|---|
| Same object is overwritten | Different objects are modified |
| One update disappears | Both updates may survive |
| Atomic update/version check often helps | Protect the broader invariant |
| Counter increment | Minimum staffing rule |

Prevention:

- Serializable isolation.
- Lock all rows involved in the invariant.
- Introduce a coordination row both transactions must update.
- Use a database constraint when the invariant can be expressed declaratively.

### Phantom read

A repeated predicate query returns a different set of rows because another transaction inserts/deletes rows matching the predicate.

```sql
SELECT * FROM bookings WHERE room_id = 10;
```

First execution returns five rows. Another transaction inserts a booking for room 10 and commits. The repeated query now returns six rows.

- Non-repeatable read: an existing row changes.
- Phantom read: the set of rows matching a condition changes.

This matters for rules over a collection, such as “no overlapping booking exists” or “at most N active reservations.”

## 7.5 Isolation levels

Isolation is not simply on/off. Levels prevent different subsets of anomalies, and database implementations differ.

### Read Uncommitted

Weakest standard level. Dirty reads may be possible. Other guarantees depend on implementation.

### Read Committed

Guarantees that reads do not expose another transaction's uncommitted data and that conflicting writes are controlled.

In PostgreSQL, Read Committed uses a new snapshot for each statement:

```text
Transaction A: SELECT -> value 100
Transaction B: UPDATE -> value 50; COMMIT
Transaction A: SELECT -> value 50
```

Repeated reads can see newly committed values. Therefore Read Committed does not prevent read skew/non-repeatable reads.

### Snapshot Isolation

A transaction reads from a consistent snapshot, usually established at the start of the transaction.

If another transaction commits after the snapshot is established, the existing transaction continues seeing the older committed versions.

This prevents read skew for snapshot reads.

Snapshot isolation commonly detects conflicting concurrent writes to the same row (often described as first-committer-wins), but it does not prevent every anomaly. In particular, write skew can still occur because transactions may update different rows.

### Repeatable Read terminology

SQL isolation names and actual implementation guarantees do not map identically across all databases.

For example, PostgreSQL Repeatable Read provides snapshot isolation. MySQL InnoDB Repeatable Read also uses MVCC, with additional details around consistent reads, locking reads, and range locking.

Never assume that the same isolation-level name means identical behavior in every database.

## 7.6 MVCC — Multiversion Concurrency Control

MVCC is an implementation technique: maintain multiple versions of a record so transactions can read the version visible to their snapshot.

Conceptually:

```text
Row X:
  Version 1 -> value 1000
  Version 2 -> value 900
```

An older snapshot may see version 1; a newer snapshot after commit may see version 2.

Benefits:

- Readers often do not block writers.
- Writers often do not block snapshot readers.
- Consistent snapshots are possible.
- Read-heavy workloads can benefit.

Costs:

- Old versions consume storage.
- Obsolete versions need cleanup.
- Long-running transactions can prevent cleanup of versions they may still need.
- Version visibility and vacuum/garbage-collection work add overhead.

PostgreSQL uses MVCC and tuple visibility information. Old tuple versions are eventually reclaimed by vacuum when no active transaction needs them.

**Important:** MVCC is not an isolation level. It is a technique used to implement isolation behavior.

## 7.7 Serializability

Serializable isolation is the strongest common isolation guarantee discussed here.

A concurrent execution is serializable if its result is equivalent to some serial execution in which transactions run one after another in a valid order.

The database does not have to literally execute everything one at a time. It must ensure the outcome is equivalent to a serial ordering.

Three approaches:

1. Actual serial execution.
2. Two-phase locking (2PL).
3. Serializable Snapshot Isolation (SSI).

## 7.8 Actual serial execution

The database runs one transaction at a time within an execution domain.

```text
A -> B -> C -> D
```

This avoids overlapping transactions in that domain and therefore avoids many concurrency anomalies.

It can be practical when:

- Transactions are short.
- Data fits in memory.
- One thread can process the workload quickly enough.
- Contention is manageable.

Limitations:

- A single execution thread can bottleneck.
- Long-running transactions block others.
- Disk I/O or network waits waste the serial execution slot.
- CPU-heavy work delays the queue.

### Stored procedures and round trips

A client-side transaction may repeatedly alternate between database and application:

```text
Application -> SQL -> DB
Application <- result <- DB
Application computes
Application -> next SQL -> DB
...
```

Network round trips make transactions longer.

A stored procedure moves transaction logic into the database, reducing communication overhead:

```text
Application -> procedure call
                    |
                    v
             DB executes logic
                    |
                    v
                  commit
```

Trade-offs: database-specific code, more complex testing/debugging, and business logic split between application and database.

### Partitioning serial execution

Independent partitions can execute transactions concurrently:

```text
Partition 1 -> Thread 1 (serial within partition)
Partition 2 -> Thread 2 (serial within partition)
Partition 3 -> Thread 3 (serial within partition)
```

Transactions confined to one partition can be processed without coordinating with others. A transaction that touches multiple partitions needs coordination and is more expensive.

## 7.9 Two-phase locking (2PL)

2PL is a concurrency-control protocol. It is not two-phase commit.

Two phases:

1. **Growing phase:** acquire locks; do not release locks yet.
2. **Shrinking phase:** release locks; do not acquire new locks after releasing the first lock.

### Shared and exclusive locks

- **Shared (S) lock:** used for reading; multiple transactions can hold shared locks simultaneously.
- **Exclusive (X) lock:** used for writing; conflicts with shared and exclusive locks.

| Existing lock | New S lock | New X lock |
|---|---|---|
| S | Allowed | Blocked |
| X | Blocked | Blocked |

Example:

```text
A obtains X-lock on account A
A updates account A
B requests X-lock on account A -> waits
A commits and releases lock
B acquires lock and continues
```

2PL can provide serializability when the required data/predicate conflicts are properly locked.

### Costs of 2PL

- Blocking and lock contention.
- Deadlocks.
- Lock-management overhead.
- Long transactions hold locks and reduce concurrency.

### Deadlocks

```text
Transaction A holds X, waits for Y
Transaction B holds Y, waits for X
```

Neither can proceed. The database detects the cycle and aborts one transaction, which releases its locks. Applications must handle deadlock victims safely.

### Predicate locks

A row lock protects an existing row. But a query such as:

```sql
SELECT * FROM bookings WHERE room_id = 10;
```

also depends on the condition `room_id = 10`. Another transaction could insert a new matching row.

A predicate lock conceptually protects all rows matching a condition, including rows that do not yet exist. It prevents a concurrent insert from changing the query's result.

### Index-range / next-key locks

An implementation can protect an index range rather than maintaining a general predicate lock.

For example, a query on `age BETWEEN 20 AND 30` can lock the relevant index range so inserts into that range are blocked.

MySQL InnoDB uses next-key locking for certain locking reads/range operations.

**Recall:** row lock = existing record; predicate/range lock = logical set of records matching a condition.

## 7.10 Serializable Snapshot Isolation (SSI)

SSI aims to combine snapshot-based reads with serializability.

Instead of blocking every conflicting operation as 2PL does, SSI allows snapshot execution and tracks dependencies. If a dangerous dependency structure could produce a non-serializable execution, the database aborts a transaction.

### Read-write dependencies / anti-dependencies

A read-write dependency occurs when transaction A reads a version that transaction B later replaces. A's read is logically before B's write in a serialization order.

These dependencies can form cycles. SSI tracks relevant dependencies and looks for dangerous structures that can lead to a serialization cycle.

It does not abort every transaction that has any dependency; it detects patterns that threaten serializability.

Conceptual flow:

```text
Transactions read snapshots
          |
          v
Transactions execute concurrently
          |
          v
Database tracks read/write dependencies
          |
          v
Dangerous structure detected?
          |
       yes -> abort one transaction
       no  -> allow commit
```

Benefits:

- Snapshot readers generally do not block writers.
- Writers generally do not block ordinary snapshot reads.
- Concurrent execution is possible.
- Serializable outcomes are preserved through conflict detection and aborts.

Costs:

- Dependency-tracking overhead.
- Transactions may be aborted and need retry.
- High contention can increase abort rates.
- Long-running transactions complicate dependency tracking.

PostgreSQL supports Serializable Snapshot Isolation with:

```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

The application must handle serialization failures and retry the entire transaction from fresh reads.

## 7.11 Compare serializability approaches

| Property | Serial execution | 2PL | SSI |
|---|---|---|---|
| Main idea | One transaction at a time per execution domain | Concurrent work controlled by locks | Concurrent snapshots with dependency tracking |
| Conflict response | Avoid overlap | Block conflicting operations | Abort dangerous transaction |
| Reader/writer blocking | No overlap in same serial domain | Possible | Ordinary snapshot reads generally avoid it |
| Deadlocks | Not typical within one serial queue | Possible | Different failure model |
| Retry reasons | Application/transaction failures | Deadlock victim, etc. | Serialization failure |
| Parallelism | Across independent partitions | Across nonconflicting work | Across snapshot transactions |

## 7.12 Practical engineering implications

- Keep transactions short.
- Prefer atomic SQL updates over application-side read-modify-write.
- Use optimistic version checks where appropriate.
- Lock all records required to protect a business invariant.
- Understand the database's actual isolation implementation.
- Retry deadlock/serialization failures by restarting the complete transaction.
- Make retryable operations idempotent.
- Do not perform irreversible external side effects inside a transaction that may be retried.
- Use outbox/saga/idempotency patterns when a workflow crosses database and external-service boundaries.

---


---

# 8. The Trouble with Distributed Systems

A distributed system is a collection of independent processes communicating by messages. There is no single machine that automatically knows the full state of the system, and there is no perfectly shared clock. Each process sees only the messages that have reached it so far.

The challenge is not merely that machines can crash. A machine can be alive but unreachable, a request can have completed while its response is lost, and a process can pause and later resume with an outdated view of ownership.

> Design correctness around incomplete and delayed information. A timeout, timestamp, or lock does not prove more than its actual contract.

## 8.1 Faults and partial failures

In a local program, a function call normally returns or the process fails visibly. With a remote call, the caller may not know what happened.

~~~text
Client                         Account service
  |                                   |
  |----------- debit 100 ------------>|
  |                                   | validates request
  |                                   | updates database
  |                                   | commits transaction
  |<---------- response --------------X response is lost
  |
  | timeout
~~~

From the client's perspective, several explanations are possible:

1. The request never reached the server.
2. The request arrived, but the server failed before executing it.
3. The server committed the operation, but the response was lost.
4. The server is still processing and may respond later.

This is a **partial failure**: one part of the system cannot communicate with another, while both parts may continue running. The client cannot directly observe whether the remote process crashed, is overloaded, is paused, or is merely slow.

### Why a remote call is not a local method call

| Local method call | Remote procedure call |
|---|---|
| Usually shares one process and memory space | Crosses a network and process boundary |
| Failure is often visible as an exception or process crash | Caller may only observe silence or timeout |
| Execution time is easier to bound | Network and queueing delay vary |
| A returned result has a direct call relationship | Operation may succeed even if response is lost |
| Retrying a pure function is usually harmless | Retrying a side effect can repeat it |

A payment API should therefore be able to answer “What is the status of operation X?” rather than forcing the caller to guess whether the previous attempt succeeded.

### Retry safety and idempotency

An operation is **idempotent** when applying it multiple times has the same final effect as applying it once.

~~~text
Set account status to CLOSED
  first request  -> status becomes CLOSED
  retry          -> status remains CLOSED

Increment balance by 100
  first request  -> balance increases by 100
  retry          -> balance increases by another 100
~~~

The first operation is naturally idempotent; the second is not.

A common API design uses an **idempotency key**:

1. The client generates a stable identifier for one logical operation.
2. The server stores the identifier and the operation result.
3. A repeated request with the same key returns the recorded result rather than applying the side effect again.
4. The record is retained for at least the period in which clients may retry.

The key must be associated with the operation's meaning and input. Idempotency does not mean the handler runs only once; it means duplicate attempts are collapsed into one logical effect.

## 8.2 Unreliable networks

A network is not a reliable pipe with a fixed delivery time. Messages can be delayed, lost, or become unreachable because a route or machine fails. A response can be delayed even when the request was delivered successfully.

Possible causes include:
- A process is not scheduled promptly.
- A machine is overloaded and packets wait in queues.
- A network interface, switch, router, or link fails.
- A route changes or packets are dropped.
- A remote service is overloaded.
- A connection closes while a request is being processed.

TCP provides an ordered byte stream while a connection works. It does not provide a business-level guarantee that a request was executed exactly once or that its response will arrive before a deadline.

For example, the server may commit a database transaction and then lose its TCP connection before sending the response. A broken connection does not imply rollback.

### Network delay vs network failure

~~~text
Case A: server crashed
Client ---- request ----X
Client waits
Client timeout

Case B: server is slow
Client ---- request ------> Server
Client waits                 Server is processing
Client timeout
                             Server may respond later
~~~

If a failure detector treats every timeout as proof of a crash, it will sometimes be wrong. If it waits forever, it cannot recover from real failures.

Use bounded waiting for the caller, expose uncertainty in operation status, and make recovery safe when the remote operation may already have happened.

## 8.3 Timeouts and failure detectors

A timeout defines how long a caller is willing to wait. It is a policy choice based on latency distributions, the operation's deadline, and the cost of waiting—not proof of remote failure.

A timeout that is too short creates false suspicions when:
- A healthy service is paused by garbage collection.
- A request waits in a queue during a traffic spike.
- A packet is delayed by congestion.
- A downstream dependency is slow.

A timeout that is too long delays recovery and leaves threads, connections, and resources occupied.

### End-to-end deadlines

Suppose an incoming request has a 2-second deadline and calls three services. Giving each service a fresh 2-second timeout can make the total request last much longer than 2 seconds.

~~~text
Total deadline: 2.0 seconds

Gateway          Service A          Service B
   |                 |                  |
   |-- 0.8 s left -->|                  |
   |                 |-- 0.5 s left --->|
~~~

Propagate the remaining deadline rather than restarting the original timeout at every hop. Reserve time for returning an error or cleaning up.

### Retries, backoff, and retry storms

Immediate retries can amplify an outage. If a dependency is already overloaded, every caller retrying at once adds more load.

A safer retry policy normally includes:
- A bounded number of attempts.
- Exponential backoff.
- Random jitter so clients do not retry simultaneously.
- A total deadline.
- Classification of retryable errors.
- Idempotency or deduplication for side effects.

Do not retry validation or authorization failures indiscriminately. A write after an ambiguous timeout requires an idempotency mechanism or a status lookup.

### Failure detectors

A failure detector uses missed heartbeats, response delays, or connection failures to suspect a process.

It balances:
- **Speed:** detect a failed node quickly.
- **Accuracy:** avoid suspecting a healthy but slow node.

In a fully asynchronous model, message delay and process pauses have no known upper bound. No timeout can perfectly distinguish a slow process from a crashed one. Adaptive detectors still provide suspicion, not proof.

The system must be safe even when a suspicion is wrong. Leader election, epochs, leases, and fencing help make ownership changes safe.

## 8.4 Synchronous and asynchronous system models

A distributed algorithm is designed under assumptions about process execution and message delivery.

| Model | Assumption | Consequence |
|---|---|---|
| Synchronous | Known upper bounds on execution and message delay | Timeouts can be based on those bounds |
| Partially synchronous | Bounds eventually hold, or exist but are not always known | Algorithms can progress after the system stabilizes |
| Asynchronous | No known upper bound on process speed or message delay | A slow process and failed process may be indistinguishable |

These are theoretical models, not labels for synchronous or asynchronous application APIs.

### Crash models

| Failure model | Meaning |
|---|---|
| Crash-stop | A process may stop permanently |
| Crash-recovery | A process may stop and later restart, possibly recovering persisted state |
| Byzantine | A process may behave arbitrarily, including sending inconsistent or malicious messages |

An algorithm designed for crash-stop failures should not be assumed to tolerate Byzantine behavior.

## 8.5 Unreliable clocks

Each machine has a clock, but machines do not share a perfectly synchronized physical clock.

- **Wall-clock / time-of-day clock:** gives calendar time, such as 10:30 UTC.
- **Monotonic clock:** measures elapsed time and should not move backward during normal operation on that machine.

A wall clock can be corrected by synchronization software or administrative changes. A monotonic clock is appropriate for durations, but its values are not generally comparable across machines.

### Clock drift and clock skew

- **Clock drift:** a clock runs at a slightly different rate from an ideal reference.
- **Clock skew:** two clocks show different times at the same real instant.

Even small rate errors accumulate. Synchronization reduces clock differences but does not make all clocks identical. Network delay limits how accurately one machine can estimate another machine's clock.

| Requirement | Prefer |
|---|---|
| Measure request duration | Monotonic clock |
| Enforce a local timeout | Monotonic clock |
| Display a timestamp to a user | Wall-clock time |
| Compare timestamps across machines | Treat as uncertain; do not assume exact order |
| Resolve concurrent updates | Explicit version or causal metadata where possible |

A wall-clock timestamp is useful metadata, not proof that one distributed event happened before another.

## 8.6 Clock synchronization and its limits

Time synchronization protocols estimate the difference between a local clock and a reference clock. Accuracy is constrained by:
- Network round-trip delay.
- Asymmetric routes.
- Queueing and scheduling.
- Clock drift between synchronization updates.
- Virtualization and hardware clock behavior.

A machine may know that its clock is within an uncertainty interval, rather than knowing the exact true time. A design requiring strict ordering must account for that uncertainty.

### Why last-write-wins is risky

A common conflict-resolution rule chooses the value with the largest timestamp.

~~~text
Replica A writes: balance = 100, timestamp 10:00:05
Replica B writes: balance = 80,  timestamp 10:00:04
~~~

If B's clock is ahead, the system may select the logically older update. Clock-based ordering can silently discard a concurrent update.

Last-write-wins can be acceptable when approximate wall-clock recency is deliberately the business rule. It is dangerous when concurrent updates must be preserved. Version vectors or application-level merge logic preserve more information about concurrency.

### Relying on synchronized clocks

Risky assumptions include:
- A smaller timestamp means an event happened first.
- A lease has expired, therefore its old holder cannot still be running.
- A write with a later timestamp includes every earlier write.
- A timestamp provides a globally consistent transaction order.

A system such as Spanner uses tightly engineered clock synchronization together with explicit uncertainty handling and commit-wait. Synchronization does not eliminate the need for a correctness protocol.

## 8.7 Process pauses, leases, and fencing

A process can stop making progress temporarily without crashing:
- Stop-the-world garbage collection.
- VM or container suspension.
- CPU starvation.
- Operating-system scheduling delays.
- Swapping or long I/O stalls.
- Debugger or runtime pause.

Consider a client that obtains a 10-second lease:

~~~text
Time 0s: Client A receives lease
Time 4s: Client A pauses
Time 10s: Lease expires
Time 11s: Client B obtains new lease
Time 12s: Client B writes successfully
Time 20s: Client A resumes and still believes it owns the resource
~~~

The old process may not know that time passed while it was paused. Merely checking the lease before the pause is insufficient.

A **lease** is a time-bounded grant of ownership. It helps ensure that a crashed or disconnected client does not own a resource forever, but it depends on timing assumptions.

### Fencing tokens

A fencing token is a monotonically increasing generation number associated with each ownership grant.

~~~text
Lock service:
  Client A -> token 41
  Client B -> token 42

Protected storage:
  accepts token 42
  later receives token 41
  rejects token 41 as stale
~~~

The storage service records the highest token it has accepted and rejects operations with smaller tokens. The check must happen at the protected resource. Issuing increasing tokens without validating them where writes are accepted does not protect the data.

Fencing is useful for distributed locks, leader epochs, shared storage, and workers writing to a common destination.

## 8.8 Knowledge, truth, and majority decisions

A node knows only the messages and persisted state it has observed. If a leader stops responding, a follower may suspect it failed, but the old leader may simply be isolated by a network partition and still communicating with some clients.

A cluster needs a protocol for decisions despite incomplete knowledge.

### Majority and quorums

In a cluster of 2f + 1 voting nodes, a majority has f + 1 nodes. Any two majorities overlap in at least one node.

That overlap is useful because two conflicting majorities cannot be completely independent. Consensus algorithms build on this property together with durable votes and log-history rules.

A majority does not mean every node is healthy or that every replica has the latest value. The protocol must ensure that a new leader respects decisions already made by a quorum.

### Why two leaders are dangerous

If two leaders both accept writes, each can create a locally valid history that the other does not know about. The system must prevent both histories from being treated as authoritative. Leader epochs, terms, consensus, and fencing distinguish current ownership from stale ownership.

## 8.9 Byzantine faults

Crash fault tolerance assumes that a process may stop or restart but does not deliberately fabricate messages. Byzantine fault tolerance considers arbitrary behavior: a node may lie, send different values to different peers, or be compromised.

This is relevant when participants may be malicious or are not under one administrative trust domain. Byzantine protocols require stronger assumptions and more communication than crash-tolerant protocols.

Do not use “Byzantine” as a synonym for a timeout, ordinary crash, or network partition.

## 8.10 System models, safety, and liveness

A **system model** states which failures and timing behaviors an algorithm must tolerate.

- **Safety:** nothing bad happens. For example, two different values are never committed for the same consensus decision.
- **Liveness:** something good eventually happens. For example, a request eventually completes when enough healthy nodes can communicate.

A protocol can preserve safety by refusing to make progress when uncertain. A protocol that always returns a result may sacrifice safety during a partition. Correctness requires stating both properties and the conditions under which liveness is expected.

### Mental model — Chapter 8

A timeout tells you that you do not know the remote outcome. A clock gives an estimate, not a perfect global order. A lease gives time-bounded ownership, but a process may resume after it expires. Use idempotency for retry safety, explicit failure assumptions for algorithms, and fencing at the protected resource to reject stale owners.

---

# 9. Consistency and Consensus

Chapter 8 explains why distributed processes have incomplete knowledge. This chapter asks how systems can still provide useful guarantees about the order in which operations take effect.

Keep the levels separate:
- Linearizability describes the real-time behavior of operations on an object.
- Serializability describes whether a transaction history is equivalent to a serial execution.
- Causality describes which events depend on other events.
- Total order broadcast gives replicas a common message order.
- Consensus is a mechanism for agreeing on decisions despite failures.

## 9.1 Consistency guarantees

A consistency model specifies what a client is allowed to observe when multiple clients read and write shared data. It is a contract between storage system and clients, not a description of the implementation.

For a single key, imagine a register:

~~~text
write(x, 10)
read(x) -> ?
~~~

A strong guarantee restricts which answers are legal. A weaker guarantee may permit an older value but still promise session ordering or eventual convergence.

The useful question is not “Is this database consistent?” but “Which observations can this client make under concurrency and failure?”

## 9.2 Linearizability

Linearizability is a guarantee for concurrent operations on shared objects. Each operation must appear to take effect atomically at one point between invocation and response. That conceptual instant is the **linearization point**.

It also respects real-time order:
- If operation A completes before operation B starts, A must appear before B.
- If A and B overlap, either order may be valid, provided the observed history is consistent with one legal order.

~~~text
Time flows downward

Client 1: invoke write(x=1) ------ linearize ------ return
Client 2:                    invoke read(x) -----> return 1
                                     |
                           read overlaps write
~~~

Because the operations overlap, the read may be ordered before or after the write, depending on the implementation and result.

Now consider:

~~~text
Client 1: invoke write(x=1) -- return
Client 2:                        invoke read(x) -> 0 -- return
                                    ^
                       read starts after write completed
~~~

This history is not linearizable if the register previously held 0. The read cannot be placed before the write because the write completed before the read began.

Linearizability is an observable behavior guarantee, not a requirement that every disk contain identical bytes at every instant.

## 9.3 Why linearizability is useful

### Uniqueness checks

Suppose two clients attempt to claim the same username:

~~~text
Client A: check username -> available
Client B: check username -> available
Client A: create username
Client B: create username
~~~

A linearizable read alone does not make the check-then-create pair atomic. The application still needs an atomic conditional insert or transaction/constraint. A linearizable compare-and-set or suitable unique constraint can provide one authoritative winner.

### Leader election and locks

If a coordination service exposes a linearizable create-if-absent operation, contenders can compete for one lock record. But the lock alone does not prevent an old process from acting after its lease expires; fencing is still needed at the protected resource.

### Cross-channel observation

If a user writes from a mobile device and then reads from a web client, linearizability prevents the web client from seeing a state that predates the completed write, assuming both operations use the same linearizable object.

The guarantee simplifies reasoning across clients but does not replace multi-object transactions or application invariants.

## 9.4 Implementing linearizable systems

### Single-leader replication

A single leader can serialize writes by assigning them an order. However, asynchronous replication alone is insufficient:

1. The leader acknowledges a write.
2. The write has not reached followers.
3. The leader fails.
4. A stale follower becomes leader.
5. A read returns the older value.

To preserve linearizability, leader changes must ensure acknowledged writes are not forgotten, and reads must be served by a leader known to be current. This requires stronger coordination than merely forwarding writes to one leader.

### Multi-leader replication

Multiple leaders accept writes independently. Concurrent updates can be accepted in different places and later conflict. Without a coordinating order or conflict policy, the system does not provide one real-time order for all operations.

### Leaderless replication

Clients write to and read from multiple replicas. Quorums can ensure overlap between read and write sets under particular assumptions, but overlap alone does not guarantee a single linearizable value. Concurrent versions, stale replicas, sloppy quorums, and repair behavior matter.

### Consensus-based replication

A consensus protocol can establish an agreed sequence of decisions. Replicas apply the same commands in the same order, allowing them to maintain one logical history, provided protocol safety rules are followed.

This is the foundation for replicated state machines and strongly consistent coordination services.

## 9.5 The cost of linearizability and CAP

Linearizability can require coordination between machines. If the network separates the nodes that need to coordinate, the system may have to reject or delay requests rather than return a result that could violate real-time order.

CAP is specifically about behavior during a network partition:
- **Consistency:** linearizability in the CAP formulation.
- **Availability:** every request to a non-failing node eventually receives a response.
- **Partition tolerance:** the system continues operating despite a communication partition.

During a partition, a system cannot provide both linearizability and availability for every request. It can preserve linearizability by refusing requests that cannot be safely ordered, or return responses with weaker consistency.

CAP is not a permanent choice between two letters. When there is no partition, a system may provide both consistency and availability. During a partition, the design must define which operations can proceed.

| Operation | Possible policy during a partition |
|---|---|
| Display cached product description | Serve stale data |
| Read account balance before a transfer | Reject or wait if strong consistency is required |
| Reserve the last available seat | Require an authoritative conditional write |
| Record a local draft | Accept locally and synchronize later |
| Elect one active scheduler | Require a safe coordination protocol |

Different data and operations can have different consistency requirements.

## 9.6 Ordering guarantees

Ordering is central to distributed systems, but there are different kinds:
- **Real-time order:** operation A completed before operation B began.
- **Causal order:** B depends on A, directly or indirectly.
- **Total order:** every pair of events is placed in one common sequence.
- **Per-partition order:** events routed to one log partition are observed in that partition's sequence.

A total order also orders concurrent events, but an arbitrary total order does not imply causality.

## 9.7 Causality and happens-before

Event A happens before B when:
1. A and B occur in the same process and A precedes B in program order.
2. A sends a message that B receives.
3. The relation follows transitively.

If neither A happens before B nor B happens before A, the events are concurrent.

~~~text
Process A                 Process B
    |                         |
    | write profile           |
    |------ update message --->|
    |                         | read profile
    |                         | send notification
~~~

The notification depends on the profile update because the message carries that causal chain. Two users independently editing different documents may produce concurrent events with no causal order between them.

Causality helps detect conflicts and prevents a client from observing an effect without its cause.

## 9.8 Sequence numbers and their limitations

A single process can assign increasing sequence numbers:

~~~text
A -> 1
B -> 2
C -> 3
~~~

In a distributed system, independently generated counters can collide or produce an order that does not reflect causal dependencies.

A timestamp-based identifier can sort events approximately by creation time, but clock skew can reverse the actual order. A random UUID provides uniqueness but not ordering.

Distinguish:
- Unique identifiers.
- Approximate time ordering.
- Causal ordering.
- A globally agreed total order.

They are different requirements and need different mechanisms.

## 9.9 Lamport timestamps

A Lamport timestamp is a logical clock that respects happens-before.

Each process maintains a counter:
1. Increment it before each local event.
2. Attach the current value to an outgoing message.
3. On receiving a message with timestamp T, update the local counter to max(local, T) + 1.

This guarantees:

~~~text
A happens-before B  =>  timestamp(A) < timestamp(B)
~~~

The reverse does not hold. If timestamp(A) is smaller than timestamp(B), that does not prove A caused B. Concurrent events can receive different timestamps.

A deterministic tie-breaker such as (timestamp, process_id) can impose a total order, but it still does not reveal causal dependency.

## 9.10 Total order broadcast and replicated state machines

Total order broadcast is a communication abstraction with two important properties:

- **Reliable delivery:** messages that are delivered follow the protocol's reliability rules.
- **Total ordering:** all correct nodes deliver messages in the same order.

~~~text
Messages proposed:  M1, M2, M3

Replica A delivers: M1 -> M3 -> M2
Replica B delivers: M1 -> M3 -> M2
Replica C delivers: M1 -> M3 -> M2
~~~

The protocol chooses an order, and every replica agrees on it.

If replicas start in the same state and apply the same deterministic commands in the same total order, they can maintain equivalent state. This is the idea behind a **replicated state machine**.

Operations depending on local randomness, wall-clock time, or unreplicated external state must be controlled. Otherwise replicas can apply the same command and still produce different results.

### Total order broadcast and consensus

They are closely related:
- A sequence of consensus decisions can determine the next message in the total order.
- A total order broadcast protocol can be used to solve repeated agreement decisions.

The common requirement is agreement on one history, not merely agreement that some machine is reachable.

## 9.11 Distributed transactions and atomic commit

A transaction that touches several independent database participants needs a way to decide whether all participants commit or all abort.

**Atomic commit** makes one decision for a distributed transaction even though participants are separate processes with separate durable state. A classic protocol is two-phase commit (2PC).

## 9.12 Two-phase commit (2PC)

2PC has a coordinator and multiple participants.

### Phase 1 — Prepare / vote

1. The coordinator sends PREPARE to every participant.
2. Each participant checks whether it can commit.
3. A participant persists enough information to commit later, then replies YES.
4. If it cannot commit, it replies NO.

A YES vote is a promise that the participant is prepared to commit if the coordinator later decides COMMIT. The participant may need to retain locks or prepared state while waiting.

### Phase 2 — Decision

- If all participants vote YES, the coordinator decides COMMIT.
- If any participant votes NO, the coordinator decides ABORT.
- The coordinator records the decision durably and sends it to participants.
- Participants commit or abort and release prepared resources.

~~~text
Coordinator                 Participant A       Participant B
     |                            |                   |
     |-------- PREPARE ---------->|                   |
     |-------- PREPARE ------------------------------>|
     |<--------- YES -------------|                   |
     |<------------------------------- YES -----------|
     |                            |                   |
     |-------- COMMIT ----------->|                   |
     |-------- COMMIT ------------------------------>|
~~~

### Why 2PC can block

Suppose participants have voted YES and recorded prepared state. The coordinator crashes before participants learn the final decision.

Participants cannot safely decide on their own:
- If they commit while the coordinator later decides ABORT, atomicity is broken.
- If they abort while the coordinator has decided COMMIT, atomicity is broken.

They may have to wait for coordinator recovery or recovery of its durable decision.

This is why 2PC is a blocking atomic commit protocol under certain failures. It is not a general consensus algorithm.

### 2PC vs 2PL

| 2PC | 2PL |
|---|---|
| Two-phase commit | Two-phase locking |
| Coordinates atomic commit across participants | Controls concurrent access to data |
| Prepare then commit/abort | Acquire locks, then release locks |
| Distributed transaction protocol | Concurrency-control protocol |

They solve different problems despite sharing the abbreviation “2P.”

## 9.13 Distributed transactions in practice

Distributed transactions can cross multiple database shards, separate database systems, a database and a broker, or several services with independent storage.

Costs include coordination round trips, prepared state, locks held while waiting, and difficult recovery. For many service workflows, a sequence of local transactions is easier to operate:

1. Commit a local state change and an outbox event atomically.
2. Publish the event asynchronously.
3. Let the next service process it with an idempotency key.
4. Record success or failure durably.
5. Use compensating actions where the business operation can be reversed.

This is a saga-style workflow, not an atomic distributed transaction. Intermediate states can be visible, and compensation is business logic rather than rollback.

## 9.14 Fault-tolerant consensus

Consensus algorithms allow nodes to agree on a decision despite some failures, under explicit assumptions.

- **Agreement:** no two correct nodes decide different values.
- **Validity:** a decided value satisfies the protocol's validity rule.
- **Termination:** correct nodes eventually decide when liveness assumptions hold.

A consensus cluster commonly uses an odd number of voting members. For N = 2f + 1, a majority is f + 1, so up to f unavailable members can be tolerated for majority-based progress if the remaining members can communicate.

### Leader, terms, and log replication

In leader-based consensus, a node is elected leader for a term/epoch. The leader proposes log entries, replicates them to followers, and commits an entry only when quorum and log-safety conditions are satisfied.

~~~text
Client command
      |
      v
Current leader (term 8)
      |
      +---- append entry ----> Follower A
      |
      +---- append entry ----> Follower B
      |
      v
Quorum confirms replication
      |
      v
Entry becomes committed
      |
      +---- apply to state machine
      +---- reply to client
~~~

A term distinguishes successive leadership periods. A stale leader must not overwrite decisions made in a newer term.

A majority alone is not the full algorithm. Protocols also constrain which candidate can become leader, which log is sufficiently up to date, when an entry is committed, and how followers recover missing entries.

### Consensus vs simple leader election

Electing a leader once does not solve ongoing agreement. A complete protocol must ensure:
- Only one valid leader's decisions are committed.
- Previously committed decisions are preserved.
- A returning old leader cannot create conflicting history.
- Membership changes are handled safely.

## 9.15 Membership and coordination services

Systems such as ZooKeeper and etcd provide coordination primitives:
- Linearizable reads and writes for small coordination records.
- Compare-and-set / conditional updates.
- Membership and health information.
- Watches for changes.
- Leader-election recipes.
- Ephemeral/session-scoped registrations.
- Monotonically increasing versions or sequence numbers.

These services are not general application databases. Their strength is coordinating small, critical pieces of state.

A watch notification signals that state changed; it is not necessarily a durable queue of every historical transition. Clients should re-read authoritative state and handle missed notifications or reconnects.

### Mental model — Chapter 9

Linearizability gives operations one real-time-compatible history. Causality orders dependent events; total order additionally orders concurrent events. Consensus establishes agreed decisions or log order. 2PC coordinates atomic commit but can block. A lock or leader election still needs fencing at the resource that accepts writes.

---

# 10. Batch Processing

Batch processing takes a bounded input dataset, performs a finite computation, and produces a result dataset. It is useful when work is too large or expensive for an interactive request and the result does not need to be updated after every event.

The chapter connects simple Unix pipelines to MapReduce and to more general dataflow engines.

## 10.1 Online services, batch systems, and stream systems

| System type | Input | Main performance concern | Typical work |
|---|---|---|---|
| Online service / OLTP | Individual requests | Response time and availability | Fetch or update one customer's account |
| Batch / offline | Bounded dataset | Throughput and job completion | Rebuild a search index from a large corpus |
| Stream processing | Unbounded event flow | Processing delay and sustained throughput | Update a fraud signal as events arrive |

A batch job knows where its input ends. It can wait for all required records, globally sort them, and then produce output.

A stream processor cannot wait for the whole input if events keep arriving indefinitely. It must decide how to emit incremental results and handle late data.

## 10.2 Batch processing with Unix tools

Unix tools illustrate the basic batch model: read records, transform them, group or sort them, and write a result.

~~~bash
cat access.log |
  awk '{print $7}' |
  sort |
  uniq -c |
  sort -nr
~~~

Conceptual stages:
1. Extract the URL field from each log line.
2. Sort records so equal URLs are adjacent.
3. Count each run of equal URLs.
4. Sort counts in descending order.

The sort stage can process data larger than memory by sorting chunks and merging them from disk. This is an external-memory algorithm.

### Sorting vs in-memory aggregation

An in-memory hash table is attractive when the number of distinct keys fits in memory:

~~~text
for each record:
    counts[key] += 1
~~~

If there are millions or billions of distinct keys, the hash table may exceed memory. External sorting spills intermediate runs to disk and merges them. It trades additional disk I/O for bounded memory.

The choice depends on distinct-key count, memory, whether output needs ordering, disk/network throughput, and whether partial aggregation can reduce data before the shuffle.

## 10.3 The Unix philosophy

### A uniform interface

Many programs read from standard input and write to standard output. A program need not know whether its input comes from a file, another process, or a network stream.

### Separation of logic and wiring

A tool should perform one well-defined transformation. The shell connects tools together. A parser need not implement sorting, aggregation, and formatting; each stage can be tested and reused independently.

### Transparency and experimentation

Text formats make intermediate output inspectable. An engineer can insert a command to view or save a stage while debugging.

A distributed dataflow engine applies similar composability to larger datasets, while adding scheduling, parallelism, and fault recovery.

## 10.4 MapReduce and distributed filesystems

MapReduce is a programming model for processing large datasets across a cluster. Input is split into chunks. Map tasks process records and emit intermediate key/value pairs. The framework groups values for each key and sends them to reducers.

~~~text
Distributed input files
        |
        v
    Input splits
        |
        v
   Map tasks (parallel)
        |
        v
Partition by key + shuffle + sort
        |
        v
  Reduce tasks (parallel)
        |
        v
   Output files
~~~

A distributed filesystem or object store provides durable input and output. The framework schedules tasks near data where possible and reruns failed tasks.

### Map function

The mapper transforms input records into intermediate key/value pairs.

~~~text
Input:  "red blue red"

Map output:
  (red, 1)
  (blue, 1)
  (red, 1)
~~~

The mapper need not know which machine will perform the reduction.

### Shuffle and sort

The framework:
1. Partitions intermediate records according to the reducer partitioner.
2. Transfers records to the machine responsible for each key.
3. Sorts/groups records by key.
4. Presents each reducer with a key and its associated values.

~~~text
Mapper A: (red,1), (blue,1)
Mapper B: (red,1), (green,1)

            shuffle
               |
               v
red   -> [1,1]
blue  -> [1]
green -> [1]
~~~

Shuffle often dominates cost because it involves network transfer, local disk writes and reads, merging sorted segments, and skewed partitions.

### Reduce function

The reducer receives one key and its grouped values, then produces output.

~~~text
(red, [1,1])   -> (red, 2)
(blue, [1])    -> (blue, 1)
(green, [1])   -> (green, 1)
~~~

Reducers should not assume every group fits in memory. Frameworks commonly expose values as an iterable so large groups can be consumed incrementally.

## 10.5 MapReduce job execution and fault tolerance

A typical job lifecycle:

1. Discover input files and create input splits.
2. Schedule map tasks across workers.
3. Read each split and write local intermediate files.
4. Partition, transfer, and sort intermediate records.
5. Run reducers over their assigned key partitions.
6. Write output files.
7. Report success only after required tasks complete.

### Task retries

Workers can crash, become unreachable, or lose local intermediate files. Since input is durable, the framework can rerun a failed task.

This works best when tasks are deterministic and intermediate outputs remain isolated until a task succeeds.

A task that directly updates an external database is harder to retry safely. The first attempt may update the database and lose its acknowledgement; a second attempt can repeat the side effect.

Safer output patterns:
- Write task output to a temporary location.
- Give each attempt a unique output path.
- Publish only the successful attempt.
- Use idempotent writes or transactional commit protocols for external sinks.

### Speculative execution and stragglers

One slow worker can delay the whole job. Some frameworks start a duplicate copy of a task that appears unusually slow and accept one successful result.

This can reduce stragglers, but only when duplicate attempts do not cause duplicate external effects.

## 10.6 Data locality and partitioning

Moving computation close to its input can reduce network traffic. If a large file is already stored on a worker's local or nearby storage, running the map task there is often cheaper than copying the file elsewhere.

Data locality is an optimization, not a correctness assumption. A task must still work when scheduled on another worker.

Input partitioning should balance both:
- Amount of data assigned to each task.
- Amount of work those records generate.

Equal byte size does not guarantee equal processing time. A partition with unusually large records or a hot key can create a straggler.

## 10.7 Reduce-side joins and grouping

A join combines records from datasets that share a key.

~~~text
Users:
  (user_id, country)

Activity:
  (user_id, page, timestamp)
~~~

To attach country to each activity record, a reduce-side join can send both datasets through the same shuffle partitioner using user_id as the key.

~~~text
Map users:
  (user_id, ("user", country))

Map activity:
  (user_id, ("activity", page, timestamp))

Shuffle by user_id
      |
      v
Reducer receives all records for one user
      |
      v
Join activity records with user record
~~~

The reducer distinguishes record types and combines records for the same user.

### Sort-merge join

If both inputs are sorted by join key, the engine scans them in key order and merges matching ranges.

~~~text
Users:    1, 2, 4, 7
Activity: 1, 1, 2, 3, 4, 4, 7

Merge on user_id:
  key 1 -> user 1 + two activity rows
  key 2 -> user 2 + one activity row
  key 3 -> no matching user
  key 4 -> user 4 + two activity rows
  key 7 -> user 7 + one activity row
~~~

Sorting is expensive, but if data is already partitioned and sorted compatibly, the join can be efficient.

### Group by

Grouping brings all records with the same key together for aggregation or custom reduction.

Examples include total revenue per customer, event count per device, latest status per order, or all pages visited by one user.

### Handling skew

If one key has far more values than others, one reducer receives much more work. A system-wide key that accounts for a large fraction of events can become a bottleneck.

Mitigations include:
- Pre-aggregate mapper output when the operation is associative and safe.
- Split a hot key into salted subkeys, aggregate partial results, then combine them.
- Handle exceptional keys in a separate path.
- Broadcast the smaller side when feasible.

Salting spreads work but requires a second aggregation or merge to reconstruct the original key's result.

## 10.8 Map-side joins

A reduce-side join shuffles both datasets. A map-side join avoids some or all of that shuffle when input size or layout allows it.

### Broadcast hash join

If one dataset is small enough to fit in memory on every worker:

1. Distribute the small dataset to all workers.
2. Each worker builds a local hash table.
3. Each worker scans its large input partition.
4. It probes the local hash table for matches.

~~~text
Small Users table
       |
       +------ broadcast to worker 1
       +------ broadcast to worker 2
       +------ broadcast to worker 3

Large Activity partitions
       |
       +------ worker 1 probes local hash table
       +------ worker 2 probes local hash table
       +------ worker 3 probes local hash table
~~~

The small side must fit with memory headroom on each worker. A dataset that is small on disk but expands substantially in memory can still cause failures.

### Partitioned hash join

If both inputs are already partitioned by the same join key using compatible rules, each worker can join its local partitions without a new global shuffle.

This depends on compatible partition counts, partitioning functions, key normalization, and partition assignment.

### Map-side merge join

If both datasets are sorted and partitioned in the same way, a worker can merge local sorted partitions directly.

Data layout determines which join algorithm is cheap. A query planner uses statistics and layout metadata to select a strategy.

## 10.9 The output of batch workflows

Batch jobs often produce **derived data**: output that can be rebuilt from authoritative input.

Examples:
- Search indexes.
- Recommendation tables.
- Precomputed aggregates.
- Warehouse tables.
- Export files.
- Key-value stores used by online applications.

A robust output protocol should not expose partially written results.

~~~text
Run job
  |
  v
Write temporary/versioned output
  |
  v
Validate all partitions and metadata
  |
  v
Publish manifest / pointer atomically
  |
  v
Consumers switch to new output
~~~

The previous successful output remains available until the new output is complete. A manifest or version pointer tells readers which output is authoritative.

Writing directly over the previous output can leave a mixture of old and new data if the job fails partway through.

## 10.10 Batch processing vs distributed databases

A distributed database is usually designed for online reads and writes with indexes, transactions, and low response time. A batch engine is designed to scan large datasets and perform high-throughput transformations.

| Dimension | Distributed database | Batch processing engine |
|---|---|---|
| Typical access | Point lookup and bounded queries | Large scans and transformations |
| Primary metric | Latency / availability | Throughput / job completion |
| Data changes | Incremental updates | Read input and generate output |
| Execution | Query plan / transaction | Scheduled tasks across partitions |
| Recovery | Transaction and replica recovery | Retry tasks from durable input |
| Indexes | Central to many workloads | Often built as derived output |
| Typical use | Account lookup, order update | Rebuild analytics or search index |

They are complementary. Batch jobs often read from databases or object stores and publish derived results into systems optimized for online serving.

## 10.11 Beyond MapReduce: dataflow engines

MapReduce uses a relatively rigid map-shuffle-reduce structure. Many workloads are better represented as a graph of operators.

~~~text
Read
  |
Filter
  |
Map
  +------------------+
  |                  |
Group/Aggregate     Join
  |                  |
  +--------+---------+
           |
         Write
~~~

A dataflow engine can represent a computation as a DAG, pipeline compatible operators, schedule work across workers, materialize intermediate data for recovery or reuse, and optimize operator order and data movement.

### Materialized vs pipelined intermediate state

**Materialized intermediate:**
- Written to durable storage.
- Reusable by downstream stages.
- Provides a recovery boundary.
- Costs disk/network I/O and storage.

**Pipelined intermediate:**
- Passed directly to the next operator.
- Reduces intermediate I/O and can lower latency.
- Couples operators' execution.
- May require recomputation if an upstream stage fails.

A system can mix both. The choice trades speed, reuse, and fault recovery.

### Iterative processing and graphs

Graph algorithms often perform repeated rounds of computation. A PageRank-like algorithm repeatedly distributes a node's rank to neighbors and combines incoming contributions.

~~~text
Initial node values
       |
       v
Send values along edges
       |
       v
Aggregate received values
       |
       v
Update node state
       |
       +---- repeat until convergence
~~~

A rigid MapReduce workflow may write large intermediate datasets to disk after every iteration. A dataflow engine that can retain working state in memory or efficiently exchange messages can reduce repeated cost. High-degree vertices can still create skew.

## 10.12 High-level APIs and languages

Map and reduce are low-level building blocks. Higher-level abstractions expose filter, map, group by, join, aggregate, sort, and write.

A query planner or dataflow optimizer can select physical strategies such as broadcast joins, partitioned joins, pipelining, and shuffle. The value is not only fewer lines of code; the engine can optimize execution while preserving the logical computation.

## 10.13 Practical batch design checklist

- Define a stable input snapshot or cutoff.
- Make tasks deterministic where possible.
- Choose partitioning based on data volume and work distribution.
- Estimate shuffle size and key skew.
- Select reduce-side or map-side joins based on size and layout.
- Pre-aggregate only when the operation can be safely combined.
- Keep task side effects isolated or idempotent.
- Plan retries and speculative execution.
- Write output to a new version and publish only after validation.
- Record input, code, schema, and output versions for reproducibility.

### Mental model — Chapter 10

Batch processing is a finite computation over bounded input. MapReduce makes key-based grouping explicit through shuffle. Shuffle is often expensive. Join strategy depends on size and layout. Dataflow engines generalize the model into operator graphs, while materialization and atomic publication make retries and recovery safe.

---

# 11. Stream Processing

Batch processing assumes a bounded input. Many applications receive data continuously: clicks, payments, sensor readings, database changes, logs, and service events. A stream processor consumes those events and maintains results as new records arrive.

The stream is conceptually unbounded. The processor must decide when to emit results, how to handle late events, how much state to retain, and how to recover after failure.

## 11.1 Events and event streams

An **event** is a record of something that happened. It usually has a type, timestamp, stable event identifier, entity key, attributes, and schema/version.

~~~json
{
  "event_id": "evt-921",
  "type": "payment_authorized",
  "order_id": "ord-18",
  "amount": 1200,
  "currency": "INR",
  "occurred_at": "2026-12-25T10:20:00Z"
}
~~~

An event records a fact; it is not a request to perform an action.

- **Command:** “Authorize this payment.”
- **Event:** “Payment authorization succeeded.”

A command may fail. An event states that a fact occurred, although consumers may still need to validate its source and identity.

An event stream is an append-oriented sequence of records that can be consumed by multiple independent applications.

## 11.2 Messaging systems

Messaging systems connect producers and consumers without requiring them to be online at exactly the same time.

~~~text
Producer
   |
   v
Message broker
   |
   +---- Consumer A
   |
   +---- Consumer B
~~~

A broker can decouple producers and consumers:
- Producers need not know which consumers exist.
- Consumers can process at their own rate.
- Broker storage can absorb temporary consumer downtime.
- Multiple consumers can process one logical event for different purposes.

### Message queues and competing consumers

A queue commonly distributes each message to one consumer in a group. This is useful for work distribution.

~~~text
Queue: M1, M2, M3, M4
        |
        +---- Worker A receives M1, M3
        +---- Worker B receives M2, M4
~~~

Assignment and ordering depend on the broker and acknowledgement strategy.

### Publish/subscribe

In publish/subscribe, a message can be delivered to multiple independent subscriptions.

~~~text
                  +---- Search index updater
Order event log --+---- Analytics consumer
                  +---- Notification service
~~~

Each subscription maintains its own progress. One slow consumer need not prevent another consumer from advancing if the broker supports independent offsets or subscriptions.

### Acknowledgement and redelivery

If a consumer acknowledges before its side effect is durable, it may lose the work after a crash. If it performs the side effect and crashes before acknowledging, the broker may redeliver the message.

- Acknowledge too early -> possible loss.
- Acknowledge too late -> possible duplicate.

Consumers should make side effects idempotent or transact the effect and progress update together when the destination supports it.

## 11.3 Log-based messaging

A log-based broker stores messages in an append-only log. Consumers track offsets instead of removing a message after one consumer processes it.

~~~text
Partition 0:
 offset 0 -> E1
 offset 1 -> E2
 offset 2 -> E3
 offset 3 -> E4
 offset 4 -> E5

Consumer A offset -> 3
Consumer B offset -> 1
~~~

Consumer A and B can independently read the same records at different speeds.

| Dimension | Traditional queue model | Partitioned log model |
|---|---|---|
| Progress | Message acknowledgement / queue state | Consumer offset |
| Multiple consumers | Often competing consumers | Independent consumer groups |
| Replay | May not be available after acknowledgement | Available while retained |
| Ordering | Depends on queue and worker semantics | Ordered within a partition |
| Retention | Often tied to acknowledgement | Retention can be independent of one consumer |

These are broad models; products can combine features from both.

## 11.4 Partitioned logs and ordering

A topic can be divided into partitions. Each partition is an ordered append-only sequence.

~~~text
Topic: order-events

Partition 0: E1 -> E4 -> E7
Partition 1: E2 -> E5 -> E8
Partition 2: E3 -> E6 -> E9
~~~

A consumer can read each partition in order. There is no automatic global order across all partitions.

A common partitioning rule hashes the event key:
- Events for the same order ID go to the same partition.
- Their order within that partition can be preserved.
- Events for different order IDs can be processed in parallel.

This provides per-key ordering, not necessarily a global total order.

### Consumer groups

A consumer group distributes partitions among its members. Usually, one partition is assigned to one active consumer within a group at a time.

Adding consumers increases parallelism only up to the number of partitions. If a topic has three partitions, a group with ten consumers cannot have ten consumers simultaneously processing different partitions of that topic.

Rebalancing changes assignments when group membership changes. Consumers must handle rebalances without losing or duplicating business effects.

### Hot keys

A single key is routed to one partition. If one key dominates traffic, its partition can become hot even when the topic has many partitions.

Adding partitions does not automatically split one key. Splitting a hot key requires changing the partitioning scheme or deliberately sharding the key, which can weaken per-key ordering and require later aggregation.

## 11.5 Databases and streams

A database table stores the current state of entities. A stream records changes or facts over time.

~~~text
Current-state table:
  order_id = 18
  status   = SHIPPED
  amount   = 1200
~~~

A change stream might contain:

~~~text
OrderCreated(18)
PaymentAuthorized(18)
OrderPacked(18)
OrderShipped(18)
~~~

The table answers “What is the order's state now?” The event history can answer “How did the order reach this state?” The representations are related but not interchangeable.

## 11.6 Keeping systems in sync: the dual-write problem

Suppose a service updates a database and publishes an event:

~~~text
1. Update database
2. Publish message
~~~

A crash between the two creates inconsistency:
- Database commit succeeds, event publish fails -> downstream systems never learn about the change.
- Event publish succeeds, database transaction fails -> consumers see an event for a state change that did not commit.

Reversing the order does not solve the problem; it changes which failure window is possible.

### Transactional outbox

The outbox pattern writes the business row and an event row in the same local database transaction.

~~~text
BEGIN
  update orders set status = 'SHIPPED'
  insert into outbox(event_id, payload, ...)
COMMIT

Outbox publisher reads unpublished rows
       |
       v
Publish to broker
       |
       v
Record publication progress
~~~

The transaction stores both the business change and the intent to publish. The publisher may publish more than once if it crashes after sending but before recording success, so consumers should still be idempotent.

The outbox solves the database-to-broker dual-write gap. It does not create exactly-once execution across every downstream system.

## 11.7 Change Data Capture (CDC)

CDC captures changes made to a database and makes them available as a stream.

### Log-based CDC

Many databases record changes in a write-ahead or replication log. A CDC connector reads committed changes and publishes row-level updates.

~~~text
Application transaction
        |
        v
    Database commit
        |
        v
Database WAL / replication log
        |
        v
     CDC reader
        |
        v
   Event / change log
        |
        +---- Search index
        +---- Cache updater
        +---- Analytics
        +---- Other services
~~~

Benefits:
- Captures committed database changes.
- Can preserve database log order within its scope.
- Avoids repeatedly scanning every table.
- Feeds several derived systems from one change stream.

CDC must handle connector restart and offsets, database log retention, initial snapshot plus ongoing changes, schema changes, deletes/tombstones, duplicate delivery, and recovery after a gap.

### Initial snapshot and change stream

A new consumer often needs:
1. The current database contents as a starting snapshot.
2. Every change that occurs after the snapshot boundary.

If the snapshot and change stream do not share a consistent boundary, a change can be missed or applied twice. CDC connectors coordinate a snapshot position with a log position so the consumer can transition safely from snapshot to streaming.

### Polling vs log-based CDC

Polling a table for rows modified after a timestamp can miss changes when timestamps collide, clocks move, transactions commit later with earlier timestamps, rows are deleted before polling, or checkpoints advance incorrectly.

Log-based CDC uses the database's own change history, but requires access to and retention of the log.

## 11.8 Event sourcing

Event sourcing stores the sequence of events as the primary record of what happened. Current state is derived by replaying events.

~~~text
Event log:
  AccountOpened
  MoneyDeposited(100)
  MoneyWithdrawn(30)
  MoneyDeposited(50)
       |
       v
Replay / fold events
       |
       v
Current balance = 120
~~~

The event log is the source of truth; the current balance is a projection.

Benefits:
- Preserves history and the reason for state changes.
- Can rebuild projections.
- Supports auditing and temporal queries.
- Allows new projections to be created from retained history.

Costs:
- Replay can become expensive as history grows.
- Event schemas must evolve carefully.
- Events are facts and should not be casually rewritten.
- Consumers must handle duplicate delivery.
- Replaying old events must not repeat external side effects.

### Snapshots

A snapshot stores the result of replaying events up to a known position.

~~~text
Events 1 ... 10,000 -> Snapshot at offset 10,000
Events 10,001 ... 10,250 -> Replay after snapshot
~~~

A snapshot accelerates recovery, but the event log remains the historical source. Snapshot position and event position must be coordinated.

### Event sourcing vs CDC

| Event sourcing | Change Data Capture |
|---|---|
| Application intentionally writes domain events | Connector observes database changes |
| Event log is the source of truth | Database tables are usually the source of truth |
| Events describe business facts | Records often describe row-level inserts/updates/deletes |
| Replay rebuilds domain projections | CDC feeds derived systems from database changes |
| Requires deliberate event modeling | Can be introduced around an existing database |

CDC does not automatically provide meaningful domain events. A row update such as status = 4 may need application context to become “Shipment delivered.”

## 11.9 State, streams, and immutability

An append-only event log preserves history. A materialized view stores a derived representation of that history.

Examples:
- Event log: every order status transition.
- Materialized view: current status of each order.
- Search index: searchable projection of order details.
- Analytics table: counts grouped by date and region.

The derived view can be rebuilt if source history is retained and projection logic is deterministic.

### Updates, deletes, and tombstones

An append-only log need not overwrite an old event when current state changes. It can append a new event describing the change.

For a compacted key-value view, a newer record for the same key can replace an older value during compaction. A **tombstone** represents deletion so downstream consumers know the key was removed.

A tombstone must be retained long enough for lagging consumers or replicas to observe the deletion. Removing it too early can cause an old value to reappear when an outdated replica catches up.

### Immutable history vs mutable derived state

A search index or cache can be updated and rebuilt. Know which representation is authoritative:
- The log preserves the sequence of facts.
- The materialized view is an optimization for queries.
- Rebuilding the view should not change the meaning of source events.

## 11.10 Uses of stream processing

### Monitoring and alerting

A stream can aggregate metrics over recent periods and detect changes:
- Error rate by service.
- Failed payment count per merchant.
- Queue lag.
- Traffic spikes.
- Unusual latency.

### Complex Event Processing (CEP)

CEP detects patterns across events rather than processing each record independently.

Example: flag a suspicious sequence when several failed login attempts are followed by a successful login from an unfamiliar device.

A CEP engine may retain partial patterns and expire them after a time interval.

### Stream analytics and materialized views

Streaming aggregation maintains rolling counts, sums, and rates. The output is often a materialized view queried by a dashboard or alerting system.

Other examples:
- Total orders by status.
- Inventory per SKU.
- Most recent device reading.
- Transactions per customer over a rolling period.

The view is derived state. It may lag behind the source and needs a recovery or rebuild strategy.

## 11.11 Reasoning about time

A stream event can be associated with several times:

- **Event time:** when the event occurred in the source domain.
- **Ingestion time:** when the stream platform accepted the event.
- **Processing time:** when the processor handled it.

Example:
- A mobile device records a sensor reading at 10:00.
- It is offline and uploads the event at 10:12.
- The stream processor handles it at 10:12:03.

Event time is 10:00; ingestion time is 10:12; processing time is 10:12:03.

The right time depends on the question:
- Transactions received in the last minute may use ingestion time.
- Transactions that actually occurred in the last minute generally need event time.
- Processor execution duration uses processing-time measurement.

### Out-of-order events

Events arrive out of order because of network delay, retries, offline devices, multiple producer paths, partition progress differences, or clock differences.

A processor that uses only arrival order may place events in the wrong business-time window.

### Windows

An unbounded stream must be grouped into finite scopes for many aggregations.

| Window | Meaning | Example |
|---|---|---|
| Tumbling | Fixed size, non-overlapping | One count per 5-minute interval |
| Hopping | Fixed size, advances by a smaller hop; overlaps | 10-minute count updated every minute |
| Sliding | Continuously moving interval | Events in the previous 10 minutes |
| Session | Activity separated by an inactivity gap | Browsing session ends after 30 minutes idle |

An event can belong to multiple hopping/sliding windows. A session window has no fixed alignment; a new event can extend the session until the inactivity gap is exceeded.

### Late events and watermarks

Suppose a dashboard computes orders per minute. At 10:05, it receives an event whose event time is 10:01. It is late relative to processor progress, but valid business data.

A **watermark** estimates that events earlier than a particular event-time boundary are unlikely to arrive. It lets a processor decide when a window is sufficiently complete to emit a result.

A watermark is not proof that no earlier event can ever arrive. It reflects assumptions about event delivery and source behavior.

Possible policies:
- Keep the window open for a grace period.
- Emit an initial result and later corrections.
- Send late records to a side output for reconciliation.
- Recompute affected aggregates.
- Drop late events only when business requirements explicitly permit it.

This trades result freshness against retained state and completeness.

## 11.12 Stream joins

Stream joins combine information from two changing inputs. Unlike a batch join, the processor cannot assume both inputs are fully available.

### Stream-stream join

Correlates two event streams, often within a time window.

Example:
- Stream A: order created.
- Stream B: payment authorized.

The processor stores unmatched events temporarily. When a matching event arrives within the allowed interval, it emits the joined result.

State is required because the matching event may arrive later. The system needs a retention/expiry rule for events that never find a match.

### Stream-table join

Enriches each event with information from a table-like view.

A purchase event contains customer_id; the customer table supplies the current customer segment. The result depends on which table version is used. If historical accuracy matters, use the table version valid at event time rather than simply the latest row.

### Table-table join

Maintains a derived join as either input table changes. An update to one side can add, change, or remove output rows. The processor must handle retractions or replacement updates rather than assuming every output is append-only.

### Temporal joins

A temporal join relates an event to the table version valid at a particular time or version. It matters when the current value is not a correct substitute for historical state.

## 11.13 Fault tolerance in stream processing

A stream processor maintains more than an input offset. It may also maintain aggregation state, join buffers, deduplication records, session state, window contents, and output progress.

On failure, the processor must recover a consistent combination of input position and state.

### Checkpoint consistency

A checkpoint should describe a coherent point in the computation:

~~~text
Input offsets
     +
Operator state
     +
Output / commit position
     |
     v
Consistent checkpoint
~~~

If operator state is saved after processing event 100 but the offset is saved before event 100, recovery may process the event again. If the offset is saved after event 100 but state is saved from before it, recovery may skip an effect.

The checkpoint must coordinate these positions according to the processing model.

### Replay

A durable log lets the processor restart from a saved offset and replay later events. Replaying is safe when input history remains available, processing is deterministic or nondeterminism is captured in the event, state is restored consistently, and output writes are transactional or idempotent.

### Exactly-once processing

“Exactly once” must name the boundary.

A framework may guarantee that an event affects internal operator state exactly once across recovery. That does not automatically mean an email is sent exactly once or an external payment is charged exactly once.

Consider:
1. Processor sends an HTTP request to an external service.
2. External service commits the effect.
3. Processor crashes before checkpointing output.
4. Processor restarts and replays the event.

The external service may receive the request again.

To make the external effect safe:
- Use an idempotency key derived from the event or business operation.
- Deduplicate at the destination.
- Write to an idempotent upsert target.
- Atomically commit output and consumed offset when the destination supports it.
- Use an outbox/inbox protocol for service-to-service delivery.

Exactly-once internal state and exactly-once external business effect are separate guarantees.

### Micro-batch vs record-at-a-time processing

Some processors group events into short batches. They can reuse batch execution/recovery mechanisms, but latency is partly bounded by the batch interval. Record-at-a-time processors can reduce per-event latency, but need careful coordination of state, offsets, outputs, backpressure, and checkpoints.

Both approaches can be correct. Choose based on latency targets, throughput, semantics, and the operational model.

## 11.14 Batch and stream processing together

Batch and stream processing are complementary ways of deriving data:
- Batch rebuilds a result from a complete historical dataset.
- Stream processing keeps the result fresh as events arrive.
- A durable event log can be replayed to reconstruct state.
- A snapshot reduces the amount of replay needed.

A practical architecture may use streaming for low-latency updates and batch for backfills, corrections, or independent verification. The outputs need a clear reconciliation rule.

### Practical stream design checklist

- Define each event as a business fact and give it a stable identity.
- Version the event schema and plan consumer compatibility.
- Choose the partition key based on ordering and parallelism.
- State the ordering scope: per key, per partition, or global.
- Decide whether the consumer needs a queue or replayable log.
- Define offset/acknowledgement behavior and duplicate handling.
- Choose event time, ingestion time, or processing time for each calculation.
- Define windows, allowed lateness, and correction policy.
- Bound state through retention, expiry, and compaction.
- Coordinate checkpoints, input offsets, and sink commits.
- Make external effects idempotent.
- Plan replay, snapshots, backfill, and recovery.
- Monitor consumer lag, event-time delay, late-event rate, state size, checkpoint duration, and failures.

### Mental model — Chapter 11

A stream is an unbounded sequence of events. A partitioned log gives replayable history and per-partition order. CDC connects database changes to streams; event sourcing makes events the source of truth. Stream processors need event-time semantics, bounded windows/state, and consistent recovery of offsets plus operator state. Exactly-once must always be qualified by its boundary.



---

# 12. Cross-chapter connections

The chapters are not independent topics. The same design question often crosses storage, transactions, replication, coordination, and derived data.

## 12.1 Storage engine, replication, partitioning, and transactions

~~~text
Logical database
     |
     +-- Storage engine
     |      B-tree / LSM / WAL / indexes
     |
     +-- Replication
     |      copies and propagation
     |
     +-- Partitioning
     |      distributes subsets of data
     |
     +-- Transactions
     |      atomicity and concurrency correctness
     |
     +-- Coordination
            ordering / consensus / ownership
~~~

A replicated database still needs a local storage engine. A partitioned database may replicate each partition. A transaction may be local to one partition or require coordination across several.

Do not use one mechanism to answer another layer's question:
- WAL protects local recovery.
- Replication sends changes to copies.
- Partitioning distributes different data subsets.
- A transaction defines atomicity and isolation boundaries.
- Consensus can establish an agreed decision or order.

## 12.2 Failure detection vs consensus vs fencing

A timeout can make a node suspect that a leader failed. It cannot prove the leader is dead.

Consensus or a coordination protocol can establish a new owner or ordered decision. A fencing token makes the protected resource reject operations from an older owner. These are three separate responsibilities.

## 12.3 Linearizability vs serializability

- Linearizability: individual operations appear in an order consistent with real time.
- Serializability: a transaction history is equivalent to some serial execution.
- Strict serializability: serializability plus real-time ordering of transactions.

A database can provide serializable transactions without every individual read being a globally linearizable operation outside the transaction. Do not treat the terms as synonyms.

## 12.4 Causality vs total order

Causality orders events that depend on one another. A total order places every pair of events in an order, including concurrent events. A tie-breaker can create a total order without proving a causal relationship.

Lamport timestamps preserve the implication from causality to timestamp order, but a timestamp order alone does not prove causality.

## 12.5 Consensus vs 2PC

Consensus agrees on a value or sequence despite failures under its assumptions. Two-phase commit coordinates participants in one atomic commit decision, but can block while the coordinator's decision is unknown.

2PC is not a substitute for consensus-based replicated logs or safe leader election.

## 12.6 Database state, CDC, event sourcing, and materialized views

~~~text
Database transaction
        |
        v
   Committed change
        |
        v
        CDC
        |
        v
    Event stream
        |
        +---- Search index
        +---- Cache
        +---- Analytics projection
        +---- Other read models
~~~

A database stores current state. CDC publishes changes to that state. Event sourcing stores domain events as the authoritative history. A materialized view is derived data maintained from events or changes.

These designs can coexist, but the source of truth must be explicit.

## 12.7 Batch vs stream

Batch recomputes over bounded input; stream processing incrementally updates results as events arrive. A durable log connects the two because it allows a streaming job to replay historical events. Snapshots reduce replay cost; batch jobs can independently rebuild or verify a derived result.

## 12.8 Delivery guarantees vs business correctness

At-least-once delivery can be correct when consumers are idempotent. Exactly-once processing inside a stream engine does not automatically make a multi-service business workflow exactly-once. State, offsets, and external side effects must be included in the guarantee.

---

# 13. High-value comparisons

| Do not confuse | Difference |
|---|---|
| Fault vs failure | Component deviation vs system-level inability to provide service |
| Latency vs throughput | Time per operation vs work per unit time |
| Average vs p99 | Central tendency vs tail behavior |
| Relational vs document | Relationship/join-oriented model vs aggregate-oriented document model |
| Wide-column vs column store | Distributed data model vs physical analytical layout |
| Schema-on-write vs schema-on-read | Validate before storage vs interpret at read time |
| Hash index vs SSTable | Key-to-location map vs sorted immutable file |
| SSTable vs LSM | File structure vs complete log-structured storage design |
| B-tree vs LSM | Page updates vs immutable files and compaction |
| WAL vs replication log | Local recovery log vs propagation of changes to replicas (implementations may reuse log records) |
| Encoding vs compression | Representation vs reducing byte count |
| UTF-8 vs JSON | Character encoding vs data format |
| JSON vs BSON | Text document vs typed binary document |
| Protobuf vs Avro | Tagged fields with field numbers vs schema-driven writer/reader resolution |
| Backward vs forward compatibility | New reader reads old data vs old reader reads new data |
| Replication vs partitioning | Multiple copies vs different subsets |
| Key-range vs hash partitioning | Preserves key order/locality vs distributes keys by hash |
| Local vs global secondary index | Per-partition index/scatter-gather vs index partitioned by indexed term |
| Quorum vs conflict resolution | Replica participation/overlap vs deciding between versions |
| Read repair vs anti-entropy | Repair during reads vs background synchronization |
| Read skew vs lost update | Inconsistent observations vs overwritten modification |
| Lost update vs write skew | Same object overwritten vs different objects violate a shared invariant |
| Non-repeatable vs phantom read | Existing row changes vs predicate result set changes |
| Snapshot isolation vs serializable | Consistent snapshot vs equivalent to serial execution |
| MVCC vs isolation level | Versioning technique vs promised concurrency behavior |
| 2PL vs 2PC | Locking/concurrency control vs distributed atomic commit |
| Predicate lock vs row lock | Protects a condition/range vs an existing row |
| 2PL vs SSI | Blocks conflicts vs tracks dependencies and aborts |
| Local transaction vs saga | Atomic DB boundary vs multi-step distributed workflow with compensation |
| Timeout vs failure | Caller stopped waiting vs remote operation definitely did not happen |
| Wall clock vs monotonic clock | Calendar timestamp vs elapsed-time measurement |
| Clock skew vs clock drift | Difference between clocks at an instant vs difference in their rates |
| Lease vs fencing token | Time-bounded ownership claim vs resource-enforced stale-owner protection |
| Linearizability vs serializability | Real-time order of object operations vs serial-equivalent transaction history |
| Causality vs total order | Dependency relation vs ordering every pair of events |
| Lamport timestamp vs wall-clock timestamp | Logical causal-order metadata vs physical-time estimate |
| Consensus vs 2PC | Agreement on a value/order vs atomic commit among participants |
| Queue vs log | Work distribution/acknowledgement model vs retained sequence with consumer offsets |
| Event vs command | Fact that happened vs request for an action |
| Event time vs ingestion time | Source occurrence time vs time accepted by the stream platform |
| Processing time vs event time | Processor handling time vs source occurrence time |
| Watermark vs guarantee | Estimate of event-time progress vs proof no older event can arrive |
| At-most-once vs at-least-once | Possible loss/no duplicates vs retry with possible duplicates |
| Exactly-once processing vs exactly-once effect | Internal state guarantee vs side effect at the external destination |
| CDC vs event sourcing | Database-change capture vs domain event log as source of truth |
| Event log vs materialized view | Append-only history vs derived current/query-optimized state |
| Batch vs stream | Bounded finite computation vs continuous computation over events |
| Reduce-side vs map-side join | Shuffle inputs to co-locate keys vs join using compatible layout or broadcast |
| Broadcast hash vs partitioned hash join | Replicate small side to workers vs colocate both sides by partition key |
| Materialized vs pipelined intermediate | Persist intermediate data vs pass it directly to the next operator |

---

# 14. Rapid recall questions

Try to answer aloud before expanding the answer or reopening the chapter. These are self-check questions; the explanatory notes above are the main study material.

The first 104 questions cover Chapters 1–7. The following continue the sequence.

## Chapter 8 — The Trouble with Distributed Systems

105. Why is partial failure harder to reason about than a local process failure?
106. What are the possible explanations for a timed-out RPC?
107. Why does TCP not provide exactly-once execution of a business operation?
108. What does idempotency mean? Why is an increment not idempotent?
109. How does an idempotency key make retries safe?
110. Why is a timeout a suspicion rather than proof of failure?
111. How can an overly short timeout create a retry storm?
112. Why should downstream calls share an end-to-end deadline?
113. Synchronous vs partially synchronous vs asynchronous system model?
114. Crash-stop vs crash-recovery vs Byzantine failure?
115. Wall-clock vs monotonic clock?
116. Clock drift vs clock skew?
117. Why does clock synchronization not establish perfect global event order?
118. Why can last-write-wins lose a logically newer update?
119. How can a process pause cause a stale lease holder to write?
120. What does a fencing token protect, and where must it be checked?
121. What is the difference between safety and liveness?
122. Why does a majority quorum help agreement but not prove every node has the latest data?

## Chapter 9 — Consistency and Consensus

123. What is a linearization point?
124. Why must a linearizable history preserve real-time order for non-overlapping operations?
125. If two operations overlap, what order can a linearizable system choose?
126. Why is a linearizable read not enough to make check-then-insert atomic?
127. Why is asynchronous single-leader replication not sufficient for linearizability after failover?
128. Why does quorum overlap not automatically imply linearizability?
129. What does CAP consistency mean?
130. What must a system give up for some operations during a network partition?
131. What is happens-before?
132. How can two events be concurrent?
133. Why does a Lamport timestamp not prove causality?
134. What is the difference between unique IDs, time-sortable IDs, and causal ordering?
135. What guarantees does total order broadcast provide?
136. How does a replicated state machine use deterministic execution?
137. Agreement vs validity vs termination in consensus?
138. What happens in the prepare phase of 2PC?
139. Why can a participant remain blocked after voting YES?
140. Why is 2PC different from 2PL?
141. Why does a majority cluster commonly use 2f + 1 members to tolerate f failures?
142. What are leader terms/epochs used for?
143. What coordination primitives do ZooKeeper/etcd-style services provide?

## Chapter 10 — Batch Processing

144. Online service vs batch processing vs stream processing?
145. Why is an input boundary important for batch processing?
146. Why can external sorting process more data than fits in memory?
147. What does the Unix philosophy contribute to data pipelines?
148. What do Map, Shuffle, and Reduce do?
149. Why does shuffle often dominate MapReduce cost?
150. How do data locality and task scheduling reduce network traffic?
151. Why can speculative execution help with stragglers?
152. Why must task retries isolate or idempotently handle side effects?
153. How does a reduce-side join bring related records together?
154. Sort-merge join vs broadcast hash join?
155. When is a partitioned hash join possible without a new shuffle?
156. How does a hot key create reducer skew?
157. How can salting distribute a hot key, and what extra step is needed?
158. Why should a batch job write temporary output and publish it atomically?
159. What is the difference between materialized and pipelined intermediate data?
160. Why can iterative graph algorithms be inefficient in a rigid MapReduce workflow?
161. How do dataflow engines optimize a DAG of operators?
162. Why are high-level SQL/DataFrame APIs more than syntactic convenience?

## Chapter 11 — Stream Processing

163. Event vs command?
164. What is the difference between current database state and an event history?
165. Queue vs publish/subscribe?
166. What is the main difference between a traditional queue and a replayable partitioned log?
167. What ordering does one log partition provide? What does it not provide?
168. Why are events with the same entity key commonly routed to one partition?
169. Why can adding partitions fail to relieve a single hot key?
170. What is the dual-write problem when a service updates a DB and publishes an event?
171. How does the transactional outbox address the dual-write gap?
172. Why can an outbox publisher still publish duplicates?
173. What does log-based CDC capture?
174. Why must an initial snapshot coordinate with a change-log position?
175. CDC vs event sourcing?
176. Why are domain events often more meaningful than raw row changes?
177. What is a materialized view, and how can it be rebuilt?
178. What is a tombstone, and why must it be retained long enough?
179. Event time vs ingestion time vs processing time?
180. Tumbling vs hopping vs sliding vs session windows?
181. What is a watermark? Why is it not a guarantee that no late event will arrive?
182. What policies can a processor use for late events?
183. Stream-stream vs stream-table vs table-table join?
184. Why does a stream-stream join require retained state?
185. What must a consistent checkpoint coordinate?
186. Why can replay cause duplicate external side effects?
187. What does exactly-once mean inside a stream processor, and what does it not guarantee?
188. How can an idempotency key make an external sink safe under replay?
189. How do snapshots reduce recovery time in event-sourced systems?
190. Why are batch and stream processing complementary?

---

# 15. Final mental map

~~~text
DATA-INTENSIVE APPLICATIONS
|
+-- 1. Foundations
|     +-- Reliability / faults / failure
|     +-- Scalability / load / latency / throughput
|     +-- Maintainability
|
+-- 2. Data models
|     +-- Relational / joins / normalization
|     +-- Document / aggregate
|     +-- Key-value / wide-column / graph
|     +-- Declarative queries / MapReduce
|
+-- 3. Storage
|     +-- Hash index / append-only log
|     +-- SSTable / LSM / compaction / Bloom filter
|     +-- B-tree / WAL / secondary index
|     +-- Row store / column store / OLTP / OLAP
|
+-- 4. Encoding
|     +-- JSON / UTF-8 / BSON
|     +-- Protobuf / Thrift / Avro
|     +-- Schema evolution / compatibility
|     +-- Database / RPC / message dataflow
|
+-- 5. Replication
|     +-- Single-leader / multi-leader / leaderless
|     +-- Lag / read guarantees / failover / split brain
|     +-- Quorum / versions / conflict resolution
|     +-- Read repair / anti-entropy / Merkle / hints
|
+-- 6. Partitioning
|     +-- Key-range / hash
|     +-- Skew / hot keys
|     +-- Local/global indexes
|     +-- Rebalancing / consistent hashing
|
+-- 7. Transactions
|     +-- ACID / single vs multi-object
|     +-- Dirty read/write / skew / lost update / phantom
|     +-- Read Committed / Snapshot Isolation / MVCC
|     +-- Serializability / serial execution / 2PL / SSI
|
+-- 8. Distributed systems trouble
|     +-- Partial failure / unreliable networks
|     +-- Timeouts / retries / failure detectors
|     +-- Clock drift / skew / wall vs monotonic
|     +-- Process pauses / leases / fencing
|     +-- System models / safety / liveness / Byzantine
|
+-- 9. Consistency and consensus
|     +-- Linearizability / CAP / consistency guarantees
|     +-- Happens-before / causality / Lamport timestamps
|     +-- Total order broadcast / replicated state machines
|     +-- 2PC / consensus / coordination services
|
+-- 10. Batch processing
|     +-- Unix pipelines / external sorting
|     +-- Map / shuffle / reduce
|     +-- Data locality / retries / stragglers
|     +-- Reduce-side and map-side joins / skew
|     +-- Dataflow DAGs / materialization / graph iteration
|
+-- 11. Stream processing
      +-- Events / messaging / partitioned logs / offsets
      +-- CDC / outbox / event sourcing
      +-- Event time / windows / watermarks / late data
      +-- Stream joins / state / checkpoints / replay
      +-- Idempotency / exactly-once boundaries / materialized views
~~~

## Final recall rules

1. **Reliability:** faults are inevitable; prevent a component fault from becoming a system failure.
2. **Scalability:** quantify the workload and measure tail latency, not only averages.
3. **Data model:** choose around entities, relationships, and access patterns.
4. **LSM:** memtable -> immutable SSTables -> compaction.
5. **B-tree:** page-oriented ordered index with page updates and recovery logging.
6. **WAL:** records changes for local crash recovery; it is not automatically a replication guarantee.
7. **Column store:** reads only required columns for analytical scans.
8. **Encoding:** data format and schema are contracts between software versions.
9. **Replication:** multiple copies improve availability/locality but can diverge.
10. **Quorum:** replica overlap is not conflict resolution or serializability.
11. **Partitioning:** spread data/work, but manage skew, routing, and rebalancing.
12. **Transactions:** atomicity handles partial failure; isolation handles concurrency.
13. **Snapshot Isolation:** gives a consistent snapshot, but write skew can remain.
14. **MVCC:** multiple versions support snapshot visibility; old versions need cleanup.
15. **Serializable:** concurrent outcome must equal a valid serial execution.
16. **2PL:** controls conflicts by blocking on locks.
17. **SSI:** tracks dangerous dependencies and aborts when necessary.
18. **Distributed calls:** a timeout is not proof that the remote operation failed.
19. **Retries:** use idempotency keys or deduplication for side effects.
20. **Clocks:** wall clocks estimate calendar time; monotonic clocks measure local elapsed time.
21. **Leases:** time-bounded ownership is not enough; use fencing at the protected resource.
22. **Linearizability:** operations appear in a real-time-compatible atomic order.
23. **Causality:** Lamport timestamps preserve causal order but do not prove that events are causally related.
24. **Consensus:** establishes one agreed decision/history under explicit assumptions.
25. **2PC:** coordinates atomic commit, but can block while the decision is unknown.
26. **Batch:** bounded input, parallel tasks, shuffle, and durable output.
27. **Stream:** unbounded events, incremental state, event-time semantics, and replay.
28. **CDC:** database log changes can feed independent consumers and derived views.
29. **Exactly-once:** state the boundary; internal processing does not automatically make external effects exactly-once.
30. **Batch and stream:** complementary tools; batch recomputes while streams update incrementally.

> These notes are designed to reconstruct the mechanisms and trade-offs after reading. Use the book for full derivations, additional examples, and implementation details.
