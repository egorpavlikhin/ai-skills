# Command-line tools and automation in C#

[Back to the handbook](index.md)

## Build a process contract, not just a console interface

Hacker News commenters described both the convenience of consistent command-line and environment configuration in .NET and the costs of shipping a runtime for tiny tools. A recent example of a C# Native AOT utility showed that the answer can differ for focused tools and larger applications with dynamic extensions. Choose a CLI when a repeatable operation has meaningful inputs, outputs, and failure semantics outside a web server. Then design for both the human who invokes it once and the script that will invoke it unattended. [HN on operational consistency of .NET configuration](https://news.ycombinator.com/item?id=50446142) · [HN on packaging trade-offs for tools](https://news.ycombinator.com/item?id=47334074) · [HN on a native telemetry utility](https://news.ycombinator.com/item?id=48930341)

The contract includes arguments, option names and defaults, executable discovery, input encoding, output formats, exit codes, current-directory behavior, signal handling, and credentials. Decide which pieces are stable enough for automation. A command like `orderctl diagnose export` can support a human-readable table by default when attached to an interactive terminal and an explicit `--format json` for scripts. A script should be able to control the format without accidentally invoking a terminal prompt or progress animation. Prefer reliable help text with concrete input ranges and examples. Keep output updates compatible with documented schema versions.

Choose what users need to learn already from common shells. A `--` separator should make it possible to pass a path beginning with a dash when supported by the parser. File paths with spaces, Unicode, and shell metacharacters should be handled as data. Use a maintained parser for command trees and option validation when it covers your requirements. For automation integrating a child process, pass arguments as separate values through a process API such as `ProcessStartInfo.ArgumentList` where supported. Be deliberate about whether any shell parsing is needed. A control path that passes untrusted arguments through a shell makes quoting a correctness and security concern.

## Keep the command adapter small

Use a command parser to resolve syntax and translate it into a typed operation. The operation lives in the application and can be tested without launching a process. Inject `TextWriter` or an output adapter if a component formats results. Treat output, initialization, and cancellation as boundary concerns. Libraries and business operations return data and expected errors, while the CLI maps them to structured output, human guidance, and exit codes. This mirrors the way an ASP.NET Core app maps typed results to status codes. It also lets a background service share an operation with the CLI without carrying console assumptions into that service. [HN on typed outputs at the integration boundary](https://news.ycombinator.com/item?id=46849121) · [Microsoft System.CommandLine overview](https://learn.microsoft.com/en-us/dotnet/standard/commandline/)

For utilities with one or two operations, a direct small command structure can be enough. For a full deployment tool with nested subcommands, consistent error reporting and help matter more. Use the parser version adopted in your repository and test command-generated help as an external contract where critical. The selection of a package has the same versioning, license, and transitive-dependency implications described in the [build chapter](16-reproducible-builds-and-dependencies.md). A utility installed from a clean repository should report missing prerequisites and offer one supported way to verify installation.

Use a dependency injection host when it clarifies common configuration and resource lifetimes. For a short-lived program with just an input and output stream, avoid making a routine invocation start arbitrary hosted services, configure one or more remote providers, or emit web-oriented logs. Separate the commands that need the full environment from those that display help, list supported formats, analyze local files, or report version. A caller should be able to request `--help` on a clean machine without reaching the network or validating deployment credentials.

## Separate stdout, stderr, and operator logs

Use stdout for the command result when someone may pipe it to another process. Use stderr for diagnostics appropriate to the process contract. Do not interleave progress text with machine-readable output. Disable color, interactive prompts, and terminal-control sequences when asked, and give scripts an explicit noninteractive mode. Keep errors useful without leaking private data through redirected logs. When `--verbose` is enabled, it can add phase and trace identifiers rather than dumping the environment or raw HTTP. A good failure instructs an operator which input, permission, or dependency to inspect without requiring them to reproduce the operation blindly.

Test the behavior of a program whose stdout is closed by the receiving process. Reading a huge file and rendering to a pipeline where the consumer only wants the first line is a common case. Decide how your tool handles the broken pipe and stops doing additional work. Use asynchronous reads and writes for large inputs, and define limits when the source can be unlimited. Output may be redirected into a storage system that changes its responsiveness. Yield and flush when useful according to the appropriate contract. Loading the full result in memory can surprise users who chose a pipeline exactly to work with large data.

Define an output versioning strategy. For a command that prints snapshots, JSON shape and key order have different meanings. Use stable schema fields and require callers to select the output version when a change is breaking. Machine output should have an unambiguous encoding, invariant numeric rules, and dates that can be interpreted without local settings. Human-facing output may use a different formatting policy. Do not let machine results depend accidentally on the process culture. Confirm JSON gets emitted with an intentional UTF-8 path when command behavior crosses shells or operating systems.

## Design exit codes and cancellation with scripts in mind

Document which exit codes mean success, invalid input, expected refusal, temporary dependency failure, and interrupted work if the product benefits from these categories. Shell wrappers may already interpret certain codes. Avoid families of undocumented status numbers that differ by command. A command that initiated a job and returns a persisted job ID can exit successfully even if the job is pending, provided the contract explicitly separates acceptance from completion. A wait command has its own timeout and should document which state is signaled by that timeout.

Wire the host or process cancellation source into asynchronous operations. For a console handler, Ctrl+C can request cancellation, and a process manager signal can have a different default interaction. Test on every platform you claim to support and within a container if that is a common environment. Ensure cancellation near a durable commit can be reconciled. Preserve enough output or stored state that a retry can discover success after an ambiguous timeout. Do not make cleanup depend on printing one final line. For a temporary export, ensure cancellation before final publication leaves no final artifact and that temporary resources follow the cleanup policy. [HN on cooperative cancellation across the call chain](https://news.ycombinator.com/item?id=47676004)

Here is a small adapter shape for a command whose outcomes are returned by a separately testable application. The actual process entry point chooses streams, configures tokens and translates unexpected failures. Keep machine-readable success and diagnostic output separate. If the command returns a partially completed job, use a distinct result that states how to continue rather than treating it as a general failure.

```csharp
static async Task<int> ExecuteAsync(
    ReconcileApplication app,
    ReconcileOptions options,
    TextWriter output,
    TextWriter diagnostics,
    CancellationToken cancellationToken)
{
    try
    {
        var report = await app.RunAsync(options, cancellationToken);
        await output.WriteLineAsync(report.Summary.AsMemory(), cancellationToken);
        return 0;
    }
    catch (OperationCanceledException) when (cancellationToken.IsCancellationRequested)
    {
        await diagnostics.WriteLineAsync("Interrupted. Check the job status before retrying.");
        return 2;
    }
}
```

The chosen exit code is an illustrative project contract. Document it alongside whether a running job can be found by operation key or an emitted identifier. In a command that can also fail independently of user cancellation, catch and classify an app-owned timeout separately. Avoid interpreting every `OperationCanceledException` as a user interruption. For unexpected failures, include enough information for troubleshooting, return a nonzero result, and keep full diagnostics in the appropriate sink for the audience.

## Implement dry-run behavior around an explicit plan

For a tool that updates orders, renames files, or executes approved maintenance, decide how users can inspect changes beforehand. A good dry run resolves the actual scope and validates important inputs using side-effect-free operations, then reports what it would attempt. Protect the final write against changed state between planning and execution. Use versions, stable identities, and explicit environment names for high-consequence administrative runs. Never treat stale output from a dry run as an authorization grant. The apply step must authenticate and check current intent and state on its own.

For a reconciliation command, create a plan containing affected identifiers, current versions, target outcomes, and reasons to skip rows. Large plans can be stored and summarized with a digest, version, and maximum scope. A human-readable rendering can display a few examples and total counts. Automation can inspect a structured plan. The apply operation references the plan identity and checks expected versions before committing. Results can include counts for applied, already applied, conflicted, and invalid entries. A re-run on the same completed plan should produce a predictable outcome under the application's duplicate-handling rules.

Keep environment selection explicit when several targets look similar. A command can take a named profile configured via a reviewed source, resolve to a known target, and report the target and revision before any mutation. Storing production credentials in shell history or process arguments creates a needless exposure. Prefer an approved auth mechanism, a credential helper, or managed identity. Use development data to test a fully unattended run with minimal permissions. For calls to external APIs, do not retry administrative writes blindly after a timeout. Use the operation's idempotency and status paths.

## Test process behavior after publishing

Separate unit tests of command mapping from integration tests that launch the exact distributable version. For the latter, capture output streams independently and check exit codes and output bytes. Test parsing on Windows and Linux if supported, including paths with spaces, inherited environment settings, localized process culture, and standard input from a pipe. Run commands with a clean filesystem and with the normal installation privileges. Test startup from a directory unrelated to the executable to prevent reliance on project-relative files that exist only in development.

For a local tool installed through a .NET tool manifest, verify clean restore and invocation from the expected location. For a self-contained or native executable, test on supported OS and architecture without assuming the SDK is installed. Confirm that signaled cancellation, repeated invocations, and output redirection work after bundling. Record file size, startup latency, and memory on the routes users use, from `--version` to a real operation. A native publish can help fast startup, and compatibility with format libraries or identity flows still needs to be exercised. [HN on cold start for tooling](https://news.ycombinator.com/item?id=50445102) · [HN on using the contemporary SDK outside Windows](https://news.ycombinator.com/item?id=43226871)

Test the automation consumers you claim to support. A shell job can initialize with a particular working directory, environment variables, signal forwarding, and credentials that differ from interactive use. A process orchestrator expects consistent exit semantics and may run several times after failure. A log collector may combine streams and truncation settings. Exercise one successful path, one recoverable dependency failure, one validation failure, and a deliberately interrupted run. Produce a release note whenever one of these contracts changes, and retain a mature compatibility path if external scripts have depended on it.

## Start small tools as file-based apps

.NET 10 runs a single C# file without a project: `dotnet run app.cs`. Directives at the top of the file add what a project file would hold, such as `#:package Name@1.2.3`, `#:sdk` and `#:property`. On Unix a shebang line and execute permission make the file directly runnable. A commenter on the announcement listed the earlier routes: `csi`, `.csx` scripts, PowerShell `Add-Type` and .NET Interactive. File-based apps are the route built into the `dotnet` CLI itself. [HN on earlier C# scripting options](https://news.ycombinator.com/item?id=44123330) · [Microsoft on file-based apps](https://learn.microsoft.com/en-us/dotnet/core/sdk/file-based-apps)

Know the costs before you replace shell scripts. `dotnet run` caches the build, so later runs skip compilation. One commenter still measured about half a second of startup, which is too slow for a command that runs inside a tight shell loop. File-based apps publish with native AOT by default. Add `#:property PublishAot=false` if the tool depends on reflection that AOT cannot support. Pin versions in `#:package` lines so a rerun next month restores the same dependencies. When the tool grows tests or more files, `dotnet project convert app.cs` creates an ordinary project from it. To run a published .NET tool once without installing it, use `dotnet tool exec`. [HN on startup cost and build caching](https://news.ycombinator.com/item?id=44123857) · [HN on one-shot tool execution](https://news.ycombinator.com/item?id=44735797) · [Microsoft on dotnet tool exec](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-tool-exec)

## Review a new command as an external API

- Validate parsing and defaults separately from the operation's business behavior.
- Document stdout, stderr, encoding, exit codes and noninteractive behavior.
- Test deadline and signal behavior on published artifacts for all supported platforms.
- Prove how a user safely inspects, retries or reconciles a consequential operation.
- Preserve a supported installation method and identify the artifact and environment in diagnostics.
