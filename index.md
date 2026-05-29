# Understanding Elasticsearch Through Real Experiments

> *A hands-on, beginner-friendly deep dive — written the way I wish someone had explained it to me.*

---

I want to tell you about the moment I first broke Elasticsearch.

I had just indexed a bunch of train data — sources, destinations, names — and ran what I thought was an obvious query: give me all trains where the source is exactly `"Chennai"`. I used a `term` query (because, you know, *exact match*). Got zero results. Nothing. The data was right there. I could see it with my own eyes. But Elasticsearch returned an empty list.

That failure taught me more about Elasticsearch in five minutes than thirty minutes of reading documentation ever did.

This blog is built around that style of learning: **experiment, observe, get confused, understand why, build a mental model, move forward**. We'll use a real-world project — an IRCTC-like train booking system — as our anchor throughout.

No memorizing syntax. No abstract theory dumps. Just you, a running Elasticsearch instance, and a lot of curiosity.

---

## Table of Contents

1. [Why Does Elasticsearch Even Exist?](#1-why-does-elasticsearch-even-exist)
2. [What Elasticsearch Actually Is](#2-what-elasticsearch-actually-is)
3. [Running Elasticsearch Locally with Docker](#3-running-elasticsearch-locally-with-docker)
4. [Creating Your First Index and Document](#4-creating-your-first-index-and-document)
5. [Understanding Indexes and Documents](#5-understanding-indexes-and-documents)
6. [Your First Search — The `match` Query](#6-your-first-search--the-match-query)
7. [The Most Important Beginner Confusion: `term` vs `match`](#7-the-most-important-beginner-confusion-term-vs-match)
8. [Text vs Keyword Fields — The Duality That Confuses Everyone](#8-text-vs-keyword-fields--the-duality-that-confuses-everyone)
9. [The Inverted Index — What's Actually Happening Inside](#9-the-inverted-index--whats-actually-happening-inside)
10. [Useful Queries You'll Actually Use](#10-useful-queries-youll-actually-use)
11. [Relevance and Scoring — Why Some Results Come First](#11-relevance-and-scoring--why-some-results-come-first)
12. [Aggregations — Elasticsearch Is Also an Analytics Engine](#12-aggregations--elasticsearch-is-also-an-analytics-engine)
13. [Shards and Replicas — How Elasticsearch Scales](#13-shards-and-replicas--how-elasticsearch-scales)
14. [Real-World Use Cases](#14-real-world-use-cases)
15. [A Mini Real Search Example — Train Search in Practice](#15-a-mini-real-search-example--train-search-in-practice)
16. [Conclusion and What to Learn Next](#16-conclusion-and-what-to-learn-next)

---

## 1. Why Does Elasticsearch Even Exist?

Let's start with a problem you already understand.

Imagine you're building a train search feature. Users type in a source and destination city and you need to return matching trains. You have PostgreSQL. Easy, right? You write:

```sql
SELECT * FROM trains
WHERE source = 'Chennai'
AND destination = 'Mumbai';
```

This works. Until users start doing what users always do.

---

### Problem 1: Users type things differently

A user types `"chennai"` (lowercase). Your query fails because `'Chennai' != 'chennai'`. You fix it with `ILIKE`. Fine.

Then someone types `"Madras"` — the old name for Chennai. Your query has no idea that Madras and Chennai are the same city. You'd have to hard-code that knowledge into your SQL. Fragile. Painful.

---

### Problem 2: Typos destroy SQL searches

A user types `"Bangalre"` instead of `"Bangalore"`. Your SQL:

```sql
WHERE source LIKE '%Bangalre%'
```

Returns nothing. The user sees a broken product. In reality, Elasticsearch has a concept called **fuzziness** that handles this gracefully — it can figure out that `"Bangalre"` is probably `"Bangalore"` because only two characters are off.

---

### Problem 3: `LIKE` queries are catastrophically slow at scale

Here's a dirty secret about SQL `LIKE` queries with a leading wildcard:

```sql
WHERE train_name LIKE '%Express%'
```

That leading `%` means the database **cannot use an index**. It has to scan every single row in the table. With 10,000 trains, maybe fine. With 10 million records? Your query takes seconds. Elasticsearch, by contrast, is built from the ground up to make text searches fast — it stores data in a structure that makes search almost instant, regardless of scale.

---

### Problem 4: Ranking — who decides what's "most relevant"?

In SQL, results come back in whatever order the database feels like (usually insertion order or primary key order). But when a user searches for `"Delhi Express"`, they expect the most relevant train to appear first — not the first one that was inserted into the database.

Elasticsearch computes a **relevance score** for every result and sorts by it automatically. You get Google-style ranking for free.

---

### So why does Elasticsearch exist?

Because SQL databases are brilliant at storing and retrieving structured data, but they were never designed for search. Elasticsearch was built specifically for:

- Fast full-text search at scale
- Handling typos, synonyms, and partial matches
- Ranking results by relevance
- Real-time analytics on huge datasets

SQL is a hammer. Elasticsearch is a scalpel — designed for a very specific job, and extraordinarily good at it.

> **Real project context:** In our IRCTC project, we use PostgreSQL for storing train data authoritatively (bookings, seats, transactions), but we use Elasticsearch as the search layer. When a user searches "Mumbai to Pune", the query goes to Elasticsearch — not Postgres. Elasticsearch handles typos like "Mumbay", synonyms like "Bombay", and returns results ranked by relevance. Postgres stays in charge of the truth; Elasticsearch stays in charge of finding things.

---

## 2. What Elasticsearch Actually Is

Before we write a single query, let's build an accurate mental model.

### Elasticsearch is a search engine, not a database

This is the single most important thing to internalize. Elasticsearch is not a replacement for PostgreSQL. It is a complementary tool. You use them together — Postgres for writes and source of truth, Elasticsearch for search and reads.

Think of it like this: a library (Postgres) stores all the books. The card catalog (Elasticsearch) helps you find them instantly. You don't *replace* the library with the card catalog. They work together.

### It's document-oriented

Elasticsearch doesn't store rows and columns. It stores **JSON documents**. Every piece of data you put into Elasticsearch is a JSON object. This is liberating — you can have documents with different shapes in the same index, and you can nest objects deeply.

```json
{
  "id": 1,
  "train_name": "Chennai Mail",
  "source": "Chennai",
  "destination": "Mumbai",
  "departure_time": "08:30",
  "price": 1200.00
}
```

### It's built on Apache Lucene

Elasticsearch is not reinventing the wheel. Under the hood, it uses **Apache Lucene** — a battle-tested search library that's been around since 1999. Elasticsearch is essentially a distributed, JSON-friendly HTTP API wrapped around Lucene. Lucene does the actual heavy lifting of indexing and searching text. Elasticsearch makes it easy to use and scale.

### It's distributed by design

From day one, Elasticsearch was designed to run across multiple machines (a "cluster"). Data is split into chunks called **shards**, distributed across nodes. This means you can scale horizontally — just add more machines — rather than buying ever-bigger servers.

### It communicates over HTTP

This is wonderful. There's no special protocol or driver to learn. You talk to Elasticsearch using plain HTTP requests with JSON bodies. That means you can use `curl`, Postman, Kibana, or any HTTP library in any language. It feels very approachable.

```
GET  http://localhost:9200/trains/_search
POST http://localhost:9200/trains/_doc
PUT  http://localhost:9200/trains
```

### Key vocabulary

| Elasticsearch | SQL equivalent | Think of it as... |
|--------------|----------------|-------------------|
| Index | Table | A collection of similar documents |
| Document | Row | One JSON record |
| Field | Column | A key in the JSON object |
| Mapping | Schema | The definition of field types |
| Shard | Partition | A piece of the index |

Now let's stop talking and start doing.

---

## 3. Running Elasticsearch Locally with Docker

The fastest way to get Elasticsearch running is Docker. If you don't have Docker installed, grab it from [docker.com](https://docker.com) first.

### Start Elasticsearch

```bash
docker run -d \
  --name elasticsearch \
  -p 9200:9200 \
  -e "discovery.type=single-node" \
  -e "xpack.security.enabled=false" \
  -e "ES_JAVA_OPTS=-Xms512m -Xmx512m" \
  docker.elastic.co/elasticsearch/elasticsearch:8.13.0
```

Let's decode the flags:

- `-p 9200:9200` — Elasticsearch listens on port 9200. This maps it to your machine.
- `discovery.type=single-node` — Tells ES it's running alone (not in a cluster). Important for local development or it'll spend time looking for other nodes.
- `xpack.security.enabled=false` — Disables authentication. Do this only locally. In production, always enable security.
- `ES_JAVA_OPTS=-Xms512m -Xmx512m` — Caps memory usage at 512MB. Without this, ES will try to grab half your RAM.

> **In our IRCTC project**, this is almost exactly what the `docker-compose.yml` does. The only difference is it's part of a multi-container setup, so ES communicates over an internal Docker network instead of localhost.

### Check if it's alive

```bash
curl http://localhost:9200
```

**Expected output:**

```json
{
  "name" : "a3f2b1c",
  "cluster_name" : "docker-cluster",
  "version" : {
    "number" : "8.13.0",
    ...
  },
  "tagline" : "You Know, for Search"
}
```

*"You Know, for Search"* — that's the official tagline, and it's been there since version 0.4. A little cheeky.

Now check cluster health:

```bash
curl http://localhost:9200/_cluster/health?pretty
```

**Output:**

```json
{
  "cluster_name" : "docker-cluster",
  "status" : "green",
  "number_of_nodes" : 1,
  "active_shards" : 0
}
```

`status: "green"` means everything is happy. You might see `"yellow"` on a single-node setup after creating indexes — that's fine locally. It means replicas can't be assigned (you'd need multiple nodes for that), but the data is fine.

You're ready. Let's build something.

---

## 4. Creating Your First Index and Document

Let's start simple. We'll create an index called `books` and put some documents in it.

### Create an index

```bash
curl -X PUT http://localhost:9200/books \
  -H 'Content-Type: application/json' \
  -d '{
    "mappings": {
      "properties": {
        "title":  { "type": "text" },
        "author": { "type": "keyword" },
        "genre":  { "type": "keyword" },
        "year":   { "type": "integer" },
        "rating": { "type": "float" }
      }
    }
  }'
```

**Output:**

```json
{
  "acknowledged": true,
  "shards_acknowledged": true,
  "index": "books"
}
```

`acknowledged: true` means Elasticsearch created the index. 

### Add your first document

```bash
curl -X POST http://localhost:9200/books/_doc/1 \
  -H 'Content-Type: application/json' \
  -d '{
    "title": "The Hitchhiker'\''s Guide to the Galaxy",
    "author": "Douglas Adams",
    "genre": "Science Fiction",
    "year": 1979,
    "rating": 4.8
  }'
```

**Output:**

```json
{
  "_index": "books",
  "_id": "1",
  "_version": 1,
  "result": "created",
  "_shards": { "total": 2, "successful": 1 }
}
```

Notice the response includes `_id: "1"` — that's the document ID we specified. If you don't specify an ID, Elasticsearch will generate a random one.

### Add a few more books

```bash
curl -X POST http://localhost:9200/books/_doc/2 \
  -H 'Content-Type: application/json' \
  -d '{
    "title": "Atomic Habits",
    "author": "James Clear",
    "genre": "Self Help",
    "year": 2018,
    "rating": 4.7
  }'

curl -X POST http://localhost:9200/books/_doc/3 \
  -H 'Content-Type: application/json' \
  -d '{
    "title": "The Power of Atomic Thinking",
    "author": "Various Authors",
    "genre": "Self Help",
    "year": 2021,
    "rating": 4.1
  }'

curl -X POST http://localhost:9200/books/_doc/4 \
  -H 'Content-Type: application/json' \
  -d '{
    "title": "Dune",
    "author": "Frank Herbert",
    "genre": "Science Fiction",
    "year": 1965,
    "rating": 4.9
  }'
```

### Fetch a document by ID

```bash
curl http://localhost:9200/books/_doc/1
```

**Output:**

```json
{
  "_index": "books",
  "_id": "1",
  "_version": 1,
  "_source": {
    "title": "The Hitchhiker's Guide to the Galaxy",
    "author": "Douglas Adams",
    "genre": "Science Fiction",
    "year": 1979,
    "rating": 4.8
  }
}
```

The `_source` field contains your original document exactly as you stored it. Elasticsearch preserves it.

---

## 5. Understanding Indexes and Documents

Let's pause here and make sure the concepts are solid before we search.

### The SQL mental model translation

If you're coming from SQL, here's the translation:

```
SQL Database   →  Elasticsearch Cluster
SQL Table      →  Elasticsearch Index
SQL Row        →  Elasticsearch Document
SQL Column     →  Document Field
CREATE TABLE   →  PUT /index_name (with mappings)
INSERT INTO    →  POST /index_name/_doc
SELECT * WHERE →  GET /index_name/_search
```

But here's where it diverges: in SQL, every row in a table must have the same columns. In Elasticsearch, documents in the same index can have different fields. Document 1 might have a `"subtitle"` field, document 2 might not — Elasticsearch handles this gracefully.

### What's a mapping?

A mapping is like a schema. It tells Elasticsearch what type each field is. When you defined:

```json
"title":  { "type": "text" },
"author": { "type": "keyword" }
```

...you were saying: analyze `title` for full-text search, and treat `author` as an exact value. We'll explore this difference deeply in the next two sections — it's the most important concept in Elasticsearch for beginners.

### Dynamic mapping — the double-edged sword

Here's something interesting: if you don't define a mapping and just start inserting documents, Elasticsearch will **guess** the field types automatically. Insert a document with a `"year"` field containing `2023`, and ES will map it as `long`. Insert one with `"title": "some text"`, and ES maps it as both `text` and `keyword`.

This is called **dynamic mapping**, and it's convenient but dangerous in production. Always define explicit mappings for serious projects so you control exactly how your data is analyzed and stored.

---

## 6. Your First Search — The `match` Query

Now the fun part. Let's search.

```bash
curl -X GET http://localhost:9200/books/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "query": {
      "match": {
        "title": "atomic"
      }
    }
  }'
```

**Output:**

```json
{
  "hits": {
    "total": { "value": 2 },
    "hits": [
      {
        "_score": 1.2039728,
        "_source": {
          "title": "Atomic Habits",
          ...
        }
      },
      {
        "_score": 0.9985,
        "_source": {
          "title": "The Power of Atomic Thinking",
          ...
        }
      }
    ]
  }
}
```

We searched for `"atomic"` (lowercase) and got two results — both books with "Atomic" in their titles. Notice:

1. The search was **case-insensitive** — "atomic" matched "Atomic"
2. It found partial matches — we searched for one word and it found it inside a longer title
3. Results have a `_score` — a relevance score

**Why did this work?** When you indexed these documents, Elasticsearch ran the `title` field through a process called **analysis**. It broke the text into individual tokens (words), lowercased them, and stored them in an inverted index. When you searched, it did the same thing to your query — lowercased it, then looked for the token `"atomic"` in the inverted index. Found it in two documents. Returned them, ranked by score.

This is why `type: "text"` fields are powerful for search. They get analyzed.

Now let's break something on purpose.

---

## 7. The Most Important Beginner Confusion: `term` vs `match`

This is the section that saves you hours of debugging. Read it carefully.

### The Experiment

Let's search for books with the title containing "Atomic" using a `term` query instead of `match`:

```bash
curl -X GET http://localhost:9200/books/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "query": {
      "term": {
        "title": "Atomic"
      }
    }
  }'
```

**Output:**

```json
{
  "hits": {
    "total": { "value": 0 },
    "hits": []
  }
}
```

Zero results. We have books with "Atomic" right there in the title. Why?

Let's try with lowercase:

```bash
curl -X GET http://localhost:9200/books/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "query": {
      "term": {
        "title": "atomic"
      }
    }
  }'
```

**Output:**

```json
{
  "hits": {
    "total": { "value": 0 },
    "hits": []
  }
}
```

Still nothing! This confused me deeply the first time. Let me explain exactly what's happening.

### The Explanation: Tokenization

When Elasticsearch indexes a `text` field, it runs the value through an **analyzer**. The default analyzer (called the `standard` analyzer) does three things:

1. **Tokenizes**: Splits text into individual words
2. **Lowercases**: Converts everything to lowercase
3. **Removes common words**: Things like "the", "a", "is" (called stopwords)

So `"Atomic Habits"` becomes two tokens stored in the index: `["atomic", "habits"]`.

The capital "A" is gone. The phrase is gone. Only individual lowercase tokens exist.

Now, the `term` query is **exact match against the stored token**. When you search `term: "Atomic"` (capital A), it looks for the token `"Atomic"` in the index — but that token doesn't exist! Only `"atomic"` exists. So you get zero results.

When you try `term: "atomic"` (lowercase), you might expect it to work — but `text` fields don't support `term` queries reliably because `term` is designed for **keyword** fields (which we'll cover next), not analyzed text fields.

### The Mental Model

Think of it this way:

```
WHAT YOU STORE:    "Atomic Habits"
WHAT ES INDEXES:   ["atomic", "habits"]  ← lowercased, split tokens
TERM QUERY LOOKS FOR: "Atomic"           ← can't find it! Wrong case, no token.
MATCH QUERY LOOKS FOR: ["atomic"]        ← analyzes your query first, finds it!
```

The key insight: **`match` query runs your search term through the same analyzer before searching. `term` query does not.**

`match` → "I'll analyze your query before searching. Use me for `text` fields."  
`term` → "I'll search for your exact value, no analysis. Use me for `keyword` fields."

### When to use which

| Query | Use for | Example |
|-------|---------|---------|
| `match` | Analyzed text (titles, descriptions, content) | Searching book titles |
| `term` | Exact values (IDs, status codes, categories) | Filtering by `genre: "Science Fiction"` |

### Let's prove it — using `term` correctly on a keyword field

```bash
curl -X GET http://localhost:9200/books/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "query": {
      "term": {
        "genre": "Science Fiction"
      }
    }
  }'
```

**Output:**

```json
{
  "hits": {
    "total": { "value": 2 },
    "hits": [
      { "_source": { "title": "The Hitchhiker's Guide to the Galaxy", ... } },
      { "_source": { "title": "Dune", ... } }
    ]
  }
}
```

It works! Because `genre` is a `keyword` field — it stores the value exactly as-is without any analysis. `"Science Fiction"` goes in as `"Science Fiction"` and comes out exactly the same.

> **The single most common beginner mistake:** Using `term` on a `text` field. You'll get zero results and spend an hour wondering why. Now you know.

---

## 8. Text vs Keyword Fields — The Duality That Confuses Everyone

We touched on this in the previous section, but it deserves its own deep treatment because it influences almost every decision you make in Elasticsearch.

### `text` — Designed for Search

A `text` field is analyzed before indexing. It's broken into tokens, lowercased, and stored in a way that's optimized for full-text search. The original value is stored in `_source`, but Elasticsearch searches against the tokens.

**Use `text` for:** anything you'd want to search through — titles, descriptions, content, addresses.

**Limitation:** You can't sort by a `text` field, and you can't do exact-value aggregations on it. Because the stored tokens are lowercase fragments, not original values.

```bash
# This will throw an error or give wrong results
curl -X GET http://localhost:9200/books/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "sort": [{ "title": "asc" }]
  }'
```

**Error:** `Text fields are not optimised for operations that require per-document field data like aggregations and sorting`

### `keyword` — Designed for Filtering, Sorting, Aggregation

A `keyword` field is stored exactly as provided, with no analysis. Perfect for values that you want to match exactly, sort by, or group.

**Use `keyword` for:** IDs, status codes, categories, tags, email addresses, country codes — anything where exact value matters.

```bash
# Sort by author name — works because author is keyword
curl -X GET http://localhost:9200/books/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "sort": [{ "author": "asc" }],
    "query": { "match_all": {} }
  }'
```

This works perfectly because `author` is a `keyword` field.

### The `.keyword` Sub-field — Getting Both

Here's where it gets clever. Often you want both: full-text search AND exact matching on the same field. For example, you want to search book titles fuzzily AND sort results alphabetically by title.

Elasticsearch lets you define a field as both `text` and `keyword` using sub-fields:

```json
"title": {
  "type": "text",
  "fields": {
    "keyword": { "type": "keyword" }
  }
}
```

Now `title` gives you the analyzed, searchable version. And `title.keyword` gives you the exact, sortable version — same data, two different representations.

**Search by title** (fuzzy, analyzed):
```bash
"match": { "title": "atomic" }   # searches title (text)
```

**Sort by title** (exact, alphabetical):
```bash
"sort": [{ "title.keyword": "asc" }]   # sorts by title.keyword
```

> **Real project insight:** In our IRCTC train search, both `source` and `destination` fields are defined this way:
> ```json
> "source": {
>   "type": "text", "analyzer": "city_analyzer",
>   "fields": { "keyword": { "type": "keyword" } }
> }
> ```
> We use the `text` side for fuzzy search with typo tolerance, and boost the `keyword` side (`"source.keyword^5"`) when a user types a perfect exact match — giving exact matches a higher score than fuzzy matches. Smart.

---

## 9. The Inverted Index — What's Actually Happening Inside

We've been talking about how Elasticsearch makes search fast. Let's look at the mechanism that makes it possible: the **inverted index**.

### The Problem it Solves

Imagine you have 1 million book titles and want to find every book containing the word "atomic". A naive approach: check each title one by one. That's 1 million comparisons. Slow.

A better approach: build a lookup table beforehand.

### How the Inverted Index Works

Think of it like the index at the back of a textbook. You look up "photosynthesis" and the index tells you it appears on pages 42, 78, and 156. You don't read every page — you go directly to the right ones.

Elasticsearch builds exactly this, for every word in your data.

When you index these four book titles:

```
Doc 1: "The Hitchhiker's Guide to the Galaxy"
Doc 2: "Atomic Habits"
Doc 3: "The Power of Atomic Thinking"
Doc 4: "Dune"
```

The standard analyzer breaks them into tokens and builds this inverted index for the `title` field:

```
Token         →  Documents
─────────────────────────────
"hitchhiker"  →  [Doc 1]
"guide"       →  [Doc 1]
"galaxy"      →  [Doc 1]
"atomic"      →  [Doc 2, Doc 3]
"habits"      →  [Doc 2]
"power"       →  [Doc 3]
"thinking"    →  [Doc 3]
"dune"        →  [Doc 4]
```

(Words like "the", "to", "of" are stopwords — removed by the analyzer.)

Now when you search for `"atomic"`, Elasticsearch doesn't scan any documents. It goes straight to the inverted index, finds `"atomic"` → `[Doc 2, Doc 3]`, and returns those documents. One lookup. Instant.

This is why Elasticsearch is fast even with millions of documents. The heavy work happens at **index time** (when you insert data), so **search time** is a cheap lookup.

### Visualizing the Flow

```
INSERT: "Atomic Habits"
           │
           ▼
      [Analyzer]
       tokenize
       lowercase
           │
    ┌──────┴──────┐
    ▼             ▼
"atomic"       "habits"
    │             │
    ▼             ▼
Inverted Index Update:
"atomic" → [..., Doc 2]
"habits" → [..., Doc 2]

SEARCH: "atomic"
           │
           ▼
    [Same Analyzer]
    query → "atomic"
           │
           ▼
    Inverted Index Lookup:
    "atomic" → [Doc 2, Doc 3]
           │
           ▼
    Return Documents 2 & 3
```

The analyzer at index time and the analyzer at search time must match. This is why `match` works (it uses the same analyzer for both) and `term` doesn't work on text fields (it skips the search-time analysis step).

---

## 10. Useful Queries You'll Actually Use

Let's build a practical query toolkit. We'll use a product catalog as our dataset.

### Setup: Index Some Products

```bash
curl -X PUT http://localhost:9200/products \
  -H 'Content-Type: application/json' \
  -d '{
    "mappings": {
      "properties": {
        "name":        { "type": "text" },
        "category":    { "type": "keyword" },
        "brand":       { "type": "keyword" },
        "price":       { "type": "float" },
        "in_stock":    { "type": "boolean" },
        "rating":      { "type": "float" },
        "description": { "type": "text" }
      }
    }
  }'
```

Add some products:

```bash
# Laptop
curl -X POST http://localhost:9200/products/_doc/1 -H 'Content-Type: application/json' -d '{"name": "Dell XPS 15 Laptop", "category": "Electronics", "brand": "Dell", "price": 89999, "in_stock": true, "rating": 4.5, "description": "Powerful laptop for developers"}'

# Phone
curl -X POST http://localhost:9200/products/_doc/2 -H 'Content-Type: application/json' -d '{"name": "Samsung Galaxy S24", "category": "Electronics", "brand": "Samsung", "price": 74999, "in_stock": true, "rating": 4.3, "description": "Flagship Android smartphone"}'

# Headphones
curl -X POST http://localhost:9200/products/_doc/3 -H 'Content-Type: application/json' -d '{"name": "Sony WH-1000XM5 Headphones", "category": "Electronics", "brand": "Sony", "price": 29999, "in_stock": false, "rating": 4.8, "description": "Industry leading noise cancelling headphones"}'

# Book
curl -X POST http://localhost:9200/products/_doc/4 -H 'Content-Type: application/json' -d '{"name": "Clean Code", "category": "Books", "brand": "Pearson", "price": 899, "in_stock": true, "rating": 4.6, "description": "A handbook of agile software craftsmanship"}'

# Keyboard
curl -X POST http://localhost:9200/products/_doc/5 -H 'Content-Type: application/json' -d '{"name": "Keychron K2 Mechanical Keyboard", "category": "Electronics", "brand": "Keychron", "price": 7999, "in_stock": true, "rating": 4.7, "description": "Compact wireless mechanical keyboard"}'
```

---

### Query 1: `match` — Full-Text Search

The workhorse query. Analyzes your input and searches.

```bash
curl -X GET http://localhost:9200/products/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "query": {
      "match": {
        "name": "laptop developer"
      }
    }
  }'
```

This searches for documents containing either "laptop" or "developer". Documents matching both score higher.

---

### Query 2: `term` — Exact Value Match

Use for filtering by exact values.

```bash
curl -X GET http://localhost:9200/products/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "query": {
      "term": {
        "category": "Electronics"
      }
    }
  }'
```

Returns only Electronics. Case-sensitive and exact — `"electronics"` would return nothing.

---

### Query 3: `range` — Numeric or Date Ranges

```bash
curl -X GET http://localhost:9200/products/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "query": {
      "range": {
        "price": {
          "gte": 5000,
          "lte": 50000
        }
      }
    }
  }'
```

`gte` = greater than or equal. `lte` = less than or equal. Also available: `gt` and `lt`.

**Output:** Samsung Galaxy S24, Sony headphones, Keychron keyboard — all priced between ₹5,000 and ₹50,000.

---

### Query 4: `bool` — Combine Multiple Conditions

This is the most powerful query type. Think of it as `WHERE` with `AND`, `OR`, and `NOT`.

```bash
curl -X GET http://localhost:9200/products/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "query": {
      "bool": {
        "must": [
          { "term": { "category": "Electronics" } },
          { "term": { "in_stock": true } }
        ],
        "should": [
          { "match": { "name": "laptop" } },
          { "match": { "name": "keyboard" } }
        ],
        "must_not": [
          { "range": { "price": { "gt": 80000 } } }
        ],
        "filter": [
          { "range": { "rating": { "gte": 4.5 } } }
        ]
      }
    }
  }'
```

**Decoding `bool` clauses:**

| Clause | SQL equivalent | Effect on score |
|--------|---------------|-----------------|
| `must` | AND | Required, affects score |
| `should` | OR | Optional, boosts score if matched |
| `must_not` | NOT | Excluded, no effect on score |
| `filter` | AND (strict) | Required, does NOT affect score |

**The `filter` vs `must` difference is subtle but important:**
- `must` affects the relevance score — matching a `must` clause makes a document score higher
- `filter` is a yes/no gate — a document either passes or it doesn't, and it doesn't get extra score points

Use `filter` for things like "must be in stock" or "must be in price range" — these are hard requirements, not relevance factors. Use `must` for actual search terms where relevance matters.

Bonus: `filter` clauses are **cached** by Elasticsearch, making repeated filter queries very fast.

---

### Query 5: `multi_match` — Search Across Multiple Fields

```bash
curl -X GET http://localhost:9200/products/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "query": {
      "multi_match": {
        "query": "noise cancelling wireless",
        "fields": ["name^2", "description"],
        "type": "best_fields"
      }
    }
  }'
```

The `^2` means "if this term is found in `name`, double the score". This lets you express: "a match in the title is more important than a match in the description."

---

### Query 6: Fuzzy Search (Handling Typos)

```bash
curl -X GET http://localhost:9200/products/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "query": {
      "match": {
        "name": {
          "query": "labtop",
          "fuzziness": "AUTO"
        }
      }
    }
  }'
```

Even though we searched for `"labtop"` (a typo), Elasticsearch finds the Dell XPS laptop.

`fuzziness: "AUTO"` means: for short words (1-2 chars), no fuzziness. For medium words (3-5 chars), allow 1 edit. For longer words (6+), allow 2 edits. An "edit" is one character insertion, deletion, substitution, or transposition.

> **In our IRCTC project**, we use `fuzziness: "AUTO"` on the `source` and `destination` fields. If a user types `"Bangalre"` instead of `"Bangalore"`, the search still works. This is one of the most user-friendly features of Elasticsearch.

---

## 11. Relevance and Scoring — Why Some Results Come First

You've noticed that search results have a `_score` field. Let's understand what it means and why it matters.

### What is a score?

A score is a floating-point number that represents how relevant a document is to a particular query. Higher score = more relevant = appears earlier in results.

Elasticsearch uses an algorithm called **BM25** (Best Match 25) by default. BM25 considers:

1. **Term Frequency (TF):** How many times does the search term appear in the document? A document mentioning "atomic" five times is probably more about "atomic" than one mentioning it once.

2. **Inverse Document Frequency (IDF):** How rare is the search term across all documents? If "atomic" appears in 90% of your documents, it's not a very useful signal. If it appears in 5%, then a document containing it is probably very specifically about it.

3. **Field Length Norm:** A match in a short title (`"Atomic Habits"`) is more significant than a match in a long description paragraph. Shorter fields score higher per match.

### Experiment: See Scores in Action

```bash
curl -X GET http://localhost:9200/books/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "query": {
      "match": {
        "title": "atomic habits thinking"
      }
    },
    "explain": true
  }'
```

Adding `"explain": true` gives you a detailed breakdown of how each score was calculated. It's verbose, but fascinating if you want to understand why result A scored higher than result B.

### Boosting — Control Relevance Manually

You can explicitly boost certain fields or certain matches:

```bash
"multi_match": {
  "query": "bangalore mumbai",
  "fields": ["source^3", "source.keyword^5", "destination^3", "destination.keyword^5"]
}
```

The `^5` on `source.keyword` means: if the user's search exactly matches the keyword field, give that document 5x the score boost compared to a regular field match. Exact matches are more trustworthy than fuzzy matches, so they deserve to rank higher.

> **In our IRCTC project**, we do exactly this. A user typing "Bangalore" perfectly gets exact-match results boosted to the top, while typo-corrected fuzzy matches appear below. The result is a search experience that feels intelligent.

### Scoring Doesn't Apply in `filter` Clauses

A subtle but important point: when you use `bool.filter` or `bool.must_not`, those clauses don't contribute to the score. They just gate documents in or out. This is why you should put hard requirements (in stock, price range, date range) in `filter`, not `must`. Cleaner intent, faster execution (filters are cached), and scores that only reflect actual relevance.

---

## 12. Aggregations — Elasticsearch Is Also an Analytics Engine

Most people think of Elasticsearch as just a search tool. But it's also a surprisingly powerful analytics engine. Aggregations let you compute statistics and summaries over your data.

Think of aggregations as `GROUP BY` in SQL, but much more powerful.

### Count by Category

```bash
curl -X GET http://localhost:9200/products/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "size": 0,
    "aggs": {
      "products_by_category": {
        "terms": {
          "field": "category"
        }
      }
    }
  }'
```

**Output:**

```json
{
  "aggregations": {
    "products_by_category": {
      "buckets": [
        { "key": "Electronics", "doc_count": 4 },
        { "key": "Books",       "doc_count": 1 }
      ]
    }
  }
}
```

`size: 0` means "don't return any search hits, just the aggregation results." 

This is the equivalent of:
```sql
SELECT category, COUNT(*) FROM products GROUP BY category;
```

### Average Price by Category

```bash
curl -X GET http://localhost:9200/products/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "size": 0,
    "aggs": {
      "by_category": {
        "terms": { "field": "category" },
        "aggs": {
          "avg_price": {
            "avg": { "field": "price" }
          },
          "max_price": {
            "max": { "field": "price" }
          }
        }
      }
    }
  }'
```

**Output:**

```json
{
  "aggregations": {
    "by_category": {
      "buckets": [
        {
          "key": "Electronics",
          "doc_count": 4,
          "avg_price": { "value": 50749.0 },
          "max_price": { "value": 89999.0 }
        },
        {
          "key": "Books",
          "doc_count": 1,
          "avg_price": { "value": 899.0 },
          "max_price": { "value": 899.0 }
        }
      ]
    }
  }
}
```

This is nested aggregation — grouping by category, then computing stats within each group. The SQL equivalent:

```sql
SELECT category, AVG(price), MAX(price)
FROM products
GROUP BY category;
```

### Price Range Histogram

```bash
curl -X GET http://localhost:9200/products/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "size": 0,
    "aggs": {
      "price_ranges": {
        "range": {
          "field": "price",
          "ranges": [
            { "to": 5000 },
            { "from": 5000, "to": 30000 },
            { "from": 30000 }
          ]
        }
      }
    }
  }'
```

This gives you a distribution of products across price buckets — perfect for building "Filter by Price" UI components.

### Aggregations + Search Combined

The real power: apply aggregations on filtered search results.

```bash
curl -X GET http://localhost:9200/products/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "query": {
      "bool": {
        "filter": [
          { "term": { "in_stock": true } }
        ]
      }
    },
    "aggs": {
      "avg_rating_in_stock": {
        "avg": { "field": "rating" }
      }
    }
  }'
```

"What is the average rating of all in-stock products?" In one request.

Aggregations are why Elasticsearch powers real-time analytics dashboards, business intelligence tools, and the log analytics platform Kibana. You can run complex statistical queries on billions of log entries in seconds.

---

## 13. Shards and Replicas — How Elasticsearch Scales

You've heard these terms. Let's demystify them with an analogy.

### The Pizza Shop Analogy

Imagine you run a pizza shop with a single oven. As orders grow, the oven can't keep up. You have two options:

**Option A (Vertical scaling):** Buy a bigger oven. This works up to a point, but ovens don't scale infinitely, and a really big oven is expensive and fragile.

**Option B (Horizontal scaling):** Open more ovens (or even more shops). Each oven handles a subset of orders. This scales almost limitlessly and is resilient — if one oven breaks, the others keep working.

Elasticsearch chooses Option B. This is what **shards** and **replicas** enable.

### Shards — Dividing the Data

A shard is a self-contained piece of an index. When you create an index, Elasticsearch splits it into N shards (default is 1 in ES 8.x). Each shard is a complete, independent Lucene index.

When you index a document, Elasticsearch calculates which shard it belongs to:

```
shard = hash(document_id) % number_of_primary_shards
```

When you search, Elasticsearch queries all shards in parallel and merges the results. This is why adding more shards (and more nodes to hold them) makes both indexing and search scale horizontally.

```
Index: trains (3 shards)
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│   Shard 0   │  │   Shard 1   │  │   Shard 2   │
│  Trains     │  │  Trains     │  │  Trains     │
│  1, 4, 7   │  │  2, 5, 8   │  │  3, 6, 9   │
└─────────────┘  └─────────────┘  └─────────────┘
     Node A            Node B            Node C
```

A search query hits all three shards simultaneously, each node searches its local shard, results come back and are merged. Fast.

### Replicas — Backup and Extra Read Capacity

A replica is a copy of a shard. If you set `number_of_replicas: 1`, every shard gets one copy. On a three-node cluster:

```
Primary Shards:   Shard 0 (Node A), Shard 1 (Node B), Shard 2 (Node C)
Replica Shards:   Shard 0 copy (Node B), Shard 1 copy (Node C), Shard 2 copy (Node A)
```

Replicas serve two purposes:

1. **Resilience:** If Node A dies, its replica (on Node B) takes over. No data loss, no downtime.
2. **Read throughput:** Search queries can be served by either primary or replica shards, effectively doubling your search capacity.

### Why "yellow" status on single node?

When you run Elasticsearch locally with one node and create an index with replicas, you'll see `status: "yellow"`. This is because Elasticsearch can't place a replica on the same node as its primary (that defeats the purpose). It's waiting for another node to appear. Functionally fine for local dev; in production, run at least 2 nodes.

### Practical advice for beginners

- For local development: 1 shard, 0 replicas. Keep it simple.
- For production: Start with 1-3 shards per index, 1-2 replicas. You can always add replicas dynamically; primary shard count is fixed at index creation time.
- A rule of thumb: each shard should be between 10GB and 50GB. Split accordingly.

> **In our IRCTC project**, we run a single-node Elasticsearch in Docker for development. The `trains` index uses ES's defaults. In a real production IRCTC system serving millions of users, you'd run a multi-node cluster with multiple shards and replicas.

---

## 14. Real-World Elasticsearch Use Cases

### 1. E-commerce Search

The classic use case. A user searches for "blue running shoes under ₹3000". Elasticsearch handles:

- Full-text matching ("running shoes" → finds "athletic footwear for running")
- Fuzzy correction ("runng" → "running")
- Filters (price < 3000, category = shoes, color = blue)
- Faceted navigation (sidebar showing brand counts, size availability)
- Autocomplete suggestions as you type
- Personalized ranking based on past behavior

### 2. Log Analytics (The ELK Stack)

This might be Elasticsearch's most widespread use. Logs from thousands of servers stream into Elasticsearch via Logstash or Filebeat. Engineers then query and visualize in Kibana:

- "Show me all 500 errors in the last hour"
- "Which endpoints have average response time > 2 seconds?"
- "Alert me if error rate exceeds 5%"

Elasticsearch handles log volumes in the billions of documents per day. It's the backbone of observability for companies like Netflix, Uber, and GitHub.

### 3. Autocomplete / Type-ahead

As you type in a search box and see suggestions appear instantly — that's often Elasticsearch. It uses `completion` suggester or prefix queries on `keyword` fields to return suggestions in milliseconds.

### 4. Geospatial Search

"Find all restaurants within 5km of my location" — Elasticsearch has `geo_point` field types and `geo_distance` queries built in. Perfect for delivery apps, maps, and location-aware services.

### 5. Similar Content / Recommendation

The `more_like_this` query takes a document (or a piece of text) and finds similar documents. Used for "readers also bought", "similar articles", and content recommendation.

### 6. Our IRCTC Use Case — Train Search

In our project, Elasticsearch specifically solves these problems:

- **Synonym search:** Users type "Madras" and find trains to "Chennai" (our custom `city_analyzer` handles this with a synonym filter)
- **Typo tolerance:** "Bangalre" finds "Bangalore" trains
- **Boosted exact matches:** If you type the city name correctly, exact-match results appear above fuzzy-match results
- **Graceful fallback:** If Elasticsearch goes down, the application seamlessly falls back to PostgreSQL queries. No outage for users.

---

## 15. A Mini Real Search Example — Train Search in Practice

Let's build the actual search query from our IRCTC project from scratch, step by step.

### Step 1: Design the Index Mapping

We need a `trains` index where:
- `source` and `destination` support both fuzzy search AND exact match boosting
- City synonyms are handled (Madras = Chennai, Bombay = Mumbai)
- Typos are tolerated

```bash
curl -X PUT http://localhost:9200/trains \
  -H 'Content-Type: application/json' \
  -d '{
    "settings": {
      "analysis": {
        "filter": {
          "city_synonyms": {
            "type": "synonym",
            "synonyms": [
              "bengaluru, bengalore, bangalore",
              "mumbai, bombay",
              "chennai, madras",
              "kolkata, calcutta",
              "delhi, new delhi"
            ]
          }
        },
        "analyzer": {
          "city_analyzer": {
            "type": "custom",
            "tokenizer": "standard",
            "filter": ["lowercase", "asciifolding", "city_synonyms"]
          }
        }
      }
    },
    "mappings": {
      "properties": {
        "id":             { "type": "integer" },
        "train_number":   { "type": "keyword" },
        "train_name":     { "type": "text", "analyzer": "city_analyzer",
                            "fields": { "keyword": { "type": "keyword" } } },
        "source":         { "type": "text", "analyzer": "city_analyzer",
                            "fields": { "keyword": { "type": "keyword" } } },
        "destination":    { "type": "text", "analyzer": "city_analyzer",
                            "fields": { "keyword": { "type": "keyword" } } },
        "departure_time": { "type": "keyword" },
        "price":          { "type": "float" },
        "available_seats":{ "type": "integer" }
      }
    }
  }'
```

The `city_analyzer` applies three filters in sequence:
1. `lowercase` — "Chennai" → "chennai"
2. `asciifolding` — handles accented characters, makes "Pondichéry" → "pondichery"
3. `city_synonyms` — expands "madras" to also index as "chennai"

### Step 2: Index Some Trains

```bash
curl -X POST http://localhost:9200/trains/_doc/1 -H 'Content-Type: application/json' -d '{"id": 1, "train_number": "12163", "train_name": "Chennai Express", "source": "Chennai", "destination": "Mumbai", "departure_time": "08:30", "price": 1200.00, "available_seats": 45}'

curl -X POST http://localhost:9200/trains/_doc/2 -H 'Content-Type: application/json' -d '{"id": 2, "train_number": "22691", "train_name": "Rajdhani Express", "source": "Delhi", "destination": "Bangalore", "departure_time": "16:00", "price": 1800.00, "available_seats": 12}'

curl -X POST http://localhost:9200/trains/_doc/3 -H 'Content-Type: application/json' -d '{"id": 3, "train_number": "12028", "train_name": "Shatabdi Express", "source": "Chennai", "destination": "Bangalore", "departure_time": "06:00", "price": 750.00, "available_seats": 0}'
```

### Step 3: Search with Fuzziness and Exact-Match Boosting

```bash
curl -X GET http://localhost:9200/trains/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "query": {
      "bool": {
        "must": [
          {
            "multi_match": {
              "query": "madras",
              "fields": ["source^3", "source.keyword^5"],
              "fuzziness": "AUTO",
              "operator": "or"
            }
          },
          {
            "multi_match": {
              "query": "bombay",
              "fields": ["destination^3", "destination.keyword^5"],
              "fuzziness": "AUTO",
              "operator": "or"
            }
          }
        ]
      }
    },
    "sort": [{ "departure_time": { "order": "asc" } }],
    "size": 50
  }'
```

**What the user typed:** `source: "madras"`, `destination: "bombay"`  
**What trains exist:** source = "Chennai", destination = "Mumbai"  
**What Elasticsearch returns:** The Chennai → Mumbai train ✓

**Why it works:**
1. The `city_analyzer` at index time expanded "Chennai" to also include the token "madras" in the inverted index
2. The `city_analyzer` at search time turns "madras" into the token "madras"
3. The search for "madras" finds the "Chennai" document because the analyzer put "madras" in its token list
4. Same for "bombay" → "mumbai"

This is the synonym filter at work. It's a beautiful piece of engineering — users can search in whatever way feels natural to them.

### Step 4: Handle the Graceful Fallback

One of the smartest decisions in our project: if Elasticsearch is down, don't crash. Fall back to PostgreSQL.

```python
def _search_with_live_seats(self, source, destination, journey_date):
    client = es_client.get_es_client()
    if client is not None:
        try:
            es_trains = es_client.search_trains(client, source, destination)
            if es_trains:
                return self._patch_available_seats(es_trains, journey_date)
            return []
        except Exception as exc:
            logger.warning("ES search failed (%s) — falling back to Postgres", exc)
    
    # ES is down or errored — use Postgres directly
    return self.repo.find_trains_by_date(source, destination, journey_date)
```

This pattern — try ES first, fall back to DB on failure — is a production best practice. Your system degrades gracefully (slower, no typo tolerance) rather than going down completely. The get_es_client function itself has a 3-second timeout and returns `None` if ES can't be reached.

### Step 5: Keep Available Seats Current

Here's a subtle architectural decision: Elasticsearch documents hold an `available_seats` field, but this number goes stale the moment someone books a ticket. Elasticsearch is not your booking database.

The solution: use Elasticsearch to identify **which** trains to show (fast search, fuzzy matching), then fetch **live seat counts** from PostgreSQL (the source of truth).

```python
def _patch_available_seats(self, es_trains, journey_date):
    # Get live seat counts from Postgres for all trains
    live_trains = self.repo.find_all_by_date(journey_date)
    live_seats_map = {t["id"]: t["available_seats"] for t in live_trains}
    
    # Overwrite the stale ES seat counts with fresh Postgres values
    patched = []
    for t in es_trains:
        train = dict(t)
        if train["id"] in live_seats_map:
            train["available_seats"] = live_seats_map[train["id"]]
        patched.append(train)
    return patched
```

This is a clean separation of concerns:
- Elasticsearch: **finds** the right trains (search, ranking, fuzzy matching)
- PostgreSQL: **owns** the booking state (seats, transactions, consistency)

It's a real-world pattern used by large booking systems everywhere.

---

## 16. Conclusion and What to Learn Next

Let's look at what we've built up from scratch.

### The Core Ideas

**Elasticsearch is a search engine, not a database replacement.** It works best alongside a traditional database — use your DB for writes and source of truth, ES for search and reads.

**Analysis is everything.** When you understand that `text` fields get tokenized and lowercased, and `keyword` fields don't, 90% of beginner confusion disappears. The `term` vs `match` distinction flows naturally from that understanding.

**The inverted index is the magic.** It's why ES can search millions of documents in milliseconds. The work happens at index time, so search time is just a lookup.

**`bool` queries are your Swiss Army knife.** `must`, `should`, `must_not`, `filter` — combine them to express complex search logic clearly.

**Scoring is intelligent by default.** BM25 takes care of ranking automatically, and you can nudge it with field boosts and scoring parameters.

**Aggregations make ES an analytics engine.** Not just for search — use it to compute statistics, build dashboards, and answer business questions in real time.

**Design for failure.** Elasticsearch can go down. Build graceful fallbacks. Keep your relational database as the source of truth.

### The Mental Model to Keep

```
User types a query
      │
      ▼
Apply analyzer to query text
      │
      ▼
Look up tokens in inverted index
      │
      ▼
Collect matching documents
      │
      ▼
Apply filters (bool.filter)
      │
      ▼
Score remaining documents (BM25)
      │
      ▼
Sort by score (or custom sort)
      │
      ▼
Return results
```

Everything we've covered fits into this pipeline somewhere.

### What to Learn Next

**Custom Analyzers:** We touched on the `city_analyzer` from our project. Go deeper — explore n-gram tokenizers for autocomplete, phonetic analyzers for name matching, edge-ngram for prefix search.

**Index Aliases:** Production systems don't search against index names directly. They use aliases. This lets you rebuild an index (with new mappings) and swap it in with zero downtime.

**Index Lifecycle Management (ILM):** For time-series data (logs, events), ILM automatically rolls over, shrinks, and deletes old indices. Essential for log analytics setups.

**Kibana:** The visualization layer of the Elastic Stack. Explore your data with dashboards, create visualizations, and monitor your cluster health.

**Vector Search (kNN):** Modern Elasticsearch supports vector embeddings, enabling semantic search — find documents that are *conceptually* similar to a query, not just keyword matches. This is the foundation of AI-powered search.

**The Elastic Python Client:** We used it in our project. Go explore the official `elasticsearch-py` library — it's Pythonic, well-documented, and handles connection pooling and retries for you.

---

The best way to learn Elasticsearch is to break it. Create an index, mess with the mappings, try a `term` query on a `text` field and watch it fail, add a synonym filter, and experience that moment when a typo-ridden query somehow finds the right result. That feeling of "oh, that's how it works" is what you're after.

The experiments in this blog are a starting point. The real learning happens when you modify them, break them, and understand why they broke.

Happy searching. 🔍

---

*Built with hands-on experiments from a real IRCTC-inspired train booking system using FastAPI, PostgreSQL, and Elasticsearch 8.13.*
