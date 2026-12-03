# Requirements: observable behaviour

A requirements document has the layout and follows the rules below, whether it covers one work item or an initiative split into many. Read its PRD or brief first; if none exists, make the user's intent and limits explicit without manufacturing a parent document. The project's own conventions add to these rules (language, where the file lives, how the tracker links to it); on layout and the rules below, this guide decides.

## What a requirement is

A **requirement** states behaviour of the product that someone outside its code can observe: a person using it, an external service it talks to, or the data it leaves behind, after a failure included. Who may do what, preconditions, and quality expectations such as latency, privacy or accessibility are requirements too, each a row of its own, with a measurable condition when one is known. Example: "An ad seen in earlier syncs of a list and absent from its complete sync becomes unavailable at the source."

How the code is built and how it is checked are governed for every work item by the project's architecture rules and quality checks, so a requirements document states only the behaviour of its own scope.

An **acceptance criterion** checks one concrete case of one or more requirements: the situation, the action or event, the observable result, and how it is checked. Example: "Given a member without edit permission, when they try to change a saved collection, the change is rejected and the saved collection remains unchanged."

## Layout

```markdown
# <Title> — Requirements

Links: [PRD](PRD.md), [solution design](solution-design.md), [glossary](<path>).

<a id="shared-requirements"></a>

## Shared requirements

| Requirement ID | Requirement | Source |
| --- | --- | --- |

<a id="<code in lowercase>"></a>

## <Code>. <Work item title> (<tracker id>)

### Goal

### Non-goals

### Requirements

| Requirement ID | Requirement | Source |
| --- | --- | --- |

### Acceptance criteria

| Criterion ID | Requirement ID | Condition | Check |
| --- | --- | --- | --- |

### Excluded shared requirements

| Shared requirement ID | Reason |
| --- | --- |

### Decisions and open questions
```

The document holds these sections only, in this order. A document for a single work item has one work item section and `None.` under Shared requirements. Every subsection of a work item section is present; one with nothing to hold says `None.`

## Header

The title and one line of links: the PRD, the solution design and the project's glossary, each that exists. Every term in the document has its glossary meaning. A term the document needs and the glossary lacks is added to the glossary before the document uses it; a project without a glossary explains the term in the sentence where it first appears.

## Shared requirements

A **shared requirement** holds for the result of several work items and is written once, here. Its ID is `SR-R01`, `SR-R02` and so on.

- It names no work item. Each work item section states for itself whether the requirement applies (see [Excluded shared requirements](#excluded-shared-requirements)).
- It applies to a work item whole or not at all. A rule with a condition that some work items meet and others do not is two shared requirements: the general rule and the conditional one.
- It has no acceptance criteria here. Its criteria are written in the work item sections.

## Work item section

One section per work item, and one work item per section. The heading is `## <Code>. <Work item title> (<tracker id>)`, the tracker id left out when there is no tracker, preceded by the anchor `<a id="<code in lowercase>"></a>` that links to the section point at.

The **code** is chosen by hand when the section is written: one to three uppercase letters and digits, starting with a letter, unique in the document, never `SR`. Every ID of the section starts with it.

### Goal

One to three sentences on what the users of the product gain when the work item is done.

### Non-goals

A bulleted list of what this work item does not aim at, each item named outright, for example "Syncing on a schedule other than the daily one". An item that points elsewhere ("everything L1 leaves out") names nothing.

Goal and Non-goals state aims only. A requirement of the work item, a shared requirement, or a reason for excluding one is stated once, in its own table.

### Requirements

One rule per row.

- **Requirement ID**: `<Code>-R01`, `<Code>-R02` and so on, numbered in the order written.
- **Requirement**: the rule, naming every behaviour it means. Words that point at behaviour without naming it ("as before", "unchanged", "as today", "correctly", "where needed") name nothing; write the behaviour itself, or a list the requirement cites.
- **Source**: who decided and when, as `<who>, <YYYY-MM-DD>`, for example `owner, 2026-12-03`.

### Acceptance criteria

One case per row. A criterion belongs to this work item only.

- **Criterion ID**: `<Code>-AC01`, `<Code>-AC02` and so on.
- **Requirement ID**: one or more IDs, separated by commas, each a requirement of this work item or a shared requirement.
- **Condition**: the situation, the action or event and the observable result, in functional terms, with concrete values where they matter. Given/When/Then is optional. Test file names, functions, libraries and directories belong to the solution design.
- **Check**: exactly one of `Automated test`, `Automated test on a real database`, `Check of the running application`.

Include the negative and boundary cases that matter to the behaviour rather than every imaginable failure. "Works correctly" and "is fast" are not decidable conditions; a latency target needs a workload and a measurement boundary, and when these are unknown the target is an open question. A criterion checks what its requirements state and adds no scope of its own.

### Excluded shared requirements

A row for each shared requirement that does not apply to this work item. The **reason** states the fact about this work item that puts the requirement out of its reach, for example "Ashby gives an ad's content in the list itself, with no separate read". A reason that only says the requirement does not apply states no fact.

### Decisions and open questions

A bulleted list. Each item starts with one of these states:

- `Confirmed (<who>, <YYYY-MM-DD>):` a decision the owner made, or a statement of an authoritative product source, linked.
- `Observed (<YYYY-MM-DD>):` a fact verified in an external service, the code, an experiment or the data, true on that date.
- `Default, does not block:` a choice taken without the owner's decision that the work may build on, with what changes if the owner decides otherwise.
- `Open, blocks:` a question with no answer, with what it blocks. A work item with one is not ready for implementation.
- `Proposed:` a recommendation with its reasoning, awaiting the owner's decision. It exists only while the document is drafted: before the work item is handed for implementation, each one becomes Confirmed, a Default or Open.

An accepted requirement may have no recorded rationale; record none rather than inventing one.

## IDs and changes

An ID, once written, keeps its meaning and is never renumbered or reused. A withdrawn requirement or criterion keeps its row, and its text becomes `Superseded (<who>, <YYYY-MM-DD>): <reason>`, naming what replaces it if anything does. A superseded criterion leaves the tracker's acceptance criteria.

## Coverage

The document is complete when every line holds:

- Every requirement of a work item is cited by at least one criterion of that work item.
- Every shared requirement, in every work item section, is either cited by at least one criterion of the work item or listed under Excluded shared requirements with its reason, never both.
- Every criterion cites at least one requirement, and each cited requirement exists and is not superseded.
- Every Check holds one of the three values; every decision item starts with one of the states.
- No ID appears twice in the document.
- Where the tracker holds a work item's acceptance criteria, it holds exactly the criteria of its section that are not superseded, one per line as `<Criterion ID>: <Condition>`, the condition copied word for word.

## Reuse, rollout, and constraints

For a port or prototype reuse, compare the requested behaviour with observed capabilities. Record gaps explicitly: the prototype may be incomplete or unsuitable for production. Existing capabilities do not override requested requirements, and speculative extensions do not become accepted scope.

Define user-visible release conditions when relevant: who gets access, what existing users experience, and any agreed migration or compatibility promise. A feature flag or phased rollout is one possible implementation, not a universal requirement. Put its technical mechanism in the SD; preserve it as a requirement when explicitly required.

## Readiness

A work item is ready for technical design when its requirements and criteria are clear enough to evaluate options. It is ready for implementation when the coverage list holds, no `Proposed` item remains and no `Open, blocks` item remains; other work items may proceed independently.
