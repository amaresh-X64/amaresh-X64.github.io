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

# Trace Anomaly Memory: A Deep Dive Into What Elasticsearch Can *Actually* Do With Your Traces

*A follow-up to "Understanding Elasticsearch Through Real Experiments" — building an IRCTC-style booking system with FastAPI, PostgreSQL, and Elasticsearch 8.13.*

---

## Where We Left Off

The first post covered the basics: indexing documents, the difference between `text` and `keyword` fields, the inverted index, synonym analyzers for fuzzy city-name search. That's Elasticsearch as a **search engine** — and it's genuinely great at that job, better than SQL for the reasons we walked through (typo tolerance, relevance ranking, synonym expansion).

But search is only one of the things Elasticsearch does. This post is about the *other* side — using the exact same database, the exact same index, to do something completely different: **automatically learn what "normal" looks like in a distributed system, detect when something deviates from that, and alert on it — in real time, with no manual rule-writing.**

We call this project **Trace Anomaly Memory**. It sits on top of the IRCTC booking system, watching every booking attempt as it happens, and answers questions like:

- "Statistically, what does a *normal* successful booking look like?"
- "Is *this specific* booking attempt normal, or does it look wrong?"
- "Right now, is the system experiencing more contention than usual?"
- "Has this exact failure pattern happened before, and how often?"
- "Can the system alert someone automatically the moment something looks wrong — without a human watching a dashboard?"

Every one of these questions gets answered using a different Elasticsearch feature — and for each one, we're going to be upfront: **where ES is genuinely the right tool, and where a different tool (Postgres, Prometheus, Kafka, Jaeger) might actually be better.** The goal isn't to "sell" ES as the answer to everything — it's to show you exactly what it's good at, with real numbers from a real running system, so you can make that call yourself for your own projects.

By the end, you'll have seen six distinct ES capabilities, each demonstrated against real data we generated together, with the exact queries, the exact code, and the exact files — so you can run this yourself and get the same results.

---

## Part 0: The Foundation — You Can't Analyze What You Don't Capture

Before any of the "smart" stuff can happen, the system needs to know *what happened*. Every booking attempt — every click of "Book Seat" — needs to leave behind a structured record of exactly what occurred: which train, which seat, did the lock succeed, did the database accept it, how long did each step take, and what was the final outcome.

This record is called a **span**. A group of related spans belonging to one logical operation (one booking attempt, with all its internal steps) is called a **trace**. This is the world of **distributed tracing** — and the standard, vendor-neutral way to produce these records is **OpenTelemetry (OTel)**.

### What we added

Three services — a Go booking engine (Gin), a Python search service (FastAPI), and a Java payment service (Spring Boot) — each got the OpenTelemetry SDK wired in. Every time `BookSeat` runs in the Go service, for example, it now produces a span like this:

```json
{
  "Name": "BookSeat",
  "TraceId": "616152ff513907cdd562993794b23f67",
  "SpanId": "8c007bcaae760ec8",
  "Duration": 2007,
  "TraceStatus": 2,
  "Attributes": {
    "booking": {
      "train_id": 8,
      "seat_id": 80,
      "outcome": "seat_unavailable",
      "locker_hit": true
    },
    "locker": { "acquired": true },
    "db": { "seat_available": false }
  },
  "Resource": {
    "service": { "name": "gin-booking" }
  }
}
```

These spans flow to a small middleman called the **OTel Collector** — its only job is to receive spans from all three services and forward them somewhere for storage. That "somewhere," in our case, is Elasticsearch — specifically an index called `irctc-traces`.

### Here's the honest part

At *this* stage — just receiving and storing these JSON span documents — **Elasticsearch isn't doing anything ES-specific yet.** It's acting as a JSON document store. You could point the OTel Collector at almost anything here: a Postgres table, MongoDB, or purpose-built tracing backends like **Jaeger** (usually backed by Cassandra) or **Grafana Tempo** (backed by cheap object storage like S3).

For *just storing traces cheaply at massive scale*, Tempo and Jaeger are arguably **better** than Elasticsearch — they're purpose-built for exactly this and don't build search indexes on every field, which makes them cheaper to run at very high trace volumes.

**So why does ES start to matter?** Because the moment you want to *ask questions* of these traces — "show me all traces where X happened and Y didn't" — storage and analysis become the same problem. That's where the next six sections come in. Each one is a different *kind* of question, and each one uses a different ES feature to answer it.

| # | Question | ES Feature | File |
|---|---|---|---|
| 1 | "What does normal look like, statistically?" | `significant_terms` + JLH scoring | `trace-anomaly/app/baseline.py` |
| 2 | "Is this *one* trace normal?" | (mostly plain code, baseline-driven) | `trace-anomaly/app/analyzer.py` |
| 3 | "What's happening *right now*?" | `terms`, `percentiles`, `date_histogram` | `trace-anomaly/app/main.py` (`/contention/summary`) |
| 4 | "Alert me automatically when X happens" | `percolator` | `trace-anomaly/app/percolator.py`, `alerting.py` |
| 5 | "Find every trace matching this 2-step pattern" | EQL `sequence` | `trace-anomaly/app/eql.py` |
| 6 | "Store flexible metadata without breaking the schema" | `flattened` field type | mapping on `irctc-traces` |

Let's go through each one, in order, with real data.

---

## Part 1: `significant_terms` + JLH Scoring — "What Does Normal Look Like?"

### The plain-English idea

Imagine you have a big pile of "booking attempt" records. Most succeeded (`outcome: confirmed`). You want the system to *automatically learn*: "what does a normal, successful booking look like?" — without hand-writing rules like "normal duration is under 50ms" or "normal seat types are these three."

Elasticsearch's `significant_terms` aggregation does this by comparing two piles of documents:

- **Foreground pile**: the subset you're curious about — in our case, spans where `outcome = confirmed`
- **Background pile**: *everything* — all spans, including failures, health checks, unrelated services

For every field (seat type, span name, service name...), `significant_terms` asks: *"which values show up way more often in the foreground than you'd expect, given how common they are in the background?"* The values that come back are the **fingerprint of normal**.

### Setting up the experiment

To get meaningful results, we needed real data — not one or two test bookings, but enough variety for statistics to mean something. We made **15 normal bookings** through the UI, spread across different trains and a mix of seat types. Here's how we verified what we'd built, before even calling the anomaly service:

```powershell
'{"query":{"bool":{"must":[{"term":{"Name.keyword":"BookSeat"}},{"term":{"Attributes.booking.outcome.keyword":"confirmed"}}]}},"size":0,"aggs":{"seat_types":{"terms":{"field":"Attributes.booking.seat_type.keyword"}}}}' | Out-File -FilePath "$env:TEMP\query-verify.json" -Encoding utf8

curl.exe "http://localhost:9200/irctc-traces/_search?pretty" -H "Content-Type: application/json" --data-binary "@$env:TEMP\query-verify.json"
```

Result — 15 confirmed bookings across 5 seat types:

```json
"buckets" : [
  { "key" : "SLEEPER",    "doc_count" : 6 },
  { "key" : "GENERAL",    "doc_count" : 3 },
  { "key" : "SECOND_AC",  "doc_count" : 3 },
  { "key" : "FIRST_AC",   "doc_count" : 2 },
  { "key" : "THIRD_AC",   "doc_count" : 1 }
]
```

Good spread — enough variety for `significant_terms` to have something to work with.

### The actual query — `trace-anomaly/app/baseline.py`

```python
resp = es.search(
    index=TRACES_INDEX,
    body={
        "size": 0,  # we don't want the documents, just aggregation results

        # ── This defines the foreground pile ──
        "query": {
            "bool": {
                "must": [
                    {"term": {"Name.keyword": "BookSeat"}},
                    {"term": {"Attributes.booking.outcome.keyword": "confirmed"}}
                ]
            }
        },

        "aggs": {
            "sig_seat_types": {
                "significant_terms": {
                    "field": "Attributes.booking.seat_type.keyword",
                    "jlh": {}   # ← the scoring algorithm
                }
            },
            "sig_span_names": {
                "significant_terms": {
                    "field": "Name.keyword",
                    "jlh": {}
                }
            },
            "sig_services": {
                "significant_terms": {
                    "field": "Resource.service.name.keyword",
                    "jlh": {}
                }
            },
            "sig_outcomes": {
                "significant_terms": {
                    "field": "Attributes.booking.outcome.keyword",
                    "jlh": {}
                }
            },

            # Plain stats — not significant_terms, just mean/stddev
            "duration_stats": {
                "extended_stats": { "field": "Duration" }
            },

            # Plain counting — not significant_terms either
            "locker_hit_rate": {
                "terms": { "field": "Attributes.booking.locker_hit" }
            },
            "db_available_rate": {
                "terms": { "field": "Attributes.db.seat_available" }
            }
        }
    }
)
```

### What JLH actually computes

For each value (say, `SLEEPER`):

```
fg_percent = (times SLEEPER appears in confirmed bookings) / (total confirmed bookings)
bg_percent = (times SLEEPER appears anywhere)               / (total spans of any kind)

JLH score = (fg_percent - bg_percent)^2 / bg_percent
```

A high score means: "this value is strongly characteristic of the foreground — if you see it, you're probably looking at a normal confirmed booking." JLH is the same kind of statistical test used in epidemiology — "is this symptom unusually common in sick people compared to the general population?"

### Real results from our run

```bash
# To reproduce: open http://localhost:8004/docs, hit GET /baseline
```

```json
{
  "total_confirmed_spans": 15,
  "significant_terms": {
    "outcomes": [
      { "term": "confirmed", "score": 26.9333, "doc_count": 15, "bg_count": 15 }
    ],
    "seat_types": [
      { "term": "SLEEPER",   "score": 10.7733, "doc_count": 6, "bg_count": 6 },
      { "term": "GENERAL",   "score": 5.3867,  "doc_count": 3, "bg_count": 3 },
      { "term": "SECOND_AC", "score": 5.3867,  "doc_count": 3, "bg_count": 3 }
    ],
    "span_names": [
      { "term": "BookSeat", "score": 26.9333, "doc_count": 15, "bg_count": 15 }
    ],
    "services": [
      { "term": "gin-booking", "score": 5.1618, "doc_count": 15, "bg_count": 68 }
    ]
  },
  "duration": {
    "mean_us": 12184.07,
    "std_dev_us": 4590.82,
    "slow_threshold_us": 21365.71,
    "min_us": 5860,
    "max_us": 23556
  },
  "locker_hit_rate":   { "true": 15 },
  "db_available_rate": { "true": 15 }
}
```

### Reading this output, piece by piece

**`seat_types`** — SLEEPER (6 occurrences) scores **10.77**, double GENERAL/SECOND_AC (3 each, scoring 5.39). The score scales with how *over-represented* a value is in the foreground — SLEEPER being the most common seat type among confirmed bookings makes it the strongest "signature" of normal.

**`span_names`** — `BookSeat` scores **26.93** with `doc_count: 15, bg_count: 15`. Every single `BookSeat` span in the *entire index* is also in our confirmed-bookings foreground — a perfect 1:1 ratio, hence the high score. This tells you: "if a trace contains a `BookSeat` span, that's a very strong signal it's part of the normal flow" — as opposed to, say, a `HEAD /` health-check span from FastAPI, which would never appear in this foreground.

**`services`** — `gin-booking` scores only **5.16**, despite having the same `doc_count: 15`. Why lower than `span_names`? Because `bg_count: 68` — gin-booking produces 15 out of 68 total spans across the whole system (FastAPI and Spring Boot generate plenty of their own HTTP/SQL instrumentation spans). Being present is less *distinctive* when the background rate is already fairly high.

**The intuition to take away:** higher score = "if you see this, you're very likely looking at a normal confirmed booking." Lower (but still positive) score = "associated with normal, but a weaker signal because it's also common elsewhere."

**`duration`** — this is **not** `significant_terms**, it's a separate aggregation called `extended_stats` — plain mean/standard-deviation arithmetic over the `Duration` field:

```python
duration_mean = dur.get("avg") or 0           # 12184.07
duration_std = dur.get("std_deviation") or 0   # 4590.82
duration_slow_threshold = duration_mean + (2 * duration_std)  # 21365.71
```

In plain English: *"normal confirmed bookings take about 12.2ms on average, varying by about ±4.6ms. Anything over 21.4ms (mean + 2 standard deviations) is unusually slow."* This is the classic "two standard deviations" rule — nothing ES-specific about the *math*, but ES computes mean/stddev for you in the same query as everything else.

**`locker_hit_rate` / `db_available_rate`** — also not `significant_terms`, just a plain `terms` aggregation counting boolean values: `{"true": 15}` means all 15 confirmed bookings had `locker_hit = true` and `db.seat_available = true`. Makes sense — if either had been `false`, the booking couldn't have been confirmed. This is a sanity check more than an insight.

### A finding worth knowing: the default `size: 3`

Notice `seat_types` only shows 3 entries (SLEEPER, GENERAL, SECOND_AC) even though we had **5** distinct seat types in our data (FIRST_AC and THIRD_AC are missing). This isn't a bug — `significant_terms` defaults to returning only the **top 3** results by score. GENERAL and SECOND_AC tied at 3 occurrences each / score 5.3867, and FIRST_AC (2) / THIRD_AC (1) simply didn't make the cutoff.

This is configurable:

```python
"sig_seat_types": {
    "significant_terms": {
        "field": "Attributes.booking.seat_type.keyword",
        "jlh": {},
        "size": 10   # ← return up to 10 instead of the default 3
    }
}
```

We left it at the default for this run, but it's worth knowing — if your baseline output looks "incomplete," check this first.

### Why Elasticsearch, specifically

This is the part that's genuinely hard to replicate elsewhere. To do the equivalent in **Postgres**, you'd write something like:

```sql
-- foreground counts
SELECT seat_type, COUNT(*) as fg_count
FROM spans WHERE outcome = 'confirmed'
GROUP BY seat_type;

-- background counts
SELECT seat_type, COUNT(*) as bg_count
FROM spans
GROUP BY seat_type;

-- then JOIN these two results in application code,
-- compute percentages, compute JLH yourself,
-- sort by score, return top N
```

Not impossible — but that's two separate table scans plus application-side math, every time you want a baseline. In ES, it's **one query, one aggregation clause, with the statistical formula built in**.

**MongoDB** has aggregation pipelines and could compute term frequencies too — but it has no equivalent built-in significance scoring. You'd be back to computing JLH yourself.

### Where ES is *not* the best choice

If your "background" and "foreground" piles were genuinely enormous (billions of documents) and you needed this recomputed continuously as a streaming pipeline, something like **Apache Flink** or **Spark Streaming** doing continuous statistical aggregation might scale better — ES's aggregation framework recomputes from scratch on each query rather than maintaining a running statistical model. At our scale (thousands to low millions of spans), this is a non-issue — ES answers `/baseline` in milliseconds.

---

*[Continued in Part 2 — using this baseline to score individual traces]*

## Part 2: `/analyze` — Scoring One Trace Against the Baseline

### The plain-English idea

Part 1 gave us a "fingerprint of normal" — a set of facts like *normal bookings have outcome=confirmed, normal seat types are SLEEPER/GENERAL/SECOND_AC, normal duration is under ~21.4ms, locker is always acquired, db.seat_available is always true*.

`/analyze` takes **one specific span** — one booking attempt — and checks it against that fingerprint, field by field. Each mismatch becomes a "flag." At the end, the flags are tallied into a verdict: `NORMAL`, `SUSPICIOUS`, or `ANOMALOUS`.

This is a fundamentally different kind of operation than Part 1. `/baseline` asks ES a *statistical* question across thousands of documents. `/analyze`'s scoring logic is almost entirely **plain Python if-statements** — the interesting ES part is just *how the one span gets fetched*.

### Generating real anomaly data

To see this work, we needed both normal *and* abnormal traces. We used the project's "Concurrency Demo" — firing **10 simultaneous booking requests for the exact same seat** (same train, same seat number, same date). Only one request can win; the rest fail in one of two ways:

- **`lock_contention`** — rejected instantly by the in-memory lock, never reaches the database
- **`seat_unavailable`** — passes the in-memory lock, but the database transaction rejects it (a genuine race condition)

After the burst, here's the full outcome breakdown:

```powershell
'{"query":{"term":{"Name.keyword":"BookSeat"}},"size":0,"aggs":{"outcomes":{"terms":{"field":"Attributes.booking.outcome.keyword"}}}}' | Out-File -FilePath "$env:TEMP\query-outcomes.json" -Encoding utf8

curl.exe "http://localhost:9200/irctc-traces/_search?pretty" -H "Content-Type: application/json" --data-binary "@$env:TEMP\query-outcomes.json"
```

```json
"buckets" : [
  { "key" : "confirmed",        "doc_count" : 16 },
  { "key" : "seat_unavailable", "doc_count" : 6 },
  { "key" : "lock_contention",  "doc_count" : 3 }
]
```

16 confirmed (15 from our baseline-building round + 1 winner from this burst), plus 9 contention spans split across both failure types. This is exactly the mix we need.

### The three ways to call `/analyze` — `trace-anomaly/app/main.py`

```python
@app.post("/analyze")
def analyze(payload: SpanPayload):
    return analyze_trace(payload.span)

@app.get("/analyze/latest")
def analyze_latest():
    es = get_es()
    resp = es.search(
        index=TRACES_INDEX,
        body={
            "query": {"term": {"Name.keyword": "BookSeat"}},
            "sort": [{"@timestamp": {"order": "desc"}}],
            "size": 1
        }
    )
    hits = resp["hits"]["hits"]
    if not hits:
        raise HTTPException(status_code=404, detail="No BookSeat spans found")
    return analyze_trace(hits[0]["_source"])

@app.get("/analyze/{trace_id}")
def analyze_by_id(trace_id: str):
    result = analyze_by_trace_id(trace_id)
    if "error" in result:
        raise HTTPException(status_code=404, detail=result["error"])
    return result
```

**`POST /analyze`** — paste a raw span JSON directly. Useful for testing hypothetical spans or debugging without touching ES.

**`GET /analyze/latest`** — a simple `term` query: *"give me the single most recent `BookSeat` span, sorted by timestamp descending."* ES is just acting as a regular document database here.

**`GET /analyze/{trace_id}`** — the most informative variant. It fetches **all** spans sharing a `TraceId`, then picks out the parent `BookSeat` span:

```python
def analyze_by_trace_id(trace_id: str) -> dict:
    es = get_es()
    resp = es.search(
        index=TRACES_INDEX,
        body={
            "query": {"term": {"TraceId.keyword": trace_id}},
            "size": 50
        }
    )

    spans = [hit["_source"] for hit in resp["hits"]["hits"]]
    if not spans:
        return {"error": f"No spans found for trace_id={trace_id}"}

    book_span = next(
        (s for s in spans if s.get("Name") == "BookSeat"),
        spans[0]
    )

    result = analyze_trace(book_span)
    result["trace_id"] = trace_id
    result["total_spans_in_trace"] = len(spans)
    result["all_span_names"] = [s.get("Name") for s in spans]
    return result
```

This shows you the **whole story** of one booking attempt — `["SeatLocker.TryLock", "BookSeat", "BookSeat.DBTransaction"]` — not just the parent span.

### Inside `analyze_trace` — field-by-field comparison

```python
def analyze_trace(span: dict) -> dict:
    baseline = build_baseline()
    flags = []

    attrs = span.get("Attributes", {})
    booking = attrs.get("booking", {})
    locker = attrs.get("locker", {})
    db = attrs.get("db", {})

    outcome = booking.get("outcome", "")
    locker_acquired = locker.get("acquired", booking.get("locker_hit", None))
    db_available = db.get("seat_available", None)
    duration = span.get("Duration", 0)
    trace_status = span.get("TraceStatus", 0)
    seat_type = booking.get("seat_type", "")

    normal_outcomes = {
        t["term"] for t in baseline["significant_terms"]["outcomes"]
    }
    normal_seat_types = {
        t["term"] for t in baseline["significant_terms"]["seat_types"]
    }
```

Worth noting: `baseline = build_baseline()` re-runs the **entire** `/baseline` query every time `/analyze` is called. For a project this size, that's fine — ES answers in milliseconds. In a production system, you'd compute the baseline on a schedule (every hour, say) and cache it, then have `/analyze` read the cached version. This is an honest "if I were to productionize this" note.

### The six flags

```python
# Flag 1 — outcome anomaly
if outcome and outcome not in normal_outcomes:
    flags.append({
        "type": "OUTCOME_ANOMALY",
        "severity": "CRITICAL",
        "detail": f"outcome '{outcome}' not in normal baseline {normal_outcomes}",
    })

# Flag 2 — lock contention
if locker_acquired is False:
    flags.append({
        "type": "LOCK_CONTENTION",
        "severity": "WARNING",
        "detail": "in-memory seat locker was not acquired — concurrent booking collision",
    })

# Flag 3 — DB contention
if db_available is False:
    flags.append({
        "type": "DB_CONTENTION",
        "severity": "CRITICAL",
        "detail": "seat was unavailable at DB level despite locker — possible race condition",
    })

# Flag 4 — slow span
slow_threshold = baseline["duration"]["slow_threshold_us"]
if slow_threshold > 0 and duration > slow_threshold:
    flags.append({
        "type": "SLOW_SPAN",
        "severity": "WARNING",
        "detail": f"Duration {duration}µs exceeds slow threshold {round(slow_threshold)}µs",
    })

# Flag 5 — trace error status
if trace_status != 0 and trace_status != 1:
    flags.append({
        "type": "TRACE_ERROR",
        "severity": "CRITICAL",
        "detail": f"TraceStatus={trace_status} indicates an OTel error status",
    })

# Flag 6 — unusual seat type
if seat_type and normal_seat_types and seat_type not in normal_seat_types:
    flags.append({
        "type": "UNUSUAL_SEAT_TYPE",
        "severity": "WARNING",
        "detail": f"seat_type '{seat_type}' not seen in normal confirmed bookings",
    })
```

A couple of details that matter:

- **Flag 2 / Flag 3 use `is False`, not `== False`.** Because `locker_acquired` could be `None` (field missing), and `None is False` correctly evaluates to `False` — a *missing* field doesn't accidentally trigger the flag. Only an explicit `false` does.
- **Flag 4 has a `slow_threshold > 0` guard.** If `/baseline` ever returns `std_dev_us = 0` (e.g. only one confirmed span exists, so there's no variance), `slow_threshold` would equal `mean_us` exactly — and *any* span slightly above the mean would get flagged, which would be noise with too little data.
- **Flag 5 (`TraceStatus`) is not ES-specific at all.** `0 = UNSET`, `1 = OK`, `2 = ERROR` are standard OpenTelemetry values — any tracing backend (Jaeger, Tempo, Datadog) exposes the same field identically.

### Tallying the verdict

```python
critical_count = sum(1 for f in flags if f["severity"] == "CRITICAL")
warning_count = sum(1 for f in flags if f["severity"] == "WARNING")

if critical_count > 0:
    verdict = "ANOMALOUS"
elif warning_count > 0:
    verdict = "SUSPICIOUS"
else:
    verdict = "NORMAL"
```

Simple priority rule: **any** CRITICAL → `ANOMALOUS`. No CRITICAL but **any** WARNING → `SUSPICIOUS`. Neither → `NORMAL`. Deliberately simple — no weighted scoring, easy to explain, easy to extend.

### Real result #1 — a normal booking

```bash
# To reproduce: GET /analyze/latest (right after Phase 1's clean bookings)
```

```json
{
  "verdict": "NORMAL",
  "flag_count": 0,
  "critical": 0,
  "warnings": 0,
  "flags": [],
  "span_summary": {
    "name": "BookSeat",
    "outcome": "confirmed",
    "locker_acquired": true,
    "duration_us": 16656,
    "trace_status": 1,
    "service": "gin-booking"
  },
  "baseline_used": {
    "total_confirmed_spans": 15,
    "slow_threshold_us": 21365.71,
    "normal_outcomes": ["confirmed"]
  }
}
```

A quick note on `_us`: this is **our own naming convention**, not an ES thing. `Duration` in OpenTelemetry is stored in **microseconds**. `16656` means 16.656 milliseconds. We suffix every duration field in the JSON response with `_us` purely so the output is self-documenting — without it, `16656` could be mistaken for milliseconds (16.6 *seconds*, which would look alarmingly slow when it isn't). No conversion happens — it's the same raw number, just labeled clearly.

### Real result #2 — the DB-level race condition

We picked a `seat_unavailable` trace and ran `/analyze/{trace_id}`:

```powershell
'{"query":{"term":{"Attributes.booking.outcome.keyword":"seat_unavailable"}},"sort":[{"@timestamp":{"order":"desc"}}],"size":1,"_source":["TraceId"]}' | Out-File -FilePath "$env:TEMP\query-su.json" -Encoding utf8

curl.exe "http://localhost:9200/irctc-traces/_search?pretty" -H "Content-Type: application/json" --data-binary "@$env:TEMP\query-su.json"
```

→ `TraceId: "616152ff513907cdd562993794b23f67"` → `GET /analyze/616152ff513907cdd562993794b23f67`:

```json
{
  "verdict": "ANOMALOUS",
  "flag_count": 3,
  "critical": 3,
  "warnings": 0,
  "flags": [
    {
      "type": "OUTCOME_ANOMALY",
      "severity": "CRITICAL",
      "detail": "outcome 'seat_unavailable' not in normal baseline {'confirmed'}"
    },
    {
      "type": "DB_CONTENTION",
      "severity": "CRITICAL",
      "detail": "seat was unavailable at DB level despite locker — possible race condition"
    },
    {
      "type": "TRACE_ERROR",
      "severity": "CRITICAL",
      "detail": "TraceStatus=2 indicates an OTel error status"
    }
  ],
  "span_summary": {
    "name": "BookSeat",
    "outcome": "seat_unavailable",
    "locker_acquired": true,
    "duration_us": 2007,
    "trace_status": 2,
    "service": "gin-booking"
  },
  "baseline_used": {
    "total_confirmed_spans": 16,
    "slow_threshold_us": 21206.37,
    "normal_outcomes": ["confirmed"]
  },
  "trace_id": "616152ff513907cdd562993794b23f67",
  "total_spans_in_trace": 3,
  "all_span_names": ["SeatLocker.TryLock", "BookSeat", "BookSeat.DBTransaction"]
}
```

Three independent CRITICAL signals, all converging on the same root cause. `all_span_names` shows the causal chain: the in-memory lock was acquired (`SeatLocker.TryLock`), but then `BookSeat.DBTransaction` rejected it at the database layer.

### Real result #3 — the in-memory lock rejection (for contrast)

Same process, but for a `lock_contention` trace:

```powershell
'{"query":{"term":{"Attributes.booking.outcome.keyword":"lock_contention"}},"sort":[{"@timestamp":{"order":"desc"}}],"size":1,"_source":["TraceId"]}' | Out-File -FilePath "$env:TEMP\query-lc.json" -Encoding utf8

curl.exe "http://localhost:9200/irctc-traces/_search?pretty" -H "Content-Type: application/json" --data-binary "@$env:TEMP\query-lc.json"
```

→ `TraceId: "0d5fdd44d2bfc43e8f94de09def12027"` → `GET /analyze/0d5fdd44d2bfc43e8f94de09def12027`:

```json
{
  "verdict": "ANOMALOUS",
  "flag_count": 3,
  "critical": 2,
  "warnings": 1,
  "flags": [
    {
      "type": "OUTCOME_ANOMALY",
      "severity": "CRITICAL",
      "detail": "outcome 'lock_contention' not in normal baseline {'confirmed'}"
    },
    {
      "type": "LOCK_CONTENTION",
      "severity": "WARNING",
      "detail": "in-memory seat locker was not acquired — concurrent booking collision"
    },
    {
      "type": "TRACE_ERROR",
      "severity": "CRITICAL",
      "detail": "TraceStatus=2 indicates an OTel error status"
    }
  ],
  "span_summary": {
    "name": "BookSeat",
    "outcome": "lock_contention",
    "locker_acquired": false,
    "duration_us": 100,
    "trace_status": 2,
    "service": "gin-booking"
  },
  "baseline_used": {
    "total_confirmed_spans": 16,
    "slow_threshold_us": 21206.37,
    "normal_outcomes": ["confirmed"]
  },
  "trace_id": "0d5fdd44d2bfc43e8f94de09def12027",
  "total_spans_in_trace": 2,
  "all_span_names": ["SeatLocker.TryLock", "BookSeat"]
}
```

### Side by side — the two failure modes

| | `seat_unavailable` (DB rejection) | `lock_contention` (locker rejection) |
|---|---|---|
| **verdict** | ANOMALOUS | ANOMALOUS |
| **critical / warnings** | 3 / 0 | 2 / 1 |
| **flags** | OUTCOME_ANOMALY, DB_CONTENTION, TRACE_ERROR | OUTCOME_ANOMALY, LOCK_CONTENTION, TRACE_ERROR |
| **locker_acquired** | true | **false** |
| **duration_us** | 2007 | **100** |
| **span chain (3 vs 2 spans)** | TryLock → BookSeat → **DBTransaction** | TryLock → BookSeat |

This single comparison tells a real story about the system's two-layer defense: when the in-memory locker rejects a request, it's rejected in **100 microseconds** flat — it never touches the database, never produces a `BookSeat.DBTransaction` span. When the locker *lets it through* but the database rejects it, it takes **20x longer (2007µs)** and produces a third span. Layer 1 (locker) is the fast-fail path; layer 2 (DB transaction) is the slower, more expensive fallback check — and the trace data makes that difference directly visible and measurable.

### Why none of this *needs* Elasticsearch (except to fetch data)

Here's an honest point worth being upfront about: **the scoring logic in `analyze_trace` is plain Python** — it would run identically if the span came from MongoDB, Postgres, or a flat JSON file. ES's role in `/analyze` is twofold:

1. **Fetching the span** (`/analyze/latest`, `/analyze/{trace_id}`) — ES is just a document store with fast exact-match lookups (`term` queries on `Name.keyword`, `TraceId.keyword`). Any document database does this.
2. **Supplying the baseline** via `build_baseline()` — *this* is where the real ES-specific work (`significant_terms`/JLH, `extended_stats`, covered in Part 1) lives.

So `/analyze` is best understood as: **"ES did the hard statistical thinking once (in `/baseline`), and `/analyze` is cheap arithmetic comparing new data against those pre-computed numbers."** This is a good pattern in general — keep the expensive analytical query in one place, keep per-item scoring lightweight and database-agnostic.

---

*[Continued in Part 3 — `/contention/summary` and the live "what's happening right now" view]*

## Part 3: `/contention/summary` — Time-Windowed Aggregations

### The plain-English idea

Part 1 answered "what does normal look like, ever?" Part 2 answered "is this *one* trace normal?" `/contention/summary` answers a third, different question: **"in the last hour, how is the system *currently* behaving — is contention spiking right now?"**

This is the closest thing to a live dashboard panel in the whole project, and it's the one endpoint where ES does the most aggregation work in a single query — four different aggregations, including a full time-series breakdown.

### The full query — `trace-anomaly/app/main.py`

```python
resp = es.search(
    index=TRACES_INDEX,
    body={
        "size": 0,
        "query": {
            "bool": {
                "must": [
                    {"term": {"Name.keyword": "BookSeat"}},
                    {"range": {"@timestamp": {"gte": "now-1h"}}}
                ]
            }
        },
        "aggs": {
            "outcomes": {
                "terms": {"field": "Attributes.booking.outcome.keyword"}
            },
            "locker_results": {
                "terms": {"field": "Attributes.booking.locker_hit"}
            },
            "duration_percentiles": {
                "percentiles": {
                    "field": "Duration",
                    "percents": [50, 90, 95, 99]
                }
            },
            "over_time": {
                "date_histogram": {
                    "field": "@timestamp",
                    "fixed_interval": "5m"
                },
                "aggs": {
                    "outcomes": {
                        "terms": {"field": "Attributes.booking.outcome.keyword"}
                    }
                }
            }
        }
    }
)
```

### The time filter — `"now-1h"`

```python
{"range": {"@timestamp": {"gte": "now-1h"}}}
```

`"now-1h"` is **ES's relative date math syntax** — "right now, minus 1 hour," recalculated fresh on every query. You never compute timestamps in your application code. This actually bit us during testing: our first attempt at this endpoint returned all zeros, because our test bookings were timestamped from the *previous day* — `now-1h` correctly excluded them. Once we generated fresh data within the hour, the window picked it up immediately.

### Aggregation 1 — `outcomes` (plain `terms`, same pattern as Part 1)

Counts how many spans in the window have each outcome value. Nothing new conceptually — same `terms` aggregation we saw for `locker_hit_rate` in Part 1.

### Aggregation 2 — `duration_percentiles` (new: `percentiles`)

This is different from `extended_stats` (mean/stddev) in Part 1. **Percentiles answer: "what value does X% of the data fall under?"**

Our real result:

```json
"duration_percentiles_us": {
    "50.0": 7783,
    "90.0": 15940.4,
    "95.0": 17045.6,
    "99.0": 22016.88
}
```

Read this as: *"50% of booking attempts in the last hour finished in under 7.8ms. 90% finished under 16ms. 99% finished under 22ms."*

**Why percentiles instead of (or alongside) mean/stddev?** Mean is easily skewed by a few extreme outliers. If 95 requests take 1ms and 5 requests take 500ms, the *mean* looks moderately bad but doesn't tell you "the vast majority of users had a great experience, but a small fraction had a terrible one." Percentiles — especially p95/p99 — are the industry-standard way of describing latency precisely because they isolate tail behavior. This is genuinely how real APM tools like Datadog and New Relic present latency.

**How ES computes this without sorting everything:** internally, ES uses an algorithm called **TDigest** — a probabilistic data structure that approximates percentiles without storing/sorting every value. This means the query stays fast even with millions of documents. The tradeoff: percentiles are *approximate*, not exact — for p99 over a few thousand documents, the error is typically negligible, but it's worth knowing this isn't a literal "sort and pick the 99th item" operation.

### Aggregation 3 — `over_time` (new: `date_histogram` with a NESTED sub-aggregation)

```python
"over_time": {
    "date_histogram": {
        "field": "@timestamp",
        "fixed_interval": "5m"
    },
    "aggs": {
        "outcomes": {
            "terms": {"field": "Attributes.booking.outcome.keyword"}
        }
    }
}
```

`date_histogram` buckets documents into **fixed time slices** — here, 5-minute windows. But then, *inside each 5-minute bucket*, it runs **another aggregation** (the same `outcomes` terms aggregation as before) — this is a **nested/sub-aggregation**.

### The real result — our cleanest demo artifact

```json
{
  "window": "last_1_hour",
  "total_book_attempts": 25,
  "confirmed": 16,
  "contention": {
    "total": 9,
    "lock_contention": 3,
    "seat_unavailable": 6
  },
  "contention_rate": 0.36,
  "anomaly_detected": true,
  "anomaly_reason": "contention_rate > 30%",
  "duration_percentiles_us": {
    "50.0": 7783,
    "90.0": 15940.4,
    "95.0": 17045.6,
    "99.0": 22016.88
  },
  "outcomes_breakdown": [
    { "key": "confirmed",        "doc_count": 16 },
    { "key": "seat_unavailable", "doc_count": 6 },
    { "key": "lock_contention",  "doc_count": 3 }
  ],
  "over_time": [
    {
      "timestamp": "2026-06-14T20:05:00.000Z",
      "total": 15,
      "outcomes": [
        { "key": "confirmed", "doc_count": 15 }
      ]
    },
    {
      "timestamp": "2026-06-14T20:10:00.000Z",
      "total": 0,
      "outcomes": []
    },
    {
      "timestamp": "2026-06-14T20:15:00.000Z",
      "total": 10,
      "outcomes": [
        { "key": "seat_unavailable", "doc_count": 6 },
        { "key": "lock_contention",  "doc_count": 3 },
        { "key": "confirmed",        "doc_count": 1 }
      ]
    }
  ]
}
```

This single response tells the whole narrative visually:

- **`20:05`** — 15 clean confirmed bookings (our baseline-building round). All normal.
- **`20:10`** — a quiet 5-minute gap, zero activity.
- **`20:15`** — the concurrency burst: 10 requests, only 1 confirmed, 9 contention (6 `seat_unavailable` + 3 `lock_contention`).

`contention_rate: 0.36` crosses the 30% threshold → `anomaly_detected: true`.

### The code that flattens the nested result

```python
aggs = resp["aggregations"]
total = resp["hits"]["total"]["value"]

outcome_buckets = aggs["outcomes"]["buckets"]
confirmed = next((b["doc_count"] for b in outcome_buckets if b["key"] == "confirmed"), 0)

lock_contention   = next((b["doc_count"] for b in outcome_buckets if b["key"] == "lock_contention"), 0)
seat_unavailable  = next((b["doc_count"] for b in outcome_buckets if b["key"] == "seat_unavailable"), 0)
total_contention  = lock_contention + seat_unavailable

contention_rate = round(total_contention / total, 4) if total > 0 else 0
anomaly = contention_rate > 0.3  # >30% contention rate = anomalous

return {
    "contention": {
        "total": total_contention,
        "lock_contention": lock_contention,
        "seat_unavailable": seat_unavailable,
    },
    "contention_rate": contention_rate,
    "anomaly_detected": anomaly,
    "anomaly_reason": "contention_rate > 30%" if anomaly else None,
    "over_time": [
        {
            "timestamp": b["key_as_string"],
            "total": b["doc_count"],
            "outcomes": b["outcomes"]["buckets"]
        }
        for b in aggs["over_time"]["buckets"]
    ]
}
```

`next((...), 0)` is a Python idiom — "find the first bucket where `b["key"] == "confirmed"`, default to `0` if none exists." This handles ES's behavior of **not returning zero-count buckets** — if zero `lock_contention` spans occurred, that bucket simply wouldn't appear in the results at all.

`total_contention = lock_contention + seat_unavailable` — this was a real bug we found and fixed during testing. The first version of this endpoint only checked for `lock_contention`, so it was blind to `seat_unavailable` — even when 75% of recent attempts were failing that way, `contention_rate` reported `0`. Fixing it was a one-line change, but it's a good example of how an aggregation can be *technically correct* while still answering the wrong question if the underlying business logic (two distinct failure modes) isn't fully accounted for.

**The `> 0.3` threshold is a hardcoded business rule**, not something ES computes — "if more than 30% of recent attempts are contention, flag it as anomalous." This number is arbitrary and would normally be tuned to your system (you could even derive it statistically — "what's the normal contention rate, plus 2 standard deviations?" — mirroring the Part 1 approach for duration).

### Why ES, why not something else, for this specific endpoint

This endpoint is the strongest case for ES in the whole project. Compare to alternatives:

**Postgres** could do `outcomes` and `locker_results` via `GROUP BY outcome`, and `duration_percentiles` via `PERCENTILE_CONT` (Postgres does support this). But `date_histogram` with a **nested** group-by inside each time bucket — "group by 5-minute window, then within each window group by outcome" — requires either `GROUP BY date_trunc('...'), outcome` (giving you a flat table you'd reshape into nested JSON yourself) or window functions. Possible, but noticeably more verbose, and the reshaping into timeline buckets becomes your application's job.

**Prometheus** — the standard tool for exactly this kind of "rate over time" question — would arguably be the *more natural* fit if this were your *only* requirement. But Prometheus stores numeric time-series (counters/gauges), not rich documents — it couldn't also answer "which seat type is statistically associated with success" (Part 1) or "find every trace matching this 2-step pattern" (Part 5, coming up). ES's advantage here isn't that it's *uniquely capable* of time-series aggregation — it's that **the same index, same documents, answer this AND the statistical AND the sequence questions**, without needing three separate systems.

---

*[Continued in Part 4 — the percolator, where queries become documents]*

## Part 4: Percolator — Flipping Query and Document

### The plain-English idea

Every endpoint so far follows the same shape: *you have documents sitting in an index, and you write a query to find/aggregate them.* The percolator does the **opposite**: *you store queries in an index, and you bring it a single new document — it tells you which stored queries that document would have matched.*

A useful mental model: normally you search a library's books for a topic. The percolator is like having a list of "standing alerts" — *"notify me the moment any new book mentions both 'volcano' and 'Iceland'"* — and instead of you searching, every new book gets checked against your list of standing interests the moment it arrives.

In our project, the "standing alerts" are things like *"any booking attempt where the seat locker says yes but the database says no"* — and every new `BookSeat` span gets checked against that list automatically.

### Step 1 — The percolator index — `trace-anomaly/app/percolator.py`

```python
RULES_INDEX_MAPPING = {
    "mappings": {
        "properties": {
            "query": {"type": "percolator"},
            "rule_name": {"type": "keyword"},
            "severity": {"type": "keyword"},
            "description": {"type": "text"},
            "Attributes.booking.outcome": {"type": "keyword"},
            "Attributes.locker.acquired": {"type": "boolean"},
            "Attributes.db.seat_available": {"type": "boolean"},
            "TraceStatus": {"type": "long"},
            "Name": {"type": "keyword"},
        }
    }
}

def ensure_percolator_index():
    es = get_es()
    if not es.indices.exists(index=PERCOLATOR_INDEX):
        es.indices.create(index=PERCOLATOR_INDEX, body=RULES_INDEX_MAPPING)
```

The field `"query": {"type": "percolator"}` is the entire trick — a **special field type** that tells ES "documents stored in this field aren't data, they're queries to be evaluated against other documents later." Everything else in the mapping mirrors the shape of the documents you'll later test against this index — ES needs to know these field types in advance to correctly evaluate stored queries like `{"term": {"Attributes.locker.acquired": false}}`.

### Step 2 — Storing the rules as documents

```python
rules = [
    {
        "id": "rule-lock-contention",
        "rule_name": "seat_lock_contention",
        "severity": "WARNING",
        "description": "Seat locker was not acquired — concurrent booking collision detected",
        "query": {"term": {"Attributes.locker.acquired": False}}
    },
    {
        "id": "rule-db-contention",
        "rule_name": "db_seat_unavailable",
        "severity": "CRITICAL",
        "description": "Seat unavailable at DB level despite passing locker — possible race condition",
        "query": {"term": {"Attributes.db.seat_available": False}}
    },
    {
        "id": "rule-booking-failed",
        "rule_name": "booking_outcome_anomaly",
        "severity": "ERROR",
        "description": "BookSeat span completed with non-confirmed outcome",
        "query": {
            "bool": {
                "must": [
                    {"term": {"Name": "BookSeat"}},
                    {"term": {"TraceStatus": 2}}
                ]
            }
        }
    },
    {
        "id": "rule-contention-spike",
        "rule_name": "lock_contention_outcome",
        "severity": "WARNING",
        "description": "Booking resulted in lock_contention outcome — seat taken by another user",
        "query": {"term": {"Attributes.booking.outcome": "lock_contention"}}
    },
]

for rule in rules:
    rule_id = rule.pop("id")
    es.index(index=PERCOLATOR_INDEX, id=rule_id, document=rule)
```

Look closely at `rule-db-contention`'s `"query"` field: `{"term": {"Attributes.db.seat_available": False}}`. This is a **completely normal Elasticsearch query** — exact same syntax as a `_search` call. The only thing special is *where it's stored* (inside a `percolator`-typed field) and *how it's later used* (against incoming documents, not against the index it lives in).

`es.index(index=PERCOLATOR_INDEX, id=rule_id, document=rule)` is also an **upsert** — calling this again with the same `id` overwrites the existing rule. This matters in practice: when we needed to fix the severity levels (see below), we just edited the Python and restarted the service — `register_default_rules()` runs on startup and re-indexed all 4 rules with their new severities automatically, no manual cleanup needed.

### A severity bug we found and fixed mid-project

Our first version of these rules had an inconsistency: `rule-contention-spike` (which fires when `outcome == "lock_contention"`) was marked **CRITICAL**, while `rule-lock-contention` (which fires on the *exact same underlying fact* — `Attributes.locker.acquired == false`) was marked **WARNING**. Two rules, describing the same event, with contradictory severities.

We fixed this with a coherent four-tier model:

| Rule | Old severity | New severity | Reasoning |
|---|---|---|---|
| `rule-lock-contention` | WARNING | WARNING | Fair-loss, self-healing — correct as-is |
| `rule-contention-spike` | CRITICAL | **WARNING** | Duplicate of above — aligned |
| `rule-booking-failed` | CRITICAL | **ERROR** | "This booking failed" — true, but not by itself an emergency |
| `rule-db-contention` | CRITICAL | CRITICAL | The actual structural concern — locker said yes, DB said no |

After the fix: a `lock_contention` span produces **2× WARNING**, and a `seat_unavailable` span produces **1× ERROR + 1× CRITICAL**. CRITICAL is now reserved exclusively for the genuine database-level race condition — the one signal that should actually page someone.

### Step 3 — Percolating: checking a new span against all stored rules

```python
def match_span_against_rules(span: dict) -> list[dict]:
    ensure_percolator_index()
    es = get_es()

    flat = {
        "Name": span.get("Name", ""),
        "TraceStatus": span.get("TraceStatus", 0),
        "Attributes.booking.outcome": span.get("Attributes", {}).get("booking", {}).get("outcome", ""),
        "Attributes.locker.acquired": span.get("Attributes", {}).get("locker", {}).get("acquired"),
        "Attributes.db.seat_available": span.get("Attributes", {}).get("db", {}).get("seat_available"),
    }

    resp = es.search(
        index=PERCOLATOR_INDEX,
        body={
            "query": {
                "percolate": {
                    "field": "query",
                    "document": flat
                }
            }
        }
    )

    return [
        {
            "rule_id": hit["_id"],
            "rule_name": hit["_source"]["rule_name"],
            "severity": hit["_source"]["severity"],
            "description": hit["_source"]["description"],
        }
        for hit in resp["hits"]["hits"]
    ]
```

Two things happening here:

**The `flat` dict** — manually pulling specific fields out of the deeply-nested span into a flat structure with dotted keys, matching the mapping from Step 1. Pure Python, no ES involved.

**The percolate query:**
```python
"query": {
    "percolate": {
        "field": "query",       # which field holds the stored queries
        "document": flat        # the new document to test against all of them
    }
}
```

This is the entire mechanism. ES evaluates `flat` against every stored rule's query and returns the rules whose query would have matched `flat` as if it were a real document.

### Real test — a span with both layers present

We pulled the parent `BookSeat` span for a `seat_unavailable` trace:

```powershell
'{"query":{"bool":{"must":[{"term":{"TraceId.keyword":"25963557a10bef0bbaaed39e778a56ad"}},{"term":{"Name.keyword":"BookSeat"}}]}}}' | Out-File -FilePath "$env:TEMP\query-parent-span.json" -Encoding utf8

curl.exe "http://localhost:9200/irctc-traces/_search?pretty" -H "Content-Type: application/json" --data-binary "@$env:TEMP\query-parent-span.json"
```

```json
{
  "@timestamp": "2026-06-14T21:21:34.176321948Z",
  "Attributes": {
    "booking": {
      "outcome": "seat_unavailable",
      "locker_hit": true,
      "seat_id": 80,
      "train_id": 8
    },
    "db": { "seat_available": false },
    "locker": { "acquired": true },
    "meta": {
      "client_request_id": "req-1-1781472094176338481",
      "lock_key": "seat_lock:8:80:2026-06-14"
    }
  },
  "Duration": 1651,
  "Name": "BookSeat",
  "TraceId": "25963557a10bef0bbaaed39e778a56ad",
  "TraceStatus": 2
}
```

POSTed to `/percolator/match` (wrapped as `{"span": {...}}`):

```json
{
  "fired_rules": [
    {
      "rule_id": "rule-db-contention",
      "rule_name": "db_seat_unavailable",
      "severity": "CRITICAL",
      "description": "Seat unavailable at DB level despite passing locker — possible race condition"
    },
    {
      "rule_id": "rule-booking-failed",
      "rule_name": "booking_outcome_anomaly",
      "severity": "ERROR",
      "description": "BookSeat span completed with non-confirmed outcome"
    }
  ],
  "rule_count": 2,
  "alerted": true
}
```

Exactly as expected: `locker.acquired: true` + `db.seat_available: false` + `TraceStatus: 2` → both `rule-db-contention` and `rule-booking-failed` fire. `rule-lock-contention` and `rule-contention-spike` correctly stay silent, since this span's outcome wasn't `lock_contention` and the locker *was* acquired.

### An important design decision: enriching the parent span

This worked cleanly because the parent `BookSeat` span carries `locker.acquired` and `db.seat_available` *directly* — but that wasn't true initially. Originally, those fields only existed on the **child spans** (`SeatLocker.TryLock` and `BookSeat.DBTransaction` respectively). The percolator rules referencing them could never fire against the parent span, because the fields simply weren't there.

The fix was in the Go service (`gin-booking/internal/booking/service.go`) — mirror these two booleans onto the parent span's attributes at the moment they're computed:

```go
if !acquired {
    span.SetAttributes(
        attribute.String("booking.outcome", "lock_contention"),
        attribute.Bool("booking.locker_hit", false),
        // Mirrored onto the parent span so percolator rules can match
        // on the full booking context in one document.
        attribute.Bool("locker.acquired", false),
    )
    ...
}
```

```go
available, err := s.repo.IsSeatAvailableForDate(req.SeatID, req.JourneyDate)
if err != nil || !available {
    ...
    span.SetAttributes(
        attribute.String("booking.outcome", "seat_unavailable"),
        // Mirrored onto the parent span for the same reason.
        attribute.Bool("db.seat_available", false),
    )
    ...
}
```

This is a small but important architectural choice: **one self-contained span per booking attempt, carrying its full business context, can be percolated against all rules in one pass** — rather than needing to percolate three separate spans per trace and somehow combine the results.

### Step 4 — The alerting poller — `trace-anomaly/app/alerting.py`

The percolator alone is *reactive on-demand* — give it one document, it tells you what matches. The poller turns this into a continuously-running alert system: every 10 seconds, find new spans, percolate them, write any matches to a new `irctc-alerts` index.

```python
_last_checked: str | None = None

def _poll_once():
    global _last_checked
    es = get_es()

    if _last_checked is None:
        _last_checked = "now-5m"

    query = {
        "bool": {
            "must": [
                {"term": {"Name.keyword": "BookSeat"}},
                {"range": {"@timestamp": {"gt": _last_checked}}}
            ]
        }
    }

    resp = es.search(
        index=TRACES_INDEX,
        body={
            "query": query,
            "sort": [{"@timestamp": {"order": "asc"}}],
            "size": 100,
        }
    )

    hits = resp["hits"]["hits"]
    if not hits:
        return 0

    new_alerts = 0
    newest_ts = _last_checked

    for hit in hits:
        span = hit["_source"]
        ts = span.get("@timestamp")
        if ts:
            newest_ts = ts

        fired = match_span_against_rules(span)
        if not fired:
            continue

        attrs = span.get("Attributes", {})
        booking = attrs.get("booking", {})

        for rule in fired:
            doc = {
                "alert_time": datetime.now(timezone.utc).isoformat(),
                "trace_id": span.get("TraceId"),
                "span_id": span.get("SpanId"),
                "span_name": span.get("Name"),
                "service": span.get("Resource", {}).get("service", {}).get("name"),
                "outcome": booking.get("outcome"),
                "rule_id": rule["rule_id"],
                "rule_name": rule["rule_name"],
                "severity": rule["severity"],
                "description": rule["description"],
                "span_timestamp": ts,
            }
            es.index(index=ALERTS_INDEX, document=doc)
            new_alerts += 1

    if newest_ts and newest_ts != "now-5m":
        _last_checked = newest_ts

    return new_alerts


async def alert_poller_loop():
    while True:
        try:
            count = _poll_once()
            if count > 0:
                logger.info("Alert poller: %d new alert(s) written", count)
        except Exception as e:
            logger.error("Alert poller error: %s", e)
        await asyncio.sleep(POLL_INTERVAL_SECONDS)
```

The key mechanism is the **watermark** — `_last_checked`. Each poll queries for spans with `@timestamp > _last_checked` (a `range` query with `gt`, strictly greater-than, so the same span never gets processed twice), percolates each one, writes matches to `irctc-alerts`, then advances the watermark to the newest timestamp seen. The `"now-5m"` initial value prevents flooding on startup — the poller doesn't try to reprocess your entire history the moment it boots.

Started in `main.py`:
```python
@app.on_event("startup")
async def startup():
    register_default_rules()
    asyncio.create_task(alert_poller_loop())
```

`asyncio.create_task` schedules this as a background coroutine running *alongside* FastAPI's normal request handling — it doesn't block incoming HTTP requests.

### Real result — fully automatic alerts, zero manual calls

After our concurrency burst, **without calling `/percolator/match` even once**, `GET /alerts` returned:

```json
{
  "total": 11,
  "returned": 11,
  "alerts": [
    {
      "alert_time": "2026-06-14T21:22:06.004477+00:00",
      "trace_id": "25963557a10bef0bbaaed39e778a56ad",
      "span_name": "BookSeat",
      "outcome": "seat_unavailable",
      "rule_id": "rule-db-contention",
      "rule_name": "db_seat_unavailable",
      "severity": "CRITICAL",
      "description": "Seat unavailable at DB level despite passing locker — possible race condition",
      "span_timestamp": "2026-06-14T21:21:34.176321948Z"
    },
    {
      "alert_time": "2026-06-14T21:22:05.995534+00:00",
      "trace_id": "25963557a10bef0bbaaed39e778a56ad",
      "span_name": "BookSeat",
      "outcome": "seat_unavailable",
      "rule_id": "rule-booking-failed",
      "rule_name": "booking_outcome_anomaly",
      "severity": "ERROR",
      "description": "BookSeat span completed with non-confirmed outcome",
      "span_timestamp": "2026-06-14T21:21:34.176321948Z"
    },
    {
      "trace_id": "2dc7e101d471ac16354af47e126f2bcc",
      "span_name": "BookSeat",
      "outcome": "lock_contention",
      "rule_id": "rule-contention-spike",
      "rule_name": "lock_contention_outcome",
      "severity": "WARNING",
      "description": "Booking resulted in lock_contention outcome — seat taken by another user",
      "span_timestamp": "2026-06-14T21:21:33.969132465Z"
    },
    {
      "trace_id": "2dc7e101d471ac16354af47e126f2bcc",
      "span_name": "BookSeat",
      "outcome": "lock_contention",
      "rule_id": "rule-lock-contention",
      "rule_name": "seat_lock_contention",
      "severity": "WARNING",
      "description": "Seat locker was not acquired — concurrent booking collision detected",
      "span_timestamp": "2026-06-14T21:21:33.969132465Z"
    }
  ]
}
```

11 alerts, all generated within ~10 seconds of the spans being written, with the corrected severity model: `seat_unavailable` → CRITICAL + ERROR; `lock_contention` → 2× WARNING. The poller picked these up, percolated them, and logged the results — no human in the loop.

### Why ES, why not elsewhere

The percolator is a **genuinely unusual feature** — most databases simply don't have an equivalent.

**Postgres** has no percolator equivalent. The closest analog would be `pg_notify`/triggers combined with a rules table you manually evaluate row-by-row — for each new row, loop through your rules table and run each rule's `WHERE` clause as a separate query against that one row. For 4 rules, that's 4 extra queries per new document. The percolator does all 4 (or 400) rule evaluations in **one** request, because internally ES compiles the stored queries into the same Lucene query execution engine used for normal search — it's reusing its own query engine in reverse.

**Kafka + a rules engine** (Flink CEP, or a custom consumer) is the more "proper" production answer for this *pattern* at very high throughput — built for continuous stream processing, would scale to much higher event rates than polling ES every 10 seconds. For our project's scale, the percolator + polling is simpler (no Kafka infrastructure) and the conceptual point — "ES queries can be stored and evaluated against incoming documents" — is the demonstrable feature, which a Flink-based system wouldn't showcase at all (it'd just be regular stream processing code, nothing ES-specific).

**The honest framing:** the percolator is elegant for *moderate* rule counts and *moderate* event rates being checked *periodically* — exactly our use case. If you had 10,000 rules and needed sub-second reaction to every single span, you'd outgrow polling-based percolation and want a streaming architecture. For "check every new booking against a handful of contention-detection rules every 10 seconds," it's a clean, minimal-infrastructure fit.

---

*[Continued in Part 5 — EQL and the limits of sequence detection]*

## Part 5: EQL — `/eql/race-conditions`

### The plain-English idea

Every aggregation we've used so far (`significant_terms`, `terms`, `percentiles`, `date_histogram`) answers questions about **a collection of documents treated as a bag** — "what's common," "what's the average," "how many fall into each bucket." None of them care about **order** or **relationships between specific documents**.

EQL (Event Query Language) asks a fundamentally different kind of question: **"Find me cases where Event A happened, and then Event B happened afterward, for the *same* trace, within a short time window."** This is a question about a *sequence* — order matters, and the two events must be linked (same `TraceId`) and close together in time.

In our project: *"Find every booking attempt where the in-memory locker said 'yes, you got it' (`SeatLocker.TryLock` with `acquired=true`), and then — within the same trace, within 5 seconds — the database transaction said 'actually no, this seat is gone' (`BookSeat.DBTransaction` with `seat_available=false`)."* That's the exact shape of the second-layer race condition.

### The query — `trace-anomaly/app/eql.py`

```python
RACE_CONDITION_QUERY = """
sequence by TraceId with maxspan=5s
  [any where Name.keyword == "SeatLocker.TryLock" and Attributes.locker.acquired == true]
  [any where Name.keyword == "BookSeat.DBTransaction" and Attributes.db.seat_available == false]
"""
```

**`sequence by TraceId`** — group documents by `TraceId`, and look for an ordered sequence of events *within each group*. Without `by TraceId`, EQL would look for any event A followed by any event B anywhere in the whole index, regardless of whether they belong to the same booking attempt — which would be meaningless (matching one user's lock acquisition with a completely different user's DB rejection, purely because of timing).

**`with maxspan=5s`** — the two events must occur within 5 seconds of each other. A safety bound — without it, EQL would consider matches across arbitrarily long time gaps, which is both semantically odd and computationally expensive.

**`[any where ...]`** — each square-bracket block defines one "event" in the sequence, with a filter that looks almost exactly like a normal ES query condition, just in EQL's own syntax:

```
[any where Name.keyword == "SeatLocker.TryLock" and Attributes.locker.acquired == true]
```

is conceptually equivalent to:
```json
{"bool": {"must": [
    {"term": {"Name.keyword": "SeatLocker.TryLock"}},
    {"term": {"Attributes.locker.acquired": true}}
]}}
```

**The order of the two bracket blocks matters.** EQL requires the *first* bracket's matching event to occur **before** the *second* bracket's matching event, in time, within the same `TraceId` group, within `maxspan`.

### Running it — `es.eql.search`, a different API entirely

```python
def find_race_conditions(size: int = 20) -> dict:
    es = get_es()

    resp = es.eql.search(
        index=TRACES_INDEX,
        body={
            "query": RACE_CONDITION_QUERY,
            "size": size,
        }
    )

    sequences = resp.get("hits", {}).get("sequences", [])

    results = []
    for seq in sequences:
        events = seq.get("events", [])
        trace_id = seq.get("join_keys", [None])[0]

        lock_event = events[0]["_source"] if len(events) > 0 else {}
        db_event = events[1]["_source"] if len(events) > 1 else {}

        results.append({
            "trace_id": trace_id,
            "lock_acquired_at": lock_event.get("@timestamp"),
            "db_rejected_at": db_event.get("@timestamp"),
            "seat_id": lock_event.get("Attributes", {}).get("locker", {}).get("key"),
            "lock_span_id": lock_event.get("SpanId"),
            "db_span_id": db_event.get("SpanId"),
            "db_duration_us": db_event.get("Duration"),
        })

    return {
        "pattern": "lock_acquired_then_db_rejected",
        "total_matches": len(results),
        "matches": results,
    }
```

Note `es.eql.search` — a **different endpoint** than `es.search`. Regular aggregations and percolator both go through `_search` with JSON query bodies. EQL has its own dedicated endpoint (`_eql/search`) because the response shape is fundamentally different — instead of `hits.hits` (a flat list of matching documents), you get `hits.sequences` (a list of *matched sequences*, where each contains the *group* of events that satisfied the pattern). `seq["join_keys"]` gives you the value of the field you grouped by (here, `TraceId`).

### The real result

```bash
# To reproduce: GET /eql/race-conditions
```

```json
{
  "pattern": "lock_acquired_then_db_rejected",
  "total_matches": 4,
  "matches": [
    {
      "trace_id": "0b03e993a5e49109e7ae6ac9fb165b97",
      "lock_acquired_at": "2026-06-14T20:17:54.852194989Z",
      "db_rejected_at": "2026-06-14T20:17:54.852209754Z",
      "seat_id": "seat_lock:6:51:2026-06-14",
      "db_duration_us": 3213
    },
    {
      "trace_id": "877970f5b9621c4d73d72472a4980370",
      "lock_acquired_at": "2026-06-14T20:17:54.855972681Z",
      "db_rejected_at": "2026-06-14T20:17:54.855984119Z",
      "seat_id": "seat_lock:6:51:2026-06-14",
      "db_duration_us": 2548
    },
    {
      "trace_id": "ba8a1de9bf12211732cb1071491ba280",
      "lock_acquired_at": "2026-06-14T20:17:54.898879554Z",
      "db_rejected_at": "2026-06-14T20:17:54.898892523Z",
      "seat_id": "seat_lock:6:51:2026-06-14",
      "db_duration_us": 2179
    },
    {
      "trace_id": "65052c786d6c7e383118c152e3d4f0c6",
      "lock_acquired_at": "2026-06-14T20:17:54.908501130Z",
      "db_rejected_at": "2026-06-14T20:17:54.908518074Z",
      "seat_id": "seat_lock:6:51:2026-06-14",
      "db_duration_us": 2119
    }
  ]
}
```

All 4 matches share the exact same `seat_id: "seat_lock:6:51:2026-06-14"`, with timestamps spanning **~56 milliseconds**. EQL surfaced the *connectedness* of these events — not just "6 things failed," but "6 things failed in the exact same way, on the exact same seat, almost simultaneously."

### An honest finding: only 4 of 6

We had **6** `seat_unavailable` spans total, but EQL's `sequence` only matched **4**. We dug into the 2 misses (`0afb15e7cbbc6e9077eb633fb8b7850e` and `616152ff513907cdd562993794b23f67`) expecting to find a structural difference — maybe a missing span, maybe a timestamp ordering issue.

We checked the full span list for both missed traces:

```powershell
'{"query":{"term":{"TraceId.keyword":"616152ff513907cdd562993794b23f67"}},"_source":["Name","@timestamp","Attributes.locker","Attributes.db"],"sort":[{"@timestamp":{"order":"asc"}}]}' | Out-File -FilePath "$env:TEMP\query-trace-detail.json" -Encoding utf8
curl.exe "http://localhost:9200/irctc-traces/_search?pretty" -H "Content-Type: application/json" --data-binary "@$env:TEMP\query-trace-detail.json"
```

Both missed traces had **all 3 spans present** (`SeatLocker.TryLock`, `BookSeat`, `BookSeat.DBTransaction`), with `SeatLocker.TryLock` correctly timestamped *before* `BookSeat.DBTransaction`, both conditions individually true, well within `maxspan=5s` — structurally **identical** to the 4 that matched. The full timestamp picture:

| TraceId | `@timestamp` (ms) | Matched? |
|---|---|---|
| `0b03e993...` | `.852` | ✅ |
| `877970f5...` | `.855` | ✅ |
| `0afb15e7...` | `.861` | ❌ |
| `ba8a1de9...` | `.898` | ✅ |
| `65052c78...` | `.908` | ✅ |
| `616152ff...` | `.912` | ❌ |

No pattern by position (not first/last), no pattern by structure. We increased `size` to rule out a result-limit cutoff — `total_matches` stayed at 4.

**Our honest conclusion:** this is most likely an **EQL engine-level limitation** with very dense, near-simultaneous trace batches — possibly related to how EQL internally deduplicates or processes sequences when many independent matches exist within a tight timestamp window — rather than a flaw in our query logic. Both misses are structurally indistinguishable from the hits.

**We're including this rather than hiding it**, because it's a genuinely useful finding: *"EQL correctly identified 4 of 6 actual race conditions — a 67% detection rate on this pattern. The 2 misses have structurally identical span sequences to the 4 hits. This is a real operational caveat: EQL sequence matching should be validated against ground truth, not treated as exhaustive — especially under bursty, near-simultaneous event volumes."*

### Why ES — and where ES is genuinely *not* the natural fit

This is the most important "honest tradeoffs" section, because EQL is the feature where ES is **least** uniquely positioned.

**What EQL was actually built for:** EQL originated in the **security/threat-detection world** — designed for questions like *"find a process that spawned a shell, which then made an outbound network connection, within 30 seconds"* — literally the same "sequence by process_id, event A then event B, within maxspan" shape. Elastic adopted EQL into Elasticsearch as part of their security/SIEM product line. Using it here means borrowing a tool from intrusion-detection and repurposing it for "race condition detection" — a legitimate and clever repurposing, but worth being upfront that this is a feature *borrowed* from a different domain, not something ES designed from scratch for distributed tracing.

**Where it's not the best fit:** if sequence/causality detection across traces were your **primary, large-scale** need, purpose-built distributed tracing tools have better-suited features. **Jaeger/Tempo** have native trace-visualization showing the parent-child span tree directly — for a *single* trace, you don't need EQL at all, you'd just look at the span tree, which already encodes "this happened, then this child span happened." EQL's real value here is **cross-trace pattern matching** — "show me *every* trace, across the whole system, that exhibits this 2-step pattern" — which a single-trace view can't do. For that broader question, a system like **Honeycomb (BubbleUp)**, or even SQL with **window functions** (`LAG()`/`LEAD()` over spans ordered by trace+timestamp), could answer something similar, though with less readable syntax than EQL's `sequence`/`maxspan`.

**The honest summary:** *"EQL let us express a 2-step causal pattern across traces in roughly 3 lines, in a syntax originally designed for security event correlation. The same question is answerable in SQL with window functions, but EQL's syntax is unusually readable for 'A then B, same group, within N seconds' — and the fact that it's the same database already holding our `significant_terms` baseline and percolator rules meant we didn't need a fourth system just for this one question. That said, our 67% detection rate on structurally identical traces is a real limitation worth testing for in your own use case."*

---

## Part 6: Hybrid Mapping — Typed Fields + `flattened`

### What "mapping" means

When ES stores a JSON document, it needs to decide, for **every field**, *how to store it internally* — is it a number, a date, an exact-match string? This decision is the **mapping**, similar to column types in SQL, except ES often auto-creates it the first time it sees a new field.

Here's the catch: **every distinct field path becomes its own entry in the mapping.** `Attributes.booking.train_id`, `Attributes.booking.outcome`, `Attributes.db.seat_available` — each is a separate entry, with its own type, its own internal data structure.

### The problem this can create

Imagine code that did something like this (hypothetically — not what we did, but illustrative):

```go
span.SetAttributes(
    attribute.String(fmt.Sprintf("meta.header_%s", headerName), headerValue),
)
```

Where `headerName` could be any HTTP header a client sends — no fixed list. Every time a *new* header name appears, ES creates a brand-new mapping entry. Elasticsearch has a **default hard limit of 1000 fields per index**. Cross that limit, and **writes start failing outright** — "rejected: too many fields." This is **mapping explosion**.

### The two extremes

**Map everything explicitly** (what we do for `Attributes.booking.*`):
```
Attributes.booking.train_id    → long
Attributes.booking.outcome     → keyword
Attributes.db.seat_available   → boolean
Attributes.locker.acquired     → boolean
```
Full power — `significant_terms`, `percentiles`, `date_histogram` all need typed fields like this. But only works for a **known, bounded** set of fields.

**Map nothing — one giant blob**: never breaks, but you lose almost all query power. No `significant_terms`, no `percentiles`, nothing — just slow text search or application-side parsing.

### The hybrid — `flattened` as a middle ground

`flattened` says: *"this specific sub-tree can contain any keys, of any number — store the whole thing as ONE mapping entry, but still let me run basic `term`/`exists` queries on the individual keys inside it."*

```json
PUT /irctc-traces/_mapping
{
  "properties": {
    "Attributes": {
      "properties": {
        "meta": { "type": "flattened" }
      }
    }
  }
}
```

This is **one mapping entry** — `Attributes.meta` — period. No matter how many different keys later appear inside `Attributes.meta.*`, ES never creates new mapping entries for them.

### Visualizing the difference

```
Typed fields — each key = its own "column":
┌──────────────────────────────┬──────────┐
│ Attributes.booking.train_id   │ long     │  ← entry #1
│ Attributes.booking.outcome    │ keyword  │  ← entry #2
│ Attributes.db.seat_available  │ boolean  │  ← entry #3
│ Attributes.locker.acquired    │ boolean  │  ← entry #4
└──────────────────────────────┴──────────┘

Flattened field — ONE "column" no matter what's inside:
┌──────────────────────────────┬───────────┐
│ Attributes.meta                │ flattened │  ← entry #5 (forever)
└──────────────────────────────┴───────────┘
   Internally stores: { "lock_key": "...", "client_request_id": "..." }
   Adding a new key tomorrow does NOT create a new entry.
```

### What we added — `gin-booking/internal/booking/service.go`

```go
// ── Hybrid mapping demo ──────────────────────────────────────────────
// meta.* attributes land in Attributes.meta, mapped as `flattened` —
// arbitrary key-value pairs queryable via exists/term but not given
// individual field mappings.
span.SetAttributes(
    attribute.String("meta.lock_key", lockKey),
    attribute.String("meta.client_request_id", fmt.Sprintf("req-%d-%d", req.UserID, time.Now().UnixNano())),
)
```

### What you can and can't do with each

| | `Attributes.booking.outcome` (keyword) | `Attributes.meta.lock_key` (flattened) |
|---|---|---|
| `term` query | ✅ | ✅ |
| `exists` query | ✅ | ✅ |
| `significant_terms` / JLH | ✅ — this is how `/baseline` works | ⚠️ technically possible but loses precision |
| `percentiles` / numeric stats | ✅ (if numeric type) | ❌ — flattened treats everything as strings internally |
| Relevance scoring | ✅ | ❌ |
| New keys without breaking | ❌ — new key = new mapping entry | ✅ — unlimited new keys, always safe |

### Real result — confirmed in production data

```powershell
'{"query":{"term":{"Name.keyword":"BookSeat"}},"size":1,"_source":["Attributes.meta","@timestamp"],"sort":[{"@timestamp":{"order":"desc"}}]}' | Out-File -FilePath "$env:TEMP\query-meta2.json" -Encoding utf8
curl.exe "http://localhost:9200/irctc-traces/_search?pretty" -H "Content-Type: application/json" --data-binary "@$env:TEMP\query-meta2.json"
```

```json
{
  "@timestamp": "2026-06-11T10:20:26.842919031Z",
  "Attributes": {
    "meta": {
      "client_request_id": "req-2-1781173226843018438",
      "lock_key": "seat_lock:10:91:2026-06-11"
    }
  }
}
```

Both `Attributes.meta.lock_key` and `Attributes.meta.client_request_id` are present, queryable via `exists`/`term`, without either contributing a separate field mapping — alongside the explicitly typed `Attributes.booking.train_id: long`, `Attributes.booking.outcome: keyword` etc. in the same document.

### The honest caveat

Our two example fields — `lock_key` and `client_request_id` — use **fixed key names** with *variable values*. ES handles many distinct *values* in a normal `keyword` field just fine; what `flattened` specifically protects against is unbounded distinct *keys* (like the hypothetical `meta.header_X-Custom-Foo` example above). So: **our implementation correctly demonstrates the `flattened` mapping mechanism and pattern**, but our specific two fields weren't actually at risk of mapping explosion — a more realistic trigger would be dynamic key *names*, not just dynamic values.

### Why ES, and the honest tradeoff vs Postgres `jsonb`

`flattened` doesn't have a direct equivalent in Postgres — the closest analog is `jsonb`, which lets you store arbitrary JSON in one column and query into it with `->`/`->>` operators. The difference: Postgres's `jsonb` is *always* available as a general-purpose escape hatch — you could store **everything** as `jsonb` and never define a typed column. ES's philosophy is the opposite — typed fields are the default (because that's what makes aggregations fast), and `flattened` is the *exception* you opt into for specific sub-trees that need schema flexibility.

**The tradeoff:** `jsonb` and `flattened` solve the same underlying problem (arbitrary nested keys without schema migrations), but Postgres's version is more *general* — full JSON query operators, indexable with GIN indexes. ES's `flattened` is more *restrictive* by design — no deep aggregations, no scoring — **specifically because** that restriction is what prevents mapping explosion. It's a deliberate "less powerful but safe at scale" tradeoff, vs. `jsonb`'s "fully powerful but you're responsible for not creating a billion distinct keys yourself."

---

## Wrapping Up — The Full Picture

| # | Endpoint / Feature | ES Feature | What it answers | Real result |
|---|---|---|---|---|
| 1 | `/baseline` | `significant_terms` + JLH, `extended_stats`, `terms` | "What's statistically normal?" | 15 confirmed bookings → SLEEPER scores 10.77, slow threshold 21.4ms |
| 2 | `/analyze`, `/analyze/{trace_id}` | (mostly Python, baseline-driven) | "Is this *one* trace normal?" | seat_unavailable → 3 CRITICAL flags; lock_contention → 2 CRITICAL + 1 WARNING |
| 3 | `/contention/summary` | `terms`, `percentiles`, `date_histogram` | "What's happening *right now*?" | 36% contention rate → anomaly_detected: true |
| 4 | `/percolator/match`, `/alerts` | `percolator` | "Does this new event match any standing alert rule?" | 11 alerts auto-generated within 10s, zero manual calls |
| 5 | `/eql/race-conditions` | EQL `sequence` | "Find every trace matching this 2-step pattern" | 4/6 race conditions found — 67% detection rate, documented limitation |
| 6 | `Attributes.meta` mapping | `flattened` field type | "Store arbitrary keys without mapping explosion" | confirmed live in production spans |

### The honest sales pitch

Elasticsearch's real strength in this project isn't that any *one* of these six features is uniquely impossible elsewhere — for nearly every one, we found a credible alternative (Postgres with application-side math, Prometheus, Kafka/Flink, Jaeger/Tempo, `jsonb`). **The strength is that all six live in the same index, queried with the same client, against the same documents** — we never needed to stand up a second database, sync data between systems, or reconcile schemas across tools. `irctc-traces` is simultaneously the statistical baseline source, the per-trace debugger, the live dashboard backend, the alert rule engine, and the sequence-pattern detector.

That consolidation is the actual pitch — not "ES can do things nothing else can," but "ES can do *enough different things, well enough*, in one place, that for a project at this scale, you genuinely don't need four other systems."

And where it falls short — EQL's 67% detection rate, `significant_terms`'s silent top-3 truncation, the percolator's polling-based latency — we found those by testing, not by reading documentation. That's the same spirit as the first post's "I broke Elasticsearch and that taught me more than the docs" — breaking things, understanding why, and being honest about what you find.

---

*All code referenced is in `gin-booking/internal/booking/service.go`, `gin-booking/telemetry/telemetry.go`, `trace-anomaly/app/{baseline,analyzer,percolator,alerting,eql,main}.py`, and the OTel Collector config at `otel-collector/otel-collector-config.yaml`.*
