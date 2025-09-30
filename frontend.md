# Frontend Specification (Next.js 15)

## Goals
- Deliver RabbitHole session UX with tree navigation, hotspot overlays, and dual search flows.
- Replace Supabase auth/data dependencies with BetterAuth + REST API fetches.
- Deploy on Cloudflare Pages using `@cloudflare/next-on-pages` adapter.

## Tech Stack
- Next.js 15 (App Router) + React 19
- TypeScript, Tailwind CSS, Framer Motion (reuse existing animation patterns)
- TanStack Query for data fetching/caching
- Zustand or Context + reducers for local session state
- BetterAuth SDK for auth (`@better-auth/next`)
- `@cloudflare/next-on-pages` for Cloudflare deployment

## App Structure
```
src/
  app/
    layout.tsx
    page.tsx (landing)
    sessions/
      [sessionId]/
        page.tsx            # main session experience
        hotspots.tsx        # server route for incremental fetching (optional)
    api/                    # BetterAuth handlers, webhooks
  components/
    SessionCanvas/
      index.tsx
      NodeCard.tsx
      TreeView.tsx
      HotspotOverlay.tsx
    SearchBar/
      GlobalSearch.tsx
      SessionSearch.tsx
    Auth/
      LoginModal.tsx (reuse design)
  hooks/
    useSessionTree.ts
    useHotspots.ts
    useTaskStatus.ts (subscribe to task queue events)
  lib/
    api-client.ts (fetch wrapper)
    auth.ts (BetterAuth client config)
    tree-utils.ts
  providers/
    AuthProvider.tsx (new BetterAuth context)
    QueryProvider.tsx
```

## Key Experience Flows

### 1. Start a RabbitHole
- Global search bar on landing page and app header.
- `onSubmit`: call `POST /api/v2/sessions` (optionally include initial question) and redirect to new session page.
- Show loading state tied to task queue event.

### 2. Session Page Layout
- **Left Panel**: Tree view (ReactFlow or custom) showing nodes with parent/child relationships, using `session_nodes` data.
- **Center Panel**: Active node hero image, title (question), answer content rendered with citation markers.
- **Right Panel**: Hotspot list + suggestions, history of highlights, metadata.
- Bottom: Session-specific search bar to add follow-up question to selected node.

### 3. Hotspot Interaction
- `HotspotOverlay` receives spans from `useHotspots(nodeId)`.
- Hover: show tooltip with concept label and short description.
- Click: call `GET /hotspots/{hotspotId}` (cached suggestions). Display menu with recommended follow-up queries.
- Selecting suggestion triggers `POST /nodes` with `origin_hotspot_id` and prefilled question text.

### 4. Highlight → Ask
- Rich text renderer allows text selection; context menu offers “Ask about this”.
- On submit: send highlight selection to `POST /nodes` (with highlight payload) and create annotation record.

### 5. Task Status Updates
- Use SSE/WebSocket (if preserved) or polling via `/tasks/{taskId}` endpoint to update node status.
- `useTaskStatus` subscribes, updates local state when node becomes `complete`.

### 6. History Page
- Replace Supabase `useHistory` hook with `GET /history` call.
- Display sessions grouped by recency, include counts of nodes/branches.

### 7. Knowledge Graph View
- Reuse visual blueprint from existing app but fetch from new `GET /knowledge-graph` endpoint.
- Render using D3/Graph libraries (non-Sigma) with filters for concept types.

## Auth Flow
- BetterAuth Next integration: server-side `app/api/auth/[betterauth]/route.ts` handles callbacks.
- Client `AuthProvider` exposes `useAuth` with `user`, `token`, `signIn`, `signOut` mirroring current API but hitting BetterAuth endpoints.
- Attach access token to API requests via `Authorization: Bearer` header (fetch wrapper).

## API Client
- `api-client.ts` exports typed functions (generated via OpenAPI or handcrafted) for sessions, nodes, hotspots.
- Hook wrappers (`useSessionTree`, `useHotspots`) encapsulate caching/invalidation.

## Styling & Accessibility
- Continue Tailwind utility approach; reorganize classnames using `clsx`/`cva` utilities.
- Ensure hotspots are keyboard-focusable (tab reveals suggestions).
- Provide accessible labels for hero images and citations.

## Deployment
- Build pipeline uses `npx @cloudflare/next-on-pages build` with env bindings for API base URL, BetterAuth keys.
- Preview deployments via Cloudflare Pages preview branches.
- Use Edge middleware if needed for auth gating.

## Testing
- Unit tests for hooks/components using Vitest/React Testing Library.
- Playwright E2E (later) to validate full RabbitHole flow (start session → follow hotspot → branch tree).
- Snapshot tests for tree rendering to catch layout regressions.

## Legacy Clean-up
- Remove `src/lib/supabase.ts`, `AuthContext.tsx`, and hooks referencing Supabase tables.
- Migrate existing components (`Canvas`, `HistoryContextModal`, etc.) by replacing data sources with new API calls while retaining visuals where possible.
