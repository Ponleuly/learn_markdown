# Markdown Format Cheat Sheet

### Document

[reference](https://www.markdownguide.org/getting-started/)

# Markdown Cheat Sheet

## 1. Basic Syntax

Basic Markdown syntax is widely supported by Markdown applications.

---

### 1.1 Headings

```markdown
# H1 - Main Title
## H2 - Section
### H3 - Topic
#### H4 - Subtopic
##### H5
###### H6
```

Example:

```markdown
# PostgreSQL DBA Course

## SECTION 1 - PostgreSQL Architecture

### PostgreSQL Processes

#### Background Processes
```

---

### 1.2 Bold

Syntax:

```markdown
**Bold text**
```

Example:

```markdown
**Important:** Always check the PostgreSQL log first.
```

---

### 1.3 Italic

Syntax:

```markdown
*Italic text*
```

Example:

```markdown
*Note:* This parameter requires a restart.
```

---

### 1.4 Bold and Italic

You can combine bold and italic:

```markdown
***Very important***
```

Example:

```markdown
***Warning:*** Check the configuration before restarting PostgreSQL.
```

---

### 1.5 Blockquote

Syntax:

```markdown
> This is a blockquote.
```

Example:

```markdown
> PostgreSQL WAL is important for recovery and replication.
```

You can also use formatting inside it:

```markdown
> **Important:** Do not manually remove WAL files without understanding the impact.
```

---

### 1.6 Ordered List

Syntax:

```markdown
1. First item
2. Second item
3. Third item
```

Example:

```markdown
1. Check PostgreSQL status
2. Check running processes
3. Check PostgreSQL logs
4. Check configuration
5. Identify the root cause
```

Nested list:

```markdown
1. Check PostgreSQL
   1. Check processes
   2. Check sessions
   3. Check logs
2. Check operating system
   1. Check CPU
   2. Check memory
   3. Check disk
```

---

### 1.7 Unordered List

Syntax:

```markdown
- First item
- Second item
- Third item
```

Example:

```markdown
- PostgreSQL
- Oracle
- MySQL
```

Nested list:

```markdown
- PostgreSQL
  - WAL
  - Shared Buffers
  - Background Processes
- Oracle
  - Redo
  - SGA
  - Background Processes
```

---

### 1.8 Inline Code

Use a single backtick around a command, filename, parameter, or object.

Syntax:

```markdown
`code`
```

Example:

```markdown
Use `pg_stat_activity` to check PostgreSQL sessions.

The main configuration file is `postgresql.conf`.

The default PostgreSQL port is `5432`.
```

---

### 1.9 Horizontal Rule

Syntax:

```markdown
---
```

Useful for separating lessons:

```markdown
## Lesson 1

Content...

---

## Lesson 2

Content...
```

---

### 1.10 Link

Syntax:

```markdown
[Title](URL)
```

Example:

```markdown
[PostgreSQL Documentation](https://www.postgresql.org/docs/)
```

---

### 1.11 Image

Syntax:

```markdown
![Alt text](image.jpg)
```

Example:

```markdown
![PostgreSQL Architecture](images/postgresql-architecture.png)
```

Local folder example:

```text
learn_postgresql/
├── architecture.md
└── images/
    └── postgresql-architecture.png
```

Then:

```markdown
![PostgreSQL Architecture](images/postgresql-architecture.png)
```

---

# 2. Extended Syntax

Extended Markdown features are not guaranteed to work in every Markdown application.

---

### 2.1 Table

Syntax:

```markdown
| Column 1 | Column 2 |
|---|---|
| Value 1 | Value 2 |
| Value 3 | Value 4 |
```

DBA example:

```markdown
| Oracle | PostgreSQL |
|---|---|
| SQL*Plus | psql |
| Redo | WAL |
| Data Guard | Streaming Replication |
| Tablespace | Tablespace |
```

Alignment:

```markdown
| Left | Center | Right |
|:---|:---:|---:|
| PostgreSQL | WAL | 100 |
| Oracle | Redo | 200 |
```

Meaning:

```text
:---   = Left
:---:  = Center
---:   = Right
```

---

### 2.2 Fenced Code Block

Use three backticks before and after the code.

Generic:

```
some code
```

For technical notes, specify the language for syntax highlighting.

SQL:

```sql
SELECT pid,
       usename,
       state,
       query
FROM pg_stat_activity;
```

Bash/Linux:

```bash
ps aux | grep postgres

systemctl status postgresql
```

PostgreSQL configuration:

```ini
listen_addresses = '*'
port = 5432
max_connections = 100
shared_buffers = 128MB
```

Shell script:

```bash
#!/bin/bash

echo "Checking PostgreSQL..."

ps aux | grep postgres
```

Python:

```python
print("PostgreSQL DBA")
```

---

### 2.3 Footnote

Syntax:

```markdown
PostgreSQL uses WAL for durability.[^1]

[^1]: WAL means Write-Ahead Log.
```

Another example:

```markdown
PostgreSQL uses MVCC.[^mvcc]

[^mvcc]: MVCC means Multi-Version Concurrency Control.
```

---

### 2.4 Heading ID

Syntax:

```markdown
### My Heading {#custom-id}
```

Example:

```markdown
### PostgreSQL Architecture {#postgresql-architecture}
```

This can be useful for linking directly to a particular section.

Note:
Support depends on the Markdown application.

---

### 2.5 Definition List

Syntax:

```markdown
Term
: Definition
```

Example:

```markdown
WAL
: Write-Ahead Log used by PostgreSQL for durability and recovery.

MVCC
: Multi-Version Concurrency Control.

PITR
: Point-in-Time Recovery.
```

Note:
Not every Markdown renderer supports definition lists.

---

### 2.6 Strikethrough

Syntax:

```markdown
~~Deleted text~~
```

Example:

```markdown
~~PostgreSQL port 5433~~

PostgreSQL port `5432`
```

Useful when showing an old or incorrect value.

---

### 2.7 Task List / Checkbox

Unchecked:

```markdown
- [ ] Task
```

Checked:

```markdown
- [x] Completed task
```

DBA example:

```markdown
### Lab Practice

- [x] Install PostgreSQL
- [x] Create database
- [ ] Create role
- [ ] Configure pg_hba.conf
- [ ] Configure replication
- [ ] Test backup
- [ ] Test recovery
```

---

### 2.8 Emoji

Some Markdown applications support emoji shortcodes.

Example:

```markdown
Database is running :white_check_mark:
```

Or simply use an emoji directly:

```markdown
Database is running ✅
```

Support for `:emoji-name:` depends on the Markdown application.

---

### 2.9 Highlight

Syntax:

```markdown
==Important text==
```

Example:

```markdown
==Restart PostgreSQL after changing this parameter.==
```

Note:
Highlighting is extended syntax and may not work in every Markdown renderer.

---

### 2.10 Subscript

Syntax:

```markdown
H~2~O
```

Result in supported applications:

H₂O

Another example:

```markdown
log~10~
```

---

### 2.11 Superscript

Syntax:

```markdown
X^2^
```

Result in supported applications:

X²

Note:
Support depends on the Markdown renderer.

---

# 3. Useful Combinations for DBA Notes

## Important Parameter

```markdown
### max_connections

**Purpose:** Controls the maximum number of concurrent connections.

**Default/Current Value:**

`100`

> **DBA Note:** Increasing this parameter can increase memory usage.
```

---

## Command Documentation

```markdown
### Check PostgreSQL Sessions

**Purpose:** Display current PostgreSQL sessions.

```sql
SELECT pid,
       usename,
       datname,
       state,
       query
FROM pg_stat_activity;
```

**Important Columns:**

- `pid` - Backend process ID
- `usename` - Connected user
- `datname` - Database name
- `state` - Session state
- `query` - Current/last query
```

---

## Troubleshooting Note

```markdown
### Problem: PostgreSQL Cannot Start

**Symptoms:**

- PostgreSQL service is down.
- Client cannot connect.
- `pg_ctl` reports startup failure.

**Investigation:**

1. Check PostgreSQL processes.
2. Check PostgreSQL logs.
3. Check port.
4. Check configuration.
5. Check data directory permissions.

**Commands:**

```bash
ps aux | grep postgres
```

```bash
lsof -i :5432
```

**Root Cause:**

- Another PostgreSQL instance was using the same port.

**Solution:**

- Stop the conflicting instance or change the PostgreSQL port.

> **Lesson Learned:** Always check existing PostgreSQL processes and ports before starting another instance.
```

---

# 4. Recommended DBA Lesson Format

# SECTION X - [Section Name]

## X. [Lesson Name]

### Overview

- What is it?
- What is its purpose?
- Why is it important?

### Key Concepts

- Concept 1
- Concept 2
- Concept 3

### How It Works

1. Step 1
2. Step 2
3. Step 3

### Important Commands

```sql
-- SQL command
```

```bash
# Linux command
```

### Important Parameters

| Parameter | Purpose | DBA Note |
|---|---|---|
| `parameter_1` | Description | Note |
| `parameter_2` | Description | Note |

### Monitoring

- What should be monitored?
- Which views should be checked?
- Which commands are useful?

### DBA Troubleshooting

**Problem:**

- Description

**Investigation:**

1. Step 1
2. Step 2
3. Step 3

**Root Cause:**

- Cause

**Solution:**

- Solution

### Oracle Comparison

| Oracle | PostgreSQL |
|---|---|
| Concept | Concept |

### Lab Practice

- [ ] Practice task 1
- [ ] Practice task 2
- [ ] Practice task 3

### Important DBA Points

- Point 1
- Point 2
- Point 3

### Summary

- Main point 1
- Main point 2
- Main point 3

---

# 5. Quick Reference

| Purpose | Markdown Syntax |
|---|---|
| H1 Heading | `# Heading` |
| H2 Heading | `## Heading` |
| H3 Heading | `### Heading` |
| H4 Heading | `#### Heading` |
| Bold | `**text**` |
| Italic | `*text*` |
| Bold + Italic | `***text***` |
| Strikethrough | `~~text~~` |
| Bullet | `- item` |
| Numbered List | `1. item` |
| Checkbox | `- [ ] task` |
| Completed Checkbox | `- [x] task` |
| Inline Code | `` `code` `` |
| Blockquote | `> text` |
| Horizontal Rule | `---` |
| Link | `[title](URL)` |
| Image | `![alt](image.jpg)` |
| Footnote | `[^1]` |
| Heading ID | `{#id}` |
| Highlight | `==text==` |
| Subscript | `H~2~O` |
| Superscript | `X^2^` |
| Code Block | Three backticks |
| SQL Block | ` ```sql ` |
| Bash Block | ` ```bash ` |
| Table | `\| A \| B \|` |

---

# 6. Most Useful Markdown for DBA Study

For daily DBA course notes, focus mainly on:

1. `#`, `##`, `###` - Organize lessons
2. `**text**` - Highlight important concepts
3. `-` - Write key points
4. `1.` - Write procedures
5. `` `command` `` - Mention commands/parameters
6. Fenced code blocks - Store SQL and Linux commands
7. `| table |` - Compare technologies and parameters
8. `> note` - Record warnings and DBA notes
9. `- [ ]` - Track lab practice
10. `---` - Separate lessons