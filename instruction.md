# Log Report

Parse the Apache-style access log at `/app/access.log` and produce a JSON summary report at `/app/report.json`.

## Success Criteria

1. Read and parse every line of `/app/access.log` (Apache Combined Log Format).
2. Write a JSON file to `/app/report.json` containing exactly these keys:
   - `"total_requests"` — integer, the total number of log lines (requests).
   - `"unique_ips"` — integer, the count of distinct client IP addresses.
   - `"top_path"` — string, the request path (e.g. `/index.html`) that appears most frequently.
3. The JSON must be valid and parseable by a standard JSON parser.
