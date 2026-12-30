# Cognizant — Full Stack Developer Interview Question Bank

**Prepared for a React / Angular + Node.js developer with approximately five years of experience. Research checked 30 December 2026.**

This is a deduplicated, paraphrased bank of candidate-reported interview questions, tasks and discussion topics in public sources. It is not an official Cognizant question paper, and exact interview wording, interview format and experience level were not published by every candidate. Questions from unrelated Java, .NET and fresher-specific tracks and unsourced generic lists have been excluded. No answers are included, so the bank can be used for mock interviews. Source codes appear beside each item. Some source reports cover adjacent React-only or Angular-only jobs; they are relevant to this stack but not identical to this opening.

**Priority for face-to-face preparation:** start with sources B, C and F. Focus on examples from your real project, JavaScript fundamentals, Angular/RxJS, Node/Express and practical API integration before broader system design.

## JavaScript, ES6+ and TypeScript

1. Compare var, let and const, including differences in scope. **[A,B,C,F]**
2. Explain hoisting and demonstrate it with code. **[B,F]**
3. Describe lexical closures and show a practical use. **[A,B,C,F]**
4. Explain the event loop and reason about the order of asynchronous code. **[A,C,D,H]**
5. Compare Promise-based asynchronous code and async/await. **[A,H]**
6. What happens when multiple asynchronous operations execute concurrently? **[A]**
7. Describe Promise.all and a practical use case. **[D]**
8. Compare map, filter and reduce for array operations. **[A]**
9. Discuss the ES6 features you use. **[A]**
10. Show the behavioral difference between a shallow clone and a deep clone. **[A,D]**
11. Describe DOM events and manipulation. **[B]**
12. Discuss JavaScript object-oriented programming concepts (exact subquestions unavailable). **[J]**
13. What role do interfaces serve in TypeScript? **[B]**
14. In what situations would you use a type alias rather than an interface? **[B]**
15. Explain TypeScript public, private and protected members. **[B]**
16. Demonstrate TypeScript generics with a practical example. **[B,H]**
17. Describe utility types: Partial, Required, Readonly and Record. **[H]**

## Live JavaScript coding and SQL

18. Find the most frequently occurring values in an array. **[C]**
19. Reverse a string using functions and a loop. **[C]**
20. Remove duplicates from an array. **[F]**
21. Solve a longest-substring coding task (exact constraints not disclosed). **[D]**
22. Predict output involving the event loop (original code not disclosed). **[C]**
23. Write a SQL query (exact requirement not disclosed). **[J]**

## Angular and RxJS

24. Describe the main pieces of an Angular application: modules, components and services. **[B]**
25. Explain Angular directives and their categories. **[B,C,I]**
26. Describe Angular decorators. **[B]**
27. Explain how dependency injection resolves dependencies. **[B,C,I]**
28. Explain the purpose of ngOnInit, ngOnChanges and ngAfterViewInit. **[B]**
29. Compare Angular view encapsulation strategies. **[B]**
30. Explain routing and lazy-loaded routes/modules. **[B,C,I]**
31. Describe route guards used for authentication. **[I]**
32. Explain HTTP interceptors and passing JWT credentials through requests. **[B,C]**
33. Describe forms of Angular data binding. **[C]**
34. Compare template-driven and reactive forms. **[C]**
35. How can related and unrelated components exchange information? **[C]**
36. What motivates the use of Angular signals? **[C]**
37. Explain how an Observable produces data. **[B,C]**
38. Compare Subject, BehaviorSubject and ReplaySubject. **[B,C]**
39. Choose appropriate RxJS flattening operators: switchMap, mergeMap, concatMap and exhaustMap. **[B,C]**
40. Explain how pipe, map and filter are applied to observable streams. **[B]**
41. Explain sequential API orchestration and handling failures using RxJS. **[B]**
42. How would you display different HTTP error responses to a user? **[C]**
43. How do you handle a failed backend request during form submission? **[C]**
44. Describe the advantages of SCSS over CSS. **[B]**
45. Differentiate HTML from XML. **[B]**
46. Discuss the security-related differences between HTTP and HTTPS. **[B]**
47. Explain experience migrating an Angular application between framework versions and improving performance. **[B]**

## Angular hands-on

48. Retrieve data from an API and display rows in a table. **[B]**
49. Implement document upload or a dark-mode toggle (candidate described scenario tasks). **[B]**
50. Discuss a custom pipe for an XSS-related scenario (candidate report; use Angular's supported sanitization strategy rather than bypassing it). **[C]**

## React

51. Distinguish inputs received through props from component state. **[A]**
52. Compare class and function components. **[F]**
53. Explain how hooks relate to lifecycle behavior in function components. **[D,F,H]**
54. Explain useEffect and dependency tracking. **[A]**
55. Distinguish useEffect from useLayoutEffect. **[D]**
56. Describe React's Virtual DOM and reconciliation. **[D,H]**
57. Discuss React Fiber and concurrent rendering. **[H]**
58. When is useMemo appropriate, and when is useCallback appropriate? **[A,H]**
59. How can unnecessary component renders be detected and reduced? **[A,H]**
60. Discuss optimizing a UI with many thousands of rendered records. **[H]**
61. Implement authenticated and protected routes. **[H]**
62. Compare Context, Redux Toolkit and Zustand. **[H]**
63. Handle API failure, retry, loading and error boundaries; discuss Axios interceptors. **[A,D,H]**
64. Explain component communication and passing data. **[A]**
65. Design a multi-tenant SaaS frontend. **[H]**
66. Architect a high-traffic e-commerce frontend; address lazy loading, caching, application state and monitoring. **[H]**

## React hands-on

67. Receive JSON through a component's props and render requested values. **[A]**
68. Build a React form with validation. **[F]**
69. Consume data from a custom Node/Express endpoint in a React UI. **[A]**

## Node.js, Express, cloud and production

70. Describe Node.js architecture. **[E]**
71. Explain the Node.js event loop, execution phases and asynchronous I/O. **[A,D]**
72. Explain Express middleware in the API request lifecycle. **[A]**
73. Describe implementation of a controller in a Node.js application. **[D]**
74. Implement a custom REST endpoint with Express. **[A]**
75. Describe HTTP request methods and response status codes. **[A]**
76. Explain how errors should be handled in an API. **[A]**
77. Expose JSON file contents through server-side code. **[A]**
78. Explain JWT fundamentals and credential handling in the client/server flow. **[B]**
79. Discuss Redis usage and disadvantages. **[E]**
80. Explain how Docker is used for deployments. **[E]**
81. Discuss MERN deployment using AWS ECS and Fargate (a reported discussion topic). **[G]**
82. How can cloud storage costs be managed as S3 data grows? **[E]**
83. Explain how to investigate a production failure or performance problem. **[E]**
84. How would you diagnose a Node.js application failing under a high-traffic load? **[G]**
85. Describe the way you handled real production issues. **[C]**

## Project, managerial and HR

86. Give an introduction covering your experience and professional background. **[A,B,C]**
87. Describe your project end-to-end, including your specific modules. **[B,C]**
88. Explain a widget or UI feature that you built. **[B]**
89. Explain a document upload module from your experience. **[B]**
90. Describe a challenging project situation and how you addressed it. **[C]**
91. Explain your daily responsibilities. **[C]**
92. Explain the Agile process used by your team. **[C]**
93. Explain the reason you are seeking a change. **[A]**
94. Discuss current/last-drawn and expected CTC. **[A,D]**
95. Discuss joining availability and notice period. **[A]**

## Source register

- **A:** [Shubham Diyundi — React.js + Node.js full-stack candidate report, screening, technical and HR rounds; hands-on JSON and API tasks.](https://www.linkedin.com/posts/shubham-diyundi_reactjs-nodejs-javascript-activity-7501106146833756160-c2Yp)
- **B:** [Tadikamalla Ayyappa — Angular Developer, explicitly 4 years of experience; face-to-face interview.](https://www.linkedin.com/posts/tadikamalla-ayyappa-514268286_cognizant-interviewexperience-angulardeveloper-activity-7396493818491088896-VKW2)
- **C:** [Marthandan K — Angular direct walk-in; technical, manager and HR rounds; reported offer.](https://www.linkedin.com/posts/marthandan-k-13916620a_hi-everyone-i-would-like-to-share-my-activity-7407086664084463616-Bmdr)
- **D:** [Myilvaganan Sakthivel — React.js and Node.js technical/managerial interview report.](https://www.linkedin.com/posts/myilvaganan_reactjs-nodejs-javascript-activity-7292035182524612608-82F0)
- **E:** [Taro candidate — Sr. Software Engineer, Cochin, 1 July 2026: Node, React and AWS; reported offer.](https://www.jointaro.com/interviews/companies/cognizant/experiences/sr-software-engineer-cochin-kerala-july-1-2026-accepted-offer-positive-e2bd2e4e/)
- **F:** [Taro candidate — React JS Engineer, Pune, 1 March 2025; face-to-face walk-in.](https://www.jointaro.com/interviews/companies/cognizant/experiences/react-js-engineer-pune-maharashtra-march-1-2025-no-offer-negative-e4fbc2e7/)
- **G:** [Taro candidate — Software Engineer, India, 24 March 2026: MERN, AWS and production scenarios; reported offer.](https://www.jointaro.com/interviews/companies/cognizant/experiences/software-developer-india-march-24-2026-accepted-offer-positive-874fa39e/)
- **H:** [Rounak Natta — React/TypeScript frontend and system design candidate report.](https://www.linkedin.com/posts/rounaknatta_reactjs-frontenddeveloper-javascript-activity-7475392786800844800-5Wtj)
- **I:** [Taro candidate — Angular Engineer, Hyderabad, 1 January 2026; 40-minute discussion.](https://www.jointaro.com/interviews/companies/cognizant/experiences/angular-engineer-hyderabad-telangana-january-1-2026-no-offer-positive-70a62c82/)
- **J:** [Glassdoor — Full Stack Developer interview entry; React, JS OOP and algorithms, and SQL. Exact SQL question/date/experience unavailable.](https://www.glassdoor.com/Interview/Mainly-about-React-How-it-works-and-a-simple-example-for-an-website-structure-with-React-OOP-javascript-questions-some-QTN_2896352.htm)

## Study tracker

| Day | Focus | Done |
|---|---|---|
| 31 Dec 2026 | JavaScript, TypeScript and coding | [ ] |
| 1 Jan 2027 | Node.js, Express and security | [ ] |
| 2 Jan 2027 | Angular and RxJS | [ ] |
| 3 Jan 2027 | React and databases | [ ] |
| 4 Jan 2027 | Production scenarios, project and full mock | [ ] |

