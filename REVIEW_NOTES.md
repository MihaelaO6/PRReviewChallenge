# PR Review Notes
 **Reviewer:** Mihaela Obadikj  
 **Date:** 28/10/2025  
 **Assignment:** PR Review Challenge – C# Calendar Scheduler + Google Calendar  

### Short summary
This PR is **not ready to merge and contains**  several critical issues that must be fixed before merge. It introduces critical security, reliability, and correctness risks: a hardcoded Google OAuth token, global mutable state, synchronous blocking HTTP calls that can deadlock, swallowed exceptions that always return "ok", and incorrect date/time and RRULE formatting that will fail across time zones and DST transitions. Immediate fixes required are removing secrets from source, refactoring into a typed async service with DI and CancellationToken support, replacing sync HttpClient usage with an injected HttpClient (or IHttpClientFactory) and proper retry/backoff, adding input validation and clear error propagation, and using DateTimeOffset with RFC3339/ISO8601 timestamps and correctly formatted RRULE UNTIL values.  
After the must-fix items are addressed, follow-ups include idempotency, metrics/tracing, token refresh handling. The rollout should be feature-flagged and monitored in staging for 2-3 days(or more) before broad production enablement.

### Inline comments


src/CalendarApp/CalendarScheduler.cs:6 → public static List<object> eventsList = new List<object>();     
**Comment:** Avoid static mutable state. Use dependency injection and instance-based storage to prevent thread-safety issues and shared state corruption during parallel requests.

src/CalendarApp/CalendarScheduler.cs:7 → public static HttpClient http = new HttpClient();  
**Comment:** Global static `HttpClient` can cause resource exhaustion. Use a properly injected singleton or `IHttpClientFactory` for lifetime management.

src/CalendarApp/CalendarScheduler.cs:8 → public static string GoogleToken = "ya29.a0AfH6SMADEUPHARDCODED";  
**Comment (Must-Fix Security Risk):** Avoid hardcoding OAuth tokens because it is a critical vulnerability. Tokens must be securely stored (for example like environment variables, Azure Key Vault, or configuration secrets). 

src/CalendarApp/CalendarScheduler.cs:9 → public static string CalendarId = "primary";  
**Comment:** Avoid hardcoding user-specific or account-specific values. Make this configurable via environment variables or user settings.

src/CalendarApp/CalendarScheduler.cs:13 → public string Schedule(string title, string start, string durationMinutes, string recurrence, string count, string until)  
**Comment:** The method has too many string parameters and no validation of them. Replace with a model object (`ScheduleRequestDto`) with proper data types and validation attributes.

src/CalendarApp/CalendarScheduler.cs:16 → DateTime s = DateTime.Parse(start);  
**Comment:** Parsing user input directly without specifying culture or time zone can be unsafe. Use `DateTimeOffset.ParseExact` or `DateTime.TryParse` with explicit `CultureInfo` and handle time zones correctly.

src/CalendarApp/CalendarScheduler.cs:30 → payload["start"] = new Dictionary<string, string> { { "dateTime", s.ToString("s") } };  
**Comment:** Google Calendar expects timestamps in RFC3339 format with timezone (`yyyy-MM-dd'T'HH:mm:sszzz`). Use `s.ToString("o")` (ISO 8601) or proper date serialization.

src/CalendarApp/CalendarScheduler.cs:38 → sb.Append(";UNTIL=").Append(rule["until"]);  
**Comment:** The UNTIL value in an RRULE must be in UTC (`YYYYMMDDTHHmmssZ`). Ensure formatting and validate recurrence end boundaries.

src/CalendarApp/CalendarScheduler.cs:46 → eventsList.Add(payload);  
**Comment:** Storing payloads as raw dictionaries without persistence or validation can lead to data loss and concurrency issues. Use a proper model and persist via repository or database if needed.

src/CalendarApp/CalendarScheduler.cs:50 → var url = "https://www.googleapis.com/calendar/v3/calendars/" + CalendarId + "/events";  
**Comment:** URL construction should be parameterized and validated. 

src/CalendarApp/CalendarScheduler.cs:54 → req.Headers.TryAddWithoutValidation("Authorization", "Bearer " + GoogleToken);  
**Comment:** Authorization should use secure OAuth 2.0 token handling with automatic refresh. Avoid manual header injection and handle expiration properly.

src/CalendarApp/CalendarScheduler.cs:59 → var resp = http.Send(req);  
**Comment:** Avoid blocking synchronous calls in async environments. Use `await http.SendAsync(req)` and handle `CancellationToken` for graceful shutdowns.

src/CalendarApp/CalendarScheduler.cs:61 → var body = resp.Content.ReadAsStringAsync().Result;  
**Comment:** Using `.Result` inside synchronous code can cause thread deadlocks. Switch to async/await pattern throughout this method.

src/CalendarApp/CalendarScheduler.cs:63 → // don't check status code; assume ok  
**Comment:** Always check `resp.IsSuccessStatusCode`. Add retry logic with exponential backoff and structured error handling (4xx vs 5xx).

src/CalendarApp/CalendarScheduler.cs:67 → catch (Exception) { /* swallow all, do nothing */ }  
**Comment (Must-Fix):** Silent catch hides failures. Log exceptions using a structured logger (`ILogger`) and use meaningful error responses.

src/CalendarApp/CalendarScheduler.cs:70 → return "ok";  
**Comment:** Misleading return value. Return a structured result or response object that indicates success or failure and error details.

src/CalendarApp/Api.cs:8 → public string PostSchedule(Dictionary<string, string> body)  
**Comment:** Accepting a raw dictionary is unsafe. Use a strongly typed DTO model and perform model validation.

src/CalendarApp/Api.cs:12 → var sched = new CalendarScheduler();  
**Comment:** Direct instantiation prevents testing and dependency management. Inject via constructor and interface abstraction (`ICalendarScheduler`).

src/CalendarApp/Api.cs:14 → body["title"], body["start"], ...  
**Comment:** Missing validation and error handling for missing or malformed fields. Use `TryGetValue` or validation attributes and return appropriate error responses.

src/CalendarApp/Api.cs:21 → return sched.Schedule(...);  
**Comment:** The API should return a proper HTTP response (e.g., 200, 400, 500) with serialized JSON, not a raw string.


## 2. Review

### Major risks: they must be fixed before the merge.
1. **Secrets in source:**
    - Hardcoded Google OAuth token in source (GoogleToken) — security leak and compliance issue.
2. **Sync-over-async and HTTP handling:**
    - Using HttpClient.Send and .Result blocks threads and can cause deadlocks.
3. **Swallowed exceptions and silent failures**
    - The Schedule method hides errors and always returns "ok", misleading callers into assuming success.
    - Fix: Implement structured error responses, return appropriate HTTP status codes, and propagate failures for visibility.
4. **Incorrect Date/Time and recurrence formatting**
    - DateTime.Parse(start) and ToString("s") are not RFC3339-compliant and mishandle time zones and DST.
    - Fix: Use DateTimeOffset with explicit timezone and ToString("o") (ISO 8601) and ensure RRULE UNTIL values are UTC (YYYYMMDDTHHMMSSZ) and validate recurrence semantics to match Google Calendar expectations.
5. **No input validation**
    - The API blindly indexes into request bodies and Schedule parses untrusted input without checks.
6. **No oservability or metrics**
    - No logging, metrics, or tracing makes it impossible to diagnose or measure reliability.
    - Fix: Add structured logging, error counters, and telemetry for success/failure/retry tracking.
7. **Missing tests & Error Handling coverage**
    - No unit or integration tests for edge cases (recurrence, time zones, overflow, cancellations).

### Follow-ups(addressed after must-fixes): 
1. Add  metrics for success or fail counts, rate limiting, retry counts.
2. Add configurable retry/backoff policy depending on server response.
3. Add comprehensive integration tests that run against a Google Calendar sandbox or mocked HTTP.

### Safe rollout plan: We should plan a safe rollout and do not merge as-is. 
1. **Secrets and configuration**
    - Replace all hardcoded secrets with configuration-based bindings for Google credentials and ensure no sensitive data is committed.
2. **Service refactor and testing**
    - Refactor Schedule into an async, DI-friendly service with clear error responses and retry logic. Add unit tests and CI checks covering recurrence, timezones, invalid input, and basic error handling.
3. **Safe rollout to staging**
    - Merge changes only behind a feature flag or to a single staging calendar or organization. Enable verbose logging, deploy to staging, and run integration tests against a test Google project. Monitor logs, metrics, and event duplication for 2-3 days(or more).
4. **Gradual production Rollout**
    - Once staging is stable, gradually enable the feature for more users. Continue monitoring for errors, duplicates, and failures. Remove the feature flag only after verifying stability in production. 

###  Tests to add
1. **Unit tests**
   - Validate event creation with and without recurrence.
   - Check correct conversion of start/end times to RFC3339 UTC format.
   - Verify recurrence rules for `daily`, `weekly`, and `until` edge cases.
   - Simulate invalid input (invalid duration, empty title,etc.).
   - Ensure exceptions are logged and handled gracefully.

2. **Security tests**
   - Ensure no secrets are logged.
   - Validate token refresh behavior and secure header handling.

3. **Performance/Load**
   - Simulate multiple concurrent event creations to ensure no race conditions due to static state.

### Observability and testing

The current implementation has no observability(no logs, metrics, or correlation).
1. **Structured logging:**  
   Use ILogger<CalendarScheduler> and include structured fields like: calendar_id, status_code, google_event_id etc.  
Example: _logger.LogInformation("Creating calendar event {@Event} for RequestId={RequestId}", 
    payload, requestId);
2. **Metrics:** We can expose counters for: 
    - Successful event exports
    - Failed exports (by status code)
    - Retry attempts
3. **Logging consistency:**  
Ensure all exceptions are logged with LogError(ex, "Error creating event {RequestId}", requestId);
  
# 3. Path

To address the issues identified in the PR, I propose the following path:

1. **Proper layering and abstractions**
   - Extract `ICalendarScheduler` interface.
   - Implement dependency injection for `HttpClient`, `ILogger`, and configuration.
   - Move configuration (token, calendar ID) to secure environment variables.

2. **Async refactor**
   - Replace all synchronous blocking calls with `async/await`.
   - Support `CancellationToken` for graceful shutdowns and improved responsiveness.

3. **Input validation and DTO Models**
   - Introduce a strongly-typed `ScheduleRequest` DTO for incoming API data.
   - Add data annotations and validation logic.

4. **Error handling and logging**
   - Replace silent catch blocks with structured logging (`ILogger`).
   - Return structured result objects.

5. **Security and configuration**
   - Remove hardcoded OAuth tokens and calendar IDs.
   - Use configuration files or environment variables.

6. **Testing**
   - Add unit and integration tests for all major paths.


## Patch example(Refactored code)
```
public class CalendarScheduler : ICalendarScheduler
{
    private readonly HttpClient _http;
    private readonly string _googleToken;
    private readonly string _calendarId;
    private readonly ILogger<CalendarScheduler> _logger;

    public CalendarScheduler(HttpClient http, string googleToken, string calendarId, ILogger<CalendarScheduler> logger)
    {
        _http = http;
        _googleToken = googleToken;
        _calendarId = calendarId;
        _logger = logger;
    }

    public async Task<ScheduleResponse> ScheduleAsync(ScheduleRequest request, CancellationToken cancellationToken = default)
    {
        if (string.IsNullOrWhiteSpace(request.Title))
            return new(false, "Title is required");
        if (request.DurationMinutes <= 0)
            return new(false, "Duration must be positive");

        var payload = new
        {
            summary = request.Title,
            start = new { dateTime = request.Start.ToString("o") },
            end = new { dateTime = request.Start.AddMinutes(request.DurationMinutes).ToString("o") },
            recurrence = request.Recurrence?.ToUpper() != "NONE"
                ? new[] { $"RRULE:FREQ={request.Recurrence.ToUpper()};COUNT={request.Count};UNTIL={request.Until:yyyyMMddTHHmmssZ}" }
                : null
        };

        try
        {
            var req = new HttpRequestMessage(HttpMethod.Post,
                $"https://www.googleapis.com/calendar/v3/calendars/{_calendarId}/events");
            req.Headers.Authorization = new System.Net.Http.Headers.AuthenticationHeaderValue("Bearer", _googleToken);
            req.Content = new StringContent(JsonSerializer.Serialize(payload), Encoding.UTF8, "application/json");

            var resp = await _http.SendAsync(req, cancellationToken);
            var body = await resp.Content.ReadAsStringAsync(cancellationToken);

            if (!resp.IsSuccessStatusCode)
            {
                _logger.LogError("Google API failed: {Status} - {Body}", resp.StatusCode, body);
                return new(false, "API call failed");
            }

            return new(true, "Event created", body);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error event");
            return new(false, "Internal error: " + ex.Message);
        }
    }
}

public record ScheduleRequest(string Title, DateTimeOffset Start, int DurationMinutes, string Recurrence, int Count, DateTimeOffset Until);
public record ScheduleResponse(bool Success, string Message, string? Data = null);
```

## test
```
[Fact]
public async Task ScheduleAsync_Error_TitleMissing()
{
    var scheduler = new CalendarScheduler(
        new HttpClient(new FakeHttpMessageHandler()),
        "example-token",
        "primary",
        new NullLogger<CalendarScheduler>());

    var request = new ScheduleRequest(
        Title: "",
        Start: DateTimeOffset.UtcNow,
        DurationMinutes: 40,
        Recurrence: "NONE",
        Count: 0,
        Until: DateTimeOffset.UtcNow.AddDays(1)
    );

    var result = await scheduler.ScheduleAsync(request);

    Assert.False(result.Success);
    Assert.Equal("Title is required", result.Message);
}
```