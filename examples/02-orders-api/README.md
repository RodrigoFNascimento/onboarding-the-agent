# 02: A repository that onboards its agent

An AI agent is like a new teammate who forgets everything between sessions. It can read the
code, but it can't guess the conventions your team never wrote down.

This is a small Orders API with those conventions written where an agent looks for them. The
API places, reads and cancels orders. The interesting part is the four files in `.github/`,
in GitHub Copilot's format. Treat this folder as the root of its own repository.

## Four files, four jobs

| File | Holds | When the agent sees it |
|---|---|---|
| [`copilot-instructions.md`](.github/copilot-instructions.md) | What's always true here | Every session |
| [`instructions/tests.instructions.md`](.github/instructions/tests.instructions.md) | Rules for some files only | When it works on files under `tests/` |
| [`skills/add-endpoint/SKILL.md`](.github/skills/add-endpoint/SKILL.md) | The steps of one kind of task | When a request matches its description |
| [`agents/reviewer.agent.md`](.github/agents/reviewer.agent.md) | A different job | When that agent is chosen |

They're separate because everything an agent loads takes up part of what it can keep in mind
at once. A rule about tests shouldn't cost attention when nobody is touching a test.

### 1. Instructions: what's always true

This is the onboarding document: what the repository is, how to build and test it, its
conventions, what not to do, and where to read more. Each convention comes with its reason:

```markdown
- Get the current time from the injected `TimeProvider`. Never use
  `DateTime.Now` or `DateTime.UtcNow`: tests need to control the clock.
```

That line answers a review comment from [example 01](../01-first-pr). Written once, it
reaches every session.

### 2. Scoped instructions: true for some files

The header says which files the rules cover:

```yaml
applyTo: "tests/**"
```

The rules below it are about tests: how to name them, and that every endpoint needs one for
success and one for each error.

There's a catch. An agent that adds an endpoint and never opens a test file never sees "every
endpoint has a test". Scoped instructions say how to edit files, not which files to create.
The next file covers that gap.

### 3. A skill: how to do a task

A skill is a list of steps, like the one you'd give a teammate. This one covers adding an
endpoint, from the handler to the docs:

```markdown
5. Add tests to `tests/OrdersApi.Tests/OrderEndpointsTests.cs`:
   the success case, then one test per error response.
```

The agent first sees only the skill's name and description, and loads the steps when a
request matches. So the description uses the words a request would use:

```yaml
description: "Use when adding or changing an HTTP endpoint in the Orders API:
  route, validation, error responses, tests and docs."
```

### 4. A custom agent: a different job

The reviewer checks changes against the conventions before a pull request is opened. Its
header limits what it can do:

```yaml
tools: ["read", "search"]
```

It has no tool to edit with, so it can only report. The author stays responsible for the
change.

## What the conventions look like in code

[`Cancel`](src/OrdersApi/Orders/OrderEndpoints.cs) follows all of them:

```csharp
public static Results<Ok<Order>, NotFound, ValidationProblem, ProblemHttpResult> Cancel(
    Guid id, CancelOrderRequest request, IOrderStore store, TimeProvider time)
```

- The return type lists every answer the endpoint can give.
- The clock is a parameter, so a test can pass one that never moves.
- It's a static method, so tests call it directly, with no web server.

[The tests](tests/OrdersApi.Tests/OrderEndpointsTests.cs) use that to check the exact time:

```csharp
Assert.Equal(Now, cancelled.CancelledAt);
```

Conventions that are easy to test are also easy for an agent to check on its own.

## Try it

You need the [.NET SDK](https://dotnet.microsoft.com/download) 10 or later. From this folder:

```bash
dotnet test
dotnet run --project src/OrdersApi
```

In another terminal (Bash or PowerShell 7.3+), place an order without a customer:

```bash
curl -i -X POST http://localhost:5108/orders -H "Content-Type: application/json" -d '{"total":42}'
```

The answer is a 400 that names the missing field: the convention at work.

**With an agent:** copy this folder to a new repository and open it with GitHub Copilot. Ask
for something the API doesn't have, such as "add an endpoint to list all orders". Then delete
`.github/`, start a new session and ask again. Compare the two against the conventions. Agents
don't give the same answer twice, so look at the pattern, not at one line.

## Use it in your repository

- **Start small.** Write down the build and test commands first. When the same review comment
  shows up twice, add a line.
- **Put each file exactly where the tool looks.** In the wrong folder it causes no error; it's
  ignored.
- **Don't rely on instructions alone.** An agent sometimes ignores them. Formatters, tests and
  a human review are what enforce a rule.
- **Using another tool?** The ideas are the same, but the file names change.
  [Example 03](../03-agents-md) shows the instructions in a format many tools read.
