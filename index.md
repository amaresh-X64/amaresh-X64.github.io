# Understanding Elasticsearch Through Real Experiments

I want to tell you about the moment I first broke Elasticsearch.

I had just indexed train data and ran what seemed obvious — give me trains where source is `"Chennai"`. Used a `term` query. Got zero results. The data was right there. I could *see* it. But Elasticsearch returned nothing.

That one failure taught me more than an hour of docs ever did. This post is built around that style: break things, understand why, move on smarter.

---

## Why Not Just Use SQL?

You probably already have Postgres. So why bother?

Try building a people search in SQL. You want to find your friend **Amaresh Mandavilli**. You type `"amaresh"` — SQL won't match `"Amaresh"` unless you add `ILIKE`. Fine. Then someone searches `"Amresh"` — a typo. SQL returns nothing. Then someone searches `"Mandavilli"` but spells it `"Mandavili"` (one `l`). Again, nothing.

And `LIKE '%Mandavilli%'` with a leading wildcard? Full table scan. Unusable at scale.

Elasticsearch solves all of this: typo tolerance, case-insensitive search, relevance ranking — out of the box.

> SQL is for storing and retrieving structured data. Elasticsearch is for *finding* things. Use both together.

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

Let's build a simple user directory. Create the index:

```bash
curl -X PUT http://localhost:9200/users \
  -H 'Content-Type: application/json' \
  -d '{
    "mappings": {
      "properties": {
        "name":       { "type": "text" },
        "username":   { "type": "keyword" },
        "city":       { "type": "keyword" },
        "role":       { "type": "keyword" }
      }
    }
  }'
```

Add some people:

```bash
curl -X POST http://localhost:9200/users/_doc/1 \
  -d '{"name": "Amaresh Mandavilli", "username": "amaresh_m", "city": "Hyderabad", "role": "backend"}'

curl -X POST http://localhost:9200/users/_doc/2 \
  -d '{"name": "Akhilesh Mandavilli", "username": "akhilesh_m", "city": "Hyderabad", "role": "fullstack"}'

curl -X POST http://localhost:9200/users/_doc/3 \
  -d '{"name": "Likhith Arigela", "username": "likhith_a", "city": "Bangalore", "role": "backend"}'

curl -X POST http://localhost:9200/users/_doc/4 \
  -d '{"name": "Srikkanth S", "username": "srikkanth_s", "city": "Chennai", "role": "devops"}'

curl -X POST http://localhost:9200/users/_doc/5 \
  -d '{"name": "Srinivas M", "username": "srinivas_m", "city": "Chennai", "role": "backend"}'
```

Quick SQL → Elasticsearch mapping:

| SQL | Elasticsearch |
|-----|--------------|
| Table | Index |
| Row | Document |
| Column | Field |
| Schema | Mapping |

---

## The Failure That Teaches Everything

Now let me recreate that mistake. You want to find **Amaresh**. Seems straightforward — use a `term` query on the `name` field:

```bash
curl -X GET http://localhost:9200/users/_search \
  -H 'Content-Type: application/json' \
  -d '{"query": {"term": {"name": "Amaresh"}}}'

# Result: 0 hits
```

Try lowercase just in case:

```bash
curl -X GET http://localhost:9200/users/_search \
  -d '{"query": {"term": {"name": "amaresh"}}}'

# Result: still 0 hits
```

Amaresh is literally in the database. Why is Elasticsearch hiding him?

When Elasticsearch indexes a `text` field, it runs it through an **analyzer**. The standard analyzer tokenizes and lowercases everything. So `"Amaresh Mandavilli"` gets stored as two tokens: `["amaresh", "mandavilli"]`. The original string is gone from the search index — only the tokens remain.

The `term` query does **zero analysis**. It looks for the exact raw string you pass. `"Amaresh"` (capital A) doesn't exist as a token. `"amaresh"` in a term query on a text field also won't work reliably. Either way — zero hits.

Use `match` instead:

```bash
curl -X GET http://localhost:9200/users/_search \
  -H 'Content-Type: application/json' \
  -d '{"query": {"match": {"name": "Amaresh"}}}'

# Result: Amaresh Mandavilli ✓
```

`match` runs your query through the same analyzer before searching. `"Amaresh"` → token `"amaresh"` → finds the document.

Now search by last name — this time both Mandavillis should show up:

```bash
curl -X GET http://localhost:9200/users/_search \
  -d '{"query": {"match": {"name": "Mandavilli"}}}'

# Result: Amaresh Mandavilli, Akhilesh Mandavilli ✓
```

**The rule that saves you hours:** `match` for `text` fields. `term` for `keyword` fields.

```bash
# This works — role is keyword, stored exactly as-is
curl -X GET http://localhost:9200/users/_search \
  -d '{"query": {"term": {"role": "backend"}}}'

# Returns: Amaresh, Likhith, Srinivas ✓
```

---

## text vs keyword — One Concept, All the Confusion

**`text`** — analyzed before indexing. Gets tokenized, lowercased. Perfect for search. You can't sort or aggregate on it because the stored value is fragments, not the original string.

**`keyword`** — stored exactly as-is. Perfect for filtering, sorting, grouping. What you put in is what you get out.

Sometimes you want both on the same field. Say you want to search people by city name fuzzily, but also group users by city for analytics. You can have both with sub-fields:

```json
"city": {
  "type": "text",
  "fields": { "keyword": { "type": "keyword" } }
}
```

Now `city` handles fuzzy search, `city.keyword` handles exact aggregations. Same data, two representations.

---

## How Elasticsearch Actually Finds Things

Imagine the index at the back of a textbook — you look up "recursion" and it says: pages 42, 87, 156. You go straight there instead of reading every page.

Elasticsearch builds exactly this, called an **inverted index**:

```
Token          →  Documents
───────────────────────────────────────
"amaresh"      →  [Doc 1]
"akhilesh"     →  [Doc 2]
"mandavilli"   →  [Doc 1, Doc 2]
"likhith"      →  [Doc 3]
"arigela"      →  [Doc 3]
"srikkanth"    →  [Doc 4]
"srinivas"     →  [Doc 5]
```

Search for `"mandavilli"` → one lookup → instantly Doc 1 and Doc 2. No scanning rows. This is why Elasticsearch is fast even with millions of documents — the work happens at index time, search time is just a dictionary lookup.

---

## Queries You'll Actually Use

**`bool` query** is the workhorse — SQL's `WHERE` with `AND`, `OR`, `NOT`:

```bash
curl -X GET http://localhost:9200/users/_search \
  -H 'Content-Type: application/json' \
  -d '{
    "query": {
      "bool": {
        "must":   [{ "match": { "name": "Srinivas" } }],
        "filter": [{ "term":  { "city": "Chennai" } }]
      }
    }
  }'
# Returns: Srinivas M (Chennai backend) ✓
# Does NOT return any Srinivas from other cities
```

| Clause | Meaning | Affects score? |
|--------|---------|---------------|
| `must` | Required — like AND | Yes |
| `filter` | Required hard gate | No, but faster (cached) |
| `must_not` | Excluded — like NOT | No |
| `should` | Nice to have — like OR | Yes, boosts score |

**Fuzzy search** — someone spells Srikkanth wrong:

```bash
"match": { "name": { "query": "Srikanth", "fuzziness": "AUTO" } }
# Still finds Srikkanth S ✓
```

`fuzziness: "AUTO"` allows 1-2 character edits depending on word length. Covers most real-world typos.

**Find all backend devs not in Chennai:**

```bash
{
  "query": {
    "bool": {
      "filter":   [{ "term": { "role": "backend" } }],
      "must_not": [{ "term": { "city": "Chennai"  } }]
    }
  }
}
# Returns: Amaresh (Hyderabad), Likhith (Bangalore) ✓
```

---

## A Real Example — Train Search with Synonyms

Here's the actual search from our IRCTC project. The problem: users search city names inconsistently. `"Madras"` vs `"Chennai"`, `"Bombay"` vs `"Mumbai"`, `"Bangalre"` vs `"Bangalore"` (typo). SQL has no answer for any of this.

The mapping — with a custom analyzer that understands Indian city synonyms:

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
        "price":            { "type": "float" },
        "available_seats":  { "type": "integer" }
      }
    }
  }'
```

The `city_analyzer` pipeline: lowercase → strip accents → expand synonyms. When you index `"Chennai"`, Elasticsearch also stores the token `"madras"`. Search for "Madras" — finds Chennai trains. Zero hardcoding.

The search query with typo tolerance and exact-match boosting:

```json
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

Amaresh types `"madras"` → `"bombay"`. Trains are stored as `"Chennai"` → `"Mumbai"`. Still returns the right trains. The `^5` boost means if someone types the city perfectly, that result ranks above fuzzy-matched ones.

One subtle problem — ES holds a snapshot of `available_seats`, but that goes stale the moment Akhilesh books a ticket. So we use ES to *find* the trains, then overwrite seat counts from Postgres:

```python
es_trains = es_client.search_trains(client, source, destination)
live_seats = {t["id"]: t["available_seats"] for t in repo.find_all_by_date(date)}

for train in es_trains:
    train["available_seats"] = live_seats.get(train["id"], 0)
```

ES finds. Postgres owns the truth. And if ES goes down? Fall back to a basic Postgres query silently — slower, no fuzzy matching, but the app stays up.

---

## The One Thing to Remember

Elasticsearch is not a database. Don't treat it like one.

Write to Postgres. Sync to Elasticsearch. Search via Elasticsearch. Fall back to Postgres if ES is down.

That's the whole pattern. Everything else is details.

---

## What to Explore Next

- **Aggregations** — group, count, average over millions of docs instantly. Think: "how many users are in each city?" in one query.
- **Custom analyzers** — phonetic matching so `"Srikkanth"` and `"Srikanth"` are treated as the same name
- **Index aliases** — rebuild indexes with new mappings and swap them in with zero downtime
- **Vector search (kNN)** — find semantically similar documents, not just keyword matches. The current frontier.

The best next step: find one search feature in your current project that feels clunky with SQL and try replacing it with Elasticsearch. The "aha" moment comes from doing, not reading.

---

*Written while building an IRCTC-style train booking system with FastAPI, PostgreSQL, and Elasticsearch 8.13.*
