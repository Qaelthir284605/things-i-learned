# SMS OTP Status Polling Explained — Storefront Login UX Without Webhooks

TL;DR: For a storefront that must show an auditable compliance notice, SMS OTP delivery-status polling can replace webhooks when the status API is the only dependable read path. Poll a short-lived record, stop on a terminal state or deadline, and keep the audit event separate from the customer-facing timer. The design trades immediacy and some carrier detail for a simpler deployment.

## Separate the notice receipt from the login result

An OTP login has two different clocks. The first is the shopper's wait for a text. The second is the business's need to prove what it sent, when it sent it, and what the delivery system reported. Treating them as one clock creates bad UX and weak evidence. A green “sent” response proves an enqueue operation; it does not prove handset arrival.

For an e-commerce compliance notice, use a delivery record keyed by a random challenge ID. It contains a protected destination reference, template version, consent reference, creation time, expiry, and the provider's latest status. The login service reads that record through a polling worker. The browser never receives the provider credential. Record notice delivery separately from the OTP: a login-text receipt does not establish that the compliance notice reached the customer.

The example schedules five attempts: immediately, then after waits of 2, 4, 8, and 16 seconds. That is 30 seconds of waiting plus request and audit-write time; it is not a hard deadline. Production needs request timeouts and a separate elapsed-time budget. These are illustrative policy choices, not carrier latency claims. The OTP expires independently, and requesting a new code creates a new challenge rather than extending the old one.

## Exercise the observation loop with a terminal-state fixture

The example below uses generic interfaces so the state machine can sit over any SMS status API. It records every observed state, including repeated states, because an auditor may need to distinguish “still queued” from “the worker stopped running.”

```ts
type DeliveryState = "queued" | "sent" | "delivered" | "failed" | "expired";

type DeliveryEvent = {
  challengeId: string;
  state: DeliveryState;
  observedAt: string;
  source: "status-api" | "timeout";
};

interface StatusReader {
  read(challengeId: string): Promise<DeliveryState>;
}

const delaysMs = [0, 2_000, 4_000, 8_000, 16_000];

export async function observeDelivery(
  challengeId: string,
  reader: StatusReader,
  append: (event: DeliveryEvent) => Promise<void>,
): Promise<DeliveryState> {
  let last: DeliveryState = "queued";

  for (const delay of delaysMs) {
    if (delay > 0) await new Promise((resolve) => setTimeout(resolve, delay));
    const state = await reader.read(challengeId);
    last = state;
    await append({
      challengeId,
      state,
      observedAt: new Date().toISOString(),
      source: "status-api",
    });
    if (state === "delivered" || state === "failed" || state === "expired") return state;
  }

  await append({
    challengeId,
    state: last,
    observedAt: new Date().toISOString(),
    source: "timeout",
  });
  return last;
}

export async function runFixture(): Promise<DeliveryEvent[]> {
  const events: DeliveryEvent[] = [];
  const result = await observeDelivery(
    "storefront-notice-test",
    { read: async () => "delivered" },
    async (event) => { events.push(event); },
  );
  if (result !== "delivered" || events.length !== 1) {
    throw new Error("Terminal-state fixture failed");
  }
  return events;
}
```

Calling `runFixture()` exercises the immediate terminal-state path without waiting. It makes no network request and returns one audit event. Add injected clocks and controlled promises for the slow paths before using this as a production worker; this minimal loop propagates read or append errors, so a supervisor must preserve the challenge and schedule recovery. Don't interpret an exception as a delivery failure.

A timeout is an observation boundary, not a fabricated failure. The UI can say “We are still waiting for delivery confirmation” while the login flow offers a new code or another factor. The audit log can retain the final observed state and the reason polling ended. Never let a client retry loop write directly to that log; otherwise a refresh can manufacture duplicate evidence. That is the boundary.

## Replay an out-of-order text before deployment

Polling adds delay and read traffic.

A status can change between two reads, and a carrier may expose only coarse states. Consider a test case in which a worker sees `delivered`, the browser times out, and the shopper requests a second code. A new challenge must not silently extend the validity of the old challenge. Verification needs its own single-use check and attempt limit, independent of the delivery observation. The same rule applies if the first text arrives after the second one: delivery order cannot determine which challenge the server accepts, and a delivery receipt must never authorize the login. That test is worth keeping beside the status fixture because it crosses the boundary between a communications worker and an authentication service, where a successful send can otherwise be mistaken for successful verification.

Rate limits need a budget at three layers: per challenge, per account, and per source address. Add jitter when many challenges start together; a fixed schedule can create a thundering herd at every two-second boundary. Store the last successful read so a temporary status outage does not erase evidence, and attach a correlation ID to the send request, each status read, and the final login decision.

The compliance notice itself should be rendered from the same template version recorded with the challenge. Keep the notice, consent reference, and delivery events under a retention policy that matches the business's legal advice. US and EU traffic can follow the same state machine, but consent wording, access requests, and retention controls should be reviewed separately for the jurisdictions in which the storefront operates.

A webhook is attractive when a provider can deliver authenticated, ordered events and the team can operate a public endpoint. It reduces read traffic and can improve freshness, but it introduces signature verification, replay handling, endpoint availability, and event-ordering work. Polling keeps the trust boundary inside an outbound worker and is easier to run in a private network.

The decision rule is operational: choose polling when a 30-second confirmation window is acceptable and the status endpoint has a documented retention period. Choose event delivery when the product needs sub-second updates and the team can monitor a callback endpoint. Polling is a poor fit for a live support console that needs instant state changes; the extra reads and stale windows become visible. In either case, test the awkward paths: delayed delivery, duplicate events, an expired code, a revoked consent record, and a user who opens two login tabs.

Before shipping, verify that the worker stops at a terminal state, that an expired challenge cannot be verified, and that every audit row has a server timestamp. Alert on rising timeout rates rather than on a single slow text. A small replay fixture with five recorded status sequences is more useful than a dashboard full of averages. Small detail. It catches ordering bugs early.

## Should SMS OTP delivery status use polling when webhooks are unavailable?

Yes, when the business can tolerate a bounded confirmation window and can state the limitation plainly. Polling cannot recover a carrier event that the status API never exposes, and it cannot prove that a handset displayed the message. It can still produce a consistent server-side record of what was observed, which is the evidence a compliance review can actually inspect.

Keep the browser out of this loop.

That separation makes incident review less ambiguous: the customer can see a waiting message while the worker records each server-side observation, and a later reviewer can distinguish a missing callback from an expired challenge without trusting browser logs.

## Further reading

References for security controls, message-classification scope, timestamps, and HTTP responses follow. The polling intervals above are example configuration, not measurements from these sources. The CAN-SPAM guide addresses commercial email; it does not establish SMS consent rules or make a login receipt proof of compliance.

- https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html
- https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business
- https://www.rfc-editor.org/rfc/rfc3339
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Status
