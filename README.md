<p align="center">
  <img src="assets/runtime-trail.svg" width="80" height="80" alt="Runtime Trail logo">
</p>

<h1 align="center">Runtime Trail</h1>
<p align="center">See what your Java application does at runtime, directly in IntelliJ IDEA.</p>

Runtime Trail is a free diagnostic plugin that connects SQL, outgoing HTTP and supported MinIO operations to the execution context that triggered them. Inspect a request from start to finish, find expensive or repeated calls, and compare the results of an optimization without leaving your IDE.

## Features

| Feature | What you can do |
| --- | --- |
| Execution contexts | Explore Spring MVC requests, application startup and supported background tasks. |
| Call tree and timeline | See nested operations, JDBC transactions, durations, errors and overlapping work. |
| SQL analysis | Group identical SQL templates, inspect JDBC parameters and copy formatted SQL. |
| HTTP analysis | Examine outgoing requests, status codes, duration and available cURL details. |
| Issues | Investigate potential N+1 queries, duplicate reads, slow operations and long transactions. |
| Compare | Use a completed HTTP request as a baseline and compare it with another run. |
| Source navigation | Jump from captured stack frames to the corresponding Java source. |
| Local snapshots | Save a session as a `.rtrail` file and reopen it later without rerunning the application. |

## Screenshots

All views below were captured from the Runtime Trail demo application in IntelliJ IDEA.

### Execution tree and SQL inspection

Follow a request from its execution context to individual JDBC calls. The timeline shows when each operation starts and how long it takes; the details pane displays formatted SQL and captured parameter values.

![Call tree and formatted SQL for a demo JPA request](assets/screenshots/Screenshot_1.png)

### Outgoing HTTP and asynchronous work

Inspect outgoing HTTP operations associated with an incoming request. See status codes, elapsed time, the invocation source, the parent context and nested asynchronous activity on the timeline.

![Outgoing HTTP call details and timeline for a demo echo request](assets/screenshots/Screenshot_4.png)

### Diagnostic issues

Find suspected N+1 queries and slow SQL in the Issues view. Each finding explains the detection criteria, suggests a next step and links the related operations to their invocation source.

![Potential N+1 and slow SQL warnings with related operations](assets/screenshots/Screenshot_2.png)

### Compare recorded executions

Compare a baseline request against another recorded execution. The comparison summarizes request duration, JDBC call counts, cumulative JDBC time and changes to individual SQL templates. Known incomplete data is indicated explicitly.

![Compare view showing baseline and current request metrics and SQL templates](assets/screenshots/Screenshot_3.png)

The demo comparison illustrates the available metrics, not a performance benchmark. The baseline is marked incomplete and the recorded workloads differ; use equivalent inputs and repeat measurements to evaluate a real optimization.


### Configurable diagnostics

Use **Settings → Tools → Runtime Trail** to enable or disable individual diagnostic rules and adjust timing and call-count thresholds. Configure the detection of N+1, duplicate SQL, excessive calls, slow HTTP requests, long transactions and batch opportunities independently. Choose whether to check repeated SQL during infrastructure startup. **Show and inline values** controls visibility of captured SQL and HTTP values; **Restore defaults** resets the settings.

![Runtime Trail settings with configurable diagnostic rules and SQL and HTTP value visibility](assets/screenshots/Screenshot_5.png)

[More about diagnostic settings](docs/diagnostics.md#configuration).

## Getting started

Initial release: **0.1.0**, targeting IntelliJ IDEA 2026.3 (build 263). The Java agent targets Java 17 and later. This repository is being prepared for the initial Marketplace release.

1. Once available, install **Runtime Trail** from JetBrains Marketplace.
2. Open a Java project and select a local **Application** run configuration.
3. Choose **Run with Runtime Trail** or **Debug with Runtime Trail** from the Run menu.
4. Trigger an application request or task and inspect its execution in the Runtime Trail tool window.

Ordinary Run and Debug do not activate Runtime Trail. All diagnostic analysis takes place in IntelliJ IDEA.

[Read the user guide](docs/getting-started.md) · [See the compatibility notes](docs/compatibility.md) · [Read about diagnostic data](PRIVACY.md)

## Documentation and feedback

- [Getting started and common workflows](docs/getting-started.md)
- [Diagnostic issues and interpretation](docs/diagnostics.md)
- [Supported environments and limitations](docs/compatibility.md)
- [Privacy policy](PRIVACY.md)
- [End-user license agreement](EULA.md)
- [Third-party notices and licenses](THIRD-PARTY-NOTICES.md)

Report bugs or suggest improvements using this repository's [Issues](https://github.com/vdovinas/runtime-trail-marketplace/issues) tab. For other support questions, email [runtimetrail.support@gmail.com](mailto:runtimetrail.support@gmail.com). Before attaching screenshots, SQL, stack traces or recordings, remove confidential and personal information. See [reporting guidance](SECURITY.md).

## License and support

Runtime Trail is intended to be free for personal and commercial use. Voluntary support will never be required to use the free release. This is a public documentation and feedback repository, not the plugin's source-code repository.

<!-- Optional support via Boosty: add the verified creator profile URL after account and payout setup. Do not publish a placeholder link. -->

The first release is subject to final review and Marketplace approval. See [release notes](CHANGELOG.md).
