# **Markdown**

## What is Markdown?

**Markdown** is a lightweight markup language for creating formmated text using a plain-text editor. Basically, it used for shorthand html for files such as:
- README files
- Blogs
- Forums
- Documents
- Messaging
- and more.

---

## 1-Paragraph and Heading

**Paragraph syntax:**

```paragraph
This is the fist parapraph example.

This is the second paragraph example.
```

**Heading syntax:**

```markdown
# Headning 1 (h1)
## Heaging 2 (h2)
### Heading 3 (h3)
#### Heading 4 (h4)
##### Heading 5 (h5)
```
**Example output:**

This is the fist parapraph example.

This is the second paragraph example.

# Headning 1 (h1)
## Heaging 2 (h2)
### Heading 3 (h3)
#### Heading 4 (h4)
##### Heading 5 (h5)

---

## 2-Bold, Italic, Strikethrough

**Syntax:**
```
not boled, **Bild 1** , __Bold 2__

not italic, *Italic 1*, _Italic 2_

not strikethrough,  ~~Strikethrough 1~~

```
**Example output:**

not boled **Bild 1** __Bold 2__

not italic *Italic 1* _Italic 2_

not strikethrough ~~Strikethrough 1~~

---
## 3-Blockquotes & Horizontal Rules

**Blockequotes:**
```
> "I am learning Markdown Blockquotes."
```

**Horizontal Rules: by using 3 dashes**
```
---
```

**Example output:**

> "I am learning Markdown Blockquotes."
---


---

## 4-List
**Lists ordered:**

```
1. List item 1
2. List item 2
    1. List sublist 1
3. List item 3
```

**Lists unordered:**

```
- List item 1
    1. List subitem 1
- List item 2
    - List subitem 1
    - List subitem 2
- List item 3
```

**Example output:**

List ordered:
1. List item 1
2. List item 2
    1. List sublist 1
3. List item 3

List unordered

- List item 1
    1. List subitem 1
- List item 2
    - List subitem 1
    - List subitem 2
- List item 3

---

## 5-Code Blocks

To write a code block using 3 backtick/backquotes with the name of the block to note.
```sql block
    ```sql
    SELECT * FROM table;
    ```
```

```bash block
    ```bash
    !/bin/bash
    echo "Hello Markdown!";
    ```
```

**Example output:**

```sql
SELECT * FROM table;
```

```bash
!/bin/bash
echo "Hello Markdown!";
```

---

## 6-Images

**Using image syntax:**
```image
![Images title](URL/File)

```

**Example output:**

![Images in Markdown](https://www.markdownguide.org/assets/images/markdown-mark-white.svg)


---

## 7-Links and Emails

**Links:**

```link
[link title](URL)
```

**Emails:**

```email
<email address>
```

**Example output:**

[This syntax using links](https://www.markdownguide.org/)

This is email: <lyponleu116@gmail.com>

**Example combining image and link together:**

Click on image below to access link:

[![Images in Markdown](https://www.markdownguide.org/assets/images/markdown-mark-white.svg)](https://www.markdownguide.org/)


---

## 8-Tables

```table
Using "|", "---" to build table structure header, ":" to align location of table's rows.

| Left  | Center | Right |
| :---  | :---:  | ---:  |
| Data1 | Data2  | Data3 |
| Data1 | Data2  | Data3 |

```

**Example output:**

| Left  | Center | Right |
| :---  | :---:  | ---:  |
| Data1 | Data2  | Data3 |
| Data1 | Data2  | Data3 |

---

## 9-Tasks List/Checkboxes

```checkbox
- [ ] checkbox1
- [X] checkbox2
```

**Example output:**

- [ ] checkbox1
- [X] checkbox2

---

## 10-Automatic URL

```autolink
**A clickable link:**

https://www.markdownguide.org/

**A text link:**

`https://www.markdownguide.org/ `

```

**Example output:**

 - A clickable link: https://www.markdownguide.org/

 - A text link: `https://www.markdownguide.org/ `

