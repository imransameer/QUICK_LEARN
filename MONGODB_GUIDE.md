# The Complete MongoDB Reference Book

> **For:** Junior developers and students learning MongoDB for the first time
> **Engine:** MongoDB 7.0+ on `mongosh` (MongoDB Shell). No Compass, no drivers — just the shell.
> **Goal:** Learn MongoDB fast. Every line earns its place. No filler.

---

# How to Read This Book

Every chapter follows the same structure:

1. **Purpose** — What this chapter covers, in one line
2. **Skeleton** — The pattern of every command, annotated with arrows (learn the pattern, not every variation)
3. **Visual Overview** — How commands relate to each other — read this before the details
4. **Command Reference** — Basic (must know), Intermediate (need to know), Advanced (nice to know)
5. **Rules to Remember** — The rules that bite you if you break them
6. **Theory** — How things work under the hood (short and direct)

---

# Read MongoDB Commands Like a Pro

Before you learn ANY command, understand this ONE pattern — every MongoDB command follows it:

```
db.collectionName.method({ arguments })
↑        ↑           ↑       ↑
│        │           │       └── WHAT to do (find, insertOne, updateMany, deleteOne...)
│        │           └── action you want to perform
│        └── WHICH table to use (users, orders, products...)
└── your current database (always starts with "db")
```

**Real example — break it down:**

```
db.users.find({ age: 30 })
│    │     │     └── filter: find documents where age equals 30
│    │     └── action: find (read data)
│    └── collection: the "users" table
└── current database
```

## Key Vocabulary — Learn These First

| Term | What It Is | Real Example |
|---|---|---|
| `db` | Your current database | Always at the start of every command |
| **Collection** | MongoDB's version of a "table" | `db.users` → the "users" collection |
| **Document** | MongoDB's version of a "row" | `{name: 'Alice', age: 30}` |
| **Field** | MongoDB's version of a "column" | `name`, `age`, `email` |
| **Method** | The action you want to perform | `.find()`, `.insertOne()`, `.updateMany()` |
| **`$operator`** | Tells MongoDB HOW to compare or change | `$gt` = greater than, `$set` = change a value |
| **Filter** | Which documents to target | `{age: {$gt: 18}}` → where age > 18 |
| **Projection** | Which fields to return | `{name: 1, age: 1}` → only name and age |

## Three Things That Confuse Beginners

**1. `$` means "operator"** — If you see `$gt`, `$set`, `$push`, it's an operator telling MongoDB *how* to do something. Never forget the `$`.

```js
// WRONG — MongoDB thinks you want the literal text "gt"
db.users.find({age: {gt: 18}})

// RIGHT — $gt means "greater than"
db.users.find({age: {$gt: 18}})
```

**2. Dot notation means "nested"** — `'address.city'` means the `city` field *inside* the `address` subdocument. Think of it as `address → city`.

**3. `1` and `0` mean include/exclude** — `{name: 1}` = include name. `{password: 0}` = exclude password. You cannot mix them (except for `_id`).

## Reading Guide for Command Tables

Every command table has two columns for syntax:

| Column | What It Shows |
|---|---|
| **Pattern** | The structure with placeholders like `collectionName`, `filter`, `field` |
| **Example** | A real command with actual values so you can see it in action |

Pattern uses **descriptive names** so you always know what each part does. Example shows the real thing.

## 5-Minute Setup

```bash
# Start MongoDB (local)
mongosh

# Connect to a remote instance
mongosh "mongodb://user:pass@host:27017/dbname"

# Show current database
db

# Switch to (or create) a database
use mydb
```

---

# Chapter 1 — Databases, Collections & Documents

## Purpose

Databases hold collections. Collections hold documents. This chapter covers creating, switching, and deleting both — plus document anatomy and BSON data types.

## Skeleton

```
DATABASE LEVEL:

use databaseName                         ← switch to (or create) a database
↑   ↑
│   └── name of the database
└── command to switch database

db.dropDatabase()                        ← delete the current database
│  ↑
│  └── action: drop (delete) the entire database
└── current database

COLLECTION LEVEL:

db.createCollection('collectionName', { options })
│  ↑                ↑                  ↑
│  │                │                  └── settings (capped, validator, timeseries...)
│  │                └── name of the new collection
│  └── action: create a collection
└── current database

db.collectionName.drop()                 ← delete the collection
│  ↑           ↑
│  │           └── action: drop (delete) the collection
│  └── which collection to drop
└── current database
```

## Visual Overview — Relationships

```
┌─────────────┐     holds many     ┌──────────────┐     holds many    ┌──────────────┐
│  DATABASE   │ ─────────────────→ │  COLLECTION  │ ────────────────→ │  DOCUMENT    │
│  (mydb)     │                    │  (users)     │                   │  {name, age} │
└──────┬──────┘                    └──────┬───────┘                   └──────┬───────┘
       │                                  │                                  │
   use <name>                createCollection()                       insertOne()
   db.dropDatabase()         collectionName.drop()                    has _id field
   show dbs                  show collections                         max 16 MB
```

```
DATABASES, COLLECTIONS & DOCUMENTS
│
├── DATABASE
│   ├── use <databaseName>          → switch to / create database
│   ├── db.dropDatabase()          → delete current database
│   ├── show dbs                   → list all databases
│   └── db.stats()                 → database size info
│
├── COLLECTION
│   ├── db.createCollection('name')  → create new collection
│   │   ├── {capped: true, size: N}  → fixed-size, auto-deletes oldest
│   │   ├── {timeseries: {...}}      → optimized for time-series data
│   │   └── {validator: {...}}       → enforce document structure
│   ├── db.collectionName.drop()    → delete collection + all indexes
│   ├── db.collectionName.renameCollection('newName')
│   └── show collections            → list all collections
│
├── DOCUMENT
│   ├── BSON format (binary JSON)
│   ├── _id field (auto-generated ObjectId if you don't provide one)
│   ├── Maximum size: 16 MB
│   └── Field names: no $ prefix, no dots
│
└── VIEWS
    ├── db.createView('viewName', 'sourceCollection', [pipeline])
    │   → saved query, read-only, no stored data
    └── On-demand materialized view ($out / $merge)
```

## Command Reference

### Basic — Learn These First

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Switch database | `use databaseName` | `use mydb` | Switches to database (creates if new) |
| List databases | `show dbs` | `show dbs` | Lists all databases with data |
| List collections | `show collections` | `show collections` | Lists all collections in current db |
| Create collection | `db.createCollection('collectionName')` | `db.createCollection('users')` | Creates a new collection |
| Delete collection | `db.collectionName.drop()` | `db.users.drop()` | Deletes collection and all its indexes |
| Delete database | `db.dropDatabase()` | `db.dropDatabase()` | Deletes current database entirely |
| Insert document | `db.collectionName.insertOne({document})` | `db.users.insertOne({name: 'Alice'})` | Creates collection implicitly + inserts |
| List collection names | `db.getCollectionNames()` | `db.getCollectionNames()` | Returns array of collection names |

### Intermediate — Need to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Capped collection | `db.createCollection('name', {capped: true, size: N, max: N})` | `db.createCollection('log', {capped: true, size: 100000, max: 5000})` | Fixed-size, auto-deletes oldest docs |
| Schema validation | `db.createCollection('name', {validator: {$jsonSchema: {...}}})` | `db.createCollection('users', {validator: {$jsonSchema: {bsonType: 'object', required: ['name'], properties: {name: {bsonType: 'string'}}}}})` | Enforces document structure |
| Timeseries collection | `db.createCollection('name', {timeseries: {timeField: 'field', metaField: 'field'}})` | `db.createCollection('temps', {timeseries: {timeField: 'ts', metaField: 'sensor'}})` | Optimized for time-series data |
| Create view | `db.createView('viewName', 'sourceCollection', [pipeline])` | `db.createView('activeUsers', 'users', [{$match: {status: 'active'}}])` | Saved query, read-only |
| Rename collection | `db.collectionName.renameCollection('newName')` | `db.users.renameCollection('customers')` | Renames a collection |
| Access other database | `db.getSiblingDB('databaseName').collectionName.method()` | `db.getSiblingDB('otherdb').users.find()` | Access another database's collections |

### Advanced — Nice to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Validation level moderate | `{validator: ..., validationLevel: 'moderate'}` | `db.createCollection('users', {validator: {...}, validationLevel: 'moderate'})` | Only validates existing docs on update |
| Validation action warn | `{validator: ..., validationAction: 'warn'}` | `db.createCollection('users', {validator: {...}, validationAction: 'warn'})` | Warns on violation, still allows write |
| Collation | `db.createCollection('name', {collation: {locale: 'en', strength: 2}})` | `db.createCollection('users', {collation: {locale: 'en', strength: 2}})` | Case-insensitive defaults for collection |
| Clustered index | `db.createCollection('name', {clusteredIndex: {key: {_id: 1}, unique: true}})` | `db.createCollection('logs', {clusteredIndex: {key: {_id: 1}, unique: true}})` | Stores docs ordered by _id on disk (5.3+) |
| Database stats | `db.stats()` | `db.stats()` | Database size, collections count, indexes |
| Collection stats | `db.collectionName.stats()` | `db.users.stats()` | Collection size, document count, index sizes |

### Data Types Quick Reference

| Type | Example | Use Case |
|---|---|---|
| Double | `3.14` | Default number type |
| String | `'hello'` | Text data |
| Object | `{key: 'val'}` | Embedded (nested) document |
| Array | `[1, 2, 3]` | List of values |
| ObjectId | `ObjectId('507f...')` | Default `_id`, 12-byte auto-ID |
| Boolean | `true` / `false` | True/false flag |
| Date | `ISODate('2024-06-01')` | Timestamp with millisecond precision |
| Null | `null` | Explicit "no value" |
| Int32 | `NumberInt(42)` | 32-bit integer |
| Int64 / Long | `NumberLong('999...')` | 64-bit integer |
| Decimal128 | `NumberDecimal('9.99')` | Precise decimal (use for money!) |
| RegEx | `/pattern/i` | Regular expression |
| Timestamp | `Timestamp(0, 1)` | Internal replication timestamp |
| Binary | `BinData(0, '...')` | Binary files |
| UUID | `UUID('...')` | Universally unique ID |

## Rules to Remember

1. A database is created **lazily** — `use newdb` doesn't create it. The database is created when you insert the first document. `show dbs` won't show empty databases.

```js
use school              // switched to db school
show dbs                // school NOT listed yet
db.students.insertOne({name: 'Alice'})
show dbs                // school now listed
```

2. Every document **MUST** have an `_id` field. If you don't provide one, MongoDB generates an `ObjectId` automatically. The `_id` field is the primary key — always unique, always indexed.

3. Field names cannot start with `$` (reserved for operators) and cannot contain `.` (dot notation is for nested fields).

```js
// WRONG — will error
db.users.insertOne({'$special': 'value'})
db.users.insertOne({'first.name': 'Alice'})

// RIGHT
db.users.insertOne({special: 'value', name: {first: 'Alice'}})
```

4. Capped collections cannot be sharded, documents cannot be deleted manually (only the oldest auto-purges). Use them for logs, caches, and fixed-size queues.

5. Schema validation fires on inserts and updates. `validationLevel: 'strict'` (default) checks every write. `'moderate'` only validates existing documents when updated.

## Theory

### Document Model vs Relational Model

MongoDB stores data as **documents** in **collections**, not rows in tables. There is no fixed schema — documents in the same collection can have different fields. This means you can evolve your data model without migrations. The tradeoff: you must enforce structure yourself (via schema validation) rather than relying on the database.

### ObjectId Structure

An ObjectId is 12 bytes: 4-byte timestamp + 5-byte random value + 3-byte counter. ObjectIds are roughly sortable by creation time. You can extract the timestamp with `.getTimestamp()`.

### Views

A view is a saved aggregation pipeline that runs each time you query it. It stores no data — it's a window into the source collection. Views are read-only. Use them to restrict fields (security) or pre-filter data.

```js
db.createView('highValueOrders', 'orders', [
  {$match: {total: {$gt: 1000}}},
  {$project: {_id: 0, customer: 1, total: 1}}
])
db.highValueOrders.find()   // query it like any collection
```

---

# Chapter 2 — CRUD: Create

## Purpose

Create operations put data into MongoDB. Use `insertOne()` for a single document, `insertMany()` for multiple, and `bulkWrite()` for mixed operations.

## Skeleton

```
SINGLE DOCUMENT:

db.collectionName.insertOne({ document }, { writeConcern })
│        ↑          ↑         ↑           ↑
│        │          │         │           └── durability settings (optional)
│        │          │         └── the data to store {field: value, ...}
│        │          └── action: insert ONE document
│        └── which collection to insert into
└── current database

MULTIPLE DOCUMENTS:

db.collectionName.insertMany([{ doc1 }, { doc2 }], { ordered: true/false })
│        ↑          ↑          ↑                   ↑
│        │          │          │                   └── stop on error? (default: true)
│        │          │          └── array of documents to insert
│        │          └── action: insert MANY documents
│        └── which collection
└── current database

BULK WRITE (mixed insert + update + delete):

db.collectionName.bulkWrite([ operations ], { ordered: true/false })
│        ↑          ↑          ↑              ↑
│        │          │          │              └── stop on error? (default: true)
│        │          │          └── array of mixed operations
│        │          └── action: bulk write (mix of insert/update/delete)
│        └── which collection
└── current database
```

## Visual Overview — Relationships

```
┌──────────┐  inserts into  ┌──────────────┐
│ insertOne│ ──────────────→│  COLLECTION  │
│ insertMany│ ──────────────→│  (one doc    │
│ bulkWrite │ ──────────────→│   at a time) │
└─────┬────┘                 └──────────────┘
      │ returns
      ↓
┌──────────────┐
│  insertedId  │  ← the _id of the new document
│  insertedIds │  ← object mapping index → _id
│  acknowledged│  ← did the server confirm?
└──────────────┘

CREATE (INSERT)
│
├── SINGLE DOCUMENT
│   ├── insertOne() → insert one document, returns insertedId
│   └── Auto-creates collection if it doesn't exist
│
├── MULTIPLE DOCUMENTS
│   ├── insertMany() → insert array of documents
│   ├── ordered: true (default) → stops on first error
│   └── ordered: false → continues past errors, reports all
│
├── BULK WRITE
│   └── bulkWrite() → mix inserts, updates, deletes in one call
│       ├── insertOne: {document: {...}}
│       ├── updateOne: {filter: {...}, update: {...}}
│       ├── updateMany: {filter: {...}, update: {...}}
│       ├── deleteOne: {filter: {...}}
│       ├── deleteMany: {filter: {...}}
│       └── replaceOne: {filter: {...}, replacement: {...}}
│
└── WRITE CONCERN (how sure do you want to be?)
    ├── w: 1 (default) → primary acknowledges
    ├── w: 'majority' → majority of replica set acknowledges
    ├── w: 0 → fire-and-forget, no confirmation
    ├── j: true → wait for journal flush to disk
    └── wtimeout: <ms> → timeout waiting for acknowledgment
```

## Command Reference

### Basic — Learn These First

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Insert one | `db.collectionName.insertOne({document})` | `db.users.insertOne({name: 'Alice', age: 30})` | Inserts one document, returns `_id` |
| Insert many | `db.collectionName.insertMany([{doc1}, {doc2}])` | `db.users.insertMany([{name: 'Bob'}, {name: 'Charlie'}])` | Inserts multiple documents at once |
| Insert many (continue on error) | `db.collectionName.insertMany([{docs}], {ordered: false})` | `db.users.insertMany([{name: 'Bob'}, {name: 'Charlie'}], {ordered: false})` | Continues past errors |

### Intermediate — Need to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Write concern majority | `db.collectionName.insertOne({document}, {writeConcern: {w: 'majority'}})` | `db.users.insertOne({name: 'A'}, {writeConcern: {w: 'majority'}})` | Waits for replica majority |
| Write concern journal | `db.collectionName.insertOne({document}, {writeConcern: {j: true}})` | `db.users.insertOne({name: 'A'}, {writeConcern: {j: true}})` | Waits for journal flush to disk |
| Write concern with timeout | `db.collectionName.insertOne({document}, {writeConcern: {w: 2, wtimeout: 5000}})` | `db.users.insertOne({name: 'A'}, {writeConcern: {w: 2, wtimeout: 5000}})` | Timeout waiting for acknowledgment |
| Bulk write | `db.collectionName.bulkWrite([{operations}])` | `db.users.bulkWrite([{insertOne: {document: {x: 1}}}, {updateOne: {filter: {x: 1}, update: {$set: {y: 2}}}}])` | Mixed batch of operations |

### Advanced — Nice to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Unacknowledged write | `db.collectionName.insertOne({document}, {writeConcern: {w: 0}})` | `db.users.insertOne({name: 'A'}, {writeConcern: {w: 0}})` | Fire-and-forget, fastest, no error check |
| Bulk with upsert | `db.collectionName.bulkWrite([{updateOne: {filter, update, upsert: true}}])` | `db.users.bulkWrite([{updateOne: {filter: {email: 'a@b.com'}, update: {$set: {name: 'A'}}, upsert: true}}])` | Insert-or-update in bulk |
| Bypass validation | `db.collectionName.insertOne({document}, {bypassDocumentValidation: true})` | `db.users.insertOne({name: 'A'}, {bypassDocumentValidation: true})` | Skip validation (requires special role) |
| Comment | `db.collectionName.insertOne({document}, {comment: 'text'})` | `db.users.insertOne({name: 'A'}, {comment: 'batch #4'})` | Tag operation in logs/profiler |

## Rules to Remember

1. `insertMany()` with `ordered: true` (default) **stops on the first error**. Documents before the error are inserted; documents after are not. With `ordered: false`, all documents are attempted.

```js
// First doc fails (duplicate _id), second never attempted
db.users.insertMany([
  {_id: 1, name: 'A'},
  {_id: 1, name: 'B'},  // duplicate — stops here
  {_id: 2, name: 'C'}
])

// All three attempted, errors reported per-document
db.users.insertMany([
  {_id: 1, name: 'A'},
  {_id: 1, name: 'B'},
  {_id: 1, name: 'C'}
], {ordered: false})
```

2. `_id` is **always unique**. Inserting a document with an `_id` that already exists causes a `DuplicateKeyError`.

3. `bulkWrite()` supports up to 100,000 operations per call. For extremely large batches, split into multiple `bulkWrite()` calls.

4. `w: 0` (unacknowledged write) means the driver sends the write and doesn't wait for any response. Use only for non-critical data like logs.

## Theory

### How Insert Works

`insertOne()` sends the document to the primary node. The primary assigns an `_id` if missing, writes the document, updates all indexes, then acknowledges the write. With `w: 'majority'`, it waits for a majority of secondaries to also write before acknowledging.

### BulkWrite vs Individual Operations

`bulkWrite()` reduces network roundtrips — instead of 1,000 `insertOne()` calls (1,000 roundtrips), you send 1 `bulkWrite()` with 1,000 operations (1 roundtrip). A single bulkWrite can be **10-50x faster** than individual operations. Always batch writes when possible.

### Document Size Limit

A single BSON document cannot exceed **16 MB**. For larger data, use GridFS. If your document approaches 16 MB, reconsider your data model — you're probably embedding too much.

---

# Chapter 3 — CRUD: Read (Queries)

## Purpose

Read operations retrieve data from MongoDB. This is the chapter you'll use more than any other. MongoDB queries use JSON-like filter documents — not a separate query language.

## Skeleton

```
FIND DOCUMENTS:

db.collectionName.find({ filter }, { projection })
│        ↑          │      ↑         ↑
│        │          │      │         └── which fields to return {name: 1, _id: 0}
│        │          │      └── which documents to find {age: {$gt: 18}}
│        │          └── action: find (returns a cursor)
│        └── which collection to search
└── current database

CHAIN CURSOR METHODS:

db.collectionName.find({ filter })
│        ↑          │
│        │          └── action: find
│        └── which collection
└── current database
  .sort({ field: 1 or -1 })    ← 1 = ascending, -1 = descending
  .limit(number)                ← max documents to return
  .skip(number)                 ← skip first N documents (for pagination)

FIND ONE DOCUMENT:

db.collectionName.findOne({ filter }, { projection })
│        ↑          │            ↑
│        │          │            └── which fields to return
│        │          └── which document to find (returns first match)
│        └── which collection
└── current database

QUERY OPERATOR PATTERN:

{ fieldName: { $operator: value } }
    ↑          ↑         ↑     ↑
    │          │         │     └── the value to compare against
    │          │         └── HOW to compare ($gt, $lt, $eq, $in...)
    │          └── the condition object (always starts with $)
    └── which field to query
```

## Visual Overview — Relationships

```
┌─────────┐   filter   ┌─────────┐   projection   ┌──────────────┐
│  find() │ ──────────→│ DOCUMENT│ ─────────────→ │ SELECT FIELDS│
│findOne()│             │  SET    │                │ (projection) │
└────┬────┘             └─────────┘                └──────────────┘
     │ returns cursor
     ↓
┌──────────────────────────────────┐
│  CURSOR METHODS (chain these)    │
│  .sort() → .skip() → .limit()   │
│  .count() .pretty() .explain()  │
└──────────────────────────────────┘

READ (QUERIES)
│
├── QUERY FILTER (first argument of find)
│   ├── Exact match: {field: value}
│   ├── Nested field: {'address.city': 'NYC'}
│   ├── Empty filter: {} (all documents)
│   │
│   ├── COMPARISON OPERATORS
│   │   ├── $eq  → equal (implicit default)
│   │   ├── $ne  → not equal
│   │   ├── $gt  → greater than          ┐
│   │   ├── $gte → greater than or equal │ range queries
│   │   ├── $lt  → less than             │
│   │   ├── $lte → less than or equal   ┘
│   │   ├── $in  → value in list ['a', 'b']
│   │   └── $nin → value NOT in list
│   │
│   ├── LOGICAL OPERATORS
│   │   ├── $and → all conditions match (usually implicit)
│   │   ├── $or  → any condition matches
│   │   ├── $nor → none match
│   │   └── $not → negate a condition
│   │
│   ├── ELEMENT OPERATORS
│   │   ├── $exists → field present or not
│   │   └── $type   → match by BSON type
│   │
│   ├── ARRAY OPERATORS
│   │   ├── $all       → array contains all listed values
│   │   ├── $elemMatch → one array element matches ALL conditions
│   │   └── $size      → array has exact length
│   │
│   └── EVALUATION OPERATORS
│       ├── $regex      → regular expression match
│       ├── $text       → full-text search (needs text index)
│       ├── $expr       → compare fields from same document
│       ├── $jsonSchema → validate against JSON schema
│       └── $where      → JavaScript expression (avoid — slow, no index)
│
├── PROJECTION (second argument of find)
│   ├── Include: {field: 1, field2: 1}     → return ONLY these fields
│   ├── Exclude: {field: 0, field2: 0}     → return everything EXCEPT these
│   ├── Cannot mix include/exclude (except _id)
│   ├── $slice → limit array elements returned
│   └── $elemMatch (projection) → return first matching array element
│
├── CURSOR METHODS (chain after find)
│   ├── .sort({field: 1})      → 1=ascending, -1=descending
│   ├── .limit(n)              → max documents to return
│   ├── .skip(n)               → skip first n documents
│   ├── .count()               → count matching documents
│   ├── .pretty()              → formatted output in shell
│   ├── .hint({field: 1})     → force specific index
│   ├── .explain('executionStats') → show query plan
│   ├── .maxTimeMS(ms)         → query timeout
│   └── .toArray()             → exhaust cursor into array (shell only)
│
└── OTHER READ METHODS
    ├── findOne()                → first matching document
    ├── distinct('field')        → unique values for a field
    ├── countDocuments({filter}) → accurate count with filter
    └── estimatedDocumentCount() → fast approximate count (no filter)
```

## Command Reference

### Basic — Learn These First

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Find all | `db.collectionName.find()` | `db.users.find()` | Returns all documents (first 20 in shell) |
| Find with filter | `db.collectionName.find({field: value})` | `db.users.find({age: 30})` | Exact match on field |
| Find one | `db.collectionName.findOne({filter})` | `db.users.findOne({_id: ObjectId('...')})` | Returns single document |
| Projection include | `db.collectionName.find({filter}, {field: 1})` | `db.users.find({}, {name: 1, age: 1})` | Only return specified fields |
| Projection exclude | `db.collectionName.find({filter}, {field: 0})` | `db.users.find({}, {password: 0})` | Exclude specified fields |
| Nested field | `db.collectionName.find({'parent.child': value})` | `db.users.find({'address.city': 'NYC'})` | Query nested field via dot notation |
| Sort | `db.collectionName.find().sort({field: 1 or -1})` | `db.users.find().sort({age: 1})` | 1=ascending, -1=descending |
| Limit | `db.collectionName.find().limit(number)` | `db.users.find().limit(10)` | Return max 10 documents |
| Skip + limit | `db.collectionName.find().skip(number).limit(number)` | `db.users.find().skip(20).limit(10)` | Pagination: skip first 20 |
| Count | `db.collectionName.find({filter}).count()` | `db.users.find({status: 'active'}).count()` | Count matching documents |
| Pretty print | `db.collectionName.find().pretty()` | `db.users.find().pretty()` | Formatted output in shell |

### Intermediate — Need to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Greater/less than | `db.collectionName.find({field: {$gt: value, $lt: value}})` | `db.users.find({age: {$gt: 18, $lt: 65}})` | Range: age between 18 and 65 |
| Greater/less or equal | `db.collectionName.find({field: {$gte: value}})` | `db.users.find({score: {$gte: 80}})` | score >= 80 |
| Not equal | `db.collectionName.find({field: {$ne: value}})` | `db.users.find({status: {$ne: 'banned'}})` | status is not 'banned' |
| In list | `db.collectionName.find({field: {$in: [values]}})` | `db.users.find({role: {$in: ['admin', 'mod']}})` | role is 'admin' OR 'mod' |
| Not in list | `db.collectionName.find({field: {$nin: [values]}})` | `db.users.find({role: {$nin: ['banned', 'guest']}})` | role is NOT in list |
| AND conditions | `db.collectionName.find({$and: [{cond1}, {cond2}]})` | `db.users.find({$and: [{age: {$gt: 18}}, {status: 'active'}]})` | All conditions match |
| OR conditions | `db.collectionName.find({$or: [{cond1}, {cond2}]})` | `db.users.find({$or: [{role: 'admin'}, {role: 'owner'}]})` | Any condition matches |
| NOT condition | `db.collectionName.find({field: {$not: {operator}}})` | `db.users.find({age: {$not: {$gt: 18}}})` | Negate a condition |
| Field exists | `db.collectionName.find({field: {$exists: true}})` | `db.users.find({email: {$exists: true}})` | Field present |
| Regex match | `db.collectionName.find({field: {$regex: /pattern/, $options: 'i'}})` | `db.users.find({name: {$regex: /^A/, $options: 'i'}})` | Regex pattern match |
| Array contains all | `db.collectionName.find({arrayField: {$all: [values]}})` | `db.users.find({tags: {$all: ['mongodb', 'nodejs']}})` | Array contains ALL listed |
| Array element match | `db.collectionName.find({arrayField: {$elemMatch: {conditions}}})` | `db.orders.find({items: {$elemMatch: {product: 'A', qty: {$gt: 5}}}})` | One element matches all conditions |
| Array size | `db.collectionName.find({arrayField: {$size: number}})` | `db.users.find({tags: {$size: 3}})` | Array has exact length |
| Field type | `db.collectionName.find({field: {$type: 'typeName'}})` | `db.users.find({age: {$type: 'int'}})` | Match by BSON type |
| Distinct values | `db.collectionName.distinct('field', {filter})` | `db.users.distinct('city')` | Unique values for a field |
| Explain plan | `db.collectionName.find({filter}).explain('executionStats')` | `db.users.find({age: 30}).explain('executionStats')` | Show query execution plan |
| Force index | `db.collectionName.find({filter}).hint({field: 1})` | `db.users.find().hint({age: 1})` | Force specific index |
| Accurate count | `db.collectionName.countDocuments({filter})` | `db.users.countDocuments({status: 'active'})` | Accurate count with filter |
| Fast count | `db.collectionName.estimatedDocumentCount()` | `db.users.estimatedDocumentCount()` | Fast approximate count |

### Advanced — Nice to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Compare fields in same doc | `db.collectionName.find({$expr: {$operator: ['$field1', '$field2']}})` | `db.orders.find({$expr: {$gt: ['$total', '$budget']}})` | Compare fields from same document |
| None match | `db.collectionName.find({$nor: [{cond1}, {cond2}]})` | `db.users.find({$nor: [{role: 'admin'}, {status: 'banned'}]})` | None of the conditions match |
| Full-text search | `db.collectionName.find({$text: {$search: 'term'}})` | `db.articles.find({$text: {$search: 'mongodb indexing'}})` | Full-text search (needs text index) |
| Query timeout | `db.collectionName.find().maxTimeMS(ms)` | `db.users.find().maxTimeMS(500)` | Kill query after 500ms |
| Read concern | `db.collectionName.find().readConcern('level')` | `db.users.find().readConcern('majority')` | Read only majority-committed data |

## Rules to Remember

1. Query operators **always start with `$`**. `{field: {$operator: value}}` is the universal pattern. Forgetting the `$` means exact match, not an operator.

2. `$and` is **usually unnecessary**. Multiple fields in the same object are implicitly ANDed. Only use `$and` when you need multiple conditions on the SAME field.

```js
// These are equivalent (different fields — no need for $and):
db.users.find({age: {$gt: 18}, status: 'active'})

// Better — implicit range on same field:
db.users.find({age: {$gt: 18, $lt: 65}})
```

3. Projection **cannot mix** include and exclude (except for `_id`). Decide: include fields OR exclude fields, not both.

4. `skip()` + `limit()` pagination **degrades with large offsets**. For production, use range-based pagination: `{_id: {$gt: lastSeenId}}`.

5. `$regex` with a leading wildcard forces a **full collection scan**. Prefer `$text` with a text index for free-text search.

## Theory

### How find() Works

`find()` builds a query plan: the optimizer examines available indexes, runs a "trial race" with candidate plans, and picks the winner. Use `.explain('executionStats')` to see the plan.

### Index Utilization

Without an index: **COLLSCAN** (reads every document). With an index: **IXSCAN** (reads only matching entries) + **FETCH** (gets actual documents). If all queried fields are in the index: **covered query** (no FETCH) — fastest path.

### Dot Notation

- `{'address.city': 'NYC'}` → city inside address subdocument
- `{'scores.0': 85}` → first element of scores array
- `{'items.product': 'A'}` → any element's product field (for array of objects)

---

# Chapter 4 — CRUD: Update

## Purpose

Update operations modify existing documents. Use `updateOne()` for the first match, `updateMany()` for all matches, `replaceOne()` to swap the whole document, and `findOneAndUpdate()` to update and return atomically.

## Skeleton

```
UPDATE ONE OR MANY DOCUMENTS:

db.collectionName.updateOne({ filter }, { updateOperators }, { options })
│        ↑          │          ↑                ↑
│        │          │          │                └── upsert: true, arrayFilters...
│        │          │          └── HOW to change {$set: {field: value}}
│        │          └── WHICH document(s) to update {age: 30}
│        └── action: update FIRST matching document
└── current database

db.collectionName.updateMany({ filter }, { updateOperators }, { options })
│        ↑          │           ↑                ↑
│        │          │           │                └── upsert: true, etc.
│        │          │           └── HOW to change {$set: {field: value}}
│        │          └── WHICH documents to update (ALL matches)
│        └── action: update ALL matching documents
└── current database

UPDATE OPERATOR PATTERN:

{ $operator: { fieldName: value } }
    ↑           ↑         ↑     ↑
    │           │         │     └── the new value
    │           │         └── which field to change
    │           └── the update specification object
    └── HOW to change ($set, $inc, $push, $pull, $unset...)

REPLACE ENTIRE DOCUMENT:

db.collectionName.replaceOne({ filter }, { replacementDocument }, { options })
│        ↑          │            ↑                    ↑
│        │          │            │                    └── upsert: true
│        │          │            └── the NEW document (except _id stays)
│        │          └── which document to replace
│        └── action: replace entire document
└── current database
```

## Visual Overview — Relationships

```
┌───────────────┐  targets  ┌──────────────┐  applies  ┌───────────────────┐
│ updateOne()   │ ────────→ │   FILTER     │          │  UPDATE OPERATORS │
│ updateMany()  │           │  {age: 30}   │          │  ($set, $inc...)  │
│ replaceOne()  │           └──────────────┘          └───────────────────┘
└───────┬───────┘                                             │
        │ returns                                             │
        ↓                                                     │
┌─────────────────┐     ┌────────────────────────────────────┘
│ matchedCount    │     │
│ modifiedCount   │     ├── FIELD OPERATORS
│ upsertedId      │     │   $set     → set/change a field value
└─────────────────┘     │   $unset   → remove a field
                        │   $inc     → increment/decrement a number
                        │   $mul     → multiply a number
                        │   $rename  → rename a field
                        │   $min     → update only if new value is smaller
                        │   $max     → update only if new value is larger
                        │   $currentDate → set to current date
                        │   $setOnInsert  → set value only during upsert insert
                        │
                        ├── ARRAY OPERATORS
                        │   $push     → add to end of array
                        │   $pull     → remove from array by condition
                        │   $pullAll  → remove exact values from array
                        │   $addToSet → add to array only if not present
                        │   $pop      → remove first (-1) or last (1) element
                        │
                        └── POSITIONAL OPERATORS (for array elements)
                            $         → first matching array element
                            $[]       → all array elements
                            $[ident]  → matching elements via arrayFilters
```

## Command Reference

### Basic — Learn These First

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Update one field | `db.collectionName.updateOne({filter}, {$set: {field: value}})` | `db.users.updateOne({_id: 1}, {$set: {name: 'Alice'}})` | Updates one field in first matching doc |
| Update many docs | `db.collectionName.updateMany({filter}, {$set: {field: value}})` | `db.users.updateMany({status: 'inactive'}, {$set: {status: 'archived'}})` | Updates all matching docs |
| Set nested field | `db.collectionName.updateOne({filter}, {$set: {'parent.child': value}})` | `db.users.updateOne({_id: 1}, {$set: {'address.city': 'NYC'}})` | Set nested field (creates path if missing) |
| Remove a field | `db.collectionName.updateOne({filter}, {$unset: {field: ''}})` | `db.users.updateOne({_id: 1}, {$unset: {tempField: ''}})` | Removes field (value doesn't matter) |
| Increment number | `db.collectionName.updateOne({filter}, {$inc: {field: number}})` | `db.users.updateOne({_id: 1}, {$inc: {loginCount: 1}})` | Increment numeric field |
| Multiply number | `db.collectionName.updateMany({filter}, {$mul: {field: number}})` | `db.products.updateMany({}, {$mul: {price: 1.1}})` | Multiply field (price +10%) |
| Rename a field | `db.collectionName.updateMany({filter}, {$rename: {oldName: newName}})` | `db.users.updateMany({}, {$rename: {oldName: 'newName'}})` | Rename a field |
| Replace document | `db.collectionName.replaceOne({filter}, {newDocument})` | `db.users.replaceOne({_id: 1}, {_id: 1, name: 'Bob', age: 30})` | Replaces whole document (must repeat _id) |

### Intermediate — Need to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Upsert (insert or update) | `db.collectionName.updateOne({filter}, {$set: {field: value}}, {upsert: true})` | `db.users.updateOne({email: 'a@b.com'}, {$set: {name: 'A'}}, {upsert: true})` | Insert if not found, update if found |
| Push to array | `db.collectionName.updateOne({filter}, {$push: {arrayField: value}})` | `db.users.updateOne({_id: 1}, {$push: {tags: 'new-tag'}})` | Append to array |
| Push multiple to array | `db.collectionName.updateOne({filter}, {$push: {arrayField: {$each: [values]}}})` | `db.users.updateOne({_id: 1}, {$push: {tags: {$each: ['a', 'b']}}})` | Append multiple to array |
| Pull from array | `db.collectionName.updateOne({filter}, {$pull: {arrayField: value}})` | `db.users.updateOne({_id: 1}, {$pull: {tags: 'old-tag'}})` | Remove from array by value |
| Pull by condition | `db.collectionName.updateOne({filter}, {$pull: {arrayField: {condition}}})` | `db.users.updateOne({_id: 1}, {$pull: {scores: {$lt: 60}}})` | Remove array elements matching condition |
| Add unique to array | `db.collectionName.updateOne({filter}, {$addToSet: {arrayField: value}})` | `db.users.updateOne({_id: 1}, {$addToSet: {roles: 'editor'}})` | Add to array only if not present |
| Pop from array | `db.collectionName.updateOne({filter}, {$pop: {arrayField: 1 or -1}})` | `db.users.updateOne({_id: 1}, {$pop: {scores: 1}})` | Remove last (1) or first (-1) element |
| Set on insert only | `db.collectionName.updateOne({filter}, {$set: {field: value}, $setOnInsert: {field: value}}, {upsert: true})` | `db.users.updateOne({email: 'a@b.com'}, {$set: {name: 'A'}, $setOnInsert: {createdAt: new Date()}}, {upsert: true})` | Only set during upsert insert |
| Current date | `db.collectionName.updateOne({filter}, {$currentDate: {field: true}})` | `db.users.updateOne({_id: 1}, {$currentDate: {lastModified: true}})` | Set field to current date/timestamp |
| Find and update | `db.collectionName.findOneAndUpdate({filter}, {$set: {field: value}}, {returnDocument: 'after'})` | `db.orders.findOneAndUpdate({_id: 1}, {$set: {status: 'shipped'}}, {returnDocument: 'after'})` | Update + return updated doc atomically |

### Advanced — Nice to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Positional $ (first match) | `db.collectionName.updateOne({filterWithArrayCondition}, {$set: {'arrayField.$.field': value}})` | `db.orders.updateOne({items: {$elemMatch: {sku: 'A'}}}, {$set: {'items.$.qty': 10}})` | Update first matching array element |
| All positional $[] | `db.collectionName.updateOne({filter}, {$inc: {'arrayField.$[].field': number}})` | `db.orders.updateOne({_id: 1}, {$inc: {'items.$[].qty': 1}})` | Update ALL array elements |
| Filtered positional $[ident] | `db.collectionName.updateOne({filter}, {$set: {'arrayField.$[ident].field': value}}, {arrayFilters: [{condition}]})` | `db.orders.updateOne({_id: 1}, {$set: {'items.$[elem].status': 'done'}}, {arrayFilters: [{'elem.qty': {$gt: 5}}]})` | Update matching array elements |
| Push + sort | `db.collectionName.updateOne({filter}, {$push: {arrayField: {$each: [values], $sort: 1}}})` | `db.users.updateOne({_id: 1}, {$push: {scores: {$each: [85, 92], $sort: 1}}})` | Sort array after push |
| Push + slice | `db.collectionName.updateOne({filter}, {$push: {arrayField: {$each: [values], $slice: -N}}})` | `db.users.updateOne({_id: 1}, {$push: {scores: {$each: [95], $slice: -10}}})` | Keep only last N elements after push |
| Aggregation pipeline update | `db.collectionName.updateOne({filter}, [{$set: {field: {expression}}}])` | `db.users.updateOne({_id: 1}, [{$set: {fullName: {$concat: ['$first', ' ', '$last']}}}])` | Use aggregation in update (4.2+) |

## Rules to Remember

1. `updateOne()` updates the **FIRST** match. `updateMany()` updates **ALL** matches. Using the wrong one silently misses documents.

2. `replaceOne()` replaces the **ENTIRE** document except `_id`. Forget existing fields and they're **gone**. Use `$set` for partial updates.

3. `$set` creates the field if it doesn't exist, including entire nested paths. `$unset` removes the field — value doesn't matter, use `''`.

4. `upsert: true` creates a new document by merging the filter and update. If no match, MongoDB inserts a doc with both the filter fields and the update fields.

## Theory

### Atomicity

A single update to one document is **atomic** — no other operation can see a partially updated document. You can safely do `$inc`, `$push`, conditional updates without transactions for single documents. Multi-document updates need transactions (Chapter 9).

### $set vs replaceOne

`$set` = surgical tool (change specific fields). `replaceOne()` = transplant (swap entire document). Use `$set` 99% of the time.

### findOneAndUpdate

This method is atomic: find, update, and return happen in one operation. Use it for queues, counters, and state machines. `returnDocument: 'before'` = pre-update; `'after'` = post-update.

### Aggregation Pipeline Updates (MongoDB 4.2+)

Use pipeline stages instead of operators to reference the document's current fields:

```js
// Double everyone's score (can't do with $set alone)
db.grades.updateMany({}, [
  {$set: {score: {$multiply: ['$score', 2]}}}
])
```

---

# Chapter 5 — CRUD: Delete

## Purpose

Delete operations remove documents from MongoDB. Deletions are permanent — no undo. Use `deleteOne()` for the first match, `deleteMany()` for all matches, `findOneAndDelete()` to delete and return atomically, and `drop()` to remove an entire collection.

## Skeleton

```
DELETE DOCUMENTS:

db.collectionName.deleteOne({ filter })
│        ↑          │       ↑
│        │          │       └── which document to delete (first match)
│        │          └── action: delete ONE matching document
│        └── which collection
└── current database

db.collectionName.deleteMany({ filter })
│        ↑          │        ↑
│        │          │        └── which documents to delete (ALL matches)
│        │          └── action: delete ALL matching documents
│        └── which collection
└── current database

db.collectionName.deleteMany({})           ← delete EVERY document in collection

db.collectionName.findOneAndDelete({ filter }, { sort, projection })
│        ↑                  │       ↑           ↑
│        │                  │       │           └── which one + which fields to return
│        │                  │       └── which document to delete + return
│        │                  └── action: find + delete + return (atomic)
│        └── which collection
└── current database

DROP ENTIRE COLLECTION:

db.collectionName.drop()                  ← removes collection + all indexes + metadata
```

## Visual Overview — Relationships

```
┌──────────────┐  removes from  ┌──────────────┐
│ deleteOne()  │ ─────────────→ │  COLLECTION  │
│ deleteMany() │                │              │
└──────┬───────┘                └──────┬───────┘
       │ returns                       │
       ↓                               │
┌────────────────┐                    │
│ deletedCount   │                    │
└────────────────┘                    │
                                       ↓
┌──────────────────┐     ┌─────────────────────────────┐
│ findOneAndDelete │     │  drop() — removes EVERYTHING│
│ returns document │     │  documents + indexes + meta │
└──────────────────┘     └─────────────────────────────┘

DELETE
│
├── deleteOne({filter})     → delete first matching document
├── deleteMany({filter})    → delete all matching documents
├── deleteMany({})          → delete every document (keeps indexes)
├── findOneAndDelete()      → atomic delete + return deleted doc
├── drop()                  → delete collection + indexes + metadata
│
└── COMPARISON: deleteMany({}) vs drop()
    ├── deleteMany({}) → removes documents, keeps indexes and collection
    └── drop()         → removes everything (faster for bulk removal)
```

## Command Reference

### Basic — Learn These First

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Delete one | `db.collectionName.deleteOne({filter})` | `db.users.deleteOne({_id: 1})` | Deletes first matching document |
| Delete many | `db.collectionName.deleteMany({filter})` | `db.users.deleteMany({status: 'archived'})` | Deletes all matching documents |
| Delete all | `db.collectionName.deleteMany({})` | `db.logs.deleteMany({})` | Deletes every document in collection |
| Drop collection | `db.collectionName.drop()` | `db.logs.drop()` | Removes collection and all its indexes |
| Find and delete | `db.collectionName.findOneAndDelete({filter}, {sort: {field: 1}})` | `db.queue.findOneAndDelete({status: 'pending'}, {sort: {created: 1}})` | Dequeue oldest pending item |

### Intermediate — Need to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Delete with hint | `db.collectionName.deleteOne({filter}, {hint: {field: 1}})` | `db.users.deleteOne({email: 'a@b.com'}, {hint: {email: 1}})` | Force index for delete filter |
| Delete + return fields | `db.collectionName.findOneAndDelete({filter}, {projection: {field: 1}})` | `db.orders.findOneAndDelete({_id: 1}, {projection: {total: 1}})` | Return only specific fields |

### Advanced — Nice to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Bulk delete | `db.collectionName.bulkWrite([{deleteOne: {filter: {...}}}, {deleteMany: {filter: {...}}}])` | `db.users.bulkWrite([{deleteOne: {filter: {_id: 1}}}, {deleteMany: {filter: {status: 'spam'}}}])` | Mixed batch deletions |

## Rules to Remember

1. `deleteMany({})` with an empty filter deletes **EVERY document**. No confirmation, no undo. Verify with `find().count()` first.

```js
// Count first — how many will be deleted?
db.products.countDocuments({stock: 0})
// Then delete
db.products.deleteMany({stock: 0})
```

2. `drop()` is **faster** than `deleteMany({})` for wiping a collection because it deallocates storage directly. However, `drop()` also removes all indexes.

3. Capped collections do **not** allow `deleteMany()` or `deleteOne()`. Documents in capped collections can only be removed automatically (oldest purged when max size is reached) or by dropping the collection.

## Theory

### Delete vs Drop: Performance

`drop()` is O(1) regardless of collection size. `deleteMany({})` is O(n) — scans and removes each document individually. For 100M documents, `drop()` takes milliseconds; `deleteMany({})` takes minutes to hours.

### Storage Reclamation

Deleted documents don't automatically release disk space to the OS. Space is marked "free" and reused by future inserts. To shrink files, run `db.runCommand({compact: '<collection>'})` — this blocks writes.

### findOneAndDelete for Queues

`findOneAndDelete()` is the standard way to implement a work queue. The atomicity guarantees exactly-once dequeue — no other worker can grab the same document.

```js
const task = db.tasks.findOneAndDelete(
  {status: 'pending'},
  {sort: {createdAt: 1}}
)
if (task) {
  // process it — no other worker has it
}
```

---

# Chapter 6 — Indexes

## Purpose

Indexes are the single most important performance tool in MongoDB. Without indexes, every query reads every document (COLLSCAN). With the right indexes, queries that took seconds take milliseconds.

## Skeleton

```
CREATE INDEX:

db.collectionName.createIndex({ field: 1 or -1 }, { options })
│        ↑          │      ↑           ↑          ↑
│        │          │      │           │          └── unique, sparse, TTL, text...
│        │          │      │           └── key pattern (1=ascending, -1=descending)
│        │          │      └── which field(s) to index
│        │          └── action: create an index
│        └── which collection
└── current database

MANAGE INDEXES:

db.collectionName.getIndexes()            ← list all indexes
db.collectionName.dropIndex('indexName')   ← remove one index
db.collectionName.dropIndexes()            ← remove all non-_id indexes
db.collectionName.hideIndex('indexName')   ← disable without dropping
db.collectionName.unhideIndex('indexName') ← re-enable

CHECK INDEX USAGE:

db.collectionName.aggregate([{$indexStats: {}}])    ← access frequency, size, usage
```

## Visual Overview — Relationships

```
┌──────────────┐  speeds up  ┌──────────────┐  used by  ┌──────────────┐
│  CREATE INDEX│ ──────────→│    QUERY     │ ←────────│  find()      │
│  {email: 1}  │             │  PLAN        │           │  aggregate() │
└──────┬───────┘             └──────┬───────┘           └──────────────┘
       │                            │
       │ explain shows              │
       ↓                            ↓
┌──────────────────────────────────────────────────────┐
│  QUERY PLAN STAGES                                   │
│  COLLSCAN → bad (reads every document)               │
│  IXSCAN   → good (reads index only)                  │
│  FETCH    → gets actual documents after IXSCAN       │
│  COVERED  → best (all fields in index, no FETCH)     │
└──────────────────────────────────────────────────────┘

INDEXES
│
├── INDEX TYPES
│   ├── Single Field    → index on one field
│   ├── Compound        → index on multiple fields (left-to-right prefix usable)
│   ├── Multikey        → auto-created when indexing arrays (one index entry per element)
│   ├── Text           → for $text full-text search queries
│   ├── Geospatial     → 2d (legacy) and 2dsphere (GeoJSON)
│   ├── Hashed         → hash of field value (for sharding even distribution)
│   ├── TTL            → auto-delete documents after N seconds
│   ├── Wildcard       → index all fields matching a pattern
│   ├── Clustered      → store documents ordered by index key (one per collection)
│   └── Sparse         → only index documents where the field exists
│
├── INDEX PROPERTIES
│   ├── unique            → reject duplicate values
│   ├── sparse            → omit documents missing the indexed field
│   ├── partialFilterExpression → index subset of documents
│   ├── expireAfterSeconds   → TTL auto-delete
│   ├── hidden              → exists but not used by optimizer (test before dropping)
│   └── collation           → language-specific sort/comparison rules
│
├── QUERY PLAN ANALYSIS (.explain())
│   ├── COLLSCAN → collection scan (BAD)
│   ├── IXSCAN   → index scan (GOOD)
│   ├── FETCH    → document fetch after index scan
│   ├── SORT     → in-memory sort (expensive, 32MB limit)
│   └── PROJECTION_COVERED → covered query (FASTEST)
│
├── INDEX MANAGEMENT
│   ├── getIndexes()       → list all indexes
│   ├── dropIndex()        → remove one index
│   ├── dropIndexes()      → remove all non-_id indexes
│   ├── hideIndex()        → disable without dropping
│   ├── unhideIndex()      → re-enable
│   ├── reIndex()          → rebuild indexes (compacts, removes bloat)
│   └── $indexStats        → access frequency, size, usage
│
└── ESR RULE (Equality, Sort, Range)
    └── Order compound index fields: Equality first → Sort → Range
```

## Command Reference

### Basic — Learn These First

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Create single-field index | `db.collectionName.createIndex({field: 1})` | `db.users.createIndex({email: 1})` | Speed up queries on email |
| Create compound index | `db.collectionName.createIndex({field1: 1, field2: -1})` | `db.orders.createIndex({userId: 1, createdAt: -1})` | Speed up queries on userId + sort by createdAt |
| List indexes | `db.collectionName.getIndexes()` | `db.users.getIndexes()` | Show all indexes on collection |
| Drop index by name | `db.collectionName.dropIndex('indexName')` | `db.users.dropIndex('email_1')` | Remove index |
| Explain query | `db.collectionName.find({filter}).explain('executionStats')` | `db.users.find({email: 'a@b.com'}).explain('executionStats')` | Analyze query performance |

### Intermediate — Need to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Unique index | `db.collectionName.createIndex({field: 1}, {unique: true})` | `db.users.createIndex({email: 1}, {unique: true})` | Enforce unique emails |
| Sparse index | `db.collectionName.createIndex({field: 1}, {sparse: true})` | `db.users.createIndex({phone: 1}, {sparse: true})` | Only index docs with phone field |
| Partial index | `db.collectionName.createIndex({field: 1}, {partialFilterExpression: {filter}})` | `db.orders.createIndex({userId: 1}, {partialFilterExpression: {status: 'active'}})` | Only index active orders |
| TTL index | `db.collectionName.createIndex({field: 1}, {expireAfterSeconds: number})` | `db.sessions.createIndex({createdAt: 1}, {expireAfterSeconds: 3600})` | Auto-delete docs after 1 hour |
| Text index | `db.collectionName.createIndex({field1: 'text', field2: 'text'})` | `db.articles.createIndex({title: 'text', body: 'text'})` | Enable $text search |
| Hidden index | `db.collectionName.hideIndex('indexName')` | `db.users.hideIndex('email_1')` | Disable without dropping (test impact) |
| Index stats | `db.collectionName.aggregate([{$indexStats: {}}])` | `db.users.aggregate([{$indexStats: {}}])` | See index usage statistics |

### Advanced — Nice to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Geospatial index | `db.collectionName.createIndex({field: '2dsphere'})` | `db.places.createIndex({loc: '2dsphere'})` | Geospatial queries ($near, $geoWithin) |
| Wildcard index | `db.collectionName.createIndex({'field.$**': 1})` | `db.products.createIndex({'attributes.$**': 1})` | Index all fields in attributes subdocument |
| Hashed index | `db.collectionName.createIndex({field: 'hashed'})` | `db.users.createIndex({email: 'hashed'})` | Even distribution for shard keys |
| Collation on index | `db.collectionName.createIndex({field: 1}, {collation: {locale: 'en', strength: 2}})` | `db.users.createIndex({name: 1}, {collation: {locale: 'en', strength: 2}})` | Case-insensitive index |
| Force index | `db.collectionName.find({filter}).hint({field: 1})` | `db.users.find({email: 'x'}).hint({email: 1})` | Force specific index (overrides optimizer) |

## Rules to Remember

1. Compound index column order is **critical**. An index on `{a: 1, b: 1}` supports queries on `{a}`, `{a, b}`, but **NOT** `{b}` alone — the leftmost prefix must be in the query.

```js
db.orders.createIndex({userId: 1, createdAt: -1})

// USES index:          {userId: 5}
// USES index:          {userId: 5, createdAt: {$gt: ...}}
// USES index (sort):   {userId: 5}.sort({createdAt: -1})
// CANNOT use index:    {createdAt: {$gt: ...}}  — missing userId prefix
```

2. A query can use at most **ONE index** per collection (with rare exceptions). If your query filters on multiple fields, you need a compound index.

3. Unique indexes reject duplicate values. **Null counts as a value** — only one document with `null` (or missing field) in a unique sparse=false index. Use `sparse: true` to allow multiple documents missing the field.

4. `explain('executionStats')` is your debugging tool. Look for: `COLLSCAN` (bad), high `totalDocsExamined` vs `nReturned` ratio (scanning too many docs), `SORT` stage (add index for sort).

5. TTL indexes run a background thread every **60 seconds**. The indexed field must be a Date. Not for instant deletion.

6. Text indexes are large — only one per collection. Create text indexes in the background on large collections.

## Theory

### ESR Rule (Equality, Sort, Range)

When designing compound indexes, order fields by: **E**quality first (exact match filters), then **S**ort fields, then **R**ange fields.

```js
// Query: find({userId: 5, status: 'active'}).sort({createdAt: -1})
// ESR: equality=userId,status → sort=createdAt
db.orders.createIndex({userId: 1, status: 1, createdAt: -1})
```

### Covered Query

If all fields in the query filter AND projection AND sort are in the index, MongoDB serves the entire query from the index alone (no FETCH stage). This is the fastest path.

```js
db.users.createIndex({email: 1, name: 1})
db.users.find({email: 'a@b.com'}, {_id: 0, email: 1, name: 1})
// explain shows: PROJECTION_COVERED — no FETCH
```

### Write Performance Cost

Every index must be updated on every insert, update (if indexed field changes), and delete. A collection with 10 indexes has 10x the write amplification. Use `$indexStats` to find unused indexes.

---

# Chapter 7 — Aggregation Pipeline

## Purpose

The aggregation pipeline is MongoDB's data processing engine. Documents flow through stages — each transforms the data and passes it to the next stage. It handles grouping, joins, reshaping, window functions, and analytics. If `find()` is a scalpel, the aggregation pipeline is a full operating room.

## Skeleton

```
AGGREGATION PIPELINE:

db.collectionName.aggregate([
│        ↑          │
│        │          └── action: aggregate (process data through stages)
│        └── which collection to process
└── current database
  { stage1: { expression } },     ← first transformation
  { stage2: { expression } },     ← second transformation
  // ... more stages ...
], {
  allowDiskUse: true,             ← use disk for large sorts (over 100MB)
  hint: {field: 1},              ← force index for $match stage
  maxTimeMS: 5000,                ← query timeout
  comment: 'text'                 ← tag in logs/profiler
})

STAGE PATTERN:

{ $stageName: { expression } }
    ↑          ↑
    │          └── what to compute / how to transform
    └── WHICH stage ($match, $group, $project, $sort...)

PIPELINE FLOW:

docs → [$match] → [$group] → [$sort] → [$limit] → results
         filter     group by    order     top N
         (reduce)   aggregate
```

## Visual Overview — Relationships

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌──────────────┐
│  $match     │ ──→ │  $group     │ ──→ │  $sort      │ ──→ │  $project    │
│  (filter)   │     │  (aggregate)│     │  (order)    │     │  (reshape)   │
└─────────────┘     └─────────────┘     └─────────────┘     └──────────────┘
                            │                                        │
                            ↓                                        ↓
                    ┌──────────────┐                        ┌──────────────┐
                    │ Accumulators │                        │  $lookup     │
                    │ $sum $avg    │                        │  (join)      │
                    │ $min $max    │                        └──────┬───────┘
                    └──────────────┘                               │
                                                                   ↓
                    ┌──────────────┐                        ┌──────────────┐
                    │  $unwind     │                        │  $out        │
                    │  (expand     │                        │  (save to    │
                    │   arrays)    │                        │  collection) │
                    └──────────────┘                        └──────────────┘

AGGREGATION PIPELINE
│
├── FILTERING & SLICING
│   ├── $match     → filter documents (like find) — USE EARLY to reduce docs
│   ├── $limit     → limit documents passing through
│   ├── $skip      → skip first N documents
│   └── $sample    → random N documents
│
├── GROUPING
│   ├── $group     → group by key, compute accumulators
│   │   ├── _id: <group_key>  → what to group by (null = all docs)
│   │   ├── $sum, $avg, $min, $max  → math accumulators
│   │   ├── $first, $last           → need preceding $sort
│   │   ├── $push          → collect into array
│   │   ├── $addToSet      → collect unique values
│   │   └── $count         → count docs in group
│   ├── $sortByCount   → shortcut: $group + $sort by count desc
│   └── $bucket / $bucketAuto → group into numeric ranges
│
├── RESHAPING
│   ├── $project       → select/exclude/compute fields
│   ├── $addFields/$set → add computed fields, keep existing
│   ├── $unset         → remove fields
│   └── $replaceRoot   → promote subdocument to root
│
├── ARRAY OPERATIONS
│   ├── $unwind        → expand array, one output doc per element
│   │   ├── includeArrayIndex: 'idx'
│   │   └── preserveNullAndEmptyArrays: true
│   └── Array operators: $map, $filter, $reduce, $slice, $size
│
├── JOINS (collection relationships)
│   ├── $lookup        → left outer join with another collection
│   │   ├── from / localField / foreignField / as  → simple join
│   │   └── pipeline / let  → join with sub-pipeline (3.6+)
│   ├── $graphLookup   → recursive graph traversal
│   └── $unionWith     → union with another collection (4.4+)
│
├── CONDITIONAL & COMPARISON EXPRESSIONS
│   ├── $cond          → if/then/else
│   ├── $ifNull        → return first non-null value
│   ├── $switch        → multi-branch case
│   └── $eq, $ne, $gt, $gte, $lt, $lte → comparison in expressions
│
├── STRING EXPRESSIONS
│   ├── $concat, $toUpper, $toLower, $split, $trim
│   └── $replaceOne, $replaceAll, $regexMatch
│
├── DATE EXPRESSIONS
│   ├── $year, $month, $dayOfMonth, $hour, $minute, $second
│   ├── $dateAdd, $dateSubtract, $dateDiff
│   └── $dateToString, $$NOW (current datetime)
│
├── MATH EXPRESSIONS
│   ├── $add, $subtract, $multiply, $divide, $mod
│   └── $abs, $ceil, $floor, $round, $pow, $sqrt
│
├── TYPE CONVERSION
│   ├── $toString, $toInt, $toDouble, $toBool, $toDate
│   ├── $convert (with onError/onNull handling)
│   └── $objectToArray, $arrayToObject
│
├── OUTPUT STAGES
│   ├── $out   → write to new collection (overwrites)
│   └── $merge → merge into existing collection (insert/replace/update)
│
└── ADVANCED STAGES
    ├── $facet             → run multiple pipelines in parallel
    ├── $setWindowFields   → window/analytic functions (5.0+)
    ├── $densify           → fill gaps in time series (5.1+)
    └── $fill              → interpolate missing values (5.3+)
```

## Command Reference

### Basic — Learn These First

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Filter | `db.collectionName.aggregate([{$match: {filter}}])` | `db.users.aggregate([{$match: {status: 'active'}}])` | Filter documents (like find) |
| Group + count | `db.collectionName.aggregate([{$group: {_id: '$field', count: {$sum: 1}}}])` | `db.orders.aggregate([{$group: {_id: '$status', count: {$sum: 1}}}])` | Count by status |
| Group + average | `db.collectionName.aggregate([{$group: {_id: '$field', avgField: {$avg: '$field'}}}])` | `db.orders.aggregate([{$group: {_id: '$customerId', avgTotal: {$avg: '$total'}}}])` | Average per group |
| Sort | `db.collectionName.aggregate([{$sort: {field: -1}}])` | `db.users.aggregate([{$sort: {age: -1}}])` | Sort documents |
| Limit | `db.collectionName.aggregate([{$limit: number}])` | `db.users.aggregate([{$limit: 10}])` | Limit to N documents |
| Project | `db.collectionName.aggregate([{$project: {field: 1, _id: 0}}])` | `db.users.aggregate([{$project: {name: 1, age: 1, _id: 0}}])` | Select specific fields |
| Add computed field | `db.collectionName.aggregate([{$addFields: {newField: {expression}}}])` | `db.users.aggregate([{$addFields: {fullName: {$concat: ['$first', ' ', '$last']}}}])` | Add computed field |

### Intermediate — Need to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Unwind array | `db.collectionName.aggregate([{$unwind: '$arrayField'}])` | `db.users.aggregate([{$unwind: '$tags'}])` | Expand array into multiple docs |
| Unwind + keep empty | `db.collectionName.aggregate([{$unwind: {path: '$arrayField', preserveNullAndEmptyArrays: true}}])` | `db.users.aggregate([{$unwind: {path: '$tags', preserveNullAndEmptyArrays: true}}])` | Keep docs with empty/missing arrays |
| Simple join | `db.collectionName.aggregate([{$lookup: {from: 'foreignCollection', localField: 'field', foreignField: 'field', as: 'outputField'}}])` | `db.orders.aggregate([{$lookup: {from: 'customers', localField: 'custId', foreignField: '_id', as: 'customer'}}])` | Left outer join |
| Pipeline join | `db.collectionName.aggregate([{$lookup: {from: 'collection', let: {var: '$field'}, pipeline: [{$match: {$expr: {condition}}}], as: 'field'}}])` | `db.orders.aggregate([{$lookup: {from: 'items', let: {orderId: '$_id'}, pipeline: [{$match: {$expr: {$eq: ['$orderId', '$$orderId']}}}], as: 'items'}}])` | Join with sub-pipeline |
| Group by date | `db.collectionName.aggregate([{$group: {_id: {year: {$year: '$dateField'}, month: {$month: '$dateField'}}, accumulator: {$sum: '$field'}}}])` | `db.orders.aggregate([{$group: {_id: {year: {$year: '$date'}, month: {$month: '$date'}}, revenue: {$sum: '$total'}}}])` | Group by compound key |
| Collect into array | `db.collectionName.aggregate([{$group: {_id: '$field', arrayField: {$push: '$field2'}}}])` | `db.orders.aggregate([{$group: {_id: '$custId', orderIds: {$push: '$_id'}}}])` | Collect values into array |
| Collect unique | `db.collectionName.aggregate([{$group: {_id: '$field', uniqueField: {$addToSet: '$field2'}}}])` | `db.orders.aggregate([{$group: {_id: '$custId', uniqueProducts: {$addToSet: '$product'}}}])` | Collect unique values |
| Bucket ranges | `db.collectionName.aggregate([{$bucket: {groupBy: '$field', boundaries: [values], default: 'label', output: {count: {$sum: 1}}}}])` | `db.scores.aggregate([{$bucket: {groupBy: '$score', boundaries: [0, 60, 70, 80, 90, 100], default: 'Other', output: {count: {$sum: 1}}}}])` | Group into numeric ranges |
| Sort by count | `db.collectionName.aggregate([{$sortByCount: '$field'}])` | `db.orders.aggregate([{$sortByCount: '$status'}])` | Group + count + sort desc |
| Parallel pipelines | `db.collectionName.aggregate([{$facet: {name1: [pipeline1], name2: [pipeline2]}}])` | `db.products.aggregate([{$facet: {byCategory: [{$sortByCount: '$category'}], byPrice: [{$bucketAuto: {groupBy: '$price', buckets: 5}}]}}])` | Run multiple parallel pipelines |
| Allow disk use | `db.collectionName.aggregate([stages], {allowDiskUse: true})` | `db.orders.aggregate([...], {allowDiskUse: true})` | Allow large sorts (over 100MB RAM) |
| Save to collection | `db.collectionName.aggregate([stages, {$out: 'collectionName'}])` | `db.orders.aggregate([{$group: {_id: '$status', total: {$sum: 1}}}, {$out: 'orderStats'}])` | Write results to new collection |
| Merge into collection | `db.collectionName.aggregate([stages, {$merge: {into: 'collectionName', on: '_id', whenMatched: 'merge'}}])` | `db.orders.aggregate([...], {$merge: {into: 'stats', on: '_id', whenMatched: 'merge'}})` | Merge into existing collection |

### Advanced — Nice to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Recursive graph | `db.collectionName.aggregate([{$graphLookup: {from: 'collection', startWith: '$field', connectFromField: 'field', connectToField: 'field', as: 'outputField'}}])` | `db.org.aggregate([{$graphLookup: {from: 'employees', startWith: '$reportsTo', connectFromField: 'reportsTo', connectToField: '_id', as: 'subordinates'}}])` | Recursive graph/hierarchy |
| Window functions | `db.collectionName.aggregate([{$setWindowFields: {partitionBy: '$field', sortBy: {field: 1}, output: {newField: {accumulator: '$field', window: {documents: ['unbounded', 'current']}}}}}])` | `db.sales.aggregate([{$setWindowFields: {partitionBy: '$region', sortBy: {date: 1}, output: {runningTotal: {$sum: '$amount', window: {documents: ['unbounded', 'current']}}}}}])` | Window/analytic functions (5.0+) |
| Random sample | `db.collectionName.aggregate([{$sample: {size: number}}])` | `db.users.aggregate([{$sample: {size: 1000}}])` | Random sample of documents |
| Conditional | `db.collectionName.aggregate([{$project: {field: {$cond: {if: {condition}, then: value, else: value}}}}])` | `db.users.aggregate([{$project: {category: {$cond: {if: {$gte: ['$age', 65]}, then: 'senior', else: 'regular'}}}}])` | If-then-else in projection |

## Rules to Remember

1. The pipeline processes documents **sequentially** — each stage receives the output of the previous stage. Order matters critically: `$match` before `$group` filters before grouping.

```js
// GOOD: filter first, then group (fewer documents to group)
db.orders.aggregate([
  {$match: {status: 'completed'}},
  {$group: {_id: '$customerId', total: {$sum: '$amount'}}}
])

// BAD: group first, then filter (grouped everything unnecessarily)
db.orders.aggregate([
  {$group: {_id: '$customerId', total: {$sum: '$amount'}}},
  {$match: {total: {$gt: 1000}}}
])
```

2. `$group` with `_id: null` groups **ALL** input documents into a single group. Use this for collection-wide stats.

3. `$unwind` on an empty or missing array **drops the document entirely** (unless `preserveNullAndEmptyArrays: true`).

4. Aggregation pipeline results are limited to **16 MB** per BSON document. For larger results, use `$out` or `$merge`.

5. `$lookup` is a **left outer join** — no match produces an empty array in `as`. Simulate inner join by adding `{$match: {'joinedField': {$ne: []}}}` after `$lookup`.

6. In aggregation expressions, `'$fieldName'` references a field value. `'$$varName'` references user variables. System variables: `$$ROOT` (current document), `$$NOW` (current datetime).

## Theory

### Pipeline Optimization

MongoDB automatically optimizes: `$match` + `$sort` at the start use indexes; `$match` is pushed before `$unwind` when possible; adjacent `$project`/`$addFields` stages are coalesced.

### $lookup Performance

`$lookup` with a `pipeline` is faster than the simple `localField`/`foreignField` syntax because you can push a `$match` into the foreign collection BEFORE the join. Always create an index on the foreign field.

```js
// FAST: $match inside $lookup pipeline
db.orders.aggregate([
  {$lookup: {
    from: 'products',
    let: {pid: '$productId'},
    pipeline: [
      {$match: {$expr: {$eq: ['$_id', '$$pid']}}},
      {$project: {_id: 0, name: 1, price: 1}}
    ],
    as: 'product'
  }}
])
```

### Memory and allowDiskUse

Aggregation has a **100 MB RAM limit** per stage. `allowDiskUse: true` lets MongoDB spill to temporary files on disk. Always enable for production pipelines.

---

# Chapter 8 — Data Modeling & Schema Design

## Purpose

Data modeling is structuring your documents to match how your application reads and writes data. MongoDB gives you two fundamental choices: embed related data in a single document, or reference it across collections. Getting this right determines performance and simplicity.

## Skeleton

```
PATTERN 1: EMBEDDING (data lives together):

One collection, nested documents and arrays

{
  _id: ObjectId('...'),
  name: 'Alice',
  addresses: [                           ← embedded array of subdocuments
    {street: '123 Main', city: 'NYC', primary: true}
  ],
  preferences: {                         ← embedded subdocument
    theme: 'dark',
    notifications: {email: true, sms: false}
  }
}

PATTERN 2: REFERENCING (data lives separately):

Two collections, linked by _id or custom field

// users collection:
{_id: ObjectId('...'), name: 'Alice'}

// orders collection:
{_id: ObjectId('...'), userId: ObjectId('...'), total: 99.99}
                               ↑
                               └── reference to user (the "foreign key")

PATTERN 3: HYBRID (embed summary, reference details):

// orders collection:
{
  _id: ObjectId('...'),
  items: [                                ← embed summary for fast reads
    {productId: ObjectId('...'), name: 'Laptop', qty: 1, price: 999.99}
  ]
}
```

## Visual Overview — Relationships

```
┌──────────────┐  always read together  ┌──────────────┐
│   EMBED      │ ─────────────────────→ │  ONE QUERY   │
│   (nested)   │                        │  (fast,      │
└──────┬───────┘                        │   atomic)    │
       │                                └──────────────┘
       │ for:
       ├── One-to-One  → user + user_profile
       ├── One-to-Few  → blog post + comments (few, bounded)
       └── Small arrays → tags, categories

┌──────────────┐  need separate access  ┌──────────────┐
│   REFERENCE  │ ─────────────────────→ │  $lookup     │
│   (linked)   │                        │  (join)      │
└──────┬───────┘                        └──────────────┘
       │ for:
       ├── One-to-Many (large) → customer + orders (many, grow independently)
       └── Many-to-Many → students + courses

┌──────────────┐  hybrid approach       ┌──────────────┐
│   HYBRID     │ ─────────────────────→ │  EMBED       │
│              │                        │  summary +   │
└──────────────┘                        │  REFERENCE   │
                                          │  details     │
                                          └──────────────┘

DATA MODELING
│
├── RELATIONSHIP PATTERNS
│   ├── One-to-One  → usually embed (user + profile)
│   ├── One-to-Many → embed if "contains" / reference if "belongs to"
│   └── Many-to-Many → reference both ways or junction collection
│
├── DESIGN PATTERNS
│   ├── Subset Pattern      → embed only frequently accessed fields
│   ├── Extended Reference  → embed key fields + reference for full data
│   ├── Bucket Pattern      → group related docs (e.g., hourly sensor readings)
│   ├── Computed Pattern    → pre-calculate and store aggregations
│   ├── Polymorphic Pattern → different doc shapes in same collection (type field)
│   ├── Tree Patterns       → parent ref, child ref, materialized path
│   ├── Outlier Pattern     → handle outliers separately from majority
│   └── Schema Versioning   → add schema_version field for migrations
│
├── SCHEMA VALIDATION
│   ├── $jsonSchema          → JSON Schema validation rules
│   ├── validationLevel      → strict (all writes) | moderate (existing docs on update only)
│   ├── validationAction     → error (reject) | warn (log but allow)
│   └── bypassDocumentValidation → skip validation (requires privilege)
│
└── ANTI-PATTERNS
    ├── Unbounded arrays     → arrays that grow without limit (use referencing)
    ├── Deep nesting (5+)    → hard to query
    ├── JOIN-heavy models    → you're fighting the document model
    ├── Treating MongoDB like SQL → don't normalize everything
    └── No indexes on referenced fields → every lookup becomes a scan
```

## Command Reference

### Basic — Learn These First

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Embed subdocument | `db.collectionName.insertOne({field: {nestedField: value}})` | `db.users.insertOne({name: 'Alice', address: {city: 'NYC', zip: '10001'}})` | One-to-one, read together |
| Embed array | `db.collectionName.insertOne({field: [values]})` | `db.users.insertOne({name: 'Bob', tags: ['mongodb', 'nodejs']})` | One-to-few relationship |
| Manual reference | `db.collectionName.insertOne({referenceField: ObjectId('...')})` | `db.orders.insertOne({userId: ObjectId('...'), total: 99.99})` | Store _id of related doc |
| Schema validation | `db.createCollection('name', {validator: {$jsonSchema: {rules}}})` | `db.createCollection('users', {validator: {$jsonSchema: {bsonType: 'object', required: ['name', 'email'], properties: {name: {bsonType: 'string'}, email: {bsonType: 'string'}}}}})` | Enforce document structure |

### Intermediate — Need to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Two-way reference | Store _ids on both sides: user has `orderIds: [...]`, order has `userId` | Both sides can find related data | Bidirectional navigation |
| Subset pattern | Embed summary, reference full data separately | `db.products.insertOne({name: 'Item', reviews: [{rating: 5, summary: '...'}]})` | Embed summary, full data in separate collection |
| Bucket pattern | Group related documents into one | `db.sensors.insertOne({sensorId: 1, date: ISODate('...'), readings: [{ts, val}]})` | Group related docs by time bucket |
| Polymorphic pattern | Single collection with `type` field | Different shapes per type | Flexible schemas for different entity types |
| Tree (parent ref) | Each node stores `parentId: ObjectId('...')` | Simple hierarchy, easy writes |
| Tree (materialized path) | Each node stores `path: '/books/fiction/scifi'` | Fast subtree queries |
| Schema versioning | Every doc has `schema_version: 2` | App handles each version | Graceful schema migrations |

### Advanced — Nice to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Computed pattern | Pre-compute `totalOrders`, `totalSpent` on user doc | Updated by app or trigger | Avoid expensive aggregations on every read |
| Attribute pattern | `{attributes: [{k: 'color', v: 'red'}]}` with index on `attributes.k` + `attributes.v` | Handle dynamic/variable fields |
| DBRef | `{$ref: 'users', $id: ObjectId('...'), $db: 'mydb'}` | Formal reference (rarely needed; manual _id is standard) |

## Rules to Remember

1. **Embed when you always read together. Reference when data grows without bound.** Rule of thumb: if you'd JOIN on every query, embed. If you'd JOIN only sometimes, reference.

2. Arrays should have a **bounded size**. An array with 100 elements is fine. An array with 100,000 elements will hit the 16 MB document limit. For unbounded collections, use referencing.

3. Denormalization (duplicating data across documents) is **intentional and expected** in MongoDB. It trades storage space for read performance. Don't fear duplication — fear slow queries.

4. Schema validation is the **last line of defense**, not a substitute for application-level validation. It cannot reference other collections or run complex logic.

## Theory

### Embed vs Reference Decision Guide

| Factor | Embed | Reference |
|---|---|---|
| Relationship cardinality | One-to-one, one-to-few | One-to-many (large), many-to-many |
| Read pattern | Always read together | Read independently |
| Update pattern | Update together | Update independently |
| Data growth | Bounded | Unbounded |
| Consistency needs | Atomic (single doc) | Multi-doc transactions needed |

### Schema Validation in Practice

```js
db.createCollection('products', {
  validator: {
    $jsonSchema: {
      bsonType: 'object',
      required: ['name', 'price', 'sku'],
      properties: {
        name: {bsonType: 'string'},
        price: {bsonType: 'decimal', minimum: 0},
        sku: {bsonType: 'string', pattern: '^[A-Z]{3}-\\d{4}$'},
        tags: {bsonType: 'array', items: {bsonType: 'string'}}
      }
    }
  },
  validationLevel: 'strict',
  validationAction: 'error'
})
```

---

# Chapter 9 — Transactions

## Purpose

Transactions make multiple operations atomic — all succeed or all fail. Use them when you update multiple documents across collections and all changes must be consistent. For single-document operations, transactions are unnecessary — MongoDB already guarantees per-document atomicity.

## Skeleton

```
TRANSACTION LIFECYCLE:

const session = db.getMongo().startSession()     ← step 1: create session
              ↑                     ↑
              │                     └── always starts a session first
              └── get the Mongo connection object

session.startTransaction({                         ← step 2: begin transaction
  readConcern: { level: 'snapshot' },   ← read isolation level
  writeConcern: { w: 'majority' },      ← write durability
  maxCommitTimeMS: 5000                  ← commit timeout
})

try {
  const collection = session.getDatabase('databaseName').collectionName
  collection.method({document}, {session})    ← ALL operations MUST pass {session}
                         ↑         ↑
                         │         └── MANDATORY: pass session to every operation
                         └── the operation

  session.commitTransaction()               ← step 3: save all changes
} catch (error) {
  session.abortTransaction()                 ← step 3 (on error): rollback all changes
} finally {
  session.endSession()                       ← step 4: release session
}
```

## Visual Overview — Relationships

```
┌──────────────┐  requires  ┌──────────────┐  wraps  ┌──────────────────┐
│ startSession │ ────────→ │  TRANSACTION │ ─────→ │  CRUD OPERATIONS │
└──────┬───────┘           │              │        │  (with {session}) │
       │                   │              │        └──────────────────┘
       │                   │              │
       ↓                   ↓              ↓
┌──────────┐     ┌──────────────────┐    ┌──────────────────┐
│ session  │     │ commitTransaction│    │ abortTransaction │
│ object   │     │ (save all)       │    │ (rollback all)   │
└──────────┘     └──────────────────┘    └──────────────────┘

TRANSACTIONS
│
├── LIFECYCLE
│   ├── startSession()           → create session (required)
│   ├── startTransaction()       → begin the transaction
│   ├── Operations               → ALL must pass {session}
│   ├── commitTransaction()      → make permanent
│   ├── abortTransaction()       → rollback all changes
│   └── endSession()             → release session resources
│
├── OPTIONS
│   ├── readConcern: 'snapshot'  → consistent point-in-time snapshot
│   ├── writeConcern: {w: 'majority'} → durable commit
│   └── maxCommitTimeMS: <ms>    → commit timeout
│
├── LIMITATIONS
│   ├── Max 60-second lifetime (default)
│   ├── Cannot create/drop collections inside transaction
│   ├── 2-5x slower than non-transactional writes
│   └── Cannot run most non-CRUD operations
│
├── WHEN TO USE
│   ├── Multiple documents must update atomically (transfer money)
│   ├── Multiple collections must stay consistent (order + order_items)
│   └── Data integrity requires no partial state
│
└── WHEN NOT TO USE
    ├── Single document updates (per-doc atomicity is free)
    ├── Eventual consistency is acceptable (view counters)
    ├── Performance is the absolute priority
```

## Command Reference

### Basic — Learn These First

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Start session | `const session = db.getMongo().startSession()` | `const session = db.getMongo().startSession()` | Create session for transaction |
| Begin transaction | `session.startTransaction()` | `session.startTransaction()` | Start multi-document transaction |
| Commit | `session.commitTransaction()` | `session.commitTransaction()` | Save all changes |
| Abort | `session.abortTransaction()` | `session.abortTransaction()` | Rollback all changes |
| End session | `session.endSession()` | `session.endSession()` | Release session |

### Intermediate — Need to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Write concern majority | `session.startTransaction({writeConcern: {w: 'majority'}})` | `session.startTransaction({writeConcern: {w: 'majority'}})` | Durable commit |
| Read concern snapshot | `session.startTransaction({readConcern: {level: 'snapshot'}})` | `session.startTransaction({readConcern: {level: 'snapshot'}})` | Point-in-time snapshot |
| Max commit time | `session.startTransaction({maxCommitTimeMS: 5000})` | `session.startTransaction({maxCommitTimeMS: 5000})` | Commit timeout |
| Read preference | `db.collectionName.find().readPref('secondary')` | `db.users.find().readPref('secondary')` | Read from secondary |
| Read concern majority | `db.collectionName.find().readConcern('majority')` | `db.users.find().readConcern('majority')` | Read only committed data |

### Advanced — Nice to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Transaction retry | Catch `TransientTransactionError`, retry entire transaction | Handle temporary failures |
| Read concern linearizable | `db.collectionName.find().readConcern('linearizable')` | `db.users.find().readConcern('linearizable')` | Strongest read consistency |
| Causal consistency | `db.getMongo().startSession({causalConsistency: true})` | `db.getMongo().startSession({causalConsistency: true})` | Read-your-writes guarantee |

## Rules to Remember

1. Every operation inside a transaction **MUST pass `{session}`**. Forgetting the `{session}` option means the operation runs outside the transaction — no rollback, no atomicity.

```js
const session = db.getMongo().startSession()
session.startTransaction()
const orders = session.getDatabase('shop').orders
orders.insertOne({item: 'A'}, {session})    // INSIDE transaction
orders.insertOne({item: 'B'})                // OUTSIDE — won't roll back!
session.abortTransaction()  // only item A is rolled back
```

2. Transactions have a **60-second lifetime** (default). Keep transactions short — seconds, not minutes. For long workflows, break into multiple small transactions.

3. `withTransaction()` is the recommended driver API. It automatically retries on transient errors and calls `abortTransaction()` on failure. Not available in mongosh.

## Theory

### When to Use Transactions

**Use when:** Multiple documents/collections must update atomically (money transfer, order + items).

**Don't use when:** Single document updates (per-doc atomicity is free), eventual consistency is acceptable, performance is priority.

### Write Concern Levels

| Level | What It Means | Use Case |
|---|---|---|
| `w: 0` | Fire-and-forget, no confirmation | Logs, telemetry |
| `w: 1` | Primary acknowledges (default) | Most use cases |
| `w: 'majority'` | Majority of replica set acknowledges | Critical data |
| `j: true` | Wait for journal commit to disk | Financial/legal data |

```js
// Critical payment — durability above all
db.payments.insertOne({amount: 100}, {writeConcern: {w: 'majority', j: true}})

// Analytics — speed above all
db.pageviews.insertOne({page: '/home'}, {writeConcern: {w: 0}})
```

---

# Chapter 10 — Security & User Management

## Purpose

Security controls who can access your MongoDB instance and what they can do. You use authentication (prove identity), authorization (grant permissions via roles), and encryption (protect data in transit and at rest). Every production MongoDB deployment requires security.

## Skeleton

```
CREATE USER:

db.createUser({
│  ↑
│  └── action: create a user
└── current database
  user: 'username',                        ← who
  pwd: 'password',                         ← their password (or passwordPrompt())
  roles: [                                 ← what they can do
    { role: 'roleName', db: 'databaseName' }
  ]
})

MANAGE USERS:

db.updateUser('username', { pwd: 'newPassword', roles: [...] })   ← change password/roles
db.dropUser('username')                                           ← remove user
db.grantRolesToUser('username', [{role: 'roleName', db: 'databaseName'}])   ← add role
db.revokeRolesFromUser('username', [{role: 'roleName', db: 'databaseName'}]) ← remove role

CREATE CUSTOM ROLE:

db.createRole({
  role: 'roleName',                        ← name of custom role
  privileges: [                             ← what this role can do
    { resource: { db: 'databaseName', collection: 'collectionName' }, actions: ['find', 'insert'] }
  ],
  roles: []                                 ← inherit from other roles (optional)
})

VIEW USERS AND ROLES:
show users                                 ← list users in current db
db.getUsers()                              ← detailed user list
db.getRoles({showPrivileges: true})        ← role details
```

## Visual Overview — Relationships

```
┌──────────────┐  authenticates  ┌──────────────┐  grants  ┌──────────────┐
│  USER         │ ─────────────→ │  ROLE        │ ─────→ │  PRIVILEGES  │
│  (username)   │                 │  (readWrite) │        │  (find,      │
└──────┬───────┘                 └──────┬───────┘        │   insert...) │
       │                                │               └──────────────┘
       │                                │
       │ one user can have              │ one role inherits
       │ multiple roles                 │ from other roles
       ↓                                ↓
┌──────────────────┐          ┌──────────────────┐
│ read + readWrite │          │ userAdmin +      │
│ + dbAdmin + ...  │          │ readWrite →      │
│ = all combined   │          │ dbOwner          │
└──────────────────┘          └──────────────────┘

SECURITY & USER MANAGEMENT
│
├── AUTHENTICATION
│   ├── SCRAM-SHA-256 → default, username/password (never sends password over wire)
│   ├── SCRAM-SHA-1   → legacy
│   ├── x.509         → client certificate auth
│   ├── LDAP          → enterprise only
│   └── Kerberos      → enterprise only
│
├── BUILT-IN ROLES
│   ├── Database User: read, readWrite
│   ├── Database Admin: dbAdmin, dbOwner, userAdmin
│   ├── Cluster Admin: clusterAdmin, clusterManager, clusterMonitor
│   ├── Backup: backup, restore
│   ├── All-Database: readAnyDatabase, readWriteAnyDatabase, dbAdminAnyDatabase
│   └── Superuser: root (all privileges)
│
├── CUSTOM ROLES
│   ├── createRole    → define custom privileges
│   ├── updateRole    → modify custom role
│   ├── dropRole      → remove custom role
│   └── grantRolesToRole → role inheritance
│
│
├── USER MANAGEMENT COMMANDS
│   ├── createUser    → create new user
│   ├── updateUser    → change password/roles
│   ├── dropUser      → remove user
│   ├── grantRolesToUser   → add roles
│   ├── revokeRolesFromUser → remove roles
│   └── passwordPrompt()   → avoid shell history
│
│
└── ENCRYPTION
    ├── TLS/SSL → encrypt data in transit
    ├── Encryption at Rest → WiredTiger storage encryption
    └── CSFLE → Client-Side Field Level Encryption (encrypt before sending)
```

## Command Reference

### Basic — Learn These First

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Create user | `db.createUser({user: 'username', pwd: 'password', roles: [{role: 'roleName', db: 'databaseName'}]})` | `db.createUser({user: 'app', pwd: 'secret', roles: [{role: 'readWrite', db: 'mydb'}]})` | Creates a database user |
| Drop user | `db.dropUser('username')` | `db.dropUser('app')` | Removes a user |
| Update user password | `db.updateUser('username', {pwd: 'newPassword'})` | `db.updateUser('app', {pwd: 'newsecret'})` | Changes user password |
| Grant role | `db.grantRolesToUser('username', [{role: 'roleName', db: 'databaseName'}])` | `db.grantRolesToUser('app', [{role: 'read', db: 'analytics'}])` | Adds role to user |
| Revoke role | `db.revokeRolesFromUser('username', [{role: 'roleName', db: 'databaseName'}])` | `db.revokeRolesFromUser('app', [{role: 'read', db: 'analytics'}])` | Removes role from user |
| List users | `db.getUsers()` | `db.getUsers()` | Lists all users in current database |
| Show users | `show users` | `show users` | Lists users in current db (mongosh) |

### Intermediate — Need to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Prompt for password | `db.createUser({user: 'username', pwd: passwordPrompt(), roles: [...]})` | `db.createUser({user: 'app', pwd: passwordPrompt(), roles: [...]})` | Prompts for password (avoids shell history) |
| Custom role | `db.createRole({role: 'roleName', privileges: [{resource: {db: 'databaseName', collection: 'collectionName'}, actions: ['find', 'insert']}], roles: []})` | `db.createRole({role: 'orderViewer', privileges: [{resource: {db: 'shop', collection: 'orders'}, actions: ['find']}], roles: []})` | Create custom permissions |
| Restrict by IP | `db.createUser({..., authenticationRestrictions: [{clientSource: ['IP']}]})` | `db.createUser({..., authenticationRestrictions: [{clientSource: ['192.168.1.0/24']}]})` | Restrict login by IP |
| Drop role | `db.dropRole('roleName')` | `db.dropRole('orderViewer')` | Remove custom role |
| Change password only | `db.changeUserPassword('username', 'newPassword')` | `db.changeUserPassword('app', 'newpassword')` | Change password only |

### Advanced — Nice to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| View role privileges | `db.getRole('roleName', {showPrivileges: true})` | `db.getRole('readWrite', {showPrivileges: true})` | View role details + privileges |
| View user privileges | `db.getUser('username', {showPrivileges: true})` | `db.getUser('app', {showPrivileges: true})` | Full user details with privileges |
| Resource: cluster | `resource: {cluster: true}` | Privileges on entire cluster |
| Resource: specific collection | `resource: {db: 'shop', collection: 'orders'}` | Privileges on one collection |

## Rules to Remember

1. The first user MUST be created on the **`admin` database** with at least `userAdmin` or `userAdminAnyDatabase` role.

```js
use admin
db.createUser({
  user: 'admin',
  pwd: 'STRONG_PASSWORD',
  roles: [{role: 'userAdminAnyDatabase', db: 'admin'}, {role: 'root', db: 'admin'}]
})
```

2. Users are scoped to a specific **authentication database** but can have roles on ANY database.

3. Roles are **additive** — a user with `read` on `db1` and `readWrite` on `db2` has both sets of permissions. There is no "deny" privilege.

4. Authentication must be enabled in `mongod.conf`. By default, MongoDB starts with **no authentication** — anyone can do anything.

```yaml
# mongod.conf
security:
  authorization: enabled
```

## Theory

### Principle of Least Privilege

Give each user exactly the permissions they need. Create a reader role for reporting, a writer role for applications, and a separate admin role. Never use `root` for application connections.

### Authentication vs Authorization

**Authentication** = prove identity (login). **Authorization** = what you can do (via roles). A user can authenticate but still be denied access if they lack the right role.

### Custom Roles in Practice

```js
db.createRole({
  role: 'orderProcessor',
  privileges: [
    {resource: {db: 'shop', collection: 'orders'}, actions: ['find', 'insert', 'update']},
    {resource: {db: 'shop', collection: 'products'}, actions: ['find', 'update']}
  ],
  roles: []
})

db.createUser({
  user: 'orderApp',
  pwd: passwordPrompt(),
  roles: [{role: 'orderProcessor', db: 'shop'}]
})
```

---

# Chapter 11 — Replication & Sharding

## Purpose

Replication copies data across servers for high availability. Sharding distributes data across servers for write scaling. Together, they provide the foundation for production MongoDB that handles terabytes of data.

## Skeleton

```
REPLICATION:

rs.initiate({                              ← create a replica set
  _id: 'replicaSetName',                   ← name of the replica set
  members: [                               ← list of servers
    {_id: 0, host: 'hostname:port', priority: 2}
    {_id: 1, host: 'hostname:port', priority: 1}
  ]
})

rs.add('hostname:port')                    ← add a member to replica set
rs.remove('hostname:port')                 ← remove a member
rs.status()                                ← view replica set health/state
rs.conf()                                  ← view configuration
rs.stepDown()                               ← make primary step down (trigger election)

SHARDING:

sh.enableSharding('databaseName')          ← enable sharding on database
│ ↑
│ └── action: enable sharding
└── sharding helper object

db.adminCommand({
  shardCollection: 'databaseName.collectionName',  ← which collection
  key: { shardKey: 1 or 'hashed' }                  ← distribution strategy
})

sh.addShard('replicaSetName/host1:port,host2:port') ← add shard to cluster
sh.status()                                          ← view sharding distribution
```

## Visual Overview — Relationships

```
REPLICATION (High Availability):

┌──────────────┐  writes to  ┌──────────────┐  replicates to  ┌──────────────┐
│ APPLICATION  │ ──────────→ │   PRIMARY    │ ─────────────→ │  SECONDARY   │
│              │             │  (1 server)  │                │  (N servers) │
└──────────────┘             └──────┬───────┘                └──────┬───────┘
                                    │                               │
                                    │ if primary dies               │ reads (stale)
                                    ↓                               │
                              ┌──────────────┐                     │
                              │   ELECTION   │ ←──────────────────┘
                              │  (auto failover)│ votes
                              └──────┬───────┘
                                     │ new primary elected
                                     ↓
                              ┌──────────────┐
                              │ NEW PRIMARY  │
                              └──────────────┘

SHARDING (Horizontal Scaling):

┌──────────────┐  connects to  ┌──────────────┐  routes to  ┌───┬───┬───┐
│ APPLICATION  │ ──────────→  │    MONGOS    │ ─────────→ │S1 │S2 │S3 │
│              │               │  (router)    │            │   │   │   │
└──────────────┘               └──────┬───────┘            └───┴───┴───┘
                                       │                    shards
                                       │ reads from
                                       ↓
                                ┌──────────────┐
                                │ CONFIG SERVER│
                                │  (metadata)  │
                                └──────────────┘

REPLICATION & SHARDING
│
├── REPLICATION (High Availability)
│   ├── Primary (1) → accepts writes
│   ├── Secondaries (N) → replicate from primary, serve reads
│   ├── Arbiters → vote in elections, no data
│   ├── Oplog → operations log, primary writes, secondaries replay
│   ├── Elections → automatic failover when primary is unreachable
│   │
│   ├── Write Concern → how many members must acknowledge
│   │   ├── w: 1 (primary only) → default
│   │   ├── w: 'majority' → most members → durable
│   │   └── w: <number> → exact count
│   │
│   ├── Read Preference → which member to read from
│   │   ├── primary (default) → always latest
│   │   ├── primaryPreferred → primary if available
│   │   ├── secondary → may be stale
│   │   ├── secondaryPreferred → secondary if available
│   │   └── nearest → lowest latency
│   │
│   └── Read Concern → data durability guarantee
│       ├── local (default) → most recent on node
│       ├── majority → only majority-committed data
│       └── linearizable → strongest consistency
│
└── SHARDING (Horizontal Scaling)
    ├── Components: Shards (data) + Config Servers (metadata) + Mongos (router)
    ├── Shard Key → determines data distribution
    │   ├── Ranged → data by key ranges (good for range queries)
    │   └── Hashed → data by hash (even distribution, no range queries)
    ├── Chunks → contiguous range of shard key values (default 128MB)
    ├── Balancer → migrates chunks for even distribution
    ├── Zones → pin data to specific shards (geo, hardware tier)
    └── Shard Key Selection: high cardinality + even distribution + query isolation
```

## Command Reference

### Basic — Learn These First

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Replica status | `rs.status()` | `rs.status()` | View replica set health/state |
| Replica config | `rs.conf()` | `rs.conf()` | View replica set configuration |
| Current node role | `rs.hello()` | `rs.hello()` | See current node's role |
| Write concern majority | `db.collectionName.insertOne({document}, {writeConcern: {w: 'majority'}})` | `db.users.insertOne({name: 'A'}, {writeConcern: {w: 'majority'}})` | Durable writes |
| Read from secondary | `db.collectionName.find().readPref('secondary')` | `db.users.find().readPref('secondary')` | Read from secondary |
| Shard status | `sh.status()` | `sh.status()` | View sharding distribution |

### Intermediate — Need to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Initiate replica set | `rs.initiate({_id: 'name', members: [{_id: 0, host: 'hostname:port'}]})` | `rs.initiate({_id: 'rs0', members: [{_id: 0, host: 'localhost:27017'}]})` | Create replica set |
| Add member | `rs.add('hostname:port')` | `rs.add('host:port')` | Add member to replica set |
| Remove member | `rs.remove('hostname:port')` | `rs.remove('host:port')` | Remove member |
| Step down primary | `rs.stepDown()` | `rs.stepDown()` | Trigger election |
| Check oplog | `rs.printReplicationInfo()` | `rs.printReplicationInfo()` | Check oplog size and time window |
| Check lag | `rs.printSecondaryReplicationInfo()` | `rs.printSecondaryReplicationInfo()` | Lag per secondary |
| Enable sharding | `sh.enableSharding('databaseName')` | `sh.enableSharding('mydb')` | Enable sharding on database |
| Shard collection | `sh.shardCollection('databaseName.collectionName', {shardKey: 1})` | `sh.shardCollection('mydb.orders', {userId: 1})` | Shard a collection |
| Add shard | `sh.addShard('replicaSetName/host:port')` | `sh.addShard('rs1/host1:27017')` | Add shard to cluster |
| Stop balancer | `sh.stopBalancer()` | `sh.stopBalancer()` | Control chunk migration |

### Advanced — Nice to Know

| What | Pattern | Example | What It Does |
|---|---|---|---|
| Reconfigure | `rs.reconfig(newConfig)` | Modify replica set topology |
| Freeze node | `rs.freeze(seconds)` | Prevent node from becoming primary for N seconds |
| Override sync source | `rs.syncFrom('hostname:port')` | Override sync source for secondary |
| Add zone | `sh.addShardToZone('shardName', 'zoneName')` | `sh.addShardToZone('shard1', 'EU')` | Pin data geographically |
| Zone key range | `sh.updateZoneKeyRange('namespace', {min}, {max}, 'zoneName')` | `sh.updateZoneKeyRange('mydb.users', {country: 'DE'}, {country: 'ZZ'}, 'EU')` | Pin specific data to zone |

## Rules to Remember

1. Replica sets require an **odd number of voting members** (to break ties in elections). Typical: 3 data-bearing members, or 2 + 1 arbiter. Max 7 voting, max 50 total.

2. Shard keys are **IMMUTABLE** — once a collection is sharded, you cannot change the shard key without dropping and re-sharding.

3. Hashed sharding provides even distribution but **loses range query efficiency**. Use hashed for `_id` when you need uniform writes. Use ranged when queries filter on ranges (e.g., dates).

```js
// Hashed — even distribution, no range query optimization
sh.shardCollection('mydb.users', {_id: 'hashed'})

// Ranged — keeps date ranges together on same shard
sh.shardCollection('mydb.events', {createdAt: 1})
```

4. `rs.hello()` replaces `rs.isMaster()` in MongoDB 5.0+. Both work, but use `rs.hello()` for new code.

## Theory

### How Replication Works

The primary writes operations to its **oplog** (capped collection). Secondaries continuously tail the primary's oplog, applying operations asynchronously. If the primary goes down, an election is held — the member with the highest priority and most up-to-date oplog becomes the new primary.

### Replication Lag

Secondaries are **eventually consistent** — there's always a small delay. Read `'primary'` for latest data. Read `'secondary'` for stale data (if lag exists). Monitor lag with `rs.printSecondaryReplicationInfo()`.

### How Sharding Works

When you shard a collection, MongoDB splits data into **chunks** (contiguous ranges of shard key values). The **balancer** distributes chunks evenly across shards. **Mongos** routers read metadata from config servers to route queries. A query including the shard key goes to **one shard** (targeted). A query without the shard key goes to **all shards** (scatter-gather — slow).

### Choosing a Shard Key

A good shard key has:
1. **High cardinality** — many unique values
2. **Even distribution** — writes spread across shards
3. **Query isolation** — most queries include the shard key

The `_id` field with hashed sharding is a **safe default** for most collections.

---

# Final Chapter — Complete MongoDB Master Reference

## Pillar Summary

| Pillar | Role | Key Commands |
|---|---|---|
| Databases & Collections | Containers for data | `use`, `createCollection()`, `dropDatabase()`, `show dbs/collections` |
| CRUD — Create | Write new data | `insertOne()`, `insertMany()`, `bulkWrite()` |
| CRUD — Read | Query data | `find()`, `findOne()`, query operators, cursors, `distinct()` |
| CRUD — Update | Modify existing data | `updateOne()`, `updateMany()`, `replaceOne()`, update operators |
| CRUD — Delete | Remove data | `deleteOne()`, `deleteMany()`, `findOneAndDelete()`, `drop()` |
| Indexes | Query performance | `createIndex()`, `dropIndex()`, B-Tree, TTL, text, geospatial |
| Aggregation | Data processing & analytics | `aggregate()`, `$match`, `$group`, `$lookup`, `$setWindowFields` |
| Data Modeling | Document structure design | Embedding, referencing, design patterns, schema validation |
| Transactions | Multi-document atomicity | `startTransaction()`, `commitTransaction()`, sessions |
| Security | Authentication & authorization | `createUser()`, roles, `grantRolesToUser()`, SCRAM, TLS |
| Replication | High availability | Replica sets, oplog, elections, read preference |
| Sharding | Horizontal scaling | Shard keys, chunks, balancer, zones, mongos |

## Complete Example — E-Commerce App

```js
// DATABASES & COLLECTIONS
use shop

db.createCollection('users', {
  validator: {
    $jsonSchema: {
      bsonType: 'object',
      required: ['name', 'email'],
      properties: {
        name: {bsonType: 'string'},
        email: {bsonType: 'string'},
        createdAt: {bsonType: 'date'}
      }
    }
  }
})

db.createCollection('products')
db.createCollection('orders')

// INDEXES
db.users.createIndex({email: 1}, {unique: true})
db.products.createIndex({category: 1, price: 1})
db.products.createIndex({name: 'text', description: 'text'})
db.orders.createIndex({userId: 1, createdAt: -1})

// CRUD CREATE
const userIds = db.users.insertMany([
  {name: 'Alice', email: 'alice@example.com', createdAt: new Date()},
  {name: 'Bob', email: 'bob@example.com', createdAt: new Date()}
]).insertedIds

const productIds = db.products.insertMany([
  {name: 'Laptop', category: 'electronics', price: NumberDecimal('999.99'), stock: 10},
  {name: 'Mouse', category: 'electronics', price: NumberDecimal('29.99'), stock: 50},
  {name: 'Desk', category: 'furniture', price: NumberDecimal('249.99'), stock: 5}
]).insertedIds

// TRANSACTIONS
const session = db.getMongo().startSession()
session.startTransaction()

try {
  const orders = session.getDatabase('shop').orders
  const products = session.getDatabase('shop').products

  orders.insertOne({
    userId: Object.values(userIds)[0],
    items: [{productId: Object.values(productIds)[0], name: 'Laptop', qty: 1}],
    total: NumberDecimal('999.99'),
    status: 'pending',
    createdAt: new Date()
  }, {session})

  products.updateOne({_id: Object.values(productIds)[0]}, {$inc: {stock: -1}}, {session})
  session.commitTransaction()
} catch (e) {
  session.abortTransaction()
  throw e
} finally {
  session.endSession()
}

// CRUD READ
db.orders.find({userId: Object.values(userIds)[0]}).sort({createdAt: -1})
db.products.find({category: 'electronics', price: {$lt: NumberDecimal('500')}})

// AGGREGATION
db.orders.aggregate([
  {$group: {_id: '$customerId', totalSpent: {$sum: '$total'}}},
  {$sort: {totalSpent: -1}},
  {$limit: 10},
  {$lookup: {from: 'users', localField: '_id', foreignField: '_id', as: 'user'}},
  {$unwind: '$user'},
  {$project: {_id: 0, name: '$user.name', totalSpent: 1}}
])

// CRUD UPDATE
db.orders.updateOne({status: 'pending'}, {$set: {status: 'shipped', shippedAt: new Date()}})

// CRUD DELETE
db.orders.deleteMany({status: 'cancelled', createdAt: {$lt: new Date(Date.now() - 90*24*60*60*1000)}})

// SECURITY
db.createUser({user: 'shopApp', pwd: passwordPrompt(), roles: [{role: 'readWrite', db: 'shop'}]})
db.createUser({user: 'shopAnalyst', pwd: passwordPrompt(), roles: [{role: 'read', db: 'shop'}]})
```

## Master Rules (Consolidated)

1. Every document must have `_id`. MongoDB auto-generates `ObjectId` if omitted.
2. `_id` is always uniquely indexed — it's the primary key.
3. Query operators start with `$`: `{field: {$operator: value}}`. Forgetting `$` means exact match.
4. `updateOne()` updates the FIRST match. `updateMany()` updates ALL matches.
5. `deleteMany({})` with empty filter deletes EVERY document. No undo.
6. Compound indexes work left-to-right. `{a, b}` supports `{a}` queries, not `{b}` alone.
7. Aggregation pipelines execute in order. `$match` early to reduce documents.
8. `$lookup` is a left outer join — no match = empty array, not dropped document.
9. Unbounded arrays should use referencing, not embedding (document size limit: 16 MB).
10. Every operation in a transaction MUST pass `{session}`.
11. Shard keys are immutable. Hashed `_id` is the safe default.
12. Authentication must be enabled for production. Never run without `--auth`.
13. Write concern `w: 'majority'` survives primary failure. Use for critical data.
14. Read preference `'secondary'` may return stale data (eventual consistency).
15. TTL indexes run every 60 seconds — not for instant deletion.

## Dangerous Commands

| Command | Risk | Precaution |
|---|---|---|
| `db.dropDatabase()` | Deletes entire database | Double-check `db.getName()`, backup first |
| `db.collection.drop()` | Deletes collection and all indexes | Verify collection name |
| `deleteMany({})` | Deletes every document | Always filter, verify with `countDocuments()` first |
| `updateMany({}) + $set` | Changes every document | Verify filter with `find()` first |
| `replaceOne()` without all fields | Silently drops fields | Use `$set` instead |
| `dropIndexes()` | Removes all non-_id indexes | Verify with `getIndexes()` first |
| `db.dropUser()` | Removes user, may lock out app | Verify user is not the only admin |

## Quick Lookup Index

| Keyword / Command | Chapter |
|---|---|
| $addFields / $set | 7 (Aggregation) |
| $addToSet | 4 (Update), 7 (Aggregation) |
| $all | 3 (Read) |
| $and | 3 (Read) |
| $avg | 7 (Aggregation) |
| $bucket / $bucketAuto | 7 (Aggregation) |
| $cond | 7 (Aggregation) |
| $currentDate | 4 (Update) |
| $each | 4 (Update) |
| $elemMatch | 3 (Read) |
| $eq, $ne, $gt, $gte, $lt, $lte | 3 (Read) |
| $exists | 3 (Read) |
| $expr | 3 (Read), 7 (Aggregation) |
| $facet | 7 (Aggregation) |
| $group | 7 (Aggregation) |
| $in / $nin | 3 (Read) |
| $inc | 4 (Update) |
| $indexStats | 6 (Indexes) |
| $jsonSchema | 1 (Databases), 8 (Modeling) |
| $lookup | 7 (Aggregation) |
| $match | 7 (Aggregation) |
| $max / $min (update) | 4 (Update) |
| $merge | 7 (Aggregation) |
| $mul | 4 (Update) |
| $nor | 3 (Read) |
| $not | 3 (Read) |
| $or | 3 (Read) |
| $out | 7 (Aggregation) |
| $pop | 4 (Update) |
| $project | 7 (Aggregation) |
| $pull / $pullAll | 4 (Update) |
| $push | 4 (Update), 7 (Aggregation) |
| $regex | 3 (Read) |
| $rename | 4 (Update) |
| $sample | 7 (Aggregation) |
| $set | 4 (Update), 7 (Aggregation) |
| $setOnInsert | 4 (Update) |
| $setWindowFields | 7 (Aggregation) |
| $size | 3 (Read) |
| $sort | 7 (Aggregation) |
| $sortByCount | 7 (Aggregation) |
| $sum | 7 (Aggregation) |
| $text | 3 (Read), 6 (Indexes) |
| $type | 3 (Read) |
| $unset | 4 (Update), 7 (Aggregation) |
| $unwind | 7 (Aggregation) |
| aggregate() | 7 (Aggregation) |
| allowDiskUse | 7 (Aggregation) |
| bulkWrite() | 2 (Create) |
| capped collections | 1 (Databases) |
| createCollection() | 1 (Databases) |
| createIndex() | 6 (Indexes) |
| createRole() | 10 (Security) |
| createUser() | 10 (Security) |
| createView() | 1 (Databases) |
| deleteOne() / deleteMany() | 5 (Delete) |
| distinct() | 3 (Read) |
| drop() collection | 1 (Databases), 5 (Delete) |
| dropDatabase() | 1 (Databases) |
| dropIndex() / dropIndexes() | 6 (Indexes) |
| dropRole() | 10 (Security) |
| dropUser() | 10 (Security) |
| embedding vs referencing | 8 (Modeling) |
| ESR rule | 6 (Indexes) |
| explain() | 3 (Read), 6 (Indexes) |
| find() / findOne() | 3 (Read) |
| findOneAndDelete() | 5 (Delete) |
| findOneAndReplace() | 4 (Update) |
| findOneAndUpdate() | 4 (Update) |
| getIndexes() | 6 (Indexes) |
| getUsers() | 10 (Security) |
| grantRolesToUser() | 10 (Security) |
| hashed index / shard key | 6 (Indexes), 11 (Sharding) |
| hideIndex() / unhideIndex() | 6 (Indexes) |
| hint() | 3 (Read), 6 (Indexes) |
| insertOne() / insertMany() | 2 (Create) |
| limit() | 3 (Read) |
| ObjectId | 1 (Databases) |
| read concern | 3 (Read), 9 (Transactions) |
| read preference | 9 (Transactions), 11 (Replication) |
| replaceOne() | 4 (Update) |
| replica sets | 11 (Replication) |
| revokeRolesFromUser() | 10 (Security) |
| rs.initiate / rs.status / rs.add | 11 (Replication) |
| schema validation | 1 (Databases), 8 (Modeling) |
| sh.enableSharding / sh.shardCollection | 11 (Sharding) |
| skip() | 3 (Read) |
| sort() | 3 (Read) |
| sparse index | 6 (Indexes) |
| startTransaction / commitTransaction | 9 (Transactions) |
| text index / $text | 3 (Read), 6 (Indexes) |
| TTL index | 6 (Indexes) |
| unique index | 6 (Indexes) |
| updateOne() / updateMany() | 4 (Update) |
| upsert | 4 (Update) |
| use <database> | 1 (Databases) |
| views | 1 (Databases) |
| wildcard index | 6 (Indexes) |
| withTransaction() | 9 (Transactions) |
| write concern | 2 (Create), 9 (Transactions) |
| zones (sharding) | 11 (Sharding) |
