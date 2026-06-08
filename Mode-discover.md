# Mode: /discover

**When to use:** `--epic` scope. The user has an idea but doesn't know exactly what to build.

## What it does

Conducts a guided brainstorming conversation — **one question at a time**, not a form. Waits for answers before asking the next question. Reflects back what was understood after each answer to confirm.

## Questions sequence

1. What problem do you want to solve? For whom?
2. What would the main flow look like — what does the user do from start to finish?
3. What is essential in the first version? What can wait?
4. Are there technical constraints? (preferred stack, required integrations)
5. Do you know a similar product you admire? What do you like about it?

## Output: `brief.md`

Generated from `references/brief-template.md`. Any point that remained ambiguous or unanswered is marked:

```
[NEEDS CLARIFICATION: description of what is undefined]
```

The brief is shown to the user, who is asked to adjust or resolve markers. The skill only instructs to advance when no markers remain unresolved.

## Next step

After confirming `brief.md`, start a new conversation with:

```
/project-maker init
```

---

← [Workflow Overview](Workflow-Overview) · [Mode: /init →](Mode-init)
