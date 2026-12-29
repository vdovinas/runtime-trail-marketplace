# Runtime Trail Privacy Policy
> Version 1.0 · Effective upon the first public release of Runtime Trail

Runtime Trail for IntelliJ IDEA
Developed by Artyom Vdovin · runtimetrail.support@gmail.com

**In brief.** During a standard local session, the Runtime Trail Java agent sends diagnostic events to IntelliJ IDEA on the same machine. Runtime Trail does not send those events to the developer. Values hidden in the IDE may still be present in memory and in files you choose to save. Review any output before sharing it.

## 1. Scope and purpose

This policy covers the Runtime Trail plugin and its bundled Java agent. They process diagnostic data from the Java application you choose to instrument so you can inspect its execution, timings and errors. The Runtime Trail End-User License Agreement governs your use of the plugin.

Use Runtime Trail only with applications and data you are authorized to analyze. Use test data where feasible.

## 2. What a session may capture

What Runtime Trail can capture depends on the application and the supported instrumentation. With default settings, the agent can capture the following data; values are hidden in the IDE by default, not excluded from collection.

- Database activity. SQL text, JDBC parameter positions, types and captured values, transaction outcomes and other supported storage operations.
- HTTP activity. Request methods, URLs, query parameters, available HTTP headers, text bodies and status codes.
- Execution details. Request and operation durations, execution context identifiers, Java class and method names, source locations, thread information, errors and stack traces.

The agent excludes Authorization, Proxy-Authorization, Cookie, Set-Cookie and other header names containing auth, cookie, token, api-key, apikey, secret or password, as well as X-Runtime-Trail. This filtering is case-insensitive. Other headers, URL paths, query strings, bodies, SQL literals, parameter values and error messages may still contain credentials, personal information or confidential business data. Capture limits can truncate or omit data.

## 3. Starting a session and local transmission

Use the dedicated Runtime Trail launch actions to enable instrumentation. The IDE’s ordinary Run and Debug actions do not enable Runtime Trail.
Before the first instrumented launch, Runtime Trail asks you to allow diagnostic capture. If you decline or close the prompt, the launch is cancelled. Your choice is saved locally in the IDE. You can reset it in Settings → Tools → Runtime Trail using Reset capture permission. Resetting permission prevents subsequent instrumented launches without renewed permission; stop any running instrumented application separately.

During a standard local launch, the Java agent communicates with the IDE over a loopback connection on the same machine. Runtime Trail disables external OpenTelemetry exporters for its own traces, metrics and logs. This description covers Runtime Trail’s diagnostic channel. The application you run may make its own network requests or use separate monitoring services.

Installing the plugin, visiting JetBrains Marketplace and opening external links involve the relevant service providers and their own privacy policies, including the JetBrains Privacy Notice.

## 4. Display, retention and export

**Display.** By default, the IDE hides captured JDBC parameter values and HTTP values. The display controls, including Show and inline values, can reveal captured values. Hiding them does not prevent capture or erase values already held in memory.

**Session history.** Runtime Trail holds diagnostic histories in memory. It may discard entries when limits are reached. You can pause capture, clear a history or close a session. Exiting the IDE clears its in-memory histories. These controls leave existing files, copied text and clipboard contents untouched.

**Saved sessions.** You can save a session to disk. The export option determines which captured fields the file contains, independently of what the IDE currently displays.

| Export option | What happens to captured values |
| --- | --- |
| Exclude values (default) | Omits JDBC parameter values, URL query parameters, HTTP headers and bodies from their respective fields. |
| Include values | Can retain those fields even when their values are hidden in the IDE. |

Runtime Trail does not encrypt either export. Even an Exclude values file can contain sensitive information in SQL literals, URL paths, host names, source identifiers or error text. For example, an email address written directly in a SQL statement can remain in the SQL text. Review and sanitize every file before sharing it.

Saved files remain in the location you choose until you delete them or a retention policy removes them. Manage any copies, backups and clipboard history separately.

## 5. Support, public issues and donations

Contacting the developer is optional. If you send a support request, the developer may receive your name, email address or account name, message and any attachments you provide. The developer uses this information to investigate the issue, communicate with you and follow up on related fixes.

- Email. Support email is handled through Gmail, subject to the Google Privacy Policy. Send only the minimum information needed to reproduce an issue.
- GitHub. Information you post in a public issue, including attachments, is publicly visible and may be copied by others. See the GitHub General Privacy Statement for details. Avoid posting unreviewed traces, secrets, personal data or confidential source code.
- Donations. If you choose to donate, the payment service processes the transaction under its own privacy policy. Runtime Trail does not receive your payment card details.
The developer normally retains private support correspondence for up to 12 months after the support request is closed, unless a longer period is required by law. Public issues can remain visible after they are closed. Service providers apply their own retention policies to the copies they control.

## 6. Your choices and privacy requests

You control the session files on your machine. To avoid a new capture, use ordinary Run or Debug. To end instrumentation for a running application, stop the instrumented process. You can restart it without Runtime Trail.

For privacy questions or requests concerning information you provided to the developer, email runtimetrail.support@gmail.com. Identify the relevant message or issue without resending sensitive data.

Depending on applicable law, you may have rights to access, correct, delete or obtain a copy of your personal data, restrict or object to its processing, or lodge a complaint with a data protection authority. The developer can address requests about information they control. You may need to contact a service provider separately about information it controls.

## 7. Changes

An updated policy will include an effective date. The developer will communicate material changes to diagnostic collection before the affected capture is enabled.
