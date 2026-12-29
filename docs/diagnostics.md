# Understanding diagnostic issues

[Back to overview](../README.md)

Runtime Trail analyzes observed execution events. It reports candidates for investigation rather than claiming that a particular database query or code path is incorrect.

| Issue | What it means | What to investigate |
| --- | --- | --- |
| Slow SQL | A JDBC execution exceeds the configured time threshold. | Query plan, indexing, rows processed, network and database waits. |
| SQL error | A JDBC driver reported an exception. | SQLState, vendor error code and caller. |
| Potential N+1 | Repeated SELECTs with different complete parameter sets at a related call site. | Lazy loading and queries inside loops. |
| Duplicate SQL | SQL and complete parameter values recur without an observed write. | Repeated reads, caching and consistency requirements. |
| Excessive SQL calls | An execution crosses the configured JDBC count threshold. | Frequent templates and unnecessary round trips. |
| Slow or failed HTTP | An outgoing operation exceeds a threshold, reports an error, or returns a 4xx/5xx status. | Upstream latency, retries and service contract. |
| Long transaction | A JDBC transaction remains open beyond its threshold. | Work between statements and transaction boundaries. |
| Batch candidate | Repeated compatible writes may benefit from batching. | Generated keys, ordering, error handling and dependencies. |
| Slow request | An incoming HTTP request exceeds its threshold. | Expensive operations and gaps on the timeline. |

Adjust individual rules and thresholds in **Settings → Tools → Runtime Trail → Diagnostics**. Some findings depend on complete captured data. Diagnostic warnings can be unavailable or misleading when a trace is incomplete, a value is truncated, or an operation is not instrumented.

## Configuration

Open **Settings → Tools → Runtime Trail**. Each diagnostic rule can be enabled or disabled separately. The numeric controls define when a finding is reported. The following values illustrate the settings shown in the demo:

| Setting | Purpose |
| --- | --- |
| Slow SQL (100 ms) | Warn when a JDBC operation reaches this duration. |
| SQL Error | Flag driver-reported exceptions. |
| Potential N+1 (5 calls, 3 distinct sets) | Detect repeated SELECTs with different complete bind values. |
| Duplicate SQL (3 calls) | Flag repeated SELECTs with identical complete bind values and no observed write. |
| Excessive SQL Calls (30 calls) | Warn about the number of JDBC calls in one execution. |
| Slow HTTP (1,000 ms) | Flag slow outgoing HTTP operations. |
| HTTP Error | Flag transport failures and HTTP 4xx/5xx responses. |
| Long Transaction (5,000 ms) | Warn about time from the first observed JDBC call through commit or rollback. |
| Batch Opportunity (10 calls) | Identify repeated writes that may benefit from batching. |
| Slow Incoming Request (2,000 ms) | Flag incoming requests that reach the duration threshold. |

**Show and inline values** reveals captured SQL and HTTP values in the IDE. Keep it disabled when working with sensitive data. It affects display, not collection. **Check N+1, duplicates and SQL count during infrastructure startup** extends these checks to startup infrastructure operations. **Restore defaults** resets the page.

## Measure before and after

- Compare the same request method, path, input and environment.
- Separate a cold start from a warmed-up JVM and database.
- Consider total elapsed request time as well as cumulative JDBC or HTTP time. Calls can overlap or be nested, so their sums are not equivalent to wall-clock time.
- Breakpoints and debugger pauses can distort duration measurements.
- Validate a suspected issue at its source location and perform an independent measurement if the result matters.
