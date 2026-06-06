<div align="center">

<br/>

```
  ██████  ██    ██ ██  ██████ ██   ██     ██      ███████  █████  ██████  ███    ██
 ██    ██ ██    ██ ██ ██      ██  ██      ██      ██      ██   ██ ██   ██ ████   ██
 ██    ██ ██    ██ ██ ██      █████       ██      █████   ███████ ██████  ██ ██  ██
 ██ ▄▄ ██ ██    ██ ██ ██      ██  ██      ██      ██      ██   ██ ██   ██ ██  ██ ██
  ██████   ██████  ██  ██████ ██   ██     ███████ ███████ ██   ██ ██   ██ ██   ████
     ▀▀
```

### **Stop reading tutorials. Start actually learning.**

<br/>

![GitHub stars](https://img.shields.io/github/stars/yourusername/QUICK_LEARN?style=flat-square&color=FFD700&labelColor=0d1117)
![GitHub forks](https://img.shields.io/github/forks/yourusername/QUICK_LEARN?style=flat-square&color=4CAF50&labelColor=0d1117)
![Last Updated](https://img.shields.io/badge/maintained-actively-brightgreen?style=flat-square&labelColor=0d1117)
![Guides](https://img.shields.io/badge/guides-3%20and%20growing-blue?style=flat-square&labelColor=0d1117)
![License](https://img.shields.io/badge/license-MIT-orange?style=flat-square&labelColor=0d1117)

<br/>

</div>

---

<div align="center">

## The Problem With How Developers Learn

</div>

You open a tutorial. It's 40 pages long. By page 3 you're already lost in theory you don't need yet. By page 10 you've forgotten page 1. You finish it, close the tab, and still can't write the code yourself.

Sound familiar?

Most learning resources are written to be **comprehensive** — not to help you **actually learn**. There's a difference. Comprehensive means everything is there. Actually learning means it sticks, you can recall it, and you can use it the next day without looking it up again.

**QUICK_LEARN is built around one goal: the shortest path from zero to writing real code.**

---

<div align="center">

## How This Works

</div>

Every guide in this repo follows the same structure — built around how your brain actually stores information, not how authors like to organize content.

<br/>

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                   │
│   TRADITIONAL TUTORIAL          QUICK_LEARN GUIDE                │
│   ─────────────────             ──────────────────               │
│                                                                   │
│   Chapter 1: History            Chapter 1: Core commands         │
│   Chapter 2: Installation       → Syntax block (the pattern)     │
│   Chapter 3: Theory             → Command table (quick lookup)   │
│   Chapter 4: Maybe syntax?      → Combining rules (how it works) │
│   Chapter 5: Basic example      → Theory (why it works)          │
│   Chapter 6: Advanced           → Real examples                  │
│   ...                                                             │
│   Chapter 12: The thing         Final chapter: everything        │
│               you actually                    in one place       │
│               needed                                             │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

<br/>

**Every chapter answers four questions in order:**

1. **What does this do?** — Purpose in one paragraph, not three pages
2. **What is the exact syntax?** — The complete pattern with every variation, annotated
3. **How do commands combine?** — The rules that connect individual commands into real programs
4. **Why does it work this way?** — The theory, kept short, placed after you've seen the syntax

You understand the pattern first. Then the theory makes sense. Not the other way around.

---

<div align="center">

## What's Inside

</div>

<br/>

<div align="center">

| Guide | Topics Covered | Chapters | Level |
|:---:|:---|:---:|:---:|
| **[SQL_GUIDE.md](./SQL_GUIDE.md)** | DDL · DQL · DML · TCL · DCL · Stored Procedures · Triggers · Indexes · Constraints · Normalization | 10 | Beginner → Advanced |
| **[MONGODB_GUIDE.md](./MONGODB_GUIDE.md)** | CRUD · Aggregation Pipeline · Indexes · Data Modeling · Transactions · Security · Replication · Sharding | 11 | Beginner → Advanced |
| **[GIT_GUIDE.md](./GIT_GUIDE.md)** | Local Operations · Branching · Remote · Undoing · Advanced workflows | 5 | Beginner → Advanced |

</div>

<br/>

> More guides are being written. Coming next: **Docker**, **Linux**, **Redis**.
> Watch or star the repo to get notified.

---

<div align="center">

## What Makes These Guides Different

</div>

<br/>

**Every command is here.** Not a curated selection. Not "the important ones". Every single command for each technology, documented with syntax and a real example. When you need something obscure at 2am, it's in here.

<br/>

**Syntax is annotated.** Not just shown — explained inline with arrows so you know what every part of every command does.

```
db.collectionName.find({ age: { $gt: 18 } }, { name: 1 })
│        ↑          ↑         ↑    ↑              ↑
│        │          │         │    └── value to compare against
│        │          │         └── $gt means "greater than"
│        │          └── find() reads documents
│        └── which collection
└── current database
```

<br/>

**Three knowledge tiers per chapter.** You always know what to learn first, what to learn next, and what to save for later.

```
  BASIC        → Commands you need on day one
  INTERMEDIATE → Commands you'll use every week
  ADVANCED     → Commands for when you need them
```

<br/>

**Theory comes after syntax.** Every guide explains why things work the way they do — but only after you've seen the syntax. Understanding the `$` operator is easier when you've already written five queries that use it.

<br/>

**Dangerous commands are called out.** Every guide has a dedicated section on commands that can destroy data, with the safe alternative and the exact precaution to take.

<br/>

**Quick lookup index at the end.** Every keyword, operator, and command alphabetically listed with the chapter it lives in. Find anything in under 10 seconds.

---

<div align="center">

## How to Use These Guides

</div>

<br/>

**If you're learning from scratch:**

```
1. Read the "How to Read This Guide" section first — 2 minutes
2. Go chapter by chapter, Basic tier only on your first pass
3. Type every example yourself — do not copy-paste
4. After each chapter, close the guide and write every command you remember
5. Check what you missed, not what you got right
6. Next day: recall before moving to the next chapter
```

<br/>

**If you're looking something up:**

```
1. Jump to the Quick Lookup Index at the end
2. Find the keyword → it tells you the chapter
3. Go to that chapter's Command Reference table
4. Done
```

<br/>

**If you already know the basics and want to go deeper:**

```
1. Go straight to the Intermediate and Advanced tiers
2. Read the Theory section of each chapter
3. Read the Final Chapter — everything consolidated in one place
```

---

<div align="center">

## The Guides at a Glance

</div>

<br/>

### SQL_GUIDE.md

Complete SQL reference covering all five pillars — DDL (structure), DML (data manipulation), DQL (querying), TCL (transactions), and DCL (permissions) — plus dedicated chapters on Stored Procedures, Triggers, Indexes, Constraints, and Normalization. Written for PostgreSQL with dialect notes for MySQL and SQL Server. Includes a master combined example, a dangerous commands cheatsheet, and an alphabetical lookup index of every keyword.

<br/>

### MONGODB_GUIDE.md

Complete MongoDB reference for `mongosh`. Starts with a pattern-first approach — every command follows `db.collection.method({args})`, explained before the first chapter begins. Covers CRUD operations across four chapters, Aggregation Pipeline with every stage and operator, Indexing with the ESR rule and query plan analysis, Data Modeling with embed vs reference decision guide, Transactions with session lifecycle, Security with roles and authentication, and production topics including Replication and Sharding.

<br/>

### GIT_GUIDE.md

Complete Git reference from first commit to advanced workflows. Covers local operations, branching strategies, remote operations, undoing mistakes at every level (working tree, staging, committed, pushed), and advanced tools including rebase, stash, cherry-pick, bisect, and hooks. Includes the most common workflows used in real teams and a section on what to do when things go wrong.

---

<div align="center">

## Contributing

</div>

Found an error, a missing command, or something explained badly? Open an issue or submit a pull request. Every guide is a living document — if something is wrong or incomplete, it gets fixed.

If you want to contribute a new guide, open an issue first describing the technology and the chapter structure you're planning. Guides that don't follow the repo's structure won't be merged — consistency is what makes this repo useful.

---

<div align="center">

## License

</div>

MIT — free to use, share, and build on. If you use these guides to teach others, a link back is appreciated but not required.

---

<div align="center">

<br/>

**If this helped you, star the repo.**
Stars help other developers find it.

<br/>

---

*Built for developers who want to learn fast and remember what they learned.*

</div>
