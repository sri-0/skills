---
name: neo4j-cypher
description: >
  Use this skill whenever the user asks about Neo4j, Cypher queries, graph databases, or graph data modeling.
  This includes writing Cypher queries, optimizing graph traversals, modeling nodes and relationships,
  debugging slow queries, bulk imports, shortest path problems, APOC procedures, and any Neo4j administration.
  Trigger on mentions of: Neo4j, Cypher, graph database, nodes, edges, relationships, MATCH, MERGE, CREATE,
  graph traversal, shortest path, APOC, GDS, graph data science, property graph, knowledge graph,
  or any question about querying/modeling connected data. Even if the user just says "graph query" or
  "relationship query" without naming Neo4j, use this skill if the context suggests a property graph database.
---

# Neo4j Cypher Query Skill

## Overview

This skill covers writing, optimizing, and debugging Cypher queries for Neo4j. It includes patterns for
CRUD operations, traversals, aggregations, bulk operations, performance tuning, and common anti-patterns.

For advanced topics (APOC procedures, GDS algorithms, full-text indexing, admin operations), see
`references/advanced.md`.

---

## 1. Query Structure & Fundamentals

Cypher reads like ASCII art. Nodes are `()`, relationships are `-[]->`, and patterns chain them together.

```cypher
// Basic read pattern
MATCH (p:Person)-[:WORKS_AT]->(c:Company)
WHERE c.name = 'Prism Group'
RETURN p.name, p.role

// The anatomy of a Cypher statement:
//   MATCH    — declare the pattern to find
//   WHERE    — filter results
//   RETURN   — project output columns
//   ORDER BY — sort
//   SKIP / LIMIT — paginate
```

### Variable binding

Every node/relationship in parentheses or brackets can be bound to a variable. If you don't need to
reference it later, leave it anonymous:

```cypher
// Named: we need 'r' to access relationship properties
MATCH (a:Person)-[r:KNOWS]->(b:Person)
RETURN a.name, r.since, b.name

// Anonymous: we only care about the endpoints
MATCH (a:Person)-->()-->(c:Company)
RETURN a.name, c.name
```

---

## 2. Creating Data

### Add a single node

```cypher
CREATE (p:Person {name: 'Alice', age: 32, email: 'alice@example.com'})
RETURN p
```

### Add a node only if it doesn't exist (idempotent)

```cypher
MERGE (p:Person {email: 'alice@example.com'})
ON CREATE SET p.name = 'Alice', p.age = 32, p.createdAt = datetime()
ON MATCH SET p.updatedAt = datetime()
RETURN p
```

**Best practice:** Always use MERGE with a unique identifying property (not a combination of mutable fields).
Create a uniqueness constraint first:

```cypher
CREATE CONSTRAINT person_email IF NOT EXISTS
FOR (p:Person) REQUIRE p.email IS UNIQUE
```

### Add a relationship (edge)

```cypher
MATCH (a:Person {email: 'alice@example.com'})
MATCH (c:Company {name: 'Prism Group'})
CREATE (a)-[:WORKS_AT {since: date('2023-01-15'), role: 'Engineer'}]->(c)
```

### Add a relationship idempotently

```cypher
MATCH (a:Person {email: 'alice@example.com'})
MATCH (c:Company {name: 'Prism Group'})
MERGE (a)-[:WORKS_AT]->(c)
ON CREATE SET a.joinedAt = datetime()
```

**Critical:** MERGE on relationships checks the ENTIRE pattern (both endpoints + rel type + direction).
If you MERGE with properties in the relationship, it will create duplicates when properties differ.
MERGE the structure, then SET properties separately.

---

## 3. Bulk Operations

### Bulk add nodes with UNWIND

```cypher
// Pass a list of maps as a parameter $people
UNWIND $people AS person
MERGE (p:Person {email: person.email})
ON CREATE SET p.name = person.name,
             p.age = person.age,
             p.createdAt = datetime()
```

Call with parameter:
```json
{
  "people": [
    {"name": "Alice", "email": "alice@example.com", "age": 32},
    {"name": "Bob", "email": "bob@example.com", "age": 28},
    {"name": "Carol", "email": "carol@example.com", "age": 45}
  ]
}
```

### Bulk add relationships with UNWIND

```cypher
UNWIND $edges AS edge
MATCH (a:Person {email: edge.from})
MATCH (b:Person {email: edge.to})
MERGE (a)-[:KNOWS]->(b)
ON CREATE SET a.metAt = edge.metAt
```

### Large-scale bulk import with LOAD CSV

```cypher
// For files > 10k rows, use periodic commit
LOAD CSV WITH HEADERS FROM 'file:///people.csv' AS row
CALL {
  WITH row
  MERGE (p:Person {email: row.email})
  ON CREATE SET p.name = row.name, p.age = toInteger(row.age)
} IN TRANSACTIONS OF 1000 ROWS
```

### Bulk import with apoc.periodic.iterate (for very large datasets)

```cypher
CALL apoc.periodic.iterate(
  'UNWIND $people AS person RETURN person',
  'MERGE (p:Person {email: person.email})
   ON CREATE SET p.name = person.name',
  {batchSize: 5000, parallel: true, params: {people: $people}}
)
```

---

## 4. Deleting Data

### Remove a relationship (edge)

```cypher
MATCH (a:Person {email: 'alice@example.com'})-[r:WORKS_AT]->(c:Company {name: 'Prism Group'})
DELETE r
```

### Remove a node (must delete relationships first)

```cypher
// Delete a node and all its relationships
MATCH (p:Person {email: 'alice@example.com'})
DETACH DELETE p
```

### Remove specific relationships by property

```cypher
MATCH (:Person)-[r:KNOWS]-(:Person)
WHERE r.since < date('2020-01-01')
DELETE r
```

### Bulk delete with batching (large graphs)

```cypher
CALL apoc.periodic.iterate(
  'MATCH (p:Person) WHERE p.inactive = true RETURN p',
  'DETACH DELETE p',
  {batchSize: 10000}
)
```

---

## 5. Multi-Node Traversal

### Variable-length paths

```cypher
// Find all people within 1-3 hops of Alice via KNOWS
MATCH (a:Person {name: 'Alice'})-[:KNOWS*1..3]->(friend:Person)
RETURN DISTINCT friend.name
```

### Collecting the full path

```cypher
MATCH path = (a:Person {name: 'Alice'})-[:KNOWS*1..3]->(friend:Person)
RETURN friend.name,
       length(path) AS hops,
       [n IN nodes(path) | n.name] AS chain
```

### Multi-type traversal

```cypher
// Traverse through mixed relationship types
MATCH (a:Person {name: 'Alice'})-[:WORKS_AT]->(c:Company)<-[:WORKS_AT]-(colleague:Person)
WHERE colleague <> a
RETURN colleague.name, c.name AS company
```

### Deep chain traversal with filtering

```cypher
// Person -> Project -> Department -> Company, filtering at each level
MATCH (p:Person {name: 'Alice'})-[:ASSIGNED_TO]->(proj:Project)
      -[:BELONGS_TO]->(dept:Department)-[:PART_OF]->(c:Company)
WHERE proj.status = 'active'
  AND dept.budget > 100000
RETURN proj.name, dept.name, c.name
```

---

## 6. Shortest Path

### Single shortest path

```cypher
MATCH path = shortestPath(
  (a:Person {name: 'Alice'})-[*..15]-(b:Person {name: 'Dave'})
)
RETURN path,
       length(path) AS hops,
       [n IN nodes(path) | n.name] AS names
```

### All shortest paths (same minimum length)

```cypher
MATCH path = allShortestPaths(
  (a:Person {name: 'Alice'})-[*..15]-(b:Person {name: 'Dave'})
)
RETURN [n IN nodes(path) | n.name] AS route,
       length(path) AS hops
```

### Shortest path with relationship type filter

```cypher
MATCH path = shortestPath(
  (a:Person {name: 'Alice'})-[:KNOWS|WORKS_WITH*..10]-(b:Person {name: 'Dave'})
)
RETURN path
```

### Weighted shortest path (Dijkstra via GDS)

```cypher
// Requires Graph Data Science library
MATCH (source:Person {name: 'Alice'}), (target:Person {name: 'Dave'})
CALL gds.shortestPath.dijkstra.stream('myGraph', {
  sourceNode: source,
  targetNode: target,
  relationshipWeightProperty: 'cost'
})
YIELD index, sourceNode, targetNode, totalCost, nodeIds, costs, path
RETURN totalCost,
       [nodeId IN nodeIds | gds.util.asNode(nodeId).name] AS names
```

---

## 7. Skipping Nodes (Excluding from Traversal)

### Skip specific nodes

```cypher
// Find paths from Alice to Dave that don't go through Bob
MATCH path = shortestPath(
  (a:Person {name: 'Alice'})-[*..10]-(b:Person {name: 'Dave'})
)
WHERE NONE(n IN nodes(path) WHERE n.name = 'Bob')
RETURN path
```

### Skip nodes by label

```cypher
MATCH path = (a:Person {name: 'Alice'})-[*1..5]-(b:Person {name: 'Dave'})
WHERE NONE(n IN nodes(path) WHERE n:Blocked)
RETURN path
ORDER BY length(path)
LIMIT 1
```

### Skip nodes by property

```cypher
MATCH path = (a:Person {name: 'Alice'})-[:KNOWS*1..6]-(b:Person {name: 'Dave'})
WHERE ALL(n IN nodes(path) WHERE n.active = true)
RETURN path
```

---

## 8. Grouping & Aggregation

### Group by node

```cypher
// Count employees per company
MATCH (p:Person)-[:WORKS_AT]->(c:Company)
RETURN c.name AS company,
       count(p) AS headcount,
       collect(p.name) AS employees
ORDER BY headcount DESC
```

### Group by multiple dimensions

```cypher
MATCH (p:Person)-[:WORKS_AT]->(c:Company)
RETURN c.name AS company,
       p.role AS role,
       count(*) AS count,
       avg(p.age) AS avgAge
ORDER BY company, count DESC
```

### Group with relationship aggregation

```cypher
// For each person, how many distinct relationship types do they have?
MATCH (p:Person)-[r]-()
RETURN p.name,
       count(r) AS totalRels,
       count(DISTINCT type(r)) AS relTypes,
       collect(DISTINCT type(r)) AS types
ORDER BY totalRels DESC
```

### Nested aggregation with collect + map projection

```cypher
MATCH (c:Company)<-[:WORKS_AT]-(p:Person)
OPTIONAL MATCH (p)-[:HAS_SKILL]->(s:Skill)
RETURN c.name AS company,
       collect(DISTINCT {
         name: p.name,
         skills: collect(DISTINCT s.name)
       }) AS team
```

**Warning:** Nested `collect()` inside `collect()` can produce unexpected results. Prefer subqueries:

```cypher
MATCH (c:Company)
CALL {
  WITH c
  MATCH (c)<-[:WORKS_AT]-(p:Person)
  OPTIONAL MATCH (p)-[:HAS_SKILL]->(s:Skill)
  RETURN p.name AS personName, collect(s.name) AS skills
}
RETURN c.name, collect({name: personName, skills: skills}) AS team
```

---

## 9. Performance Best Practices

### Always create indexes for lookup properties

```cypher
// Composite index for frequent multi-property lookups
CREATE INDEX person_name_email IF NOT EXISTS
FOR (p:Person) ON (p.name, p.email)

// Range index for comparison queries
CREATE RANGE INDEX person_age IF NOT EXISTS
FOR (p:Person) ON (p.age)

// Text index for CONTAINS / STARTS WITH
CREATE TEXT INDEX person_name_text IF NOT EXISTS
FOR (p:Person) ON (p.name)
```

### Use PROFILE / EXPLAIN to diagnose

```cypher
// EXPLAIN shows the plan WITHOUT executing
EXPLAIN MATCH (p:Person)-[:KNOWS*1..5]->(f:Person)
WHERE p.name = 'Alice'
RETURN f.name

// PROFILE shows the plan WITH execution stats (row counts, db hits)
PROFILE MATCH (p:Person)-[:KNOWS*1..5]->(f:Person)
WHERE p.name = 'Alice'
RETURN f.name
```

**What to look for in PROFILE output:**
- `NodeByLabelScan` → missing index, add one
- `AllNodesScan` → missing label in your MATCH, always label your nodes
- High `db hits` on an `Expand` step → unbounded variable-length path, add upper bound
- `Eager` operator → pipeline barrier, often caused by CREATE/DELETE conflicting with MATCH reads

### Use parameters, never string interpolation

```cypher
// GOOD — parameterized, plan is cached and reused
MATCH (p:Person {email: $email}) RETURN p

// BAD — literal string, new plan compiled every time
MATCH (p:Person {email: 'alice@example.com'}) RETURN p
```

### Limit variable-length path depth

```cypher
// GOOD — bounded
MATCH (a)-[:KNOWS*1..5]->(b) ...

// BAD — unbounded, will explode on real graphs
MATCH (a)-[:KNOWS*]->(b) ...
```

### Push filters down early

```cypher
// GOOD — filter before expanding
MATCH (p:Person)
WHERE p.age > 25
MATCH (p)-[:KNOWS]->(friend)
RETURN p.name, friend.name

// BAD — expands everything, then filters
MATCH (p:Person)-[:KNOWS]->(friend)
WHERE p.age > 25
RETURN p.name, friend.name
```

In practice Neo4j's planner often reorders, but helping it with explicit `WITH` clauses
guarantees the filter runs first:

```cypher
MATCH (p:Person)
WHERE p.age > 25
WITH p
MATCH (p)-[:KNOWS]->(friend)
RETURN p.name, friend.name
```

---

## 10. Common Anti-Patterns

### Anti-pattern: Cartesian products

```cypher
// BAD — creates a cross product of ALL people and ALL companies
MATCH (p:Person), (c:Company)
RETURN p.name, c.name

// GOOD — only connected pairs
MATCH (p:Person)-[:WORKS_AT]->(c:Company)
RETURN p.name, c.name
```

Neo4j warns about cartesian products in EXPLAIN output. If you intentionally need one, use it
sparingly and filter aggressively.

### Anti-pattern: MERGE without a unique key

```cypher
// BAD — matches on mutable fields, creates near-duplicates
MERGE (p:Person {name: 'Alice', age: 32})

// GOOD — merge on immutable identifier, set mutable fields separately
MERGE (p:Person {email: 'alice@example.com'})
ON CREATE SET p.name = 'Alice', p.age = 32
```

### Anti-pattern: Collecting then UNWINDing unnecessarily

```cypher
// BAD — pointless collect/unwind round-trip
MATCH (p:Person)-[:KNOWS]->(f:Person)
WITH p, collect(f) AS friends
UNWIND friends AS friend
RETURN p.name, friend.name

// GOOD — just return directly
MATCH (p:Person)-[:KNOWS]->(f:Person)
RETURN p.name, f.name
```

### Anti-pattern: Using OPTIONAL MATCH when you mean MATCH

```cypher
// BAD — returns people even without companies, then filters out nulls
OPTIONAL MATCH (p:Person)-[:WORKS_AT]->(c:Company)
WHERE c IS NOT NULL
RETURN p.name, c.name

// GOOD — just use MATCH
MATCH (p:Person)-[:WORKS_AT]->(c:Company)
RETURN p.name, c.name
```

### Anti-pattern: N+1 queries from application code

```cypher
// BAD (in app code):
//   for person in get_all_people():
//       friends = run_query("MATCH (p)-[:KNOWS]->(f) WHERE p.id = $id RETURN f", id=person.id)

// GOOD — single query returns everything
MATCH (p:Person)-[:KNOWS]->(f:Person)
RETURN p.name, collect(f.name) AS friends
```

### Anti-pattern: DETACH DELETE on unbounded match

```cypher
// DANGEROUS — deletes every Person node in the database
MATCH (p:Person)
DETACH DELETE p

// SAFER — batch with a limit
CALL {
  MATCH (p:Person) WHERE p.inactive = true
  WITH p LIMIT 10000
  DETACH DELETE p
} IN TRANSACTIONS OF 1000 ROWS
```

---

## 11. Useful Patterns & Recipes

### Check if a path exists (boolean)

```cypher
MATCH (a:Person {name: 'Alice'})
RETURN EXISTS {
  MATCH (a)-[:KNOWS*1..5]-(:Person {name: 'Dave'})
} AS connected
```

### Conditional MATCH with CASE

```cypher
MATCH (p:Person)-[:WORKS_AT]->(c:Company)
RETURN p.name,
       CASE
         WHEN p.age < 30 THEN 'Junior'
         WHEN p.age < 50 THEN 'Senior'
         ELSE 'Executive'
       END AS tier,
       c.name
```

### Return nodes as maps (API-friendly)

```cypher
MATCH (p:Person)-[:WORKS_AT]->(c:Company)
RETURN p {.name, .email, .age, company: c.name} AS person
```

### Pagination

```cypher
MATCH (p:Person)
RETURN p.name
ORDER BY p.name
SKIP $offset
LIMIT $pageSize
```

### Temporal queries

```cypher
// Find relationships created in the last 30 days
MATCH (a:Person)-[r:KNOWS]->(b:Person)
WHERE r.since > datetime() - duration('P30D')
RETURN a.name, b.name, r.since
```

---

## Quick Reference

| Task                          | Pattern                                                   |
|-------------------------------|-----------------------------------------------------------|
| Add node                      | `CREATE (n:Label {props})` or `MERGE` for idempotent      |
| Add edge                      | `MATCH ... MATCH ... CREATE (a)-[:REL]->(b)`              |
| Bulk add nodes                | `UNWIND $list AS item MERGE (n:Label {key: item.key})`    |
| Bulk add edges                | `UNWIND $list AS e MATCH ... MATCH ... MERGE (a)-[:R]->(b)` |
| Delete edge                   | `MATCH (a)-[r:REL]->(b) DELETE r`                         |
| Delete node                   | `MATCH (n) DETACH DELETE n`                               |
| Shortest path                 | `shortestPath((a)-[*..N]-(b))`                            |
| All shortest paths            | `allShortestPaths((a)-[*..N]-(b))`                        |
| Skip nodes in path            | `WHERE NONE(n IN nodes(path) WHERE ...)`                  |
| Variable-length traverse      | `(a)-[:REL*1..N]->(b)`                                    |
| Group by node                 | `RETURN node.prop, count(*), collect(...)`                 |
| Check path exists             | `EXISTS { MATCH (a)-[*1..N]-(b) }`                        |
| Parameterized query           | Use `$paramName` — never string concat                    |
| Create index                  | `CREATE INDEX ... FOR (n:Label) ON (n.prop)`              |
| Diagnose performance          | `PROFILE <query>` and look for scans                      |

---

## Next Steps

- For APOC procedures, GDS algorithms, full-text search, and admin tasks, see `references/advanced.md`
