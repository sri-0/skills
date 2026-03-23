# Advanced Neo4j & Cypher Reference

## Table of Contents

1. [APOC Procedures](#1-apoc-procedures)
2. [Graph Data Science (GDS)](#2-graph-data-science-gds)
3. [Full-Text & Vector Indexes](#3-full-text--vector-indexes)
4. [Subqueries & Query Composition](#4-subqueries--query-composition)
5. [Transactions & Concurrency](#5-transactions--concurrency)
6. [Schema & Constraints](#6-schema--constraints)
7. [Import & Export](#7-import--export)
8. [Driver Patterns (Python & JavaScript)](#8-driver-patterns)
9. [Administration](#9-administration)

---

## 1. APOC Procedures

APOC (Awesome Procedures on Cypher) extends Cypher with hundreds of utility functions.

### Batch processing

```cypher
// Batch delete with progress
CALL apoc.periodic.iterate(
  'MATCH (n:TempNode) RETURN n',
  'DETACH DELETE n',
  {batchSize: 5000, parallel: false}
)
YIELD batches, total, errorMessages
RETURN batches, total, errorMessages
```

### Conditional execution

```cypher
// Run a subquery only if a condition is true
MATCH (p:Person {name: 'Alice'})
CALL apoc.do.when(
  p.role = 'Admin',
  'SET p.accessLevel = 10 RETURN p',
  'SET p.accessLevel = 1 RETURN p',
  {p: p}
) YIELD value
RETURN value.p.accessLevel
```

### Dynamic labels and relationship types

```cypher
// Create a node with a dynamic label
CALL apoc.create.node([$labelName], {name: $name, id: $id})
YIELD node
RETURN node

// Create a relationship with a dynamic type
MATCH (a:Person {id: $fromId}), (b:Person {id: $toId})
CALL apoc.create.relationship(a, $relType, {since: date()}, b)
YIELD rel
RETURN rel
```

### Path expansion with fine-grained control

```cypher
// Expand from a node with min/max hops, label filters, and limits
MATCH (start:Person {name: 'Alice'})
CALL apoc.path.expandConfig(start, {
  relationshipFilter: 'KNOWS>|WORKS_WITH>',
  labelFilter: '+Person|/Blocked',  // + = allowlist, / = deny
  minLevel: 1,
  maxLevel: 4,
  uniqueness: 'NODE_GLOBAL',
  limit: 100
}) YIELD path
RETURN [n IN nodes(path) | n.name] AS chain
```

**Label filter syntax:**
- `+Label` — only traverse nodes with this label (allowlist)
- `-Label` — don't return nodes with this label (but traverse through them)
- `/Label` — don't traverse through nodes with this label (terminate)
- `>Label` — end nodes must have this label

### JSON import from URL

```cypher
CALL apoc.load.json('https://api.example.com/people')
YIELD value
UNWIND value.data AS person
MERGE (p:Person {id: person.id})
SET p.name = person.name, p.email = person.email
```

### Schema introspection

```cypher
// Get the full schema as a visualization-friendly map
CALL apoc.meta.schema() YIELD value
RETURN value

// Get node/relationship counts by type
CALL apoc.meta.stats() YIELD labels, relTypes
RETURN labels, relTypes
```

---

## 2. Graph Data Science (GDS)

GDS provides graph algorithms that run on in-memory projected graphs.

### Project a graph

```cypher
// Project a named graph for algorithm use
CALL gds.graph.project(
  'social',                              // graph name
  'Person',                              // node label
  'KNOWS',                               // relationship type
  {relationshipProperties: ['weight']}   // optional properties
)
```

### PageRank

```cypher
CALL gds.pageRank.stream('social', {maxIterations: 20, dampingFactor: 0.85})
YIELD nodeId, score
RETURN gds.util.asNode(nodeId).name AS name, score
ORDER BY score DESC
LIMIT 20
```

### Community detection (Louvain)

```cypher
CALL gds.louvain.stream('social')
YIELD nodeId, communityId
RETURN gds.util.asNode(nodeId).name AS name, communityId
ORDER BY communityId, name
```

### Node similarity

```cypher
CALL gds.nodeSimilarity.stream('social', {topK: 5})
YIELD node1, node2, similarity
RETURN gds.util.asNode(node1).name AS person1,
       gds.util.asNode(node2).name AS person2,
       similarity
ORDER BY similarity DESC
```

### Betweenness centrality

```cypher
CALL gds.betweenness.stream('social')
YIELD nodeId, score
RETURN gds.util.asNode(nodeId).name AS name, score
ORDER BY score DESC
LIMIT 10
```

### Cleanup

```cypher
// Always drop projected graphs when done
CALL gds.graph.drop('social')
```

---

## 3. Full-Text & Vector Indexes

### Full-text index (Lucene-backed)

```cypher
// Create
CREATE FULLTEXT INDEX personSearch IF NOT EXISTS
FOR (p:Person) ON EACH [p.name, p.bio, p.notes]

// Query with scoring
CALL db.index.fulltext.queryNodes('personSearch', 'graph AND database')
YIELD node, score
RETURN node.name, score
ORDER BY score DESC
LIMIT 10
```

### Vector index (Neo4j 5.11+)

```cypher
// Create a vector index for embeddings
CREATE VECTOR INDEX personEmbeddings IF NOT EXISTS
FOR (p:Person)
ON p.embedding
OPTIONS {
  indexConfig: {
    `vector.dimensions`: 1536,
    `vector.similarity_function`: 'cosine'
  }
}

// Query nearest neighbors
CALL db.index.vector.queryNodes('personEmbeddings', 10, $queryEmbedding)
YIELD node, score
RETURN node.name, score
```

---

## 4. Subqueries & Query Composition

### CALL subquery (correlated)

```cypher
// Top 3 friends per person
MATCH (p:Person)
CALL {
  WITH p
  MATCH (p)-[:KNOWS]->(f:Person)
  RETURN f
  ORDER BY f.name
  LIMIT 3
}
RETURN p.name, collect(f.name) AS topFriends
```

### UNION for combining result sets

```cypher
MATCH (p:Person)-[:WORKS_AT]->(c:Company)
WHERE c.name = 'Prism Group'
RETURN p.name AS name, 'Employee' AS type
UNION
MATCH (p:Person)-[:ADVISES]->(c:Company)
WHERE c.name = 'Prism Group'
RETURN p.name AS name, 'Advisor' AS type
```

### EXISTS subquery (filtering)

```cypher
// People who know at least one person at Prism Group
MATCH (p:Person)
WHERE EXISTS {
  MATCH (p)-[:KNOWS]->(:Person)-[:WORKS_AT]->(:Company {name: 'Prism Group'})
}
RETURN p.name
```

### COUNT subquery

```cypher
// People who know more than 5 engineers
MATCH (p:Person)
WHERE COUNT {
  MATCH (p)-[:KNOWS]->(f:Person {role: 'Engineer'})
} > 5
RETURN p.name
```

---

## 5. Transactions & Concurrency

### CALL IN TRANSACTIONS (Neo4j 5+)

For mutations on large datasets, break the work into batches to avoid out-of-memory:

```cypher
MATCH (p:Person)
WHERE p.needsMigration = true
CALL {
  WITH p
  SET p.version = 2, p.needsMigration = null
} IN TRANSACTIONS OF 5000 ROWS
```

### Locking order

Neo4j uses node-level write locks. Deadlocks occur when concurrent transactions lock
nodes in different orders. Mitigate by:

1. Sorting operations by internal node ID when bulk-updating
2. Keeping transactions short and focused
3. Using retry logic in your application driver

---

## 6. Schema & Constraints

### Node property uniqueness

```cypher
CREATE CONSTRAINT person_email_unique IF NOT EXISTS
FOR (p:Person) REQUIRE p.email IS UNIQUE
```

### Node property existence (Enterprise)

```cypher
CREATE CONSTRAINT person_name_exists IF NOT EXISTS
FOR (p:Person) REQUIRE p.name IS NOT NULL
```

### Relationship property existence (Enterprise)

```cypher
CREATE CONSTRAINT works_at_since_exists IF NOT EXISTS
FOR ()-[r:WORKS_AT]-() REQUIRE r.since IS NOT NULL
```

### Node key (composite uniqueness, Enterprise)

```cypher
CREATE CONSTRAINT person_key IF NOT EXISTS
FOR (p:Person) REQUIRE (p.firstName, p.lastName, p.dob) IS NODE KEY
```

### List all constraints and indexes

```cypher
SHOW CONSTRAINTS
SHOW INDEXES
```

---

## 7. Import & Export

### LOAD CSV patterns

```cypher
// Two-pass import: nodes first, then relationships
// Pass 1: Nodes
LOAD CSV WITH HEADERS FROM 'file:///people.csv' AS row
CALL {
  WITH row
  MERGE (p:Person {id: row.id})
  SET p.name = row.name, p.email = row.email
} IN TRANSACTIONS OF 2000 ROWS

// Pass 2: Relationships
LOAD CSV WITH HEADERS FROM 'file:///knows.csv' AS row
CALL {
  WITH row
  MATCH (a:Person {id: row.from_id})
  MATCH (b:Person {id: row.to_id})
  MERGE (a)-[:KNOWS {since: date(row.since)}]->(b)
} IN TRANSACTIONS OF 2000 ROWS
```

### Export to JSON with APOC

```cypher
CALL apoc.export.json.query(
  'MATCH (p:Person)-[:WORKS_AT]->(c:Company) RETURN p, c',
  'export.json',
  {}
)
```

### Export to CSV with APOC

```cypher
CALL apoc.export.csv.query(
  'MATCH (p:Person) RETURN p.name AS name, p.email AS email',
  'people.csv',
  {}
)
```

### neo4j-admin import (fastest for initial loads)

```bash
# Offline bulk import — database must be stopped
neo4j-admin database import full \
  --nodes=Person=people_header.csv,people.csv \
  --relationships=KNOWS=knows_header.csv,knows.csv \
  neo4j
```

---

## 8. Driver Patterns

### Python (neo4j package)

```python
from neo4j import GraphDatabase

driver = GraphDatabase.driver("bolt://localhost:7687", auth=("neo4j", "password"))

# Always use sessions as context managers
def get_colleagues(tx, person_name):
    result = tx.run(
        """
        MATCH (p:Person {name: $name})-[:WORKS_AT]->(c:Company)<-[:WORKS_AT]-(colleague)
        RETURN colleague.name AS name, c.name AS company
        """,
        name=person_name
    )
    return [record.data() for record in result]

with driver.session() as session:
    colleagues = session.execute_read(get_colleagues, "Alice")
    for c in colleagues:
        print(c)

driver.close()
```

**Key driver rules:**
- Always use `$param` syntax — never f-strings or string concatenation
- Use `execute_read` for reads, `execute_write` for writes (enables routing in clusters)
- Consume results inside the transaction function (don't return raw `Result` objects)
- Close the driver on application shutdown

### JavaScript (neo4j-driver)

```javascript
const neo4j = require('neo4j-driver');

const driver = neo4j.driver('bolt://localhost:7687', neo4j.auth.basic('neo4j', 'password'));

async function getColleagues(personName) {
  const session = driver.session();
  try {
    const result = await session.executeRead(async tx => {
      const res = await tx.run(
        `MATCH (p:Person {name: $name})-[:WORKS_AT]->(c:Company)<-[:WORKS_AT]-(colleague)
         RETURN colleague.name AS name, c.name AS company`,
        { name: personName }
      );
      return res.records.map(r => ({ name: r.get('name'), company: r.get('company') }));
    });
    return result;
  } finally {
    await session.close();
  }
}

// On shutdown
await driver.close();
```

---

## 9. Administration

### Database management

```cypher
// List databases
SHOW DATABASES

// Create a database (Enterprise)
CREATE DATABASE analytics IF NOT EXISTS

// Switch database in session
:use analytics
```

### User management (Enterprise)

```cypher
CREATE USER readonlyUser SET PASSWORD 'changeme' CHANGE REQUIRED
GRANT ROLE reader TO readonlyUser
```

### Monitoring

```cypher
// Active queries
CALL dbms.listQueries()

// Kill a long-running query
CALL dbms.killQuery('query-id')

// Transaction status
SHOW TRANSACTIONS
```

### Memory tuning (neo4j.conf)

Key settings to tune:
- `server.memory.heap.initial_size` / `server.memory.heap.max_size` — JVM heap (typically 50% of RAM, max 31g)
- `server.memory.pagecache.size` — OS page cache for store files (remaining RAM minus heap)
- `db.memory.transaction.max` — per-transaction memory limit (prevents OOM from bad queries)
