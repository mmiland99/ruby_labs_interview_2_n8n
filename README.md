# n8n – Future Country Holidays

This repo contains an n8n workflow JSON that exposes a secured GET endpoint to return public holidays filtered after a given date, with optional name formatting.

## Workflow Overview

### Security
- The webhook is protected using **Basic Auth** via **Webhook credentials**.

### Process
1. Validate query params (`country_name`, `after_date`, optional `formatter`).
2. Call Nager.Date **AvailableCountries** api and validate `country_name` → resolve `countryCode`.
3. Call Nager.Date **PublicHolidays/{year}/{countryCode}**.
4. Filter holidays where `date >= after_date`.
5. Map to `{ date, holiday_name: localName }`, applying formatter if requested.

### Error handling
- Input validation → `400 { "error": "..." }`
- Invalid country → `400 { "error": "Invalid country_name..." }`
- Upstream API issues (timeouts/HTTP errors/empty responses) → `502 { "error": "...", "details": "..." }`
- Potentially it can be extended with a sub-workflow of an **Error Trigger Node** which can help sending and logging worfklow errors.

### Extendability
- Formatters are implemented via a simple registry/map in the Code node. Adding a new formatter can be done by extending just the codebase in the Code nodes without needing to rewire to workflow itself.

## Import & Setup

1) **Import the workflow JSON**
- In n8n Editor UI: **⋮ menu → Import from File** → select the exported `.json`.

2) **Create the Webhook Basic Auth credential**
- Go to **Credentials** → create a **Webhook** credential using **Basic auth**:
  - Username: `username`
  - Password: `password`

3) **Attach the credential to the Webhook node**
- Open the **Webhook** node at the start of the workflow → it should be set for **Authentication = Basic auth** → select your created credentials

4) **Test URL vs Production URL**
- The Webhook node provides both a **Test URL** and a **Production URL**. Use **Test** if editing, then **Activate** the workflow and use **Production**.

---

## Endpoint

`GET /webhook/future-country-holidays`

Query params:
- `country_name` (required) – e.g. `Austria`
- `after_date` (required) – `YYYY-MM-DD`
- `formatter` (optional) – `alternating_case_formatter` or omitted/null

---

## cURL Examples

### Bash
```bash
# default formatter (localName)
curl -i -u "username:password" \
  "http://localhost:5678/webhook/future-country-holidays?country_name=Austria&after_date=2026-01-27"

# alternating case formatter
curl -i -u "username:password" \
  "http://localhost:5678/webhook/future-country-holidays?country_name=Austria&after_date=2026-01-27&formatter=alternating_case_formatter"
```

### PowerShell
```powershell
# default formatter (localName)
curl.exe -i -u "username:password" `
  "http://localhost:5678/webhook/future-country-holidays?country_name=Austria&after_date=2026-01-27"

# alternating case formatter
curl.exe -i -u "username:password" `
  "http://localhost:5678/webhook/future-country-holidays?country_name=Austria&after_date=2026-01-27&formatter=alternating_case_formatter"
```