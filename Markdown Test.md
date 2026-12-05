---
aliases: Markdown Test
linter-yaml-title-alias: Markdown Test
created: 2026-12-05T11:45:59+11:00
modified: 2026-12-05T11:46:18+11:00
---
# Markdown Test

## Header 2

### Header 3

#### Header 4

##### Header 5

###### Header 6

Sample text

## Formatting

**Bold**

_Italics_

**_Bold italics_**

- list item
- second
	- indented
	- another
- final

1. ordered
2. sequential
	1. nested
3. thirdly

~~strikeout~~

==default highlight==

==🔴red highlight==

- [ ] to-do
- [/] incomplete
- [x] done

Provided by the theme:

- [-] cancelled
- [>] forwarded
- [<] scheduling
- [?] question
- [!] important
- [*] star
- ["] quote
- [l] location
- [b] bookmark
- [i] information
- [S] savings
- [I] idea
- [p] pros
- [c] cons
- [w] win
- [u] up
- [d] down
- [+] add
- [B] bug
- [a] alarm
- [n] note
- [L] love
- [r] review
- [f] fire
- [k] key
- [D] draft pull request
- [P] open pull request
- [M] merged pull request

[[Example]]

www.google.com

#Example/Markdown

[visiblekey:: seen]

(hiddenkey:: unseen)

| table | header | columns |
| ----- |:------:| -------:|
| cell  |        |    weee |
|       |  yort  |         |

`inline code`

```md
code block

bugs = false
```

	Indented code block
	second line

> Quote block header
>
> Body of block

> [!note] note

> [!abstract] abstract, summary, tldr

> [!info] info, todo

> [!tip] tip, hint, important

> [!success] success, check, done

> [!question] question, help, faq

> [!warning] warning, caution, attention

> [!failure] failure, fail, missing

> [!danger] danger, error

> [!bug] bug

> [!example] example

> [!quote] quote, cite

> [!tip]+ Open callout
> Visible text

> [!tip]- Closed callout
> Hidden text

> [!tip] Callout table

---

___

***

Mermaid diagram ([docs](https://mermaid.js.org/intro/))

```mermaid
%%{init: {'theme':'neutral'}}%%
mindmap
	((Router A))
		)C 25 hosts(
		)D 127 hosts(
		((Router B))
			)B 3800 hosts(
			)A 126 hosts(
		((Router C))
			)E 540 hosts(
			)F 63 hosts(
```

```mermaid
flowchart LR
DataT --> Computer-ML_Algorithms
OutputT --> Computer-ML_Algorithms
Computer-ML_Algorithms --> Program
Program --> Computer
DataI --> Computer
Computer --> OutputI
```

```mermaid
flowchart TD
id1[Agent A] --> id3[**Preference Profile**] --> id5[Outcome Set] --> id6[Negotiation Domain]
id2[Agent B] --> id4[**Preference Profile**] --> id5
id1 --> id7[**Interaction Protocol**] & id8["`**Strategy**
• Bidding
• Accepting
• Opponent Modelling`"]
id2 --> id7 & id9["`**Strategy**
• Bidding
• Accepting
• Opponent Modelling`"]
```

![[Index]]
