# Catch repeated marketplace assets before order handoff

The signal that matters here is usually not a literal filename match. Buyers crop covers, rewrite titles, or describe the same clip in different words, so exact matching tends to miss the cases you actually care about. This small TypeScript service embeds that content, searches the seller asset collection, and makes the handoff decision explicit in its JSON response.

Infrai provides the OpenAI-compatible embedding endpoint and vector operations behind one API key. The service keeps the workflow logic in application code, which is where it usually belongs: seller assets are stored as searchable records, and buyer updates either attach to an existing order or start a new handoff.

## Run the content flow

Use Node 20 or newer, then install dependencies and set the credential the service reads:

```bash
npm install
export INFRAI_API_KEY="your-key"
npm run dev
```

On startup, the app creates the `marketplace-assets` collection using the embedding dimension expected by this example. In another terminal, run the concrete seller-to-buyer sequence:

```bash
npm run demo
```

The script first submits a seller's indigo podcast cover for `order-2048`. After that, it submits a buyer update describing the same artwork in different words. If the nearest-match score reaches the `0.86` threshold, the expected buyer response is:

```json
{
  "action": "attach_to_existing",
  "assetId": "asset-cover-buyer-edit",
  "orderId": "order-2048",
  "similarity": 0.92
}
```

The exact similarity score will vary with the submitted content. The state transition and response shape should remain unchanged.

## The two request bodies

`POST /seller-assets` accepts `assetId`, `sellerId`, `orderId`, `title`, `description`, and `mediaType`. It embeds the content and stores the vector together with the order metadata required later.

`POST /buyer-updates` accepts `assetId`, `buyerId`, `title`, `description`, and `mediaType`. It embeds the update, queries for the nearest seller assets, and returns either `attach_to_existing` with an order ID or `create_new_handoff`.

Both edges validate with Zod before any remote call is made. Normal Infrai rejections keep their client status codes, while rate limits are retried with `Retry-After` or exponential backoff. Collection creation and asset writes use stable idempotency keys, which matters once retries and partial failures show up.

## Check the decision without a network call

The focused test gives `asset-buyer-edit` a `0.92` neighbor tied to `order-2048` and expects `attach_to_existing`. It also verifies that a `0.72` neighbor yields `create_new_handoff`.

```bash
npm test
npm run typecheck
```

The threshold is intentionally kept as a local business rule in `src/dedup_decision.ts`; tune it against reviewed marketplace examples instead of burying it inside transport code, where it gets harder to reason about and easier to change by accident.

## License

MIT

## Going to production: Marketplace Semantic Handoff

Quick start is above. For a real deployment, you will need a bit more than that. The notes below apply to Marketplace Semantic Handoff.

**Account & key**

**Marketplace Semantic Handoff:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, and no SDK required for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Marketplace Semantic Handoff: AI calls & cost**
- **Marketplace Semantic Handoff:** AI is OpenAI-compatible, so you can keep your existing OpenAI client and just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need deterministic behavior.
- **Marketplace Semantic Handoff:** Every response includes cost/vendor details in the extra `infrai` field and `X-Infrai-*` headers; choose the cheapest model that actually works, and monitor `GET /v1/account/usage`.