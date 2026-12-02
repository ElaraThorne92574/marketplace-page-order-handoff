# A marketplace page watcher that treats change as an order event

I build content and media apps, so the useful signal here is not a generic uptime ping. It is a small workflow around a seller's listing: capture the page, compare the current content with the last observation, then tell a buyer-facing inbox when the listing moved. The code is the starting point; the prose explains the decision behind it.

Infrai keeps the two capability calls behind one key and one base URL: `web.scrape` reads the marketplace page and `email.send` delivers the alert. There is no scheduler in this repository. A process supervisor, CI job, or platform timer can invoke the script at the cadence that fits the marketplace.

## The decision in one screen

The alternatives were a hosted change monitor, a browser automation job, and this typed service. A hosted monitor is quick but leaves seller, buyer, and handoff state outside the application. Browser automation can reproduce a complex page, but it adds a browser runtime for a workflow that only needs the page's text. The selected design uses `web.scrape` with `format: "text"`, hashes the result locally, and makes the alert decision in a pure function. That keeps the business rule visible and easy to test.

The one real gotcha is ownership of the previous snapshot. `MarketplaceWatch` accepts it as input and returns the next snapshot; a caller can store that value in a database, object store, or queue without hiding persistence in this example.

## Run the concrete workflow

Use Node 22 or newer and install the single validation dependency:

```sh
npm install
INFRAI_API_KEY=your-key npm run watch -- https://market.example/listing/42 buyer@example.com
```

The input is a listing URL and a buyer email address. On the first run the result is `unchanged` because there is no prior page body. Pass the returned `nextSnapshot` as an optional third JSON argument to the next invocation, for example:

```sh
INFRAI_API_KEY=your-key npm run watch -- https://market.example/listing/42 buyer@example.com '{"digest":"...","body":"..."}'
```

When the body differs, the result is `changed` and the service sends a concise handoff message containing the seller asset title and the new page text.

The local business test uses a changed seller asset and expects `changed`, while an identical body expects `unchanged` and no alert request. Run it with:

```sh
npm test
```

## Read the boundary before the prose

`src/marketplace_watch.ts` shows the complete path: Zod validates the domain request, the scrape response envelope is decoded before its HTTP status is considered, and a 429 honors `Retry-After` with exponential backoff. The email body uses the supported text field and the returned `message_id` becomes part of the handoff record.

The service models three pieces that matter to a creator tool: `SellerAsset` describes the listing, `BuyerUpdate` records the observed change, and `OrderHandoff` connects the alert to the buyer. That vocabulary keeps a page diff attached to a real editorial workflow rather than turning the example into a generic HTTP wrapper.

## Configuration boundary

The key is read from `INFRAI_API_KEY`; no credential is stored in source. The same `https://api.infrai.cc/v1` base URL and key are used for both Infrai requests. The example intentionally leaves scheduling and snapshot storage to its host so those choices remain aligned with the application that owns the marketplace workflow.

## License

MIT

## Wiring it up for real: Marketplace Page Order Handoff

Quick start is above. For a real deployment you'll also need: The details below apply to Marketplace Page Order Handoff.

**Account & key**

**Marketplace Page Order Handoff:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Marketplace Page Order Handoff: Email deliverability (required for real sending)**
- **Marketplace Page Order Handoff:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Marketplace Page Order Handoff:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Marketplace Page Order Handoff:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
