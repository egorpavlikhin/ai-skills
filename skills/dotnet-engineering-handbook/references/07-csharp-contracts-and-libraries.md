# Contracts at C# API boundaries

[Back to the handbook](index.md)

A useful C# contract lets callers make correct choices from the type, the method name, and a short description of exceptional behavior. That matters inside one solution, where people can follow a call into its implementation. It matters even more between deployables and packages, where consumers might stay on a version for months. The examples in this chapter focus on the observable behavior of methods and types. [API evolution and packaging](18-library-api-evolution-and-packaging.md) covers how to preserve those contracts across releases. [Data types and text](17-csharp-data-types-and-text.md) examines the semantics of values that cross them.

## Start with the caller's decisions

In a 2026 discussion about C# unions, one commenter focused on listing outcomes as separate types. Another distinguished a tagged outcome from a union that collapses structurally identical alternatives. The distinction matters in public APIs because the caller may need to distinguish two results that carry the same shape. A missing rate and a currency that the provider does not support can both carry a currency code. They need different downstream behavior. The caller might retry the first and classify the second as an invalid request. The API can preserve that distinction without forcing a caller to parse a diagnostic message. [HN on representing alternatives](https://news.ycombinator.com/item?id=48251662) · [HN on tagged alternatives](https://news.ycombinator.com/item?id=47699947)

Before picking the representation, write each action a caller takes. An inventory query might yield a count, a known SKU with no sellable inventory, an unknown SKU, or an unavailable inventory system. If the call site only distinguishes availability from unavailability, returning a richer type may send teams chasing distinctions their product has never agreed on. If an external client needs to distinguish an unknown SKU from zero inventory, a sentinel `0` loses essential information. Use named cases as soon as the caller has a reason to branch. The case name describes a business condition. Its payload carries the data needed to act on it.

Design for at least two consumers when the surface is public. A billing worker might call a rate service with business dates and react by rescheduling the job. The admin UI might call it while an operator edits an invoice. Both know about missing rates, yet each needs a different transport action. Failure cases that describe an application decision can travel across those hosts, while HTTP codes and delivery acknowledgement remain at the respective edge. A reusable runtime library may expose technical exceptions that are already well understood. The same library should avoid depicting every network status or implementation detail as a domain result.

## Give absence one meaning per method

A November 2026 HN comment noted that a change from `string` to `string?` should become immediately visible to callers. In C#, nullable references track static analysis state and appear in metadata, with warning severity determined by the consuming project. A warnings-as-errors build can make an annotation change immediately actionable. A consumer with warnings suppressed can still run the same calls. The observable question is whether callers might receive `null` after earlier releases supplied a usable reference. Annotate honestly and treat a newly nullable return as a compatibility decision even if an assembly still loads. [HN on changing a nullable return](https://news.ycombinator.com/item?id=50397216) · [Microsoft nullable references](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/null-safety/nullable-reference-types)

Choose one convention per family of methods. `FindCustomerAsync` can return a nullable customer when absence is expected. `GetRequiredCustomerAsync` can use a documented exception when the consumer asserts that a known customer exists. A synchronous dictionary-like lookup can offer a `TryGet` method. The annotation tells the compiler which branch makes the output non-null. For an asynchronous path, return a task of a result rather than trying to port the `out` signature across `await`.

```csharp
using System.Diagnostics.CodeAnalysis;

public sealed class CustomerIndex
{
    private readonly Dictionary<string, Customer> _byId =
        new(StringComparer.Ordinal);

    public bool TryGet(string id, [NotNullWhen(true)] out Customer? customer)
    {
        ArgumentNullException.ThrowIfNull(id);
        return _byId.TryGetValue(id, out customer);
    }
}
```

The annotation on `customer` becomes a promise about every return path. If a later implementation handles deleted customers by returning `true` and a null payload, it breaks the method's own contract even if a suppression makes it compile. Add a test for present, absent, and rejected IDs. Decide what empty IDs mean separately from null. When malformed values routinely arrive from an external source, put validation in the conversion into the typed API, or provide an explicit parsing method that callers can use without handling an exception for each rejected item. [Microsoft attributes for nullable static analysis](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/attributes/nullable-analysis)

Optional input has a second trap. Two possible states, a provided value and no value, are enough for creating a new contact. Updating a contact can require three states, no change, clear the existing value, and set a new value. A single nullable string decoded from JSON may collapse omission and explicit null. Capture field presence in the transport, use distinct commands such as replacing or clearing the field, or use an explicit patch value type. Test against real request bytes, especially with serializer settings that skip nulls or ignore defaults. A test that constructs a DTO directly can accidentally supply a distinction the wire format has already erased.

## Make validation and failure timing part of the shape

Let a public method fail close to the incorrect request. A parameter whose accepted range is zero to one hundred should be rejected before the library creates temporary files or schedules a job. Validate the input once where construction happens, then let internal code use the invariant. If an enumerable is lazy, a validation inside its iterator body typically runs when enumeration advances, and a caller may never enumerate. This can move an expected validation error into a different subsystem or onto a different thread. Make the wrapper validate before returning and keep actual I/O inside the appropriate delayed scope.

```csharp
public IEnumerable<int> ParseLines(IEnumerable<string> lines, int limit)
{
    ArgumentNullException.ThrowIfNull(lines);
    ArgumentOutOfRangeException.ThrowIfNegative(limit);
    return ReadValidLines(lines, limit);
}

private static IEnumerable<int> ReadValidLines(
    IEnumerable<string> lines, int limit)
{
    if (limit == 0)
        yield break;

    foreach (var line in lines)
    {
        if (!int.TryParse(line, out var value))
            continue;

        yield return value;
        limit--;
        if (limit == 0)
            yield break;
    }
}
```

Here the caller sees bad arguments immediately and sees source exceptions during enumeration. The parsing policy is intentionally minimal for an illustration, and a public file format should specify culture and how skipped lines are reported. State whether the returned object can be enumerated again and whether re-enumeration repeats I/O. If you open a stream for the consumer and rely on enumeration for cleanup, make early abandonment safe. A `foreach` disposes an enumerator it owns, and a wrapper that stores the underlying enumerator elsewhere can defeat that ownership model.

Methods returning `Task` have a similar distinction. A failure in an `async` method body is generally conveyed through the returned task. Some libraries use a synchronous wrapper to validate usage errors before invoking an asynchronous core. Either approach can work when consistent. Existing clients can depend on the observed timing, especially with retry wrappers or fire-and-forget mistakes. Include a test that calls the method without immediately awaiting it if synchronous rejection is an intentional guarantee. Avoid creating ambiguous partial work before a validation, such as starting two outbound operations and only then checking whether the third input is present.

Make the success boundary equally clear. `SaveAsync` might mean the data reached a stream, that the OS accepted the bytes, or that a database transaction committed. `EnqueueAsync` might mean an item entered a process-local channel, reached a durable message broker, or finished execution. These differences matter whenever the caller might shut down immediately. Name the operation after the guarantee, and record the observed commit point in the contract. Use tests around the boundary rather than relying on naming alone.

## Define who owns each disposable resource

A January 2026 discussion of `ArrayPool<T>` likened renting and returning buffers to an explicit allocation protocol. A separate C# memory-safety discussion noted how restricted references and `Span<T>` let many library internals stay inside safe boundaries. Together they suggest a rule. Give the consumer a small safe surface and make the transfer of any underlying resource explicit. A `ReadOnlyMemory<byte>` can describe a slice, and read-only access alone says nothing about how long its storage remains valid. A pool can hand the same array to another caller immediately after it is returned. [HN on ArrayPool lifetime](https://news.ycombinator.com/item?id=46646243) · [HN on C# memory safety](https://news.ycombinator.com/item?id=48251300) · [Microsoft memory and span usage guidance](https://learn.microsoft.com/en-us/dotnet/standard/memory-and-spans/memory-t-usage-guidelines)

Choose among three ordinary ownership models. Borrow a value for the duration of a method when work completes before it returns. Transfer it using an object that represents ownership and that the consumer explicitly disposes. Copy it when an isolated lifetime is worth the allocation. Avoid a design where the method silently retains something a caller believes it can reuse. Include an example in the XML documentation if correct disposal is hard to infer from the signature.

A library that writes an archive into a caller-provided `Stream` normally leaves that stream open. A library that opens a path itself owns the stream and closes it after the archive is finalized. If it offers a wrapper that can take ownership as well, expose the switch at construction and signal its default clearly. Document which method flushes buffered state and that disposing an archive writer might complete the format footer. Avoid accepting a stream in a method with an innocuous name and closing it as a side effect without an ownership agreement.

Consider a network frame decoder. An internal synchronous decoder can read `ReadOnlySpan<byte>` and return parsed header values. This is a good borrowing contract because no data outlives the call. A public API that delivers payload bytes to another asynchronous component has a different choice. It can copy into a fresh array when frames are small and simplicity matters. If throughput requires pooling, it can return an owned frame object that exposes payload length and disposes the lease. State whether references obtained from that object become invalid after disposal. Design tests that immediately rent again after returning the frame so stale reads become visible.

A 2026 HN thread described the cost of reasoning about cleanup in all the paths where manually managed memory can fail. Garbage collection removes much of the ownership burden for managed object memory. Deterministic cleanup is still crucial for handles, sockets, and pool leases. Prefer `SafeHandle` around owned native handles where applicable. For objects with both managed and unmanaged resources, keep finalization concerns inside the handle owner if possible. Callers can then use `using` for sync lifetimes or `await using` for disposal that actually performs asynchronous cleanup. Scope ownership to clearly named types so a reviewer can follow it through helpers and failure paths. [HN on cleanup reasoning](https://news.ycombinator.com/item?id=50597733) · [Microsoft dispose pattern](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose) · [Microsoft async dispose pattern](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-disposeasync)

## Use immutable observations and explicit mutability

One benefit of C# records is a compact way to define a data carrier. A record copied using `with` retains references to nested objects unless a custom copy or immutable representation changes that behavior. An `IReadOnlyList<T>` exposes a narrower interface, and a mutable list referenced elsewhere can still change. A public quote response can produce a snapshot by building a new immutable collection of values, or it can explicitly expose a live read-only view backed by changing state. These are different contracts. Snapshot semantics matter when the caller binds the result to a UI or uses it twice during an operation that assumes consistency.

Value equality also means something different in each context. A postal address value may compare by its normalized fields according to a documented policy. An entity may compare by a stable customer identifier even while its name and address change. A cache key must remain stable for the period in which it indexes an entry. A record value containing a mutable array can appear stable in source yet preserve array reference equality. Reconstructing the same logical payload in a new array may produce a cache miss. Test equality with equivalent values built through separate paths, and test hash-based lookup before and after any allowed mutation.

Treat a constructor, serialization constructor, `init` properties, record copy, and `default(T)` as distinct creation routes. A value type can be zero-initialized without invoking its validating constructor. That might make `default` an explicit empty value, or it might make a struct a poor fit for the invariant. If the API accepts a public type that callers can construct freely, decide what it does with invalid instances even if all current internal callers use a factory. For a value object requiring canonicalization, a single factory followed by a read-only representation is easier to reason about than several independent writable properties.

Annotations and newer syntax can make these contracts easier to implement, while language features still carry different consequences under each target. A recent HN contributor described the ecosystem's long-lived combination of features and compatibility requirements. Use the notation that expresses the guarantee cleanly on the lowest supported C# toolchain. Reserve compile-time shortcuts that rely on a newer compiler for packages and applications whose support matrix can absorb the change. [HN on C# language evolution and compatibility](https://news.ycombinator.com/item?id=50447367)

## Decide what concurrency callers can rely on

A read-only-looking service can still write caches, rotate credentials, reuse a native handle, or track progress. Document if a public instance supports concurrent calls, whether a member may be invoked during disposal, and whether callbacks can re-enter the object. Prefer instances that are stateless or whose mutable state has a clear owner. When an object is inherently single-use, describe how a caller creates one per operation. When a callback runs on an internal thread or scheduler, keep domain code from silently assuming UI affinity. A 2026 ASP.NET Core discussion illustrated how continuation expectations depend on the actual host and context. [HN on continuation assumptions](https://news.ycombinator.com/item?id=50442730)

Suppose a reusable CSV reader implements both `ReadNextAsync` and `DisposeAsync`. Allowing two readers to advance the same underlying stream concurrently is hard to make meaningful. Expose a single enumeration whose contract controls ordering. If the caller needs parallel parsing, let it partition input into independent owned readers or offer a higher-level operation that owns scheduling and ordering. Protect a malformed or repeated usage with a useful error if the common failure would otherwise appear as unexplained data corruption.

If callbacks are necessary, avoid invoking them while holding locks around internal state. Document the order and possible concurrency of callbacks. Unsubscribe or return an explicit subscription lifetime so subscribers can stop receiving notifications. A producer wrapping a long operation should communicate whether progress is approximate and whether missing a progress update affects correctness. A current total or elapsed duration can often be sent periodically. A completion or failure needs its own reliable delivery path.

Tests for lifetime and concurrency should control the schedule. Use gates to force one operation to reach the decision point before another is released. For example, stop a test inside the first read and then attempt disposal or a second read. Assert the chosen outcome, release the gate, then verify the underlying resource was released once. A thousand repetitions of a race can remain green without ever hitting the critical interleaving.

## Document what a consumer can verify

The best API documentation says which arguments are measured in which units, which errors the caller should handle, and what ownership or cancellation obligations remain. A typical contract block fits in a brief summary, remarks for side effects and threading, and an example that a consumer could copy into a small test. Avoid internal class names in descriptions of public behavior. If external callers care about order, comparer, mutation, or retry policy, describe it explicitly. The culture-, precision-, and time-related guarantees behind this advice have worked examples in [C# data types and text](17-csharp-data-types-and-text.md).

Write a reference consumer when a public API is hard to review abstractly. For a file ingestion component, include one high-level success example, a rejected input, an interrupted read, and two consumers that select different policies. Ask a reviewer who did not implement the library to explain which owner disposes each resource. Review their code for unnecessary null suppressions and exception handling. If the expected calling pattern needs several flags whose order matters, consolidate them into a policy value or a distinct method that makes the choice visible.

A .NET 11 commenter described an internal library that built against a newer runtime and failed only when executed. The report supports a valuable distinction in contract tests. Run representative consumer examples against the installed package and exact runtime, and exercise the wire and persistence boundaries those consumers use. Project-to-project tests are useful for quick feedback and can miss an asset or runtime difference that appears only after packaging. [HN on a runtime-only upgrade failure](https://news.ycombinator.com/item?id=50451890)

## Apply the contract review to a client

Imagine shipping a customer lookup client used by two applications. The worker reads identifiers from a queue and retries service outages. The admin UI accepts user-entered values, updates a table, and can cancel a lookup when an operator changes selection. Write down what happens for a malformed identifier, a missing customer, a returned customer with an empty name, a timeout, a caller cancellation, and a disposed client. Give malformed input a validation error at the conversion boundary, represent a missing customer as an ordinary outcome, and make transport failures actionable. Forward cancellation to the actual request. Record that the shared client supports concurrent operations if its dependencies genuinely do.

Then write an upgrade case. A later service response adds an account state and begins omitting a display name for erased records. Preserve the behavior of the earlier response shape if clients rely on it. Alternatively introduce a distinct API version or an explicit erased record outcome. A consumer can then update its treatment of the record without losing the ability to display all the previous states. Drive this decision with old response fixtures and independent consumer tests. One test should use the older client against a supported new response. Another should use the new client against a supported older response and assert the same behavior when the account state is unavailable.

Before release, build consumer examples with nullable diagnostics enabled, exercise them with the actual package, and test the full cleanup path under cancellation and early enumeration exit. Review potential collisions between public member names and downstream use, including overload resolution and optional arguments. Record effort required to adopt an upgrade in terms of code changes and business behavior. If the answer requires surprising consumers, the release and packaging chapter provides a way to preserve the old path while introducing a clearer contract.

## Design a streaming contract that callers can stop

An asynchronous sequence has cancellation and ownership on both sides. Consider a library that emits parsed statements from a stream. A caller can stop after the first match, cancel an ongoing read, or abandon the whole containing request. Decide whether enumeration owns the input stream and which token reaches that stream. A method taking an already open stream commonly borrows it. A path-based overload can open and dispose its own stream for each enumeration. If the library starts a background producer, early enumeration disposal must also signal and join the producer, or move that ownership to a clearly documented session whose lifetime can outlast the iterator.

For an async iterator that accepts the enumeration token, `[EnumeratorCancellation]` lets the compiler connect the token supplied through enumeration with the iterator's token. Teach consumers to pass cancellation through the actual enumerator and to use the appropriate async disposal path when abandoning it. If the iterator hands out buffer leases, ownership transfers at each yield. A consumer should dispose each result independently or the API should return self-contained immutable values. A subscriber that stops early should not leave an I/O task or buffer lease behind. [Microsoft on consuming async streams](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/generate-consume-asynchronous-stream)

In a test, build a stream that exposes a signal after beginning a read and continues only when the test releases it. Start enumeration, wait for the signal, cancel, and verify the token reached the blocked read. In another test, return one valid statement and cause the consumer to break. Verify that the library releases producer resources, keeps a borrowed stream open, and closes a path-owned stream. These checks exercise three distinct contracts. A unit test that only enumerates to the end cannot see resources that leak when cancellation and early exit interrupt normal exhaustion.

Also choose what a consumer may do after a faulty enumeration. A fixed data source can be re-opened and reparsed. A socket with advancing state may be single-use after partial consumption. A public iterator that appears repeatable while silently sharing the original stream can produce inconsistent results. Document whether repeat enumeration restarts, consumes remaining data, or is rejected. Give callers a simpler alternative when they need a snapshot, such as a bounded materialization helper, and ensure its limit and failure behavior are explicit. An API can offer the streaming path for large inputs and use the same parser to drive both variants. Compare their results on a finite fixture so streaming and bulk forms stay aligned when rules change.

## Contract review worksheet

- List the distinct responses that lead a caller to take different actions.
- Identify every boundary value whose absence, invalidity, unit, or encoding the caller must interpret.
- Write the operation's success point, cancellation scope, expected failures, and retry behavior.
- Trace every resource from acquisition through transfer, use, and disposal, including exceptional paths.
- Decide whether repeated use, re-enumeration, concurrent calls, and callback re-entry are supported.
- Test independently built consumer examples against the actual packaged version and supported runtime.
