# API Performance Analyzer (.NET)

A C# / ASP.NET Core Web API port of [api_performance_analyser](https://github.com/kudrettaya/api_performance_analyser). It analyses request logs grouped by endpoint and reports request volume, success/failure counts, and average response time.

## Stack

- .NET 10 (LTS), ASP.NET Core Minimal API
- System.Text.Json for JSON input
- xUnit for unit tests

## Features

- `GET /health` — health check.
- `GET /report` — analyse the bundled `data/request_logs.json` file.
- `GET /report/{endpoint}` — return the report for one endpoint, e.g. `/report/login` or `/report/api/users`.
- `POST /analyze` — analyse a JSON array of request logs supplied in the request body.

A 2xx status code is counted as successful; every other status code is counted as failed. Average response time is rounded to two decimal places. The POST endpoint validates required values and returns HTTP 422 for invalid log entries.

## Run locally

Install the .NET 10 SDK, then from the repository root:

```bash
dotnet run --project src/ApiPerformanceAnalyzer.Api
```

The API listens on the URL printed by ASP.NET Core (typically `http://localhost:5000` or `https://localhost:7000`). Open `/swagger` if Swagger is enabled in the current environment, or use the curl examples below.

Run tests:

```bash
dotnet test
```

## Example requests

```bash
curl http://localhost:5000/health
curl http://localhost:5000/report
curl http://localhost:5000/report/login
curl -X POST http://localhost:5000/analyze \
  -H 'Content-Type: application/json' \
  -d '[{"customerId":"C101","endpoint":"/login","statusCode":200,"responseTime":120,"timestamp":"2026-12-01T10:00:00Z"}]'
```

## Sample report

For the bundled sample data, `/report` returns one summary per endpoint. `/login` has 3 requests (2 successful, 1 failed; average response time 206.67 ms), `/payment` has 4 (1 successful, 3 failed; 800 ms average), and `/users` has 1 successful request (150 ms average).

## Project layout

```text
src/ApiPerformanceAnalyzer.Api/   ASP.NET Core API and analysis service
  data/request_logs.json          Bundled sample input
 tests/ApiPerformanceAnalyzer.Tests/ xUnit tests for analysis logic
```

## Interview exercise (45 minutes)

The baseline is intentionally complete and runnable. Ask the candidate to implement one focused enhancement:

**Add a customer-level report**

Create `GET /report/customer/{customerId}`. It should return the same four metrics (total requests, successful, failed, average response time), but calculated only for logs belonging to the requested customer across all endpoints.

Acceptance criteria:

1. Match `customerId` case-insensitively.
2. Return HTTP 404 when the customer has no matching logs.
3. Keep the existing endpoints and response shapes unchanged.
4. Add at least two unit tests: one for correct aggregation and one for an unknown customer.

Suggested follow-up discussion: how would you support date-range filtering, large log volumes, or persistent storage without loading the entire JSON file for every request?

## Source parity

This port preserves the original Python project's input fields (`customer_id`, `endpoint`, `status_code`, `response_time`, `timestamp`), 2xx success rule, endpoint aggregation, sample data, and three HTTP operations. JSON property names are idiomatic camelCase in API responses and requests; `System.Text.Json` accepts the sample's snake_case fields through explicit property mappings.

## License

No license has been added. Add one if you intend to distribute or reuse this project under specific terms.
