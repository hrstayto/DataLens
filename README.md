# DataLens

DataLens is a self-service data exploration platform that turns raw datasets into useful, interactive insights.

## Initial scope

- Import CSV and JSON datasets.
- Profile columns, types, missing values, duplicates, and unusual values.
- Explore data with filtering, sorting, and summary statistics.
- Generate visualizations and save reusable dashboards.
- Export cleaned data and reports.

## Starter datasets

All included records are **synthetic** and created for development/testing:

- `retail_sales.csv` — transaction-level sales data for revenue and product analysis.
- `server_metrics.csv` — hourly infrastructure metrics for five fictional hosts.
- `shipments.csv` — delivery records for carrier and logistics analysis.
- `retail_sales_messy.csv` — intentionally imperfect sales data for testing data-quality checks (missing values, duplicates, inconsistent labels, and invalid values).

## First milestone

Build CSV upload and a dataset profile page that reports row/column counts, inferred data types, missing values, duplicate rows, and basic numeric summaries.

## Tech direction

Stack: React + TypeScript, ASP.NET Core Web API, PostgreSQL, and Docker.

## Architecture

### Approach

Build DataLens as a modular monolith: one ASP.NET Core API and one React application, with clear boundaries inside each. Prefer straightforward code and explicit dependencies over generic frameworks or abstractions that have only one use.

Use controllers for resource and feature APIs, such as dataset operations. Keep simple operational routes, such as the liveness check, in minimal API endpoint modules. Avoid mixing endpoint styles within a feature. Both styles should delegate application work rather than contain parsing, profiling, or persistence logic.

### Backend structure

Start with one API project, organized by responsibility:

- `Controllers/` — HTTP endpoints, grouped by resource or feature (`DatasetsController`).
- `Endpoints/` — minimal API modules for small operational routes, such as the development-only `/ping` liveness check.
- `Contracts/` — HTTP request and response types; do not expose persistence entities as API contracts.
- `Features/Datasets/` — dataset use cases, such as CSV upload and profile retrieval.
- `Domain/` — dataset and column concepts and business rules, independent of ASP.NET Core and storage.
- `Infrastructure/` — external technology implementations, such as CsvHelper parsing, PostgreSQL persistence, and original-file storage.
- `Program.cs` — application composition root: configuration, dependency registration, middleware, endpoint registration, and OpenAPI setup.

Keep this in one project while the application is small; add folders as code requires them rather than creating empty placeholders. When the domain and infrastructure boundaries become substantial, split into `DataLens.Api`, `DataLens.Application`, `DataLens.Domain`, and `DataLens.Infrastructure` projects. Keep dependencies pointing inward: Domain has no project dependencies; Application depends on Domain; Infrastructure implements Application-facing interfaces; API wires everything together.

### CSV upload decisions

Implement CSV upload as the first supported format; do not build a generic file-processing framework before another format is needed.

- Accept one file as `multipart/form-data` on a dataset-creation endpoint.
- Apply a documented, configurable upload-size limit. The initial limit is a product decision, not a security guarantee by itself.
- Treat the extension and MIME type as hints, not proof. Validate text decoding and CSV structure.
- Initially document supported encoding, delimiter, header, and malformed-row behavior.
- Keep the HTTP upload type (`IFormFile`) in the API layer. Pass a stream to the ingestion service.
- Keep the upload endpoint thin. An application service coordinates parsing, validation, profiling, and later persistence.
- Treat malformed CSV as an input error; treat missing, mixed, or unusual cell values as profile findings where possible.
- Do not use the client filename as a storage path. When original-file storage is added, use generated identifiers and storage outside the web root.
- Start with bounded synchronous processing. Add streaming/background jobs when file sizes or measured processing time require them.
- Until persistence is implemented, make clear that an upload response is a computed result, not a durable dataset.

### Handling ambiguous features

For a feature with multiple reasonable behaviors, document the user-visible contract, limits, and failure cases before implementing it. Choose the simplest reversible behavior that meets the current milestone; record decisions that affect data formats, persistence, or public API behavior. Add general abstractions only when a second real use case demonstrates the need, and add tests for the chosen behavior.