# One dataset, five query languages

A small shop (4 customers, 5 orders, 4 products, loaded as nested JSON) and four questions, each asked in
SQL, openCypher, ISO GQL, SQL/PGQ, Gremlin and RushDB's native SearchQuery document:

1. Products over 50, most expensive first (filter)
2. Customers who bought Paper filters (two hops)
3. Orders and spend per customer, including a customer with no orders (optional match / outer join)
4. Customers who bought Paper filters also bought... (four hops, distinct counts)

The script prints one line per language per question, so differences are easy to spot.

Article: [Gremlin vs Cypher vs GQL vs SQL/PGQ: one dataset compared](https://rushdb.com/blog/gremlin-cypher-gql-sql-pgq-compared)

## Prerequisites

- A RushDB 3.x engine with every language enabled. Cypher and GQL are release candidates and opt-in, and
  `--languages` replaces the default set:

  ```bash
  rushdb serve --token local-token --languages sql,gql,cypher,gremlin,sql-pgq,mongodb
  ```

- `bash`, `curl`, `jq`

## Run

```bash
export RUSHDB_URL=http://127.0.0.1:3000 RUSHDB_TOKEN=local-token
./run.sh
```

The script deletes every `CUSTOMER`, `ORDER` and `PRODUCT` record first, so it can be re-run.

## Files

- `data/customers.json`: nested customers → orders → products (made-up data); products are merged on `sku`
- `queries/qN.{sql,cypher,gql,pgq,gremlin,searchquery.json}`: one file per question and language
- `expected-output.txt`: output of a real run against RushDB 3.0.15

Notes: `ORDER` is a reserved word in SQL and SQL/PGQ, so those files quote it. The Gremlin answer to Q3
counts orders only: grouped projections with anonymous traversals (`by(out(...).count())`) are outside
RushDB's tested Gremlin profile and were refused.

The Cypher answer to Q4 is smaller than the other languages' on purpose: openCypher never matches one
relationship twice inside a `MATCH`. When Paper filters and the other product are in the same order, both
`PLACED` hops are the same relationship, so Cypher drops that row and only products from a second order
count. Split the pattern into two `MATCH` clauses to count products from the same order too (2, 2 and 1,
like the other languages):

```cypher
MATCH (:PRODUCT {name: 'Paper filters'})<-[:CONTAINS]-(:ORDER)<-[:PLACED]-(c:CUSTOMER)
MATCH (c)-[:PLACED]->(:ORDER)-[:CONTAINS]->(other:PRODUCT)
WHERE other.name <> 'Paper filters'
RETURN other.name AS product, count(DISTINCT c) AS customers
ORDER BY customers DESC, product
```

GQL keeps those rows by default; `MATCH DIFFERENT EDGES` gives Cypher's answer.
