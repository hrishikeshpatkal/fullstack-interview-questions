# Cognizant Full Stack Interview — 5-Day Preparation Plan

**31 December 2026 – 4 January 2027 | 8 focused hours per day | 40 hours total**

Target: experienced Angular / React + Node.js full-stack developer, with strong practical enterprise project experience. Preparation is aligned with recruiter-provided role topics and public candidate reports. Exact questions and interview format are not guaranteed.

## References

- [Cognizant full-stack question bank — 95 candidate-reported items](./Cognizant_Full_Stack_Interview_Questions.md)
- [Cognizant Pune F2F question bank — 9 items](./Cognizant_Pune_F2F_Interview_Questions.md)

Candidate-reported topics include JavaScript closures and event loop, Angular/RxJS and HTTP interceptors, React hooks, Express APIs, practical UI-to-API exercises, and production troubleshooting. SQL, databases, security, testing, cloud and deployment are included additionally because they are relevant to the target role. The exercises in this plan are original preparation exercises, not actual examination questions.

## Daily timetable (IST)

| Time | Duration | Session |
|---|---:|---|
| 09:00–11:00 | 2h | Session 1 |
| 11:00–11:15 | Break | |
| 11:15–13:15 | 2h | Session 2 |
| 13:15–14:15 | Lunch | |
| 14:15–16:15 | 2h | Session 3 |
| 16:15–16:30 | Break | |
| 16:30–18:30 | 2h | Session 4, including mock interview |
| **Total study** | **8h** | Excludes breaks |

Every day:
1. Learn or revise the concepts, then explain them aloud in English.
2. Start coding exercises without AI or copied solutions; use help only after a genuine attempt.
3. Give a definition, an example, and a takeaway or trade-off for every interview answer.
4. Keep a mistake log; review weak points before the next session.
5. End the day with a mock interview, one question at a time, and review feedback.

---

## Day 1 — Thursday, 31 December | JavaScript ES6+, TypeScript & live coding

| Time | Subject | Topics and activities |
|---|---|---|
| 09:00–09:30 | JavaScript foundations | Scope, var/let/const, hoisting, temporal dead zone, declarations vs expressions. |
| 09:30–10:00 | Closures | Lexical scope, encapsulated counter, debounce, callback state. |
| 10:00–10:30 | Functions and this | Arrow vs regular functions, call/apply/bind, prototypes. |
| 10:30–11:00 | ES6+ and objects | Destructuring, spread/rest, Map/Set, shallow/deep copy, modules and classes. |
| 11:15–11:50 | Async execution | Call stack, runtime APIs, event loop, microtasks and tasks. |
| 11:50–12:25 | Promises | Pending/fulfilled/rejected, then/catch, async/await, try/catch. |
| 12:25–12:55 | Concurrent operations | Promise.all, allSettled, race, any; sequential vs concurrent requests. |
| 12:55–13:15 | Output questions | Predict order, run and verify, then explain the reasoning. |
| 14:15–15:15 | Coding | Frequency map, reverse string, deduplication, newest record per ID. |
| 15:15–16:15 | Coding | Longest unique substring, reduce cart total, group transactions, complexity and edge cases. |
| 16:30–17:00 | TypeScript | Types vs interfaces, optional fields, generics, utility types, access modifiers. |
| 17:00–17:30 | TypeScript practice | Define a task type, generic API response, typed array function. |
| 17:30–18:30 | Mock interview | JavaScript fundamentals, output prediction, TypeScript and short live coding. |

### Day 1 interview anchors

- Function declarations can be called before the declaration. Calling a var function expression before initialization invokes undefined and throws TypeError. Let/const bindings are in the TDZ until initialization; accessing them earlier throws ReferenceError.
- Closure: a function retains access to its lexical environment. A debounced search callback can retain the previous timer.
- Arrow functions use lexical this; ordinary function this depends on the call. Call/apply invoke the function, bind returns a bound function.
- Spread and Object.assign create shallow copies; nested references remain shared. structuredClone performs deep cloning for supported types, not functions.
- Promise.all rejects when an input rejects; other started operations are not automatically canceled. allSettled collects every outcome; race settles with the first settled input; any fulfills with the first fulfilled input or rejects with AggregateError if all reject.
- Await pauses the async function, not the whole thread. The runtime event loop coordinates asynchronous callbacks.

### Practice: output prediction

```js
console.log('A');
setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => {
  console.log('C');
  queueMicrotask(() => console.log('D'));
});
console.log('E');
```

Predict and justify the order before executing it. Explain what changes if a timer is already due while the synchronous call stack is busy.

### Coding exercises

1. Frequency map: input `[3, 5, 3, 2, 5, 3]` → value 3, count 3.
2. Reverse `"Cognizant"` using a loop without reverse().
3. Remove duplicates from `[2,2,3,5,3,1]`, preserving first-seen order.
4. Deduplicate task objects by ID, keep the newest timestamp; on ties keep the first record. For A/2, B/4, A/6, B/4, expect A/6, B/4.
5. Find the length of the longest substring without repeating characters. Input `abcabcbb` → 3.
6. Use reduce to calculate cart total and group transactions by category.

Test empty input, multiple identical values, negative numbers where applicable, ties and timestamps. Explain O(n) time for maps and sliding windows and the space trade-off.

### TypeScript mini-exercise

```ts
interface Task {
  id: string;
  status: 'OPEN' | 'DONE';
}
type ApiResponse<T> = { data: T; success: boolean };
function first<T>(items: T[]): T | undefined {
  return items[0];
}
```

Add optional fields, extend the interface, and build a typed response for Task[].

**Deliverable:** Six working coding solutions, five correctly explained async outputs, and one concise project-based explanation of ES6+ usage.

---

## Day 2 — Friday, 1 January | Node.js, Express, REST & security

| Time | Subject | Topics and activities |
|---|---|---|
| 09:00–10:00 | Node.js architecture | V8, libuv, single JavaScript thread, non-blocking I/O and thread pool. |
| 10:00–11:00 | Runtime and scaling | Event loop phases, nextTick, Promise microtasks, setImmediate, timers, streams, worker threads vs cluster vs child processes. |
| 11:15–12:15 | Express | Routers, middleware, next, controllers, services and request validation. |
| 12:15–13:15 | REST APIs | Methods, status codes, error handling, pagination, idempotency and API design. |
| 14:15–15:15 | Hands-on backend | JSON-backed task CRUD, routes, validation, proper error responses, Postman tests. |
| 15:15–16:15 | Security | JWT login, authorization and RBAC, ownership checks, refresh-token concepts, CORS, safe input. |
| 16:30–17:15 | Production | Microservices, RabbitMQ, caching, rate limiting, timeout/retry trade-offs, debugging latency. |
| 17:15–17:30 | Project discussion | Draw a real project API flow from route to database and response. |
| 17:30–18:30 | Mock interview | Node internals, middleware, REST and troubleshooting scenarios; code a small API. |

### Day 2 interview anchors

- Node uses the event loop plus operating-system asynchronous I/O and libuv thread pool for selected operations. CPU-heavy JavaScript can block the main thread; worker threads can help with CPU-bound tasks.
- Middleware can authenticate, validate, log or terminate the request. Use next() to pass control; make sure failures reach the error handler and never send twice.
- Authentication identifies a caller; authorization determines allowed actions. JWT verification is server-side. Never trust ownership or role fields supplied by the frontend; enforce permissions in the backend.
- CORS controls browser cross-origin access, not authorization. Use HTTPS, validation, proper secret handling and least privilege.
- When traffic spikes, examine latency/error rates/logs and metrics; distinguish resource saturation from bugs; mitigate safely and investigate root cause.

### Hands-on API

Build a small Express and TypeScript task API:
- GET /tasks (filter by status), GET /tasks/:id
- POST /tasks, PATCH /tasks/:id, DELETE /tasks/:id
- Validate input; use 400/401/403/404/409/500 appropriately.
- Add JWT authentication, role checks and user ownership.
- Separate routes, controllers and services. Keep the API key and JWT signing secret server-side.
- Test valid requests, invalid IDs, expired/invalid tokens, forbidden access, missing fields and unexpected errors.

### Scenario prompts

1. One API endpoint takes 4 seconds under load. How would you isolate the cause?
2. How would you process an expensive operation without blocking an HTTP request?
3. When would you use a queue rather than a synchronous service call?
4. Explain how frontend and backend securely communicate when independently deployed.

**Deliverable:** Working API with error handling and access controls; explain the request lifecycle without notes.

---

## Day 3 — Saturday, 2 January | Angular & RxJS

| Time | Subject | Topics and activities |
|---|---|---|
| 09:00–10:00 | Architecture | Components, services, directives, pipes, DI, lifecycle hooks, modules/standalone concepts. |
| 10:00–11:00 | Angular navigation and forms | Data binding, reactive/template-driven forms, validators, routing, guards, lazy loading. |
| 11:15–12:15 | Reactive programming | Observable, Subject, BehaviorSubject, ReplaySubject, unsubscribe, async pipe, signals. |
| 12:15–13:15 | RxJS operators | switchMap, mergeMap, concatMap, exhaustMap, map/filter, debounceTime, catchError. |
| 14:15–15:15 | Hands-on UI | Fetch task records from the Day 2 API, render a table, filter and refresh. |
| 15:15–16:15 | Integration and security | Form submit, HTTP interceptor, loading/error states, auth guards, backend validation errors. |
| 16:30–17:15 | Performance | Change detection, OnPush, view encapsulation, tracking list rows, lazy loading, component communication, XSS prevention. |
| 17:15–17:30 | Project discussion | Explain one real enterprise Angular screen, inputs/outputs, API and performance. |
| 17:30–18:30 | Mock interview | RxJS operator scenarios, Angular lifecycle, interceptors and UI integration. |

### Day 3 interview anchors

- Use switchMap for search requests where stale results should be discarded; concatMap for ordered saves; mergeMap for independent concurrent work; exhaustMap to ignore new submissions while one is running. Cancellation behavior depends on the inner observable.
- DI provides dependencies from injectors rather than having classes construct dependencies themselves.
- Use an interceptor for common HTTP concerns such as attaching auth credentials and standardized error handling. Enforce authorization server-side.
- Angular sanitizes untrusted HTML in relevant contexts; do not bypass trust checks for user-supplied data.
- Signals track reactive dependencies for UI state; RxJS is useful for streams and asynchronous orchestration. They can coexist.

### Hands-on UI

Build a task-list screen on the Express API: data table, loading/error/empty state, date or status filter, create/update form, HTTP interceptor and permission-aware UI. Exercise a failing request and demonstrate a graceful user-facing message. Avoid storing secrets in frontend code.

**Deliverable:** Angular UI connected to the API and four RxJS operator use cases explained with reasoning.

---

## Day 4 — Sunday, 3 January | React & databases

| Time | Subject | Topics and activities |
|---|---|---|
| 09:00–10:00 | React building blocks | Functional/class components, JSX, props, state, Virtual DOM, reconciliation and keys. |
| 10:00–11:00 | Hooks and lifecycle | useState, useEffect dependency array, cleanup, useLayoutEffect, rendering. |
| 11:15–12:15 | Performance and state | useMemo/useCallback, context, Redux Toolkit basics, controlled forms, preventing unnecessary renders. |
| 12:15–13:15 | Hands-on React | Build a small consumer of Day 2 API; fetch, display, validate form, handle loading and failure. |
| 14:15–15:15 | SQL | Joins, WHERE/HAVING, GROUP BY, aggregates, subqueries, second highest salary, duplicates. |
| 15:15–16:15 | SQL performance | Indexes, execution plans, transactions, pagination, constraints, query optimization and normalization. |
| 16:30–17:15 | MongoDB | Document modeling, CRUD, aggregation, indexes, relationships, transaction trade-offs, SQL vs NoSQL. |
| 17:15–17:30 | DB exercise | Query task data by date/status and examine how indexing affects the query. |
| 17:30–18:30 | Mock interview | React fundamentals and practical API integration, SQL queries and MongoDB indexes. |

### Day 4 interview anchors

- React props are passed by parents; state is managed by the component. State updates can trigger rendering. A stable key helps React match list items across renders.
- useEffect synchronizes with external systems; cleanup handles subscriptions, timers or stale work. Avoid unnecessary effects for derived values.
- useMemo memoizes a computed value, useCallback memoizes a function reference; use only where it solves an actual rendering or dependency issue.
- SQL indexes can speed selective lookups and joins at the cost of storage and write overhead. Inspect execution plans.
- Choose relational databases for structured relationships/constraints/transactions and document databases based on access patterns, not a generic performance claim.

### Practice

1. Build a React table from JSON returned by Express.
2. Build and validate a controlled form, include loading/error states.
3. Write SQL queries to retrieve duplicate emails, second-highest distinct salary, task count per user, users with no tasks, and rows filtered by date/status.
4. Design MongoDB aggregation to group tasks by owner/status; select an index for the filter and explain the trade-off.

**Deliverable:** Minimal functional React API consumer, five SQL queries, one MongoDB aggregation and an honest account of actual frontend experience.

---

## Day 5 — Monday, 4 January | DevOps, architecture, project, full mock

| Time | Subject | Topics and activities |
|---|---|---|
| 09:00–10:00 | Docker and deployment | Images vs containers, Dockerfile, environment configuration, networking; describe deployment and rollback. |
| 10:00–11:00 | CI/CD and Git | Build/test/release pipeline, pull requests, code review, merge conflicts, deployment troubleshooting. |
| 11:15–12:15 | AWS and monitoring | EC2, S3, IAM, Lambda/API Gateway, ECS/Fargate fundamentals, CloudWatch, logs and metrics. |
| 12:15–13:15 | Testing and system design | Jest unit/integration tests, mocking; HLD/LLD, component boundaries, schema and API contracts. |
| 14:15–15:15 | Full technical mock | JS, TypeScript, Node, Express, Angular, React, DB and security; strict follow-ups. |
| 15:15–16:15 | Full hands-on mock | Timed JavaScript coding, REST endpoint, UI consumer or SQL query. Explain choices and complexity. |
| 16:30–17:15 | Project whiteboard | Enterprise workflow/task module: requirements → frontend → auth → API → DB → testing/deployment; production issue and optimization. |
| 17:15–18:00 | Targeted revision | Fix mistakes from mock; repeat weak coding problems; practice clear explanations. |
| 18:00–18:30 | Manager/HR mock | Introduction, role motivation, project responsibilities, realistic availability and salary discussion. |

### Project interview checklist

Prepare one actual enterprise workflow: what problem it solved, modules you owned, how the user interacts with the UI, API call contract, authentication and permission validation, service logic, DB query/index, error response, testing, deployment, and an incident or performance challenge. Draw the flow on paper for face-to-face discussion. Only claim tools and responsibilities actually used; be ready for follow-up questions.

### Final mock rubric

- Technical accuracy: 40%
- Reasoning and practical examples: 25%
- Coding correctness, edge cases and complexity: 25%
- Clear interview communication: 10%

After each answer, record what was correct, what needs improvement, and the ideal answer. Ask one question at a time, without forcing repetition of understood answers. Keep a short mistake log.

**Deliverable:** Full technical and hands-on mock, project whiteboard, HR answers and weak-topic revision list.

---

## Remaining days before the interview

Use 5–8 January for catch-up, weak topics, two timed full mocks, and a light recap. Confirm the interview time and venue from the recruiter before travel. This plan is for preparation only and does not guarantee the actual interview questions.

## Progress checklist

- [ ] Day 1: JavaScript, TypeScript, coding and mock
- [ ] Day 2: Node/Express, security and mock
- [ ] Day 3: Angular/RxJS, API integration and mock
- [ ] Day 4: React, SQL/MongoDB and mock
- [ ] Day 5: DevOps, architecture and full mock

| Date | Topic | Coding score | Technical mock score | Weak areas | Next step |
|---|---|---|---|---|---|
| Dec 31 | JavaScript/TS | | | | |
| Jan 1 | Node/Express | | | | |
| Jan 2 | Angular/RxJS | | | | |
| Jan 3 | React/DB | | | | |
| Jan 4 | Full mock | | | | |
