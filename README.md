# Annotation Activity Console

An operations dashboard built with Next.js (App Router), React 18, Redux Toolkit, Tailwind CSS, and TypeScript. It displays a real-time event feed of tasks being annotated, updates task structures dynamically using WebSockets, streams summaries via SSE securely, and caches dashboard content in IndexedDB using `localforage`.

---

## Getting Started

### 1. Installation
Install dependencies for both the client app and the mock server:
```bash
# Install main application dependencies
npm install

# Install mock server dependencies
npm --prefix mock-server install
```

### 2. Running the Application
Start both the mock server and the Next.js development client:

1.  **Start the Mock Server**:
    ```bash
    npm run mock
    # Server runs on http://localhost:4000 (WS on ws://localhost:4000/ws)
    ```
2.  **Start the Next.js Client**:
    ```bash
    npm run dev
    # Client runs on http://localhost:3000
    ```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Running Unit Tests
We have integrated Jest and React Testing Library to test the normalizer, Redux selectors, and component rendering/filtering.

To run the tests:
```bash
npm run test
```

---

## Architectural Layout
*   **API Normalizer** ([normalize.ts](file:///f:/predusk%20technology/src/utils/normalize.ts)): Turns raw/messy payloads (mismatched spelling, casing, epochs vs ISO dates, string annotation counts) into clean TypeScript models.
*   **Redux Slice** ([tasksSlice.ts](file:///f:/predusk%20technology/src/store/tasksSlice.ts)): Implements normalized entity storage using `createEntityAdapter`, selectors for filters/sorting/metrics, and optimistic assignments with rollbacks.
*   **Real-time Hook** ([useTaskFeed.ts](file:///f:/predusk%20technology/src/hooks/useTaskFeed.ts)): Synchronizes WebSocket events and dynamically pulls unloaded tasks from the REST API to guarantee state consistency.
*   **Secure Markdown Stream** ([TaskSummaryStream.tsx](file:///f:/predusk%20technology/src/components/TaskSummaryStream.tsx)): Connects to `/api/tasks/:id/summary` via SSE and parses/sanitizes markdown using `DOMPurify` to block XSS attacks.
*   **IndexedDB Cache**: Configured in Redux slice, stores tasks offline, and performs background revalidation.
*   **Bug Hunt Fixes** ([TaskTicker.tsx](file:///f:/predusk%20technology/buggy/TaskTicker.tsx)): Corrected teammate's component regarding state mutations, stale closures, missing fetch cleanups, and key indices (details in `DECISIONS.md`).
*   **Decision Details** ([DECISIONS.md](file:///f:/predusk%20technology/DECISIONS.md)): Complete writeup on design choices, security, caching, and bugs.
