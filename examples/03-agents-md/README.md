# 03: The same instructions, for any agent

[Example 02](../02-orders-api) keeps its instructions in `.github/copilot-instructions.md`, a
file made for GitHub Copilot. If your team also uses other AI tools, each may look for its own
file, and copying the same rules into all of them means they'll soon disagree.

[AGENTS.md](https://agents.md/) is an open format for that: one Markdown file, at the root of
the repository, that many agents read. Think of it as a README written for agents.

## What changes

Almost nothing. [This `AGENTS.md`](AGENTS.md) has the same content as
[the Copilot version](../02-orders-api/.github/copilot-instructions.md): what the repository
is, how to build and test, the conventions, what not to do.

| | Copilot's file | AGENTS.md |
|---|---|---|
| Where it goes | `.github/copilot-instructions.md` | `AGENTS.md`, at the root |
| Who reads it | GitHub Copilot | many tools |
| Link to the API docs | `../docs/api.md` | `docs/api.md` |

The link is the only line that differs, because the file sits in a different folder.

The format allows more than one file. In a large repository, a folder can have its own
`AGENTS.md`, and the one nearest to the code wins.

## Which one should you use?

- **One tool:** its own file is enough. Moving later is a small change.
- **More than one tool:** `AGENTS.md` pays off, because everyone reads the same rules.
- **Never both with the same rules.** Two copies drift apart, and then the agent's behavior
  depends on which one it read. That's why this version lives in its own folder instead of
  next to the other.

Only the instructions move. The scoped instructions, the skill and the reviewer from example
02 stay where they are.

## Try it

There's no code to run here. To see that the two files match, compare them from this folder:

```bash
git diff --no-index ../02-orders-api/.github/copilot-instructions.md AGENTS.md
```

The only difference is the link. To use the format in your own repository, copy `AGENTS.md`
to its root and replace the content with your commands and conventions.
