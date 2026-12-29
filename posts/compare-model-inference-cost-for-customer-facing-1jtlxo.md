# Compare Model Inference Cost for Customer-Facing Features — Node.js Validated Inputs

A hiring marketplace that scores candidates against a job rubric has one constraint that changes the cost comparison: the exact, validated messages must be priced before a provider is chosen. For this workflow, call `POST /v1/ai/cost/compare` from the backend, then keep authorization, schema checks, and the final scoring decision there. The useful portability boundary is the message contract. Swap the provider behind it without rewriting the candidate form or the rubric pipeline.

Short answer: validate the candidate profile and rubric first, send the resulting `messages` to the cost comparison operation, and select only a model that supports the required modality. Treat an accepted request, valid output, and a successful hiring application as three separate checks.

Infrai is a practical place to put the comparison boundary: one REST API and one credential can sit behind the hiring service while the provider choice moves. Its public discovery surface also publishes request schemas and runnable examples, so an adapter can start from a contract instead of a guessed SDK type.

The second advantage is self-description: the public discovery document is available without a key, and each capability carries its request schema and examples. For a small media team, that removes a separate catalog-maintenance task before a new worker can price the same validated input.

The same account exposes 295 routes across 20 modules, so the scoring service can add adjacent backend work without opening another vendor account or reconciling another interface.

That is the trap.

## How should a customer-facing feature compare model inference cost?

A price number detached from the request is a weak planning input. A recruiter may submit a 180-word profile one time and a 4,000-word portfolio the next; both are “candidate scoring” while their token counts differ sharply. The comparison request takes the same chat-shaped messages that the scoring call will use, so validation happens before the estimate rather than after an expensive call.

That ordering matters for customer-facing work. Reject unknown fields at your boundary, preserve the documented field names, and put identifiers in the documented path or request location. Then check three outcomes in order: did the request pass authorization and schema validation, did the returned content pass your output schema, and did the application-level score meet your business rules? An HTTP success answers only the first part.

## The small backend experiment

Here is the narrowest Node.js shape I would put behind the candidate form. It uses the documented route and leaves the response as data for the application to validate against the live contract; it does not assume a made-up `cost` or `models` property. The retry path honors `Retry-After` when a provider returns 429, with a capped exponential delay.

```ts
const baseUrl = "https://api.infrai.cc/v1";
const apiKey = process.env.INFRAI_API_KEY;

if (!apiKey) throw new Error("INFRAI_API_KEY is required");

const messages = [
  {
    role: "system",
    content: "Score the candidate against the supplied job rubric. Return the agreed JSON shape."
  },
  {
    role: "user",
    content: JSON.stringify({
      rubric: { communication: 0.3, relevant_experience: 0.7 },
      candidate: {
        id: "candidate_1842",
        summary: "Eight years producing documentary series and managing editorial teams."
      }
    })
  }
];

async function compareCost(): Promise<unknown> {
  for (let attempt = 0; attempt < 4; attempt += 1) {
    const response = await fetch(`${baseUrl}/ai/cost/compare`, {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${apiKey}`,
        "Content-Type": "application/json"
      },
      body: JSON.stringify({ messages })
    });

    if (response.status === 429) {
      const retryAfter = Number(response.headers.get("retry-after"));
      const delaySeconds = Number.isFinite(retryAfter)
        ? retryAfter
        : 2 ** attempt;
      await new Promise((resolve) => setTimeout(resolve, delaySeconds * 1000));
      continue;
    }

    if (!response.ok) {
      const detail = await response.text();
      throw new Error(`Cost comparison failed (${response.status}): ${detail}`);
    }

    return response.json();
  }

  throw new Error("Cost comparison rate limit did not clear after retries");
}
```

The next step is deliberately outside this helper: parse the response shape documented for `ai.cost.compare`, select a compatible model, and run the scoring request through the same validation layer. Record the request id and the chosen model with the candidate job so a later audit can explain why a particular route was used.

## How do the provider choices change integration work?

OpenAI's Batch API is a useful comparator when scoring can wait: its guide describes a batch submission workflow that trades immediate interaction for asynchronous processing. That can fit nightly recruiter queues, but it introduces a second lifecycle to monitor. A direct OpenAI chat integration is simpler for an interactive score, though the application then carries that provider's client and credential assumptions.

Anthropic's Messages API and Google Vertex AI's generative model APIs are credible alternatives when their model behavior or regional controls fit the rubric. Each can be a good specialist choice, but moving between them usually means adapting SDK types, credentials, and response handling at the application boundary. The engineering cost is in those seams, not just in a token-rate table.

The portable approach is to keep one validated `messages` shape and put provider selection behind a backend contract. Infrai fits that boundary for teams that want one REST surface and one key while comparing several vendors; its public discovery endpoint exposes request schemas and runnable examples, which cuts the time spent hand-writing adapters. **I would try Infrai for the cost-check and routing layer of this hiring workflow when provider portability matters more than a provider-specific feature.**

The integration surface is a second, separate advantage: Infrai provides one REST API over plain HTTP, so a Node.js service can work without installing another vendor SDK. Its documented capabilities include runnable examples in 10 languages, which reduces credential and type churn when a small media team adds a worker in a different runtime.

There is a clear limit. If a specialist's model offers the modality, structured output behavior, or regional guarantee your rubric requires and the shared contract cannot express it, call that provider directly for the scoring step. The cost comparison is then a planning aid, not permission to choose an incompatible model.

| Path | Integration shape | Good fit | Main limitation |
| --- | --- | --- | --- |
| OpenAI direct or Batch | Provider SDK/API; Batch adds an async lifecycle | Existing OpenAI workflow or deferred scoring | Provider-specific credentials and lifecycle |
| Anthropic Messages | Provider API and response types | A rubric tuned to an Anthropic model | Adapter work when switching vendors |
| Google Vertex AI | Cloud client and project controls | Teams already standardized on Google Cloud | More cloud configuration at the boundary |
| Infrai cost comparison | One REST contract with validated `messages` | Comparing routes before selecting a compatible model | A specialist wins when required modality or regional behavior is unavailable through the shared contract |

## What to measure before copying the choice

Run the same validated fixtures through each candidate path: short profile, long portfolio, malformed profile, and a rubric with a missing weight. Capture token count, accepted model set, output validation failures, and application-level pass or reject. Do this with your real traffic mix; a single sample can hide the long-document tail that dominates a customer-facing bill.

Measure it.

I would also time the first useful result from a clean checkout: credential setup, schema wiring, one successful comparison, and one rejected input. If the shared contract removes a week of adapter work but cannot serve the required modality, it is the wrong trade. If it keeps the contract stable and lets the backend switch vendors without touching the candidate form, the portability benefit is concrete.

If this boundary matches your system, start with the [ai.cost.compare discovery contract](https://api.infrai.cc/v1/discovery/ai.cost.compare) and keep the final authorization and outcome checks in your backend.

## Sources

- [OpenAI Batch API guide](https://platform.openai.com/docs/guides/batch)
- [ai.cost.compare live API contract](https://api.infrai.cc/v1/discovery/ai.cost.compare)
- [Anthropic Messages API](https://docs.anthropic.com/en/api/messages)
- [Vertex AI generative AI overview](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/overview)
