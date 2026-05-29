# Understanding Elasticsearch Through Real Experiments

I want to tell you about the moment I first broke Elasticsearch.

I had just indexed train data and ran what seemed obvious — give me trains where source is `"Chennai"`. Used a `term` query. Got zero results. The data was right there. I could *see* it. But Elasticsearch returned nothing.

That one failure taught me more than an hour of docs ever did. This post is built around that style: break things, understand why, move on smarter.

---

## Why Not Just Use SQL?

You probably already have Postgres. So why bother with Elasticsearch at all?

Try building a train search in SQL. Someone types `"Bangalre"` instead of `"Bangalore"`. SQL returns nothing — it doesn't know about typos. Someone types `"Madras"` (old name for Chennai). Again, nothing, unless you hardcode every synonym. And `LIKE '%express%'` with a leading wildcard? Full table scan. Unusable at scale.

Elasticsearch solves exactly these problems: typo tolerance, synonyms, full-text search, and relevance ranking — all out of the box.

> SQL is for storing and retrieving structured data. Elasticsearch is for *finding* things. Use both together — Postgres as your source of truth, Elasticsearch as your search layer.

---

## Running It Locally

```bash
docker run -d --name elasticsearch -p 9200:9200 \
  -e "discovery.type=single-node" \
  -e "xpack.security.enabled=false" \
  -e "ES_JAVA_OPTS=-Xms512m -Xmx512m" \
  docker.elastic.co/elasticsearch/elasticsearch:8.13.0
```

Check it's alive:
```bash
curl http://localhost:9200
# "tagline": "You Know, for Search"
```

---

## Indexing Your First Documents

Create an index (think: a table, but for JSON documents):

```bash
curl -X PUT http://localhost:9200/books \
  -H 'Content-Type: application/json' \
  -d '{
    "mappings": {
      "properties": {
        "title":  { "type": "text" },
        "author": { "type": "keyword" },
        "genre":  { "type": "keyword" },
        "rating": { "type": "float" }
      }
    }
  }'
```

Add some books:

```bash
curl -X POST http://localhost:9200/books/_doc/1 \
  -H 'Content-Type: application/json' \
  -d '{"title": "Atomic Habits", "author": "James Clear", "genre": "Self Help", "rating": 4.7}'

curl -X POST http://localhost:9200/books/_doc/2 \
  -H 'Content-Type: application/json' \
  -d '{"title": "The Power of Atomic Thinking", "author": "Various", "genre": "Self Help", "rating": 4.1}'

curl -X POST http://localhost:9200/books/_doc/3 \
  -H 'Content-Type: application/json' \
  -d '{"title": "Dune", "author": "Frank Herbert", "genre": "Sci-Fi", "rating": 4.9}'
```

Quick SQL → Elasticsearch translation:

| SQL | Elasticsearch |
|-----|--------------|
| Table | Index |
| Row | Document |
| Column | Field |
| Schema | Mapping |

---

## The Failure That Teaches Everything

Now let me recreate that mistake I mentioned. Search for books with "Atomic" in the title using a `term` query:

```bash
curl -X GET http://localhost:9200/books/_search \
  -H 'Content-Type: application/json' \
  -d '{"query": {"term": {"title": "Atomic"}}}'

# Result: 0 hits
```

Try lowercase:

```bash
# Result: still 0 hits
```

The data is there. Why nothing?

When Elasticsearch indexes a `text` field, it runs it through an **analyzer**. The standard analyzer breaks text into tokens and lowercases everything. So `"Atomic Habits"` gets stored as two tokens: `["atomic", "habits"]`. Capital A is gone. The original phrase is gone.

The `term` query does **no analysis** — it looks for the exact string you pass. `"Atomic"` doesn't exist in the index. Neither does `"atomic"` (as a term query on a text field). Zero results.

Now use `match` instead:

```bash
curl -X GET http://localhost:9200/books/_search \
  -H 'Content-Type: application/json' \
  -d '{"query": {"match": {"title": "atomic"}}}'

# Result: 2 hits — Atomic Habits and The Power of Atomic Thinking ✓
```

`match` runs your query through the same analyzer first. `"atomic"` → token `"atomic"` → finds both books.

**The rule:** `match` for text fields (analyzed search). `term` for keyword fields (exact match).

```bash
# This works — genre is a keyword field, stored exactly as-is
curl -X GET http://localhost:9200/books/_search \
  -d '{"query": {"term": {"genre": "Self Help"}}}'
```

---

## text vs keyword — The Field Type That Changes Everything

This is the single most important concept for beginners.

**`text`** — analyzed before indexing. Broken into tokens, lowercased. Great for search. Can't sort or aggregate on it.

**`keyword`** — stored exactly as-is. Great for filtering, sorting, grouping. `term` queries work perfectly here.

Often you want both on the same field. Elasticsearch handles this with sub-fields:

```json
"source": {
  "type": "text",
  "fields": { "keyword": { "type": "keyword" } }
}
```

Now `source` is searchable (fuzzy, analyzed), and `source.keyword` is sortable and filterable (exact). Same data, two representations.

In our IRCTC project, every city field is defined this way. We search against `source` (text) and boost exact matches from `source.keyword` — so if you spell the city perfectly, your result ranks higher than a fuzzy-corrected one.

---

## How Elasticsearch Actually Finds Things — The Inverted Index

Imagine the index at the back of a textbook. You look up "photosynthesis" and it says: pages 42, 78, 156. You go straight there instead of reading every page.

Elasticsearch builds exactly this for your data:

```
Token         →  Documents
──────────────────────────
"atomic"      →  [Doc 1, Doc 2]
"habits"      →  [Doc 1]
"dune"        →  [Doc 3]
"power"       →  [Doc 2]
```

Search for `"atomic"` → one lookup → instantly know it's in Doc 1 and Doc 2. No scanning. This is why Elasticsearch is fast even at millions of documents — the heavy work happens at index time, search is just a lookup.

---

## Queries You'll Actually Use

**`bool` query** is the workhorse. Think of it as SQL's `WHERE` with `AND`, `OR`, `NOT`:

```bash
curl -X GET http://localhost:9200/books/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "query": {
      "bool": {
        "must":     [{ "match":  { "title": "atomic" } }],
        "filter":   [{ "term":   { "genre": "Self Help" } }],
        "must_not": [{ "range":  { "rating": { "lt": 4.0 } } }]
      }
    }
  }'
```

| Clause | Meaning | Affects score? |
|--------|---------|---------------|
| `must` | Must match (like AND) | Yes |
| `filter` | Must match, hard gate | No — but faster, cached |
| `must_not` | Must not match (like NOT) | No |
| `should` | Nice to have (like OR) | Yes, boosts score |

**Fuzzy search** — handles typos automatically:

```bash
"match": { "title": { "query": "atomik", "fuzziness": "AUTO" } }
# Finds "Atomic Habits" despite the typo
```

**Range** — for numbers and dates:

```bash
"range": { "rating": { "gte": 4.5 } }
```

---

## A Real Example — Train Search with Synonyms

Here's the actual search query from our IRCTC project. We needed to handle: typos, city synonyms (Madras = Chennai, Bombay = Mumbai), and boost exact matches over fuzzy ones.

First, the index mapping with a custom analyzer:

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
              "chennai, madras",
              "mumbai, bombay",
              "bangalore, bengaluru"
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
        "source":      { "type": "text", "analyzer": "city_analyzer",
                         "fields": { "keyword": { "type": "keyword" } } },
        "destination": { "type": "text", "analyzer": "city_analyzer",
                         "fields": { "keyword": { "type": "keyword" } } },
        "price":       { "type": "float" },
        "available_seats": { "type": "integer" }
      }
    }
  }'
```

The `city_analyzer` does three things in order: lowercase → strip accents (asciifolding) → expand synonyms. So when you index `"Chennai"`, Elasticsearch also stores the token `"madras"`. A search for "Madras" finds Chennai trains. No hardcoding anywhere.

The search query:

```bash
{
  "query": {
    "bool": {
      "must": [
        {
          "multi_match": {
            "query": "madras",
            "fields": ["source^3", "source.keyword^5"],
            "fuzziness": "AUTO"
          }
        },
        {
          "multi_match": {
            "query": "bombay",
            "fields": ["destination^3", "destination.keyword^5"],
            "fuzziness": "AUTO"
          }
        }
      ]
    }
  }
}
```

User types `"madras"` → `"bombay"`. Trains stored as `"Chennai"` → `"Mumbai"`. Still works. The `^5` boost on keyword fields means exact matches rank above fuzzy matches.

One more thing we did — Elasticsearch holds a snapshot of `available_seats`, but that goes stale the moment someone books. So we use ES to *find* the trains, then overwrite seat counts with live values from Postgres:

```python
es_trains = es_client.search_trains(client, source, destination)
live_seats = {t["id"]: t["available_seats"] for t in repo.find_all_by_date(date)}

for train in es_trains:
    train["available_seats"] = live_seats.get(train["id"], 0)
```

ES finds. Postgres owns the truth. Clean separation.

And if ES goes down? We fall back to a basic Postgres query silently. Users get slower, less fuzzy search — but the app stays up.

---

## The One Architecture Lesson

Elasticsearch is not a database. Don't use it as one. It's a search layer that sits in front of your real database.

Write to Postgres. Sync to Elasticsearch. Search via Elasticsearch. Fall back to Postgres if ES is down.

That's the whole pattern. Everything else is details.

---

## What to Explore Next

- **Custom analyzers** — n-gram tokenizers for autocomplete, phonetic analyzers for name matching
- **Aggregations** — group, count, average over millions of docs in milliseconds (think real-time dashboards)
- **Index aliases** — swap indexes with zero downtime when you change mappings
- **Vector search (kNN)** — semantic search using embeddings; the future of search

The best next step: take whatever project you're working on, identify one search feature that feels clunky in SQL, and try replacing it with Elasticsearch. The "aha" moment comes from doing, not reading.

---

*Written while building an IRCTC-style train booking system with FastAPI, PostgreSQL, and Elasticsearch 8.13.*
