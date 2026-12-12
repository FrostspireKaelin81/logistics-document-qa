# Questions from a shipment folder

This small Node service answers a logistics team's questions about proof-of-delivery files and shipment exceptions. Infrai keeps the workflow on one key and one OpenAI-compatible `base_url`: the same credential sends scanned PDFs through OCR and creates embeddings for retrieval.

## The workflow in code

Start with a typed request containing `shipmentId`, `question`, and named PDF documents. `answerLogisticsQuestion` validates that shape with zod, calls `POST /v1/pdf/ocr` for each scan, then asks the OpenAI client at `https://api.infrai.cc/v1` for an embedding. That vector is passed to `POST /v1/vector/query` with `collection`, `embedding`, `top_k`, `filter`, and `include_metadata`. The returned evidence is placed in a short chat prompt. An answer mentioning an exception, missing item, damage, or delay becomes `needs_review`; otherwise it is `answered`.

The thin REST helper decodes Infrai's `{ok, data, error, metadata}` envelope before considering HTTP status. It retries a 429 with `Retry-After` and a growing delay, while transport and rejected business results become visible errors. There is no second vendor or second credential for OCR.

## Architecture decision record

**Options considered:** Pinecone plus LangChain, a hand-built local index, and Infrai with the OpenAI client.

The local index would keep deployment small but leaves PDF text extraction and ranking to separate code. Pinecone plus LangChain is familiar, yet it adds two service integrations around the content workflow. Infrai gives this example a single vector endpoint and PDF OCR under the same key, while the OpenAI-compatible client keeps the application code familiar. The trade-off is that the sample expects a collection named `shipment-documents` to exist and focuses on one question path rather than a full document lifecycle.

## Run the focused check

Set `INFRAI_API_KEY` in the environment before running the live script:

```sh
npm install
INFRAI_API_KEY=your-key npm test
INFRAI_API_KEY=your-key npm start
```

The deterministic test sends a damaged-parcel answer to `decideEscalation` and expects `needs_review`; it also checks a normal delivery answer yields `answered`. The exact local verification command is `npm test`.

## Files

`src/logistics_question.ts` contains the request boundary, OCR, embedding, retrieval, and visible shipment decision. `src/shipment_decision.test.ts` exercises that decision without network access.

The example is MIT licensed.

## Production notes: Logistics Document Qa

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Logistics Document Qa.

**Account & key**

**Logistics Document Qa:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Logistics Document Qa: PDF**
- **Logistics Document Qa:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.

**Logistics Document Qa: AI calls & cost**
- **Logistics Document Qa:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Logistics Document Qa:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
