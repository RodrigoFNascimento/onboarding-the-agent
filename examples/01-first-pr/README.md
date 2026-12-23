# 01: The first pull request

Someone asks an AI agent: "add an endpoint to cancel an order". The agent opens a pull
request. It builds, its test passes, and it still comes back from review with three comments.

This example is that pull request. It shows what happens when an agent works in a repository
where nobody wrote the conventions down. An *agent* here is an AI that acts on the repository
itself: it reads the code, edits files and runs the tests.

## What the agent wrote

The [endpoint](src/FirstPr/CancelOrderEndpoint.cs) takes a reason, finds the order and cancels
it:

```csharp
if (string.IsNullOrWhiteSpace(request.Reason))
    throw new ValidationException("A reason is required.");
if (store.Find(id) is not { } order)
    return TypedResults.NotFound();

var cancelled = order.Cancel(request.Reason, DateTime.Now);
store.Save(cancelled);
return TypedResults.Ok(cancelled);
```

It's valid C#, and it does what was asked.

## The three review comments

| In the pull request | The convention here | Why it matters |
|---|---|---|
| `DateTime.Now` | Take the time from an injected `TimeProvider` | A test can fix the clock and check the exact time |
| `throw new ValidationException(...)` | Return `TypedResults.ValidationProblem(...)` | The caller gets a 400 that says which field is wrong |
| A test named `Test1` | `Method_Scenario_Expected` | When it fails, the name says what broke |

[The test](tests/FirstPr.Tests/UnitTest1.cs) shows how one shortcut causes another. It checks
that the order ends up cancelled, but not *when*, because the endpoint reads the real clock.

There's also a gap that no comment mentions: cancelling the same order twice works both times.
The version below refuses the second one.

## The same endpoint, with the conventions

The [Orders API](../02-orders-api) has
[the version that follows them](../02-orders-api/src/OrdersApi/Orders/OrderEndpoints.cs):

```csharp
if (string.IsNullOrWhiteSpace(request.Reason))
    return TypedResults.ValidationProblem(Error("reason", "A reason is required."));
if (store.Find(id) is not { } order)
    return TypedResults.NotFound();
if (order.Status == OrderStatus.Cancelled)
    return TypedResults.Problem("The order is already cancelled.", statusCode: 409);

var cancelled = order.Cancel(request.Reason, time.GetUtcNow());
```

Its tests can now check the exact cancellation time, and there's one for each error.

## Try it

You need the [.NET SDK](https://dotnet.microsoft.com/download) 10 or later. From this folder:

```bash
dotnet test tests/FirstPr.Tests
```

It passes, and that's the point: **a green build doesn't know your conventions.** A new
teammate would make the same mistakes once and learn from the review. An agent starts from
zero in every session, so it makes them again unless the conventions are in the repository.
[Example 02](../02-orders-api) writes them down.
