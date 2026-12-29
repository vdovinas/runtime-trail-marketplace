# Getting started with Runtime Trail

[Back to overview](../README.md)

## 1. Start a diagnostic session

After installing Runtime Trail, select a local **Application** run configuration. In the **Run** menu, select **Run with Runtime Trail** (or **Debug with Runtime Trail** when breakpoints are needed). The plugin builds the application and launches an instrumented copy of the configuration. The original configuration is not changed.

On the first instrumented launch, review the diagnostic capture notice and choose **Allow capture** to continue. Cancelling leaves the application uninstrumented and does not start this launch. You can reset your permission under **Settings → Tools → Runtime Trail → Reset capture permission**.

Open the **Runtime Trail** tool window. Trigger a request in the application, wait for a scheduled task, or inspect startup activity.

## 2. Inspect an execution

- The left panel lists execution contexts with their status, elapsed time, SQL count and total JDBC time.
- Select an execution to inspect its **Call tree**. Expand transactions and nested operations to see SQL and outgoing requests.
- Enable the timeline to see where operations started, how long they lasted and whether they overlapped.
- Use **By template** to find repeated SQL statements and their cumulative reported durations.
- Select an operation to view its details, SQL or cURL, parameters where applicable, and stack trace. Navigate to Java source when the corresponding code is available in the project.

## 3. Investigate issues

Open **Issues** to review suspected performance and correctness problems. Select a related operation to inspect its SQL or HTTP details and source location.

Configure thresholds under **Settings → Tools → Runtime Trail**. For guidance on interpreting the findings, see [Diagnostic issues](diagnostics.md). A warning is a lead to investigate, not proof of a defect.

## 4. Compare before and after

1. Run the application and perform a representative HTTP request.
2. In the left execution list, select the completed request and choose **Set baseline** from its context menu.
3. Make an optimization, run the application again, and perform the same HTTP method and path.
4. Select the corresponding completed request in the other run and open **Compare**.
5. Inspect changes in call counts, reported time and SQL templates. Clear the baseline when finished.

Use comparable inputs and execution conditions. Repeat measurements to account for warm-up, caching and debugger pauses. A decrease in total JDBC duration does not necessarily mean an equal decrease in request latency.

## 5. Work with values safely

By default, the UI masks captured SQL parameters and HTTP values. **Show and inline values** in Settings → Tools → Runtime Trail reveals captured values. Masking affects display only; values may already exist in memory. Never treat masking as a guarantee that secrets were not captured.

The plugin copies the displayed SQL or cURL. Inspect any copied command before running it.

## 6. Save and reopen a session

1. Select **Save session…** from the session's toolbar or context menu.
2. Prefer **Exclude values**. It removes JDBC values, URL query parameters, HTTP headers and bodies from the export.
3. Save the `.rtrail` file. To reopen it, use **Run → Open Runtime Trail Dump…**.
4. Inspect the snapshot without launching the recorded application. Source navigation needs the relevant project.

Snapshots are not encrypted. SQL literals, URLs, host identifiers and stack locations may still contain sensitive information. Do not publish or share unreviewed snapshots.

## 7. Pause or stop collecting

Use **Pause collection** to suspend capture and **Resume collection** to continue. Closing the live session disconnects its IDE receiver; ending the instrumented application ends that launch. Use ordinary Run or Debug to launch without the Runtime Trail agent.

See [Privacy](../PRIVACY.md) for what is recorded and how it is retained.
