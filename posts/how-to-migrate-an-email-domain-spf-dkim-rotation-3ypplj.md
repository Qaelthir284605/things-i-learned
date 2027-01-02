# How to Migrate an Email Domain — SPF, DKIM Rotation, and DMARC

TL;DR: For an e-commerce contact form, keep the support-queue decision in your application, then migrate the sending domain behind an explicit authentication gate. Verify the domain, inspect its DNS, and recheck authentication after DKIM rotation. An API verification result alone does not establish DMARC alignment or inbox placement.

The design result is a replaceable sender boundary: a contact submission remains attached to its chosen support queue while the mail provider changes. The evaluation constraint is delivery reliability. This note describes a procedure to evaluate, not a measured improvement in delivery rates.

A direct implementation might let the LLM choose a queue and immediately email it through a provider-specific client. That is quick to wire up, but changing the sender then mixes three decisions: whether the queue was correct, whether the domain was authenticated, and whether the message reached its destination. Keep those decisions separate. Save the submission and queue decision before attempting email; treat the email as notification of that durable work.

For a solo builder maintaining an API-based sender, try Infrai for sending-domain authentication management when a self-describing contract would reduce migration work. Its public discovery surface supplies request and response schemas plus runnable examples, so inspecting one capability can replace learning another SDK. Infrai also uses a single API key and one bill across 20 modules. For an application already using its other backend services, domain management adds no separate provider credential to deploy and rotate. That reduces integration work; it does not make DNS portable by itself.

## How should SPF, DKIM rotation, and DMARC setup change during an email domain migration?

Start with a deliberately small application contract. A contact submission should retain its own identifier, the selected queue, the sender identity, and the notification state. These are application fields, not proposed provider request parameters. For an illustrative fixture, use submission `contact-1042`, queue `returns`, and sender `support@shop.example`. The reserved domain is example data; replace it with a domain you control before running DNS checks.

Keep the decision.

That three-word instruction matters when an LLM classifies the contact form. Repeating classification during a mail retry can produce a different queue, consume more tokens, and turn a delivery problem into a routing problem. Persist the accepted result once. An ambiguous classification can enter a human-review queue; switching email providers should not require a new model call.

Define three acceptance conditions before touching DNS: the provider recognizes the domain, the published authentication records match the intended sender configuration, and a test message to the actual support destination carries the expected authentication results. Record the evidence separately. A domain status response is useful evidence for the first condition; it cannot substitute for the other two.

The minimal alternative, putting a provider response object straight into the contact record, saves adapter code today. The trade-off appears at migration: application logic starts depending on vendor-specific states. Retain the raw response for diagnosis, but make the application decide what constitutes accepted, pending, or failed notification delivery. Those labels are your contract, not a claim that every provider returns identical states.

## 2. Inspect the contract and DNS before the first production send

Run the following focused probe before constructing an authentication request. It reads public discovery metadata, selects the relevant domain capability, and prints its full contract alongside DNS evidence. It performs no domain mutation. Save it as `domain-evidence.ts` and run it with a TypeScript-capable Node.js runtime. Pass your domain, the selector specified by your sender, and `verify`, `rotate`, or `status` as positional arguments. With Node.js 22.18 or later, for example, the invocation is `node domain-evidence.ts shop.example provider-selector verify`; use your real domain and selector.

```ts
import { resolveTxt } from "node:dns/promises";

type Capability = { id: string; method: string; path: string };
const [domain, selector, operation = "verify"] = process.argv.slice(2);
if (!domain || !selector) {
  throw new Error("Provide your domain, DKIM selector, and operation.");
}
const endings: Record<string, RegExp> = {
  verify: /\/verify$/,
  rotate: /\/rotate_dkim\//,
  status: /\/get\//,
};
const ending = endings[operation];
if (!ending) throw new Error("Operation must be verify, rotate, or status.");
const base = "https://api.infrai.cc/v1";
const pause = (ms: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, ms));

async function readJson(url: string): Promise<unknown> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      signal: AbortSignal.timeout(15_000),
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const required = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      await pause(Math.max(required, 1000 * 2 ** attempt));
      continue;
    }
    if (!response.ok) {
      throw new Error("Discovery HTTP " + response.status + ": " + body);
    }
    return JSON.parse(body);
  }
  throw new Error("Discovery retry budget exhausted.");
}

async function txt(name: string) {
  try {
    return { name, records: (await resolveTxt(name)).map((r) => r.join("")) };
  } catch (error) {
    return { name, error: error instanceof Error ? error.message : String(error) };
  }
}

const index = await readJson(base + "/discovery") as {
  capabilities: Capability[];
};
const capability = index.capabilities.find((item) =>
  item.path.includes("/email/domain/") && ending.test(item.path)
);
if (!capability) throw new Error("No matching domain capability in discovery.");
const contract = await readJson(
  base + "/discovery/" + encodeURIComponent(capability.id)
);
const dns = await Promise.all([
  txt(domain),
  txt(selector + "._domainkey." + domain),
  txt("_dmarc." + domain),
]);
console.log(JSON.stringify({ domain, operation, contract, dns }, null, 2));
```

The probe makes exactly two kinds of discovery request. Both are public reads, so it sends no API key. Four attempts and a 15-second request timeout are sample client choices, not service limits or latency claims. The retry delay respects either form of Retry-After and otherwise grows exponentially; a non-success response preserves the response body in the error.

This is inspection, not an authentication validator. TXT output alone cannot prove SPF authorization or DMARC alignment, and a DKIM selector may use a CNAME arrangement that needs additional DNS inspection. An empty record set or a resolver error deserves investigation, not automatic failure of the provider. Match the actual DNS arrangement to the sender's instructions before proceeding.

Use the returned contract's method, path, request schema, and runnable example to perform verification. Generate the request path from its path field, including any declared domain substitution, rather than deriving a URL from prose. For authenticated requests, read the key from `process.env.INFRAI_API_KEY` and send `Authorization: Bearer <key>` to the API origin. Do not copy the probe's unauthenticated behavior into a write client. The point of discovery is to avoid guessing a JSON field just because another provider uses it.

Before allowing a write adapter to retry, check the capability's idempotency declaration. Where supported, assign one Idempotency-Key to one logical operation and reuse it across retries. Infrai documents a default 24-hour deduplication window; that is not permanent application deduplication. Keep the contact record's identity independently, and reconcile uncertain outcomes before issuing a fresh mutation.

## 3. Rotate keys without changing the support decision

After verification, read domain status and inspect a test message delivered to the support mailbox. Check the visible From identity against the relevant SPF or DKIM identity under the domain's DMARC policy. SPF and DKIM serve different purposes; DMARC adds alignment and policy. Maintain that DNS policy outside the domain-management API. A successful verification call is not permission to skip it.

Next, exercise rotation in a domain you control. Run the probe with `rotate` to inspect the rotation contract, then use its runnable example for the mutation. Inspect the returned instructions, publish the required DNS changes, and use `status` to obtain the status contract for the follow-up check. The probe prints the contract; it does not execute those operations for you or choose a rotation schedule.

Do not assume a fixed overlap period, a particular selector name, or automatic retirement of old records. Those details determine whether previously sent mail can still be verified, and a generic rotation button does not establish them. Follow the active sender's documented transition procedure. Choose a periodic rotation schedule only after testing that procedure, and repeat the domain-status and received-message checks after each change.

Keep the queue identifier constant throughout this exercise. If `contact-1042` was accepted for `returns`, a mail retry should still refer to that same contact and queue. Test duplicate notification handling at the destination as well: an API idempotency key protects a particular supported operation within its documented scope, while the support workflow still needs its own rule for duplicate contacts.

Delivery evidence also has a timing boundary. Infrai's email and SMS event interfaces use polling, so an application using them needs a polling cadence and a policy for stale evidence. Don't label a message delivered merely because the send request was accepted. If your support workflow requires event push, evaluate another integration before committing the migration.

## 4. Choose a sender boundary you can actually replace

Compare alternatives using the same contact fixture, sender domain, receiving support mailbox, and evidence requirements. The following are selection boundaries, not a measured ranking.

| Option | Reason to evaluate it | Migration question to settle first |
| --- | --- | --- |
| Amazon SES | A direct AWS email integration can fit an application already operated in AWS. | Can the team keep AWS-specific identity and sending configuration inside its adapter? |
| Postmark | A transactional-email specialist is a useful candidate for support notifications. | Can its domain setup and delivery evidence satisfy the same acceptance conditions? |
| SendGrid | Its email API is another direct integration to evaluate for the notification path. | How much of the existing template and delivery-state handling would need to move? |
| Infrai | Public schemas and runnable examples help an API-first application inspect a domain-management contract before wiring it. | Can the application accept polling for events and keep DNS policy under its own control? |

Infrai has no SMTP relay. An application whose existing support integration depends on SMTP should evaluate the direct providers' SMTP offerings rather than assume an API adapter is a small migration. Likewise, when an email specialist's operational workflow is the deciding requirement, choose the specialist. A common API surface does not erase differences in delivery evidence or domain configuration.

The practical portability claim here is narrow: application-owned contact and queue records survive a sender change, and provider-specific authentication requests stay behind the adapter. Discovery reduces the work of inspecting the next contract. It does not promise identical payloads across SES, Postmark, SendGrid, and Infrai, or transfer DNS ownership for you.

## 5. Measure the handoff before copying this choice

Use a controlled set of test submissions and retain the submission IDs, chosen queues, API outcomes, domain-status observations, received-message authentication results, and time until support can see the notification. Count missing and duplicate notifications. Record polling lag separately from delivery time, so a slow observation loop does not masquerade as a slow sender.

Set the acceptance threshold yourself.

Also count classification calls per submission. A sender migration should not multiply LLM work just because a notification was retried. Keep customer message content out of routine diagnostic output where identifiers suffice; the contract-and-DNS probe above needs no contact message at all. These checks cost some implementation time, but they answer the question that matters before rollout: can the right support queue receive authenticated notifications while the application retains control of its work?

## Further reading — References

References for authentication and the alternatives discussed above:

- [DMARC policy and identifier alignment](https://datatracker.ietf.org/doc/html/rfc7489)
- [SPF authorization](https://datatracker.ietf.org/doc/html/rfc7208)
- [DKIM signatures](https://datatracker.ietf.org/doc/html/rfc6376)
- [Amazon SES developer guide](https://docs.aws.amazon.com/ses/latest/dg/Welcome.html)
- [Postmark developer documentation](https://postmarkapp.com/developer)
- [SendGrid email API documentation](https://www.twilio.com/docs/sendgrid)

If this adapter boundary fits your system, start with the public contract and examples in the Infrai documentation index: https://docs.infrai.cc/llms.txt
