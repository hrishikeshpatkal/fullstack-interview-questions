# Full-Stack Developer Interview Questions

Question-only bank: 307 reframed questions across nine sections.

**Company information:** The source PDF does not provide a company name for the individual questions. Where a company name becomes available from additional interview notes, it should be added before the relevant question as `Company: <name>`. The source currently provides dates and interview context only.

## 1. JavaScript and TypeScript

1. What is the difference between a TypeScript `type` and an `interface`?
2. How would you migrate a JavaScript application to TypeScript?
3. How do you handle runtime errors in TypeScript?
4. What is the difference between `Map` and `forEach()`?
5. When would you use `forEach`, `map`, `for...of`, and `for...in`?
6. What is a JavaScript closure, and why is it useful?
7. What is an IIFE, and what are its disadvantages?
8. What is the difference between `localStorage` and `sessionStorage`?
9. What are the outputs of `3 + true`, `false == []`, `false == ![]`, `5 + +"3"`, and `5 - -"3"`?
10. What is wrong with `users.forEach(async user => ...)`, and how would you fix it?
11. How do `async/await` and Promises help prevent callback hell?
12. What is the difference between a Promise and `async/await`?
13. What are microtasks and macrotasks?
14. What is the difference between shallow and deep copying?
15. What is the difference between `Object.freeze()` and `const`?
16. How do `undefined`, `null`, and an empty array differ?
17. What is currying in JavaScript?
18. What are pure and impure functions?
19. What are the differences among `var`, `let`, and `const`?
20. What are JavaScript `Proxy` and `Reflect`?
21. What are iterators and generators?
22. What is hoisting?
23. What is lexical scope?
24. What is the difference between rest and spread operators?
25. What is a callback function, and when is it useful?
26. How do you convert a callback-based function into a Promise?
27. Explain `Promise.all()`, `Promise.race()`, `Promise.any()`, and chaining.
28. What does an `async` function return?
29. How does execution order work for logs inside and outside an async function?
30. What are primitive and non-primitive data types?
31. What are mutable and immutable values?
32. Does JavaScript use call by value or call by reference?
33. What is the difference between a function declaration and expression?
34. What is the HTML File API?
35. What are generics in TypeScript?
36. How does asynchronous execution work in JavaScript?

### Answers: JavaScript and TypeScript

1. **Type vs interface:** Both describe shapes. Interfaces are ideal for extendable object contracts and support declaration merging; types also support unions, tuples, primitives, and intersections. Example: `type Status = 'active' | 'inactive'`; `interface User { id: number }`.

2. **JavaScript-to-TypeScript migration:** Add `tsconfig.json`, allow JavaScript temporarily, rename files gradually, type shared models and API contracts first, replace unsafe `any` values, enable strict checks incrementally, run tests and `tsc --noEmit` in CI.

3. **Runtime errors in TypeScript:** TypeScript only checks compile time. Treat external data as `unknown`, validate it with type guards or a schema library, use `try/catch`, custom errors, centralized error middleware, structured logs, and safe client responses.

4. **Map vs forEach:** `Map` is a key-value collection with `set`, `get`, and `has`; `forEach` iterates over items. Example: `const counts = new Map<string, number>();` is useful for frequency counting, while `items.forEach(x => console.log(x))` performs a side effect.

5. **forEach, map, for...of, for...in:** Use `map` to transform and return an array, `forEach` for simple side effects, `for...of` for values and `break`/`continue` or sequential `await`, and `for...in` for object keys. Avoid `forEach(async ...)` when you need to wait.

6. **Closure:** A closure is a function retaining access to variables from its lexical scope after the outer function returns. Example: `function counter(){ let n=0; return () => ++n; }`. It is useful for encapsulation, factories, and memoization.

7. **IIFE:** An Immediately Invoked Function Expression runs as soon as it is created: `(() => { const secret = 1; })();`. It historically created private scope, but modules and block scope are clearer today; debugging and reuse can be drawbacks.

8. **localStorage vs sessionStorage:** Both store strings in the browser. `localStorage` survives browser restarts; `sessionStorage` lasts only for the current tab session. Neither should store sensitive tokens because JavaScript can access them during an XSS attack.

9. **Type coercion:** `3 + true` is `4`; `false == []` is `true`; `false == ![]` is `true`; `5 + +"3"` is `8`; `5 - -"3"` is `8`. Prefer strict equality (`===`) to avoid surprising coercion.

10. **forEach with async:** `forEach` does not await returned Promises. For sequential work use `for (const user of users) await getUserOrders(user)`. For parallel work use `await Promise.all(users.map(getUserOrders))`.

11. **Async/await and callback hell:** Promises represent future results and can be chained; `async/await` provides readable syntax over Promises. Use `try/catch` for errors and small functions instead of deeply nested callbacks.

12. **Promise vs async/await:** A Promise is the object representing pending, fulfilled, or rejected work. `async/await` is syntax for consuming Promises. Every `async` function returns a Promise, even when it returns a plain value.

13. **Microtasks vs macrotasks:** Promise callbacks and `queueMicrotask` run in the microtask queue, while timers, I/O callbacks, and UI events are macrotasks. The runtime drains microtasks before moving to the next macrotask.

14. **Shallow vs deep copy:** A shallow copy duplicates only the top level, so nested objects remain shared: `{ ...user }`. A deep copy recursively duplicates nested data; use `structuredClone()` for supported data instead of unsafe JSON serialization when types must be preserved.

15. **Object.freeze vs const:** `const` prevents reassignment of a variable but does not freeze an object. `Object.freeze(obj)` prevents changes to the object’s own properties, shallowly. Deep immutability requires recursively freezing or immutable data patterns.

16. **undefined, null, empty array:** `undefined` usually means no assigned value; `null` explicitly represents no value; `[]` is an existing array with length zero. `typeof null` is a historical JavaScript bug that returns `"object"`.

17. **Currying:** Currying transforms a multi-argument function into a chain of single-argument functions: `const add = a => b => a + b;`. It helps create reusable partially configured functions.

18. **Pure and impure functions:** A pure function has no side effects and returns the same output for the same input. An impure function changes external state, reads time, performs I/O, or mutates arguments. Pure functions are easier to test and cache.

19. **var, let, const:** `var` is function-scoped and can be redeclared; `let` and `const` are block-scoped and have a temporal dead zone. `const` prevents reassignment, although object contents can still mutate. Prefer `const`, then `let`; avoid `var`.

20. **Proxy and Reflect:** `Proxy` intercepts operations such as property access or assignment; `Reflect` provides standard implementations of those operations. They are useful for validation, logging, reactivity, and meta-programming.

21. **Iterators and generators:** An iterator exposes `next()` returning `{ value, done }`. A generator function uses `function*` and `yield` to create an iterator lazily. Generators are useful for large sequences and controlled iteration.

22. **Hoisting:** JavaScript processes declarations before execution. Function declarations are callable before their source line; `var` is initialized as `undefined`; `let` and `const` are hoisted but inaccessible in the temporal dead zone.

23. **Lexical scope:** Scope is determined by where code is written, not where a function is called. Inner functions can access outer variables, but outer functions cannot access inner variables.

24. **Rest vs spread:** Rest collects multiple values: `function sum(...nums) {}`. Spread expands an iterable or object: `const copy = [...items]`. Both use `...`, but their behavior depends on context.

25. **Callback:** A callback is a function passed to another function for later execution, such as `array.map(x => x * 2)`. Callbacks are useful for events and asynchronous APIs, but excessive nesting can reduce readability.

26. **Callback to Promise:** Wrap the callback API and resolve or reject once: `const read = file => new Promise((resolve, reject) => fs.readFile(file, (err, data) => err ? reject(err) : resolve(data)));`.

27. **Promise methods:** `Promise.all` fails fast and waits for all successes; `race` settles with the first settled Promise; `any` returns the first fulfillment; chaining passes results through `.then()` and errors to `.catch()`.

28. **Async return type:** An `async` function always returns a Promise. `async function f(){ return 5 }` has type `Promise<number>`, so consume it with `await f()` or `.then()`.

29. **Async execution order:** Code before the first `await` runs synchronously. The continuation after `await` is scheduled as a microtask. Therefore, surrounding synchronous logs usually run before logs after the await.

30. **Primitive vs non-primitive:** Primitives include string, number, bigint, boolean, undefined, symbol, and null. Objects, arrays, and functions are non-primitives and are reference values.

31. **Mutable vs immutable:** Mutable values can change after creation, such as arrays and objects. Primitive values are immutable. For predictable state management, create new objects with spread or structured cloning instead of mutating shared state.

32. **Call by value/reference:** JavaScript is pass-by-value. For objects, the copied value is a reference to the same object, so property mutations are visible to the caller, but reassigning the parameter is not.

33. **Function declaration vs expression:** A declaration such as `function run(){}` is hoisted with its body. An expression such as `const run = function(){}` is assigned at runtime and cannot be called before initialization.

34. **HTML File API:** It lets browser applications access user-selected files through `File`, `FileList`, `FileReader`, and related APIs. Access normally requires an explicit file selection; browsers do not allow arbitrary local-file access.

35. **Generics:** Generics allow reusable code while preserving type information: `function first<T>(items: T[]): T { return items[0]; }`. The same function works for strings, numbers, or custom objects safely.

36. **Asynchronous execution:** JavaScript executes synchronous code on the call stack. Timers, I/O, and Promises schedule callbacks through runtime queues; the event loop moves work to the stack when it is empty, prioritizing microtasks before the next macrotask.

## 2. Node.js and Express.js

37. Explain the Node.js event loop and its phases.
38. How do `process.nextTick()`, `setTimeout()`, and `setImmediate()` differ?
39. What are worker threads, clusters, and child processes?
40. When would you use worker threads instead of the cluster module?
41. What is libuv?
42. How does Node.js handle concurrent requests using non-blocking I/O?
43. What is Express middleware?
44. How does middleware ordering affect an Express application?
45. What is the purpose of the `next()` function?
46. How can middleware modify request and response objects?
47. Explain JWT structure and authentication flow.
48. What happens if a JWT signature is removed or modified?
49. How do you validate a JWT?
50. What is the difference between JWT, OAuth, and SSO?
51. How would you optimize a Node.js application?
52. How would you investigate sudden latency spikes?
53. How would you handle peak traffic in a Node.js API?
54. How do you create a GET endpoint in Node.js?
55. How would you consume a Node.js endpoint from Angular?
56. What are streams and buffers in Node.js?
57. How would you process a 2 GB CSV file efficiently?
58. What is backpressure?
59. What is the difference between streaming data and aggregating it in memory?
60. How can you stream files to or from Amazon S3?
61. How do you secure a Node.js application?
62. What are Helmet, rate limiting, and brute-force protection?
63. How do you validate request data?
64. How would you debug a production API crash when logs are unavailable?
65. How do you implement file uploads using Multer?
66. How would you upload files to S3 or Google Cloud Storage?
67. How do you handle database errors in an API?
68. What is Node.js `EventEmitter`?
69. How do you implement retries with exponential backoff?
70. How do you enable HTTPS in Express?
71. How should environment variables be managed?
72. How would you implement query filtering?
73. What is the difference between binary and text APIs?
74. Which packages are included by default in Node.js?
75. What is the Node.js REPL?
76. Describe a critical Node.js issue you solved.
77. How do you identify and fix memory leaks in Node.js?
78. How should unexpected errors be handled?
79. What is the difference between Node.js and Express.js?
80. What is the difference between PUT and PATCH?
81. Which HTTP status codes would you return for common API scenarios?
82. What causes a 403 response?
83. What is the difference between authentication and authorization?
84. How would you implement role-based access control?
85. How would you version an API?
86. How would you paginate millions of database records?
87. What are `dependencies` and `devDependencies`?
88. How do you exclude development dependencies in production?
89. What is the purpose of `package-lock.json`?
90. How should third-party package licenses be handled?
91. Where should a bearer token be stored and attached to requests?
92. How would you design an API health-check endpoint?
93. How would you implement centralized exception handling?
94. What are V8 hidden classes and inline caching?
95. Why might an application take two seconds in UAT but 45 seconds in production?

## 3. Angular and Frontend

96. What is the difference between a constructor and `ngOnInit()`?
97. Why should complex initialization logic be avoided in a constructor?
98. What is the difference between a Promise and an Observable?
99. How does `switchMap()` work?
100. Compare `Subject`, `BehaviorSubject`, `ReplaySubject`, and `AsyncSubject`.
101. Explain Angular lifecycle hooks and their execution order.
102. What are `ngOnChanges`, `ngOnInit`, and `ngDoCheck`?
103. What is Angular change detection?
104. Compare Default and `OnPush` change-detection strategies.
105. What role does Zone.js play in Angular?
106. What events trigger Angular change detection?
107. Compare Angular and AngularJS.
108. Explain Angular’s architecture.
109. What is the difference between NgModules and standalone components?
110. What is the purpose of `angular.json`?
111. How does Angular `HttpClient` work?
112. What are HTTP interceptors?
113. What is `withCredentials`?
114. What is CORS?
115. How do you secure an Angular application?
116. What are lazy-loaded routes?
117. What are child routes?
118. Explain `CanActivate`, `CanDeactivate`, and route resolvers.
119. How would you prevent navigation when a form has unsaved changes?
120. What are pure and impure pipes?
121. How do you create a custom pipe?
122. What is the difference between structural and attribute directives?
123. How would you create a custom structural directive?
124. Compare template-driven and reactive forms.
125. How do you implement synchronous, asynchronous, and custom validators?
126. What is the difference between `onClick` and `onSubmit`?
127. Explain NgRx Store, Actions, Reducers, and Effects.
128. What are Angular Signals?
129. How do you decide between local, derived, and global state?
130. What is server-side rendering?
131. Compare AOT and JIT compilation.
132. What is Ivy?
133. What is tree shaking?
134. What is Webpack?
135. What is a Progressive Web App?
136. Explain Angular view encapsulation and Shadow DOM.
137. What are `ViewChild` and `ContentChild`?
138. How do you optimize Angular performance?
139. What is virtual scrolling?
140. Why is `trackBy` important in `ngFor`?
141. How do you create dynamic components?
142. How do you detect and prevent Angular memory leaks?
143. How would you upgrade Angular from version 9 to 19?
144. How would you upgrade Angular from version 16 to 19?
145. How would you perform an Angular upgrade with zero downtime?
146. What are important Angular 19 features?
147. What is the difference between creation and pipeable RxJS operators?
148. How do `take()` and `takeUntil()` work?
149. How would you implement polling every five seconds and cancel the previous request?
150. How does `forkJoin()` work?
151. How would you call five APIs, with the first three completing before the next two?
152. Compare client-side rendering and server-side rendering.
153. What is semantic HTML?
154. What is AJAX?
155. What is mobile-first design?
156. What are alternatives to fixed CSS breakpoints?
157. How would you build a reusable dropdown component?
158. How would you implement dependent dropdowns?
159. How would you synchronize filters, charts, and tables?
160. What are the advantages and disadvantages of Angular Material?
161. How do you create a custom Angular Material theme?
162. How would you upgrade PrimeNG?
163. How would you improve chart performance?
164. Compare declarative and imperative programming.
165. Explain a complete login and logout flow in Angular.
166. How can JSON files be used in an Angular application?

## 4. React

167. What is React?
168. How does state updating or state patching work in React?
169. How does React Context work?
170. How can React Context cause performance problems?
171. What is the purpose of the `key` prop?
172. Explain React reconciliation.

## 5. SQL and MongoDB

173. What are MongoDB index types?
174. How do MongoDB indexes work internally?
175. What are the different types of SQL indexes?
176. How do indexes improve search performance?
177. How would you enforce unique email addresses?
178. Compare SQL and NoSQL databases.
179. When would you choose MySQL over MongoDB?
180. Explain DDL, DML, DCL, and TCL commands.
181. Compare `DELETE`, `TRUNCATE`, and `DROP`.
182. What is the difference between `WHERE` and `HAVING`?
183. Compare `UNION` and `UNION ALL`.
184. Explain primary, foreign, unique, and composite keys.
185. Can a foreign key contain duplicate values?
186. What are cascade constraints?
187. How do stored procedures work?
188. Compare sharding, replication, and partitioning.
189. How would you optimize `db.users.find({ age: { $gt: 25 } })`?
190. How can you find duplicate records without `DISTINCT` or `GROUP BY`?
191. Write a query to find duplicate employees.
192. What is the SQL `CASE` expression?
193. How would you find the second-highest salary?
194. How would you find the third-highest salary?
195. How do `COUNT`, `LIMIT`, `OFFSET`, `FETCH NEXT`, and `DENSE_RANK()` work?
196. What are MongoDB aggregation pipelines?
197. Compare MongoDB `aggregate()` and `find()`.
198. What is `lean()` in Mongoose?
199. What are compound indexes?
200. What is MongoDB MapReduce?
201. What is a MongoDB write backlog?
202. What does `1 = 0` mean in SQL?
203. What are SQL table types?
204. How do you prevent SQL injection?
205. Compare inner, left, right, and full outer joins.
206. What is a self join?
207. Why can a `WHERE` condition on a left join change its behavior?
208. Compare normalization and denormalization.
209. Design a MongoDB schema for a blogging application.
210. When should comments be embedded or referenced?
211. What are MongoDB write concern and read preference?
212. How do you optimize a large MongoDB collection?

## 6. System Design, Microservices, and Messaging

213. Compare a monolith and microservices architecture.
214. What are micro-frontends?
215. How are micro-frontends different from microservices?
216. Explain a microservices architecture.
217. How do microservices communicate?
218. How do you decouple microservices?
219. How do you secure inter-service communication?
220. How do you version microservice APIs?
221. What is the role of an API Gateway?
222. What are RabbitMQ exchanges, queues, and consumers?
223. How does RabbitMQ routing work?
224. How would you implement retries and exponential backoff in RabbitMQ?
225. How would you handle oversized messages?
226. What happens when a queue overflows?
227. Compare RabbitMQ and Kafka.
228. How would you design tenant isolation for a multi-tenant ERP?
229. How would you import 10,000 shipment records reliably?
230. Design a high-level architecture for an Amazon-like system.
231. How would you design a real-time application?
232. How would you design for maintainability and extensibility?
233. How does Redis caching work?
234. What is a cache stampede, and how can it be prevented?
235. How would you handle traffic increasing from 10,000 to 500,000 requests?
236. How would you use rate limiting, queues, CDNs, and load balancers?
237. How would you process 10 GB of data when the system has a 2 GB limit?
238. How would client-side chunking work?
239. How can you identify requests from the same client?
240. What is orchestration in AI agents?
241. Describe an agentic AI workflow.
242. What is eventual consistency?
243. Which application flows should and should not be cached?

## 7. Cloud, DevOps, Testing, and Engineering Practices

244. Describe your AWS experience.
245. Explain a Lambda, API Gateway, and database architecture.
246. Compare AWS Lambda and EC2.
247. How would an Angular frontend communicate with a Node.js backend on AWS?
248. Explain the SOLID principles.
249. What are ORM tools?
250. Which tools do you use for API documentation and testing?
251. How does Agile methodology work?
252. Explain an Azure DevOps CI/CD pipeline.
253. What are the steps for deploying an application with Docker?
254. How would you deploy a Node.js application to Azure?
255. Which Azure services are commonly used for full-stack applications?
256. How do you configure deployment alerts and notifications?
257. How do you verify that an Angular build targets the correct environment?
258. What are the basics of Kubernetes?
259. Compare vertical and horizontal scaling.
260. What is the difference between Jasmine, Karma, and Jest?
261. How would you mock services in Jest?
262. What should be included in a code-review checklist?
263. How would you improve code written by a junior developer?
264. What is SonarQube, and how does it improve code quality?
265. Which design patterns are useful in a MEAN-stack application?
266. How do you use AI tools to build projects?
267. How do you verify code generated by GitHub Copilot?
268. What are the risks and limitations of AI-assisted development?

## 8. Coding and DSA

269. How would you remove duplicate values from an array?
270. How would you implement a delay function that pauses execution for five seconds?
271. How would you implement a debounce function?
272. How would you capitalize a string without built-in methods?
273. How would you reverse a string without built-in methods?
274. How would you reverse a person’s full name?
275. How would you build a character-frequency map for `['a','b','s','t','d','a']`?
276. How would you find the first non-repeating character in `"automation"`?
277. How would you find the missing number in an array?
278. How would you find common elements between two arrays in `O(n)` time?
279. How would you fetch email addresses from an API and remove duplicates?
280. How would you count request headers in Express?
281. How would you solve Largest Rectangle in Histogram with and without built-in methods?
282. How would you remove adjacent duplicate characters from a string?
283. How would you group objects by age?
284. How would you transform grouped objects to include a `fullName` property?
285. How would you find duplicate values and sort them in ascending order without built-in sorting?
286. How would you find the most frequently occurring element, including ties?
287. How would you solve Contains Duplicate II using brute force?
288. How would you solve Contains Duplicate II using a `Map` and explain the complexity?
289. How would you compare two JSON objects?
290. How would you compare deeply nested JSON objects?
291. How would you compare JSON objects without built-in serialization methods?

## 9. Behavioral, Project, and HR Questions

292. Tell me about yourself.
293. Explain your main project.
294. Describe your Project Management System.
295. What were the most complex workflows in your project?
296. Describe the toughest technical problem you faced.
297. How did you investigate and solve that problem?
298. What was your role in the project?
299. How did you collaborate with frontend, backend, QA, and DevOps teams?
300. How do you handle production incidents?
301. What is your notice period?
302. What are your salary expectations?
303. How much experience do you have with Node.js?
304. How much experience do you have with Angular?
305. Are you willing to relocate or work from the required location?
306. Why are you looking for a new opportunity?
307. Why should we hire you as a full-stack developer?
