# C# data types, text, and time

[Back to the handbook](index.md)

A value crosses more boundaries than its C# type suggests. A customer name appears in a text box, travels through an HTTP body, gets compared in a dictionary, and is stored in a database with its own collation. A price crosses a decimal calculation, a settlement rule, a database with a fixed scale, and perhaps a JSON consumer that parses numbers as double precision. A billing date can be valid in one time zone and mean the previous calendar day in another. Treat those transformations as part of the application contract.

## Specify the unit at each stage

Give each value a semantic unit before choosing a representation. A `long` might be bytes, milliseconds since an epoch, or a counter. A `decimal` might be a gross amount, discount ratio, weight, or exchange rate in a specified direction. A `DateTimeOffset` can identify an instant plus an offset but cannot describe the law that determines the offset on another date. Use names and types that fit the decisions people actually make. An `elapsedMilliseconds` parameter is clearer than `delay`. A `TimeSpan` is clearer when the caller need not perform numeric conversion. Use distinct types if swapping the values will compile and cause expensive errors.

Boundaries still need validation with stronger types. A serialized integer can exceed an expected range before construction. A ratio expressed as a decimal can mix 5 and 0.05. A date and a time zone identifier can each be valid while the pair falls into a daylight-saving transition. Define valid ranges, units, and exceptions together. A value object protects an invariant once the boundary parser has selected the intended interpretation. Keep diagnostics precise enough that a producer can fix a malformed value without reverse-engineering the parser.

## Preserve decimal value through the computation

Two 2026 HN comments distinguished writing a decimal literal from converting a value that has already been represented in binary floating point. Use decimal inputs and literals, such as `0.1m`, when the required semantics are decimal from the beginning. Converting a pre-existing `double` might be unavoidable at an integration boundary. Validate its range and finite status and apply the business precision before recording a settlement result. A cast in a downstream helper cannot recover precision lost earlier. Serialization and the column type matter as much as the local calculation. [HN on decimal literals](https://news.ycombinator.com/item?id=50465241) · [HN on explicit conversion policy](https://news.ycombinator.com/item?id=50451060) · [Microsoft numeric type reference](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types)

Use decimal arithmetic when exact base-ten input and decimal rounding rules are part of the domain. Decimal has finite precision, a limited range, and still rounds values such as one third. For scientific measurements and computations whose data already comes in binary floating point, choose floating point when it matches the algorithms and accepted error. Decide how your pipeline handles NaN, infinity, negative zero, underflow, and overflow if they can enter through a sensor, parser or external library. For a floating-point convergence test, use a tolerance related to the measurement and required error. For a settled integer amount, compare the actual stored value exactly.

An example tax rule uses an explicitly stated rounding step. It is an application policy chosen for illustration and should be replaced by the business rule relevant to the product.

```csharp
static decimal LineTax(decimal lineNet, decimal taxRate, int scale)
{
    if (lineNet < 0m) throw new ArgumentOutOfRangeException(nameof(lineNet));
    if (taxRate is < 0m or > 1m)
        throw new ArgumentOutOfRangeException(nameof(taxRate));
    return Math.Round(lineNet * taxRate, scale, MidpointRounding.ToEven);
}
```

The example makes the mode and scale visible. An actual application must specify whether to round per line, per jurisdiction or on document totals. With two lines whose tax is `0.005m` each, rounding to even at two decimals per line produces a total of zero. Rounding their sum produces one cent. Either might be correct under a stated policy. Document which one is used and test positive and negative adjustments. This example rejects negative input because reversal and refund calculation are separate operations. If both cases share an API, add tests for midpoint values on both sides of zero. [Microsoft Math.Round overloads](https://learn.microsoft.com/en-us/dotnet/api/system.math.round)

A June 2026 contributor cautioned that passing minor units through an API can hide the scale consumers rely on. Using integer minor units internally can work because one service owns the scale, overflow rules and supported currencies. A wire contract with an integer plus an implicit multiplier binds every consumer to unwritten metadata. Include the currency and documented amount representation. If exact decimals must survive JavaScript and other consumers, a canonical decimal string is a practical choice, provided clients validate the format. A JSON number can also be appropriate if the client ecosystem and range guarantee the needed semantics. [HN on monetary interchange and scale](https://news.ycombinator.com/item?id=48697271)

In a table, specify precision and scale deliberately and test the actual provider. Check the database's behavior when more digits arrive, including rounding or rejection. If the calculation depends on more precision than the settlement amount, store or reproducibly derive the intermediate value as needed for reconciliation. Align the C# precision policy with the column and parameter metadata. A recalculation checkpoint can record rate version, origin, and rounding policy so an older invoice can be explained even after tariff schedules change. Avoid rebuilding a published settlement from current product defaults. [HN on surprises across data boundaries](https://news.ycombinator.com/item?id=50335041)

## Use checked arithmetic and verify extreme inputs

Integer selection depends on maximum realistic input, expected operations, and the range of intermediate values. The sum of one million individually valid entries may exceed the value accepted for each entry. Choose a sufficiently large accumulator and use `checked` around vulnerable integer arithmetic and narrowing conversions. Casting to a wider type after a narrower multiplication comes too late. For a duration such as days converted to milliseconds, put the widened value into the first multiplication. Validate input unit, sign, and business range separately from checked overflow.

When a boundary provides bytes or flags, unsigned types can express the storage format. Public business APIs often benefit from signed arithmetic and explicit validation because differences and negative sentinel values arise in surrounding code. Build tests at zero, one below a cutoff, the cutoff, one above it, the highest documented input, and malformed external input. For vectors or measurements, test values far enough apart that the comparator must respect the chosen tolerance. A comparison tool should distinguish numerical rounding from a domain error like mixing incompatible units.

An example label-count service accepts packages containing quantities bounded by the warehouse system. Before it allocates a list of all labels, it sums counts in a wide checked accumulator and validates the total against a documented per-job cap. This protects the process and gives API clients a predictable rejection path. When the label count is a zero quantity, the business rules decide whether the row is valid. Overflow policy answers a separate question: whether the operation can be represented at all. Avoid using a negative sentinel from uncontrolled arithmetic as an ordinary business outcome.

## Separate bytes, Unicode scalars, and display elements

A 2025 comment noted that a 16-bit C# character value is a UTF-16 code unit. A 2026 commenter asked why C# can contain invalid surrogate pairs. Another comment explained why what a person perceives as one character does not map to one index across encodings. These observations matter in field limits, substring operations, and storage decisions. In C#, `string.Length` counts UTF-16 code units. A supplementary Unicode scalar can consume two units and a single visible element can comprise multiple scalars. Read output length constraints according to the receiving system. [HN on UTF-16 units](https://news.ycombinator.com/item?id=44169454) · [HN on invalid surrogate pairs](https://news.ycombinator.com/item?id=49873350) · [HN on characters across layers](https://news.ycombinator.com/item?id=44044181) · [Microsoft character encoding in .NET](https://learn.microsoft.com/en-us/dotnet/standard/base-types/character-encoding-introduction)

Take a name field that allows 30 visible elements in a UI and 80 UTF-8 bytes in an export. Use a text-element concept such as `StringInfo` for a user-facing length rule where its segmentation fits. Count encoded bytes for the export and enforce the limit at that boundary. Depending on typography and font, even grapheme count is an approximation for display widths, so let the actual UI layout handle truncation where feasible. A two-pass process that checks bytes and then silently cuts the string at a code-unit index can split a surrogate pair. It can also keep an accent while dropping the character it modified. Reject excess content when truncation would lose identity data.

```csharp
using System.Text;

static bool FitsPartnerField(string value, int maxBytes)
{
    ArgumentNullException.ThrowIfNull(value);
    ArgumentOutOfRangeException.ThrowIfNegative(maxBytes);
    var strictUtf8 = new UTF8Encoding(
        encoderShouldEmitUTF8Identifier: false,
        throwOnInvalidBytes: true);

    try
    {
        return strictUtf8.GetByteCount(value) <= maxBytes;
    }
    catch (EncoderFallbackException)
    {
        return false;
    }
}
```

An export validation API may want distinct errors for malformed text and a long field. Return those results separately if the producing client can act on them. Use a documented strict decoder for input bytes when invalid sequences should be rejected. Replacement characters can be suitable for an operator's preview, where there is a separate way to inspect raw content. When persistent external identifiers or signed messages must round-trip, replacement changes meaning. Confirm the byte-order-mark policy, line ending, actual protocol encoding, and any maximum length that includes delimiters.

## Choose comparison where equality has a meaning

A November 2026 C# syntax discussion included a collection whose constructor uses `StringComparer.OrdinalIgnoreCase` and collapses multiple spellings of a name. That example raises a practical design point. Specify the comparer with the collection and with any protocol check that uses the same identity. Decide what happens when two inputs compare equal and which original spelling, if any, should be retained. Internal string keys and protocol tokens usually need ordinal comparison under their specified case rules. Display sorting should use the culture expected by the user. Protocol-specific profiles can require a different canonicalization. [HN on a comparer changing collection cardinality](https://news.ycombinator.com/item?id=50455652) · [Microsoft string comparison guidance](https://learn.microsoft.com/en-us/dotnet/standard/base-types/best-practices-strings)

Cross-check an application's comparison with database collation and uniqueness constraints when names are stored persistently. The server can treat two strings as different while an index folds them to the same key. A test that uses an in-memory dictionary behaves differently from the deployment and might never expose the conflict. Test with duplicate-looking inputs in the actual database under the actual collation. Compare casing in Turkish and other interesting cultures when defaults are present and test forms that differ by Unicode normalization. Choose whether to normalize for a specific key, document the rule and its version, and keep the display value when preservation matters.

For a username migration, a team may build a new normalized key while retaining the original field. First inventory collisions under the new canonicalization and decide how to resolve them. Add a separate column and populate it in controlled batches. When both paths operate during transition, ensure the old and new login or lookup logic agree for all non-conflicting accounts. Put uniqueness on the canonical representation that actually governs new records. A display label can be formatted and sorted for the locale without changing account identity.

## Distinguish time points, durations, and civil schedules

A March 2026 comment highlighted a familiar date-API naming trap, and another contributor described using `DateTimeOffset` at a Dapper boundary over integer timestamps. Begin with what a consumer needs to answer. A completed payment occurred at an instant and can be compared globally. An invoice due date is often a civil date in a business jurisdiction. A store reminder at 09:00 local time follows future time-zone rules. A request timeout measures elapsed duration. Choose `DateTimeOffset` or a well-specified UTC instant for recorded events, `DateOnly` for a civil date, and a local date and time with a named zone for a schedule that depends on civil rules. Use `TimeSpan` for elapsed durations whose units are fixed. [HN on separate date and timestamp semantics](https://news.ycombinator.com/item?id=47345036) · [HN on application-side time mapping](https://news.ycombinator.com/item?id=44284523) · [Microsoft choosing date and time types](https://learn.microsoft.com/en-us/dotnet/standard/datetime/choosing-between-datetime)

Record time-zone identifiers and the accepted mapping policy. An offset such as `-05:00` supplies a relation to UTC on that occurrence. A local appointment planned months ahead needs the named zone's rules for the appointment date. When reading zone names across systems, test both the accepted surface and the target runtime because operating systems and runtime globalization configurations can affect lookups. If external messages accept epoch times, carry the epoch and precision in the protocol or a versioned schema. A timestamp value of ten digits might describe seconds in one message and milliseconds in another. A validation rule can catch out-of-range values early.

For a reminder set at 02:30 during a clock transition, test both ambiguous and nonexistent local times. A policy may reject an ambiguous local time and ask a human to choose between two offsets. It may choose the first or later occurrence for automatic jobs, depending on the business rule. Test across transitions and with a fixed arbitrary zone. Preserve the selected original local date, time, time zone, and computed instant if an audit or later explanation requires them. Persist the user instruction separately if future changes to civil time should re-evaluate the planned execution. [Microsoft resolving ambiguous times](https://learn.microsoft.com/en-us/dotnet/standard/datetime/resolve-ambiguous-times)

Use the appropriate clock for the operation. One April 2026 developer described using `TimeProvider` with a fake for deterministic tests. Inject the clock where it affects behavior. Use a wall-clock instant for recorded facts and a monotonic elapsed-time measurement for deadlines, durations, and throttling calculations. On a node whose wall clock is adjusted, elapsed calls should not take negative time or gain accidental extensions. A test that advances a fake wall clock can verify an expiry rule, while testing monotonic elapsed behavior may require controlling the clock used by the timer. [HN on TimeProvider](https://news.ycombinator.com/item?id=47836682) · [Microsoft TimeProvider](https://learn.microsoft.com/en-us/dotnet/standard/datetime/timeprovider-overview)

## Exercise the round trip, not only individual conversions

Consider a CSV import with account names, expected balances and local invoice due dates. The boundary declares UTF-8, uses a specified text comparison for account lookup, parses amounts with a fixed decimal format, and treats due dates as civil dates in the account's business zone. An exporter may need to use a partner-defined format that is different from the application's UI. Build a fixture with composed and decomposed text, a supplementary character, cents near a rounding boundary, a date near a daylight-saving transition, and a negative adjustment if the product supports refunds. Import and export it via the real stream, database and serializer. Compare stored values and expected partner data at each step.

Trace any failure backward. If UTF-8 count differs, inspect bytes and where invalid input was normalized. If two rows merge unexpectedly, inspect the comparer and storage collation. If a total differs by one minor unit, reproduce each operation with the correct input scale and settlement rounding point. If an invoice appears dated a day early, identify where a civil date became an instant and which zone the UI used when displaying it. Document that rule where the conversion occurs and keep the fixture in the compatibility suite. [HN on UTF-16 implications between environments](https://news.ycombinator.com/item?id=48374014)

## Compare stable textual representations across client languages

An invariant format is a protocol decision with an exact grammar. Suppose a service stores a human-entered supplier code, an optional reference number, an amount, and posting time. The web client needs display values suited to its locale. A file exporter needs a single byte representation because a partner deduplicates messages from identical payloads. Keep user-facing formatting separate from the export. Pin allowed number styles and precision, the timestamp format including offset or explicit UTC, newline convention, encoding and field escaping, and the representation of absent values. Required syntax is different from display polish.

Exercise a directly parseable malformed value. A number string with grouping separators may successfully parse to a different value under another culture, which is more dangerous than an obvious format error. With a stated invariant decimal contract, choose accepted separators and reject grouping if it is not part of the grammar. Test with cultures whose decimals look different and with a sample carrying more scale than the target column. Preserve a separate marker for an empty optional field when zero or an empty string is a meaningful present value. If the exporter needs checksums, sign the exact bytes intended for transmission and verify the receiver sees those bytes without an unexpected BOM or line-ending conversion.

Order is another part of deterministic output. If the result comes from a dictionary grouped by a culture-aware label, stable formatting alone cannot guarantee stable record order. Choose a sort with an explicit comparer and a stable tie-breaker. If a hash-based index builds on strings, remember that a runtime hash is a process-local implementation detail unless the API guarantees a stable algorithm. Use a defined digest over a known byte representation for persistent identifiers. Where equivalent spellings should map to the same digest, make normalization and comparer rules part of the identifier version before the initial release. Where original spelling carries meaning, store and sign that representation instead.

Build a small independent consumer test, preferably in a language a partner actually uses. Export several realistic rows, parse, and return the values under its defined semantics. Include a decimal that exceeds a binary floating-point client's exact integer representation when documented limits allow it, a timestamp with a nonzero offset, a separately empty or omitted field, and a supplementary character. Record which fields remain byte-identical and which consumers are allowed to reformat. Verify a checksum or signature outside of an object-level equality test. Format glitches are data compatibility issues when a receiving system has already acted on the prior representation. [HN on nominally similar data concepts across ecosystems](https://news.ycombinator.com/item?id=50335041) · [Microsoft string comparison guidance](https://learn.microsoft.com/en-us/dotnet/standard/base-types/best-practices-strings)

## Data contract review worksheet

- Mark the meaning, bounds, and unit of every data field that crosses a process boundary.
- Test representative values using the real serializer, parser, database collation, and numeric column type.
- Specify encoding and distinct units for display length, text indexing, and protocol storage.
- Keep comparison, normalization, collision handling, and original display value explicit.
- Reproduce rounding, precision changes, and signed arithmetic at threshold values.
- Exercise daylight-saving transitions, ISO/epoch conversion, and independent elapsed-time measurement.
