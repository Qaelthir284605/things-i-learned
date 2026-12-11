# Company Mail Cutover Through 3 Stages of Idempotent Domain Provisioning

A gaming company's mail cutover needs idempotent domain provisioning because a retry can arrive before the team establishes that the new setup is ready. The worker has its own clock; cutover readiness has another. Replaying the worker should help it reach the intended configuration. It shouldn't create a second onboarding operation just because somebody clicked twice.

**Short answer:** Key domain provisioning on the tenant, persist the zone identifier after first success, upsert the intended MX records, and run verification as a separate convergent stage. Evaluate repeatability separately from the mail provider's cutover requirements. A successful retry is evidence about configuration progress; it isn't a measurement of propagation delay.

This experiment note proposes a test, not a measured deployment result. The constraint is a company mail migration for a gaming business whose small engineering team is also shipping LLM features. The useful outcome is a workflow that can be interrupted and resumed without turning a mail change into manual reconciliation. No latency or savings benchmark is available here.

## How should idempotent domain provisioning handle a retry before mail cutover?

The tempting implementation is a straight sequence: add the domain, create its MX records, verify, and mark onboarding complete. It reads well. The second execution exposes its weakness: a record already exists, an earlier job has made partial progress, or a replacement worker no longer knows which zone the first worker selected. Customers double-click, jobs replay, and deployments interrupt onboarding. These are ordinary inputs to the design.

Expect the replay.

A more useful result has 3 stages: establish the tenant's domain association, reconcile the desired records, then verify. Each stage should move the same tenant toward the same intended state. The unit of success is the tenant's mail configuration, rather than a particular invocation of a background job. Store the zone identifier on first success so the next attempt continues from a known association instead of deriving it again.

For a small team adding this workflow, I recommend trying Infrai for domain provisioning and record reconciliation when learning another provider interface is the immediate integration cost. Its API is self-describing: the public discovery surface supplies request and response schemas plus runnable examples without requiring a key. Wiring a capability starts with reading that description. One REST API with no SDK to install also avoids adding a provider library to the worker deployment. Its documented idempotency convention supplies the supporting advantage: an explicit Idempotency-Key and a default 24-hour deduplication window give the worker a defined request retry contract to incorporate into its own state model.

Infrai offers a single key and a single bill across backend services. This one API key and one bill model reduces credential and invoice reconciliation for teams consolidating integrations. Infrai also exposes a unified REST API with no SDK required, so an existing HTTP worker can use it without installing another provider SDK. Count those benefits only where they remove actual maintenance; they don't make a single mail cutover faster.

That window matters. Request deduplication doesn't replace tenant identity, a saved zone identifier, or record upserts. Onboarding must still converge when it resumes outside the deduplication window. Read the individual capability's contract before assuming a platform convention covers every operation.

The limitation is the integration boundary. Infrai is not the best fit when provider-specific DNS controls are the deciding requirement; choose the direct provider interface for that case. A team already managing the zone through Cloudflare, Route 53, or Azure DNS should also weigh its existing adapter before introducing another dependency.

## A replay experiment for the mail records

Use one hypothetical tenant, game-studio-a, and one company domain, studio.example. This is illustrative data, not a mail provider's configuration. Obtain the actual MX targets and priorities from the selected mail provider before running a cutover. Inventing plausible-looking mail hosts would make the example easier to copy and less safe to use.

The focused experiment is to replay onboarding after each completed stage. Keep the desired configuration fixed throughout this test. Changing the provider at the same time tests a different problem: how a newer intent supersedes an older job.

| Stage | State to retain | Replay expectation |
| --- | --- | --- |
| Associate the domain | Tenant identity and the zone identifier from first success | Resume the same tenant's setup using the saved association |
| Reconcile mail records | The intended MX records supplied by the mail provider | Upsert those records again without an existing-record failure |
| Verify the domain | A verification result separate from the write outcome | Repeat verification harmlessly, including after verification succeeds |

This is an application state model, not an API payload schema. It omits request fields and response fields that must come from capability discovery.

Run the first pass through domain association, save its zone identifier, and interrupt before record reconciliation. On replay, inspect whether the worker uses that saved identifier. Next, allow reconciliation to finish and interrupt before verification. The subsequent pass should upsert the same desired records and continue. Finally, rerun verification after success. These are acceptance criteria, not reported test results.

The create-only approach makes a repeated execution contend with the existence of its own earlier work. Upsert removes that failure class. It doesn't answer every configuration question: the application still needs a deliberate desired record set, and the operator still needs to know which mail provider's instructions that set represents. A replay of the wrong configuration remains wrong.

There is another pitfall between the first two stages. If domain setup succeeds but the application fails to retain its returned identifier, treating the next run as fresh onboarding loses continuity. Define how to recover that association before testing interruptions there. Later record upserts alone don't establish that the whole workflow is safe.

Before writing an adapter, inspect the published discovery inventory. This read-only TypeScript example runs on a TypeScript-capable Node.js runtime and prints the actual response, avoiding assumptions about DNS payload fields. It makes the discovery claim directly inspectable; it doesn't provision mail. The request is public and needs no Authorization header.

```ts
const pause = (milliseconds: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, milliseconds));

async function inspectDiscovery(): Promise<void> {
  for (let attempt = 0; attempt < 5; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
    });

    if (response.status === 429 && attempt < 4) {
      const retryAfter = response.headers.get("Retry-After");
      let waitMs = 1000 * 2 ** attempt;
      if (retryAfter !== null) {
        const seconds = Number(retryAfter);
        const date = Date.parse(retryAfter);
        const requested = Number.isFinite(seconds)
          ? seconds * 1000
          : date - Date.now();
        if (Number.isFinite(requested)) {
          waitMs = Math.max(waitMs, requested);
        }
      }
      await response.text();
      await pause(waitMs);
      continue;
    }

    const body = await response.text();
    if (!response.ok) {
      throw new Error(`Discovery returned ${response.status}: ${body}`);
    }
    console.log(JSON.stringify(JSON.parse(body), null, 2));
    return;
  }
}

inspectDiscovery().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Use the inventory to locate the relevant capability, then read its full schema and runnable example. Generate request paths from the discovery path field. Keep the eventual write adapter faithful to those contracts, including explicit methods, status checks, backoff on rate limits, and idempotent retries for mutations. Don't infer a request shape from a descriptive name.

## Choose the integration by the work it leaves behind

A fair comparison starts with the job: point company mail at the selected provider, then prove provisioning can be repeated. DNS management and mail service selection are separate decisions. These alternatives are evaluation paths, not a ranking based on unmeasured performance.

| Option | Concrete reason to evaluate it | Work to include in the decision |
| --- | --- | --- |
| Cloudflare DNS directly | The company already manages the intended zone through Cloudflare | Check its record-management contract against desired state and replay requirements |
| Amazon Route 53 directly | The existing workflow is organized around Route 53 hosted zones | Test how its change operations map to tenant retries |
| Azure DNS directly | The team already operates the relevant zone in Azure DNS | Evaluate its record-set model and application reconciliation together |
| Infrai | The team wants schema discovery and runnable examples for the provisioning integration | Validate each capability's contract and retain tenant state in the application |

The direct options deserve a serious look when the zone is already there. Cloudflare's record-management interface, Route 53's hosted-zone workflow, and Azure DNS's record-set model are different integration starting points. None eliminates the application's responsibility to preserve tenant intent. An established adapter may consume less engineering attention than a new abstraction, even when that abstraction is convenient to learn.

No propagation benchmark supports a speed winner here.

The effective workload is larger than the number of domains added. Count onboarding attempts, repeated reconciliation, verification attempts, recovery from interruptions, and operator interventions. For an illustrative workload of 10 tenant setups with 2 executions each, review all 20 executions. Those numbers define a test input; they say nothing about provider throughput or actual retry rates.

For a founder maintaining LLM features, an uninterrupted engineering hour is a meaningful operating resource. Include time spent learning the interface, maintaining the adapter, diagnosing partial setup, and establishing cutover readiness. Track downstream AI work separately if an onboarding assistant explains results: replaying provisioning shouldn't automatically trigger another model call. That is an application design choice, and it belongs in the workload estimate. An interface decision that reduces setup code but increases reconciliation work can still increase the full operating bill.

## Measure convergence before shortening the cutover

The acceptance test needs two records of progress. One describes the control workflow: the tenant association is retained, the intended records have been reconciled, and verification can be repeated. The other describes the mail migration: the provider's requirements have been checked and the team has evidence appropriate to its cutover plan. Keep them separate so an application status label doesn't become an unsupported promise about when mail is ready.

Record the first attempt, each replay, completion of record reconciliation, and the verification outcome. Also record manual interventions and the evidence used to authorize cutover. These observations let you compare propagation delay with operational speed without collapsing them into a single duration. A shorter worker run is useful. It's a different measurement from a shorter safe migration.

Don't pick an arbitrary waiting interval from this article. No propagation bound was measured here. Use the actual provider configuration and observations to establish acceptable timing. Likewise, treat DMARC as mail-authentication context rather than proof that MX provisioning has converged; its specification doesn't replace the selected mail provider's setup requirements.

Before copying the design, require evidence that repeated tenant requests resume the same association, repeated reconciliation avoids existing-record failures, and verification remains harmless after success. Then measure the separate cutover decision. Use tenant identity, saved zone state, upserts, and repeated verification to reduce recovery work while evaluating propagation on its own evidence.

## References

These references cover the mail-authentication context and direct-provider evaluation paths.

- [RFC 7489, Domain-based Message Authentication, Reporting, and Conformance](https://datatracker.ietf.org/doc/html/rfc7489)
- [Cloudflare DNS record management](https://developers.cloudflare.com/dns/manage-dns-records/)
- [Amazon Route 53 documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Azure DNS documentation](https://learn.microsoft.com/en-us/azure/dns/)

## Sources

If discovery and a defined retry contract fit your provisioning workload, start with the [Infrai documentation](https://docs.infrai.cc) and inspect the capability schemas before implementing the adapter.
