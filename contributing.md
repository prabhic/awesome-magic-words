# Contribution Guidelines

An entry is added only when it meets all of these:

1. **It names a concept.** A term the agent already knows that changes what it builds, such as `strangler pattern` or `optimistic UI`. A general request to try harder, such as "be careful", does not count.
2. **It has a source.** Link to where it was shared or explained (a post, article, docs page or paper), not to a search page.
3. **It says what the term makes the agent do.** Write one line describing the effect, not what the term means in general.
4. **It is not already listed.** Search the readme first. Add a synonym to the existing entry instead of making a new one.

Add a row to the table in the right section:

```markdown
| `term` | What it means, in plain words. | What the agent does differently. | [Source name](https://link) |
```

Each URL may appear only once in the readme. If the source is already listed under **Sources**, write its short name (such as `swyx`) in the Source column instead of the link. If it is new and you expect more entries from it, add it to **Sources** and use its short name.

Put the row at the bottom of the table. If a phrase is popular but there is evidence that it does not help, add it under **Phrases That Do Not Work**.

Open one pull request for each entry, with a title in the form `Add term`.
