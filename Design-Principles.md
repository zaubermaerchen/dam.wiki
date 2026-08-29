# Design Principles

`dam` is a release gate for Unix pipelines. A producer may start immediately, while `dam` holds the beginning of the stream behind a one-way gate and lets data flow downstream only when a configured release condition is satisfied. These principles define the boundary of the core tool and provide criteria for future feature decisions.

## Keep the release-gate model central

The core abstraction is a single, one-way gate. It starts closed, opens at most once, and stays open for the rest of the process lifetime. Release conditions answer one question:

> When may this already-running pipeline begin delivering data downstream?

New behavior should preserve a clear distinction between the closed and open states, predictable release semantics, byte preservation, bounded buffering, and ordinary pipeline backpressure.

Repeated closing and reopening, cycles, or arbitrary state transitions would create a different abstraction. Such behavior should be treated as a separate tool or orchestration layer unless a concrete release-gate use case demonstrates otherwise.

## Preserve the data path

During normal stream processing, standard output is reserved for the original input stream. Data is forwarded byte-for-byte and in order. `dam` should not interpret, transform, filter, enrich, or reformat the stream.

Diagnostics belong on standard error. Help and version output are explicit control paths rather than stream-processing behavior.

This keeps `dam` safe to insert between a producer and consumer without changing the consumer's input format.

## Schedule release, not execution

`dam` controls when data may cross the gate. It does not control when the producer or consumer process is created or run.

The core should not grow responsibilities for:

- launching or delaying the launch of producers or consumers;
- supervising, restarting, or retrying commands;
- sequencing command execution; or
- managing process lifecycles outside the gate itself.

Command schedulers such as `at`, service supervisors, and workflow tools already address those jobs. The producer and consumer remain ordinary processes in a shell pipeline; `dam` only controls when the already-running pipeline may begin delivering data downstream.

## Model readiness, not workflows

A release source represents evidence that the gate may open. Deadlines, signals, files, and logical combinations of conditions are useful only insofar as they express that readiness decision.

Release conditions should not become a general event or workflow system. In particular, the core should not add callbacks, command execution, post-release automation, recurring events, or arbitrary state-machine actions. External commands can prepare a signal or file, and ordinary pipeline composition can handle side effects around `dam`.

A new release source is justified only when it has a clear readiness meaning and its validation, failure, cleanup, and platform behavior can be defined predictably.

## Prefer composition over built-in complexity

Before adding a CLI option or runtime behavior, first ask whether ordinary Unix tools and shell composition already express the requirement naturally.

Neighboring tools solve different problems:

- `at` schedules a command.
- `delay` delays data.
- `sponge` collects input before writing it.
- `dam` gates a running pipeline until release.

These are tool-selection boundaries, not a ranking. `dam` is not intended to replace the other tools, and they should not be treated as competitors whose features must be matched.

The README's [Choosing a tool](https://github.com/zaubermaerchen/dam#choosing-a-tool) section explains these distinctions for users. For core design decisions, the distinction is a scope test: per-item delay, EOF-driven collection, or command scheduling does not belong in `dam` merely because another nearby tool provides it.

## Bound buffering; do not become storage

Pre-release buffering exists to implement the gate. It is bounded, and once the configured limit is reached, ordinary pipe backpressure limits the producer.

The buffer should not turn `dam` into a general collection or storage system. Persistence, recovery, replay, retention, random access, and spill-to-disk policies introduce storage semantics beyond a small pipeline gate. They require a strong concrete case and will usually belong in another process composed with `dam`.

## Fill the gap, not the whole space

`dam` should remain a small Unix tool focused on one-way pipeline release. It is not intended to become a command scheduler, stream processor, workflow engine, persistent queue, or general-purpose condition framework.

"Possible to implement" does not mean "belongs in the core."

A built-in feature is justified when it strengthens the release-gate model or when a concrete use case cannot be expressed cleanly through composition. Feature parity with a neighboring tool is not sufficient justification.

## Evaluate features against the boundary

When evaluating a proposal, ask:

1. Does it strengthen the meaning of a one-way release gate?
2. Does it control data flow in an already-running pipeline rather than schedule surrounding processes?
3. Does it preserve the byte stream and keep normal stdout free of metadata?
4. Can pre-release behavior, release ordering, empty input, failures, cleanup, and exit status be defined clearly?
5. Can existing Unix tools or an external process express the behavior naturally?
6. Would the change turn `dam` into a scheduler, transformation tool, workflow engine, or storage system?
7. Is the proposal motivated by a concrete use case rather than feature matching?

If the boundary or semantics are unclear, deferring the feature is preferable to expanding the core speculatively.

## Documentation boundary

The [README](https://github.com/zaubermaerchen/dam#readme) is user documentation. It should contain the information needed to install, run, and operate `dam`, including usage, release conditions, stream behavior, diagnostics, and platform limitations. The related-tools comparison is documented in its [Choosing a tool](https://github.com/zaubermaerchen/dam#choosing-a-tool) section.

The Wiki holds contributor-oriented design rationale: why the core has its current boundaries and how future behavior should be evaluated. Accepted proposals and implementation progress belong in the issue tracker and milestones rather than being duplicated here.
