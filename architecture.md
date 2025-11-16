# DocSorter UI‑First Architecture

## Goals
- Deliver a fluid review UI for multi-page deal packets with layered views that finance/billing teams can navigate entirely via keyboard.
- Ensure alignment with backend OCR/classification/compliance services while keeping the UI testable locally on macOS.
- Keep the document pipeline observable and resilient; favor asynchronous processing with clear status surfaced in the UI.

## User Experience & Layers
- **Layer navigation**: Left/Right switches pages in the carousel; Up/Down switches visualization layers (1: Page carousel, 2: Transcript, 3: Refined, 4: Categorization, 5: Summary). Escape or Cmd+K opens command palette/help.
- **Layer 1 — Page carousel**: Perspective carousel with the focused page at apex; nearby pages scaled down; click or arrow keys to change; scroll-wheel allowed but debounced. Thumbnail rail for quick jumps.
- **Layer 2 — Transcript**: Smooth, inertial scrolling text pane synced to page; per-line labels (e.g., `text-native`, `graphic illustration`, `graphic badge`, `graphic icon`). Keyboard Down scrolls through transcript without stutter; anchor markers map lines back to page coordinates.
- **Layer 3 — Refined**: Cleans stopwords (“the”, “and”, “i”), promotes meaningful tokens, labels digital vs. scanned text (e.g., `graphic-icon`, `digital-born`, `ocr-scanned`). Hover highlights bounding boxes on the page; keyboard Up/Down cycles highlights.
- **Layer 4 — Categorization**: Buckets content into deal concepts (e.g., `tag-and-registration`, `compliance`, `insurance`, `buyer-info`). Shows confidence and allows manual override; bulk apply to pages.
- **Layer 5 — Summary**: Brief summary per page/packet with required actions/findings; links back to specific lines/regions. Include “ready-to-fund” checklist and unresolved flags.
- **Human-in-loop**: Low confidence or conflicts route to a Review queue with quick-fix controls (relabel, recalc, approve).

## Frontend Architecture
- **Framework**: React (with Next.js or Vite), TypeScript, component library (e.g., Radix primitives + Tailwind/CSS vars). Framer Motion for the carousel and smooth transcript scroll; React Query (TanStack) for data fetching.
- **State**: Global UI state via Zustand or Redux Toolkit (layers, selection, keyboard focus); server cache via React Query; URL/state sync to support deep links (`/deal/:id?page=2&layer=3`).
- **Rendering**: 
  - Page viewer: PDF.js or custom canvas renderer; offscreen canvas for thumbnails.
  - Overlays: SVG layers for bounding boxes; CSS transforms for perspective.
  - Transcript: Virtualized list (e.g., react-virtuoso) with smooth scrolling and anchor mapping to page coordinates.
- **Keyboard system**: Centralized handler with focus trapping; conflict-free shortcuts; status HUD showing current page/layer; reversible keybinding map for macOS (⌘ modifiers) and Windows.
- **Feature flags**: Configurable per dealership for rule sets, labels, and buckets; use LaunchDarkly/Simple flags stored in config service.

## Data Contracts (UI ↔ Services)
- **Document payload** (per page): `{ pageNumber, width, height, imageUrl, ocrJsonUrl, transcript: [{text, label, bbox, lineId}], refined: [{text, label, bbox, tokenId}], categories: [{bucket, confidence, source, spans:[lineId]}], status }`
- **Packet summary**: `{ dealId, overallStatus, findings:[{type, severity, page, lineId}], missing:[...], readyToFund:boolean, updatedAt }`
- **Label taxonomy**: Provided by config service; versioned (`labelsVersion`). Include mappings for standard OCR tags and DocSorter-specific categories.
- **Events**: `ocr.completed`, `classification.completed`, `compliance.flagged`, `packet.ready`, `review.required`, `user.override`; all carry `dealId`, `page`, `version`.

## Backend/Service Topology
- **API Gateway (.NET)**: AuthZ (RBAC per dealer), session, pre-signed URLs for page images and OCR JSON; exposes Deal, Document, Findings, Category, and Summary endpoints.
- **Python ML/OCR**: Tesseract-based OCR with positional metadata (hOCR/JSON), refinement pass (stopword removal, digital-born vs. scanned detection), classifier for labels/buckets.
- **Compliance/Rules (.NET)**: Rules engine producing `findings` and `readyToFund`; versioned rules per lender/dealer/state.
- **Message broker**: RabbitMQ/Redis Streams to drive stages; orchestrator maintains per-deal state machine.
- **Storage**: Object store for originals/derivatives; Postgres for deals/docs/findings; optional search index for full-text; Redis for cache and throttling.

## Document Processing Flow
1. Upload (UI) → store raw PDF/images → emit `ingestion.received`.
2. OCR service: split pages, deskew, run Tesseract → produce page images + OCR JSON (with bounding boxes and labels) → emit `ocr.completed`.
3. Refinement: stopword filtering, digital-born vs. scanned detection, label normalization → emit `refine.completed`.
4. Classification: bucket assignment and confidence scores → emit `classification.completed`.
5. Compliance checks: apply rule engine, produce findings/summary → emit `compliance.completed` / `review.required`.
6. UI subscribes/polls: updates page/layer views, shows progress and review tasks.

## State Machine (per deal)
- States: `received → ocr → refined → classified → compliance → ready|needs_review|failed`.
- Transitions driven by broker events; idempotent handlers; retries with DLQ. UI polls `status` and listens for push (SSE/WebSocket) for low-latency updates.

## Performance & Smoothness
- Preload adjacent pages; cache rendered canvases per page; throttle carousel transitions.
- Transcript virtualized list; anchor scroll uses requestAnimationFrame for smoothness; avoid layout thrash by precomputing heights.
- Batching updates from React Query to prevent reflow; use web workers for heavy diffing/mapping.

## Accessibility & UX Quality
- WCAG AA: proper roles (`list`, `tabpanel`, `carousel` ARIA), focus-visible, logical tab order.
- Keyboard-first: full feature parity without mouse; screen-reader labels for layer names and current page/layer status.
- Color/system prefs: support reduced motion; allow turning off perspective effects.

## Observability
- Correlation ids `dealId:page` on every request.
- Metrics: per-stage latency, OCR confidence distribution, scroll/render FPS, classification confidence, rule failure rate.
- Structured logs from UI (sampled) for key interactions (layer switch, override).

## macOS Developer Experience
- Run locally via `npm run dev` (Vite/Next); ensure PDF.js builds with ARM64; use CanvasKit fallback disabled on Intel if needed.
- Use Playwright for headless UI tests (works on macOS); map ⇧/⌘ shortcuts; include storybook for layered components.
- Provide `make dev` that boots API mock (MSW) so UI can run without backend; mock OCR payloads to test layers and keyboard flows.

## Testing Strategy
- Unit: label mapping, bucket assignment display, keyboard handler, stopword highlighting.
- Integration/UI: carousel smoothness, transcript scrolling, layer switching, highlight-to-page sync, summary links.
- Contract: OpenAPI/JSON schema for document payloads; Pact or schema validation in CI against mocks.
- Performance: Lighthouse/React Profiler for scroll jank; threshold FPS ≥ 55 on macOS laptops.

## Security & Compliance
- Auth via gateway; signed URLs time-limited for page assets; PII redaction in logs; no OCR JSON in client logs.
- Tenant isolation: dealerId scoped queries; feature flags gated per tenant.
- Audit user overrides and exports; WORM/object versioning for originals.

## Open Questions
- Final choice: Next.js (SSR/routing) vs. Vite (SPA) based on deployment.
- Preferred broker (RabbitMQ vs. Redis Streams) and push channel to UI (SSE/WebSocket).
- Target label taxonomy and bucket list per dealership/lender.
