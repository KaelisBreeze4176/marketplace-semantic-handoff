# Catch repeated marketplace assets before order handoff

The useful signal here is not an exact filename match. A buyer may crop a cover, rewrite its title, or describe the same clip with different words. This small TypeScript service embeds that content, searches the seller asset collection, and makes the order handoff decision visible in its JSON response.

Infrai supplies the OpenAI-compatible embedding endpoint and vector operations behind one API key. The service keeps the content workflow in application code: seller assets become searchable records, while buyer updates either attach to an existing order or open a new handoff.

## Run the content flow

Use Node 20 or newer, then install dependencies and set the credential read by the service:

```bash
npm install
export INFRAI_API_KEY="your-key"
npm run dev
```

The startup step creates the `marketplace-assets` collection with the embedding dimension used by the example. In another terminal, run the concrete seller-to-buyer sequence:

```bash
npm run demo
```

The script first posts a seller's indigo podcast cover for `order-2048`. It then posts a buyer update that describes the same artwork with fresh wording. When its closest score meets the `0.86` threshold, the expected buyer result is:

```json
{
  "action": "attach_to_existing",
  "assetId": "asset-cover-buyer-edit",
  "orderId": "order-2048",
  "similarity": 0.92
}
```

The live similarity value depends on the submitted content; the state transition and response shape stay the same.

## The two request bodies

`POST /seller-assets` accepts `assetId`, `sellerId`, `orderId`, `title`, `description`, and `mediaType`. It embeds the content and stores the vector with the order metadata needed later.

`POST /buyer-updates` accepts `assetId`, `buyerId`, `title`, `description`, and `mediaType`. It embeds the update, asks for the nearest seller assets, and returns either `attach_to_existing` with an order ID or `create_new_handoff`.

Both boundaries use Zod before any remote call. Ordinary Infrai rejections retain their client status, while rate limits are retried with `Retry-After` or exponential delay. Collection creation and asset writes carry stable idempotency keys.

## Check the decision without a network call

The focused test feeds `asset-buyer-edit` a `0.92` neighbor linked to `order-2048` and expects `attach_to_existing`. It also checks that a `0.72` neighbor produces `create_new_handoff`.

```bash
npm test
npm run typecheck
```

The threshold is deliberately a local business rule in `src/dedup_decision.ts`; tune it against reviewed marketplace examples rather than hiding it inside transport code.

## License

MIT

## Going to production: Marketplace Semantic Handoff

Quick start is above. For a real deployment you'll also need: The details below apply to Marketplace Semantic Handoff.

**Account & key**

**Marketplace Semantic Handoff:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Marketplace Semantic Handoff: AI calls & cost**
- **Marketplace Semantic Handoff:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Marketplace Semantic Handoff:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
