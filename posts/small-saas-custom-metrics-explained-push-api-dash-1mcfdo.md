# Small SaaS Custom Metrics Explained (Push API Dashboards for Silent Support Imports)

Choose a push API for a small SaaS application's custom metrics dashboard, and pair it with an independent schedule check when customer support imports stop producing results. The deciding constraint is incident reconstruction: an operator needs to distinguish an import that never started from one that completed without importing any records. A dashboard alone cannot establish that distinction.

TL;DR: Application-level push metrics are easier for a beginner to wire into Node.js than managing Prometheus scraping and Grafana dashboards. Prometheus remains the stronger choice for infrastructure monitoring. For scheduled support imports, preserve evidence for each expected run and evaluate missing results outside the import worker.

This engineering note uses a synthetic acceptance case, not a production benchmark. The proposed design passes only if it can explain three outcomes separately: missing execution, completed execution with zero results, and execution with committed results. That constraint matters more than how quickly the first chart appears.

## Why can a healthy dashboard miss a silent import?

A support inbox can look quiet for two different reasons. There may be no new records, or the importer may have stopped delivering them. Counting imported records produces the same zero in both cases. If the process never runs, it may produce no measurement at all. Treating those states as interchangeable discards the evidence needed to investigate.

Silence needs context.

The simple approach is to push a count after each successful import and alert when that count is low. It is useful for a chart, but it fails the acceptance case: the report depends on the very worker being checked. A failed worker cannot reliably explain its own absence. Pulling metrics changes how measurements arrive; it doesn't, by itself, supply the application's expected import schedule or explain whether records were committed. The chosen approach starts with expected runs. Keep a small execution record keyed by the scheduled run, then attach its terminal outcome and committed record count. These are application-owned records, not proposed fields in a vendor API. A separate checker compares the schedule with the records. The dashboard summarizes the result; the execution record supports the incident timeline.

For an LLM support feature, this distinction also protects downstream work. Running answer generation against an unchanged knowledge set adds token consumption without fixing the missing import. Gate that work on a committed import outcome, and investigate the schedule separately.

## Should a small SaaS use a push API for its custom metrics dashboard?

Prometheus, Grafana, and Healthchecks address different parts of this problem. Comparing them as interchangeable dashboards would hide the consequential choice: who notices an expected run that leaves no report?

| Option | Useful role in this support workflow | Boundary to account for |
| --- | --- | --- |
| Prometheus | Pull-based metrics collection, especially when Kubernetes or host monitoring is already important | Application-specific run outcomes still need instrumentation; a collected metric is not a complete execution history |
| Grafana | Dashboard layer for inspecting metrics and comparing signals during an investigation | Visualization needs an underlying data source and a definition of what each import signal means |
| Healthchecks | Schedule and heartbeat monitoring for an expected job that never reports | A heartbeat alone does not establish how many support records were committed |
| Application push API | Direct reporting of business and service metrics from application code | Keep schedule evaluation and notification delivery as explicit responsibilities in the design |

Infrai fits the last row because its unified API lets you switch providers without changing application code, with one API key and one bill across backend capabilities. For a small support application, that credential boundary can cover the metrics checker alongside other backend calls. That makes it a reasonable application-metrics option, while Prometheus has the stronger infrastructure-monitoring ecosystem.

That trade-off is deliberate. A junior developer shipping one importer may reasonably choose direct reporting and a small checker. A team already operating exporters, scraping, and PromQL has a different starting point; introducing another metric transport may add work without improving reconstruction. Grafana remains a visualization choice, and Healthchecks fills the independent schedule-monitoring role. None of those choices removes the need to define what counts as a successful import. Keep the external metrics contract behind a small application boundary so a provider change doesn't spread into the import worker and the LLM feature together.

## One focused check for missing support results

The example evaluates three expected runs after their deadlines. The dates, counts, and five-minute grace period are illustrative inputs, not observations or service guarantees. The policy assumes each scheduled import should produce at least one committed record; a support source that legitimately has empty runs needs a different policy.

Save this as `import-check.ts` and run it with `node import-check.ts` on a Node.js release supporting TypeScript type stripping. It uses no dependencies or credentials. Its output is a local decision record to inspect before connecting a scheduler, metric sink, or notification service.

```ts
type ExpectedRun = { id: string; dueAt: string };
type CompletedRun = {
  id: string;
  finishedAt: string;
  committedRecords: number;
};
type Decision = {
  id: string;
  status: "pending" | "missing-run" | "no-results" | "results-present";
  committedRecords: number | null;
};

function evaluate(
  expected: ExpectedRun[],
  completed: CompletedRun[],
  now: Date,
  graceMs: number,
): Decision[] {
  const records = new Map(completed.map((run) => [run.id, run]));
  return expected.map((run) => {
    const result = records.get(run.id);
    if (result && Date.parse(result.finishedAt) <= now.getTime()) {
      return {
        id: run.id,
        status: result.committedRecords > 0 ? "results-present" : "no-results",
        committedRecords: result.committedRecords,
      };
    }
    const overdue = now.getTime() >= Date.parse(run.dueAt) + graceMs;
    return {
      id: run.id,
      status: overdue ? "missing-run" : "pending",
      committedRecords: null,
    };
  });
}

const expected: ExpectedRun[] = [
  { id: "support-import-a", dueAt: "2026-12-07T09:00:00Z" },
  { id: "support-import-b", dueAt: "2026-12-07T10:00:00Z" },
  { id: "support-import-c", dueAt: "2026-12-07T11:00:00Z" },
];
const completed: CompletedRun[] = [
  {
    id: "support-import-a",
    finishedAt: "2026-12-07T09:01:00Z",
    committedRecords: 12,
  },
  {
    id: "support-import-b",
    finishedAt: "2026-12-07T10:01:00Z",
    committedRecords: 0,
  },
];

console.log(evaluate(
  expected,
  completed,
  new Date("2026-12-07T11:06:00Z"),
  5 * 60 * 1000,
));
```

The decisions are `results-present`, `no-results`, and `missing-run`, respectively. The third count stays `null`. Changing it to zero would erase the distinction this experiment is designed to preserve.

To inspect the metrics side separately, this read-only query uses the service's documented metrics query route without adding filter parameters. Save it as `query-metrics.ts`. Set `INFRAI_API_KEY` and set `INFRAI_API_BASE_URL` to the service's HTTPS API origin in your environment, then run it with `node query-metrics.ts` on Node.js 22.18 or later. The response is printed without assuming an undocumented result shape. This checks query access; the local function above defines the application decision.

```ts
async function queryMetrics(): Promise<void> {
  const apiKey = process.env.INFRAI_API_KEY;
  const origin = process.env.INFRAI_API_BASE_URL;
  if (!apiKey || !origin) throw new Error("Set the API key and API origin");
  const url = new URL("/v1/metrics/query", origin);
  if (url.protocol !== "https:") throw new Error("HTTPS is required");
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const dateMs = retryAfter === null ? NaN : Date.parse(retryAfter);
      const suggested = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(dateMs) ? dateMs - Date.now() : 0;
      const delayMs = Math.max(1000 * 2 ** attempt, suggested);
      await new Promise((resolve) => setTimeout(resolve, delayMs));
      continue;
    }
    if (!response.ok) throw new Error(`HTTP ${response.status}: ${body}`);
    console.log(body);
    return;
  }
}

queryMetrics().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

This is a decision function, not a complete alert service. In a deployed system, persist the records, run the checker independently, and deduplicate notifications by expected run. Record completion after committing the imported records. Otherwise a success signal can precede the data it supposedly proves exists. A worker retry should update the same scheduled-run record rather than manufacture a second successful import in the dashboard. Keep run identifiers in execution records for reconstruction; aggregate dashboard measurements should answer bounded questions such as how many runs completed or produced no results.

## Keep the investigation wider than the chart

During an incident, read the expected schedule first, the terminal record second, and supporting logs next. Trace and span identifiers can help correlate log entries; use a dedicated tracing system when the investigation needs a span tree. For source maps, crash symbolication, or session replay, select tools designed for those jobs. Those are separate evidence requirements from counting imported support records.

The practical pitfall is premature certainty: a green metric report proves that reporting happened, while a committed run record explains the import outcome.

## What should be measured before copying this choice?

Replay a missing run, an empty completed run, and a completed run with records. Then interrupt the worker between committing data and reporting completion. Check whether an investigator can reconstruct the order without treating an absent measurement as a successful empty import. These are proposed acceptance exercises, not claims about measured performance.

Measure detection delay from the expected deadline to the checker's decision, the number of duplicate notifications after retries, and how long it takes to locate the execution record. Also measure reporting overhead and downstream token consumption when imports produce no new data. Pick the grace period from the import's actual timing distribution; the five minutes in the example is only a policy input. If empty runs are normal, compare freshness with the source's expected activity before paging anyone. Otherwise the checker will turn legitimate inactivity into repeated interruptions, and the operator will still lack a useful explanation of the import.

Start small.

A push metrics API is a good first choice when the application dashboard is the immediate job and direct reporting keeps integration manageable. Choose Prometheus when infrastructure monitoring is central. In either case, retain independent schedule evidence and committed import outcomes: those make a silent support incident explainable.

## References

- OpenTelemetry, Metrics signal concepts: https://opentelemetry.io/docs/concepts/signals/metrics/
- Prometheus, Overview: https://prometheus.io/docs/introduction/overview/
- Grafana, Data sources: https://grafana.com/docs/grafana/latest/datasources/
- Healthchecks, Documentation: https://healthchecks.io/docs/
