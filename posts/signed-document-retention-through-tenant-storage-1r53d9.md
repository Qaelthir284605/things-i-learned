# Signed Document Retention Through Tenant Storage Change Notifications With Explicit Outcomes

Retain the signed document in private storage, accept bucket notifications through a trusted adapter, and check the document's recorded tenant before changing its state. Start with one destination and an explicit deletion deadline. For a fintech signing workflow, that is the smallest useful design: an event can report a storage change, but it cannot grant access or extend retention.

Short answer: configure notifications for the signed-document prefix and the required creation and deletion events, send them to a backend consumer, and map each event to an existing document record. Return an explicit outcome for an applied change, duplicate, ownership mismatch, or unsupported event. Treat deletion at the deadline as a separate application responsibility.

The data flow is straightforward. A signing service creates a document record with its tenant, object key, and deletion deadline; a bucket adapter translates a storage notification into a small internal event; the consumer checks ownership and updates that record. A deadline worker requests deletion and waits for confirmation. A browser reads the resulting document status through an authenticated application endpoint. It never supplies the tenant identity used to authorize an incoming storage event.

## Configure the boundary before writing the consumer

Use a narrow notification rule: the bucket holding signed documents, the prefix allocated to those documents, and the event categories your workflow actually handles. Record the destination and the enabled rule in deployment configuration. The provider-specific setup must establish how the destination authenticates the sender, which event fields identify an object revision, and what acknowledgment means. Those details belong in the adapter's contract; the example below deliberately makes no claim about a particular storage service's payload or delivery guarantees.

Keep the signing result and its retention metadata together in the application record. Here, tenant `tenant-a` owns `doc-42`, stored at `signed/tenant-a/doc-42.pdf`. The example assigns a deadline in 2026 solely as test data, not as a statutory retention period. Your policy must supply the real deadline.

The prefix narrows traffic. The database decides ownership.

## How should bucket change notifications enforce tenant ownership in a file workflow?

It should resolve to a record whose ownership was established before the notification arrived. A tenant-looking string in an object key is useful for routing, but this design requires both an exact key match and a match against the recorded tenant. The adapter obtains that tenant from the application's trusted object binding, never from a browser's request body. If notifications cannot be bound to an existing record, return an explicit rejection and investigate the binding.

The following TypeScript example is runnable with a TypeScript runner. It models the consumer after sender verification and payload normalization. Its two event kinds are internal application values, not names to paste into a bucket console. Likewise, `eventId` is an adapter contract: production integration must establish a stable identity for repeated delivery of the same event.

```ts
type Change = {
  eventId: string;
  tenantId: string;
  key: string;
  kind: "created" | "deleted";
};

type DocumentRecord = {
  tenantId: string;
  key: string;
  deleteAt: number;
  state: "awaiting-upload" | "available" | "expired" | "deleted";
};

type Outcome =
  | "applied"
  | "duplicate"
  | "unknown-document"
  | "ownership-mismatch"
  | "unsupported-event"
  | "ignored-terminal-state";

const documents = new Map<string, DocumentRecord>([
  ["doc-42", {
    tenantId: "tenant-a",
    key: "signed/tenant-a/doc-42.pdf",
    deleteAt: Date.parse("2026-12-20T00:00:00Z"),
    state: "awaiting-upload",
  }],
]);
const seen = new Set<string>();

function consume(
  documentId: string,
  event: Change,
  now: number,
): Outcome {
  const document = documents.get(documentId);
  if (!document) return "unknown-document";
  if (event.tenantId !== document.tenantId ||
      event.key !== document.key) {
    return "ownership-mismatch";
  }
  if (event.kind !== "created" && event.kind !== "deleted") {
    return "unsupported-event";
  }

  const identity = JSON.stringify([
    documentId, event.tenantId, event.key, event.kind, event.eventId,
  ]);
  if (seen.has(identity)) return "duplicate";

  let outcome: Outcome = "applied";
  if (event.kind === "deleted") {
    document.state = "deleted";
  } else if (document.state === "deleted") {
    outcome = "ignored-terminal-state";
  } else {
    document.state = now >= document.deleteAt
      ? "expired"
      : "available";
  }
  seen.add(identity);
  return outcome;
}

function mayRead(
  documentId: string,
  authenticatedTenantId: string,
  now: number,
): boolean {
  const document = documents.get(documentId);
  return document !== undefined &&
    document.tenantId === authenticatedTenantId &&
    document.state === "available" &&
    now < document.deleteAt;
}

const event: Change = {
  eventId: "change-1",
  tenantId: "tenant-a",
  key: "signed/tenant-a/doc-42.pdf",
  kind: "created",
};
const beforeDeadline = Date.parse("2026-12-19T12:00:00Z");
console.log(consume("doc-42", event, beforeDeadline)); // applied
console.log(consume("doc-42", event, beforeDeadline)); // duplicate
console.log(mayRead("doc-42", "tenant-b", beforeDeadline)); // false
console.log(mayRead(
  "doc-42", "tenant-a", Date.parse("2026-12-20T00:00:00Z"),
)); // false
```

This is intentionally a single-process demonstration. The maps disappear when the process exits. In production, persist the event identity and the document transition in the same transaction, with a uniqueness constraint on that identity, so concurrent consumers cannot both commit the same transition. Parse and validate the adapter's input before calling this typed function; TypeScript types do not validate a received payload. There is also a strict modeling choice here: an object key belongs to one document generation and is never reused. A deletion event closes that generation permanently. If your signing flow replaces objects at the same key, add a revision binding and revision-aware transitions before deployment. Otherwise, an old deletion could close a newer signed document. For a first release, assigning a fresh key to every signed artifact keeps that ambiguity out of the consumer.

## Keep delivery convenience inside the access deadline

For this workflow, access control takes priority over easy browser delivery.

The application's read decision checks the authenticated tenant and the deadline on every request, even if no deadline worker has updated the stored state yet. At exactly `deleteAt`, the example denies access. That boundary is deliberate.

A convenient download mechanism must preserve it. If you choose time-limited download links, require their expiry to fall within the document's remaining access window and verify the delivery system's actual expiration behavior. If your policy needs each read authorized against current application state, serve the bytes through that authorization path. The extra application traffic is the trade-off for keeping the decision in one place. Do not use notification arrival as the clock that decides whether a document is still readable.

CORS addresses a different boundary. MDN describes it as an HTTP-header mechanism through which a server indicates the origins from which a browser may load resources. Configure the allowed origins, methods, and headers required by your browser flow, and test preflight behavior where applicable. Successful cross-origin access does not establish that the requesting user owns the document. Keep tenant authorization in the application regardless of the CORS policy.

Deletion needs its own completion condition. In this design, a deadline worker marks the document unavailable, submits a deletion request through the storage adapter, and records a pending deletion until the adapter confirms the required removal. A notification is evidence to reconcile with that record. It is not the mechanism that schedules the deadline.

Be specific about the scope of removal. Before calling a document deleted, establish whether the configured storage behavior covers the relevant revisions and retained copies. This note cannot infer those semantics from a generic bucket notification. Write them into the deployment contract and test them against the selected backend.

## Operate explicit outcomes without creating busywork

Use the outcome to decide the next action. A committed change and a known duplicate can complete normally. An ownership mismatch or unknown document belongs in an investigation record with the event identity and internal document reference. A transient persistence failure should leave the event eligible for retry under the transport's documented acknowledgment contract. Do not disguise that failure as an ownership rejection.

Keep the logs small.

Signed document contents do not help diagnose whether a binding matched. Record the outcome, event identity, processing time, and document reference instead. Measure deadline lateness separately from notification processing time: fast event handling says little about whether the deletion worker finished its work. Reconciliation should compare pending application records with storage state through the adapter, using an interval chosen from the actual deadline policy.

Before deployment, exercise the boundary with concrete cases: tenant B targeting tenant A's key, repeated creation, deletion followed by a delayed creation, and a read at the exact deadline. Then restart the consumer between deliveries to verify persistent deduplication, and interrupt the deletion worker after it submits a request to verify recovery. Confirm that the notification rule routes a test object to the intended destination and that a rejected sender cannot reach the trusted consumer.

For a small team, keep one transition function and one internal event shape. That limits the code that must change when storage adapters change. Control operating cost by narrowing notification scope, bounding retry behavior, and avoiding document bodies in operational logs; there is no need to route this deterministic ownership decision through an LLM.

Ship only after the deployed configuration, persistent transitions, and deletion confirmation agree. The useful result is a signed document that the right tenant can read before its deadline, with an explicit explanation for every accepted or rejected storage change.

## References

The CORS discussion uses the browser behavior documented below. The event schema, state transitions, sample identifiers, and deletion workflow are proposed application design choices; their storage-specific guarantees must be verified during integration.

## Further reading

- MDN: Cross-Origin Resource Sharing (CORS): https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS
