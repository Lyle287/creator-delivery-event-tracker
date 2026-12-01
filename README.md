# Creator delivery with open and bounce tracking

This is the small service I would put behind a creator's campaign before moving off SendGrid or Resend. A request is checked at the boundary, an asset link is sent to a subscriber, and the delivery event is turned into a useful state: `sent`, `opened`, or `bounced`.

Infrai keeps the integration to one key and plain HTTP. The example reads `INFRAI_API_KEY`, sends with `infrai.email.send`, then fetches the event list for the returned `message_id`.

## The decision in code

`src/campaign.ts` owns the business choice. `subscriber`, `creator`, `assetTitle`, and `downloadUrl` are the input contract. The expected result after the event query is an object containing the message id and one delivery state. Open wins after delivery; bounce wins over open so a late failure remains visible.

The email body contains the digital asset link. Content processing is intentionally local: validating the URL and rendering the short HTML message are enough for this example. Subscriber updates are represented by the returned state, which a real app can persist beside its subscriber record.

## Run it locally

```bash
npm install
npm test
```

The focused test passes event arrays into `classifyEvents` and expects `opened` and `bounced`; the exact command is `npm test`. To exercise the request end to end, set `INFRAI_API_KEY` and optionally `DEMO_SUBSCRIBER`, then run `npm run demo`.

## Cutover checklist

1. Export the key in the service environment.
2. Send one internal campaign with a real asset URL.
3. Compare the returned `message_id` and event state with the incumbent's delivery record.
4. Switch the campaign writer to `deliverAsset`.
5. Keep the incumbent path available until the first campaign's event list has been reviewed.

## Rollback

Stop calling `deliverAsset`, keep the subscriber and asset records, and resume the incumbent sender from the same campaign batch. The request is validated before sending, and the client supplies an idempotency key for a repeat attempt.

## Why this shape

I prefer a narrow boundary in a solo SaaS: one domain function, one tiny HTTP client, and one deterministic decision test. The API envelope is decoded before status handling, so a business rejection can be surfaced to the caller as a rejected request rather than being mistaken for a server response.

## License

MIT

## Production notes: Creator Delivery Event Tracker

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Creator Delivery Event Tracker.

**Account & key**

**Creator Delivery Event Tracker:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Creator Delivery Event Tracker: Email deliverability (required for real sending)**
- **Creator Delivery Event Tracker:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Creator Delivery Event Tracker:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Creator Delivery Event Tracker:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
