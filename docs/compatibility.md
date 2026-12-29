# Compatibility and limitations

[Back to overview](../README.md)

## Initial release target

| Component | Target |
| --- | --- |
| IntelliJ IDEA | 2026.3, build 263.x |
| Plugin version | 0.1.0 |
| Application JVM | Java 17 or later; validate against the specific runtime |
| IDE launch | Local Java Application configurations, Run and Debug |
| Analysis | Local IDE tracing and snapshot analysis |

Compatibility with older or newer IDE builds is not declared for the initial release. The product is not yet a substitute for a production APM or a general-purpose CPU/memory profiler.

## Instrumentation scope

Runtime Trail observes supported JDBC executions irrespective of the ORM that issued them. Spring MVC requests, supported Spring startup stages and background task entry points are used to organize the execution tree. Outgoing HTTP and supported MinIO operations depend on the client and instrumentation available in the application.

Coverage varies by framework and version. Not every asynchronous boundary, client library, JDBC operation or request body can be observed. Some operations cannot be linked to a known context. The absence of a span does not prove that no work occurred.

The initial IDE launch integration does not support Maven/Gradle task launch configurations, remote targets or attaching to an already-running JVM.

## Limits

Capture uses bounded queues and in-memory histories. A session is limited to 1,000 contexts, 10,000 JDBC executions, 20,000 spans and approximately 32 MiB of encoded messages; complete traces can be evicted. Actual JVM memory use includes additional objects, indices and UI data. A project can retain up to three session histories. Snapshot import is limited to 256 MiB.

Events, parameters and request values may be dropped or truncated. The interface indicates known incomplete or discarded data where applicable. Instrumentation has a runtime cost, so use controlled development and test environments.

Provide your application and IDE versions when reporting a compatibility problem.
