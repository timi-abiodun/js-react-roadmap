# JS + React Roadmap (v2) — Day-by-Day

Follows Stage 1 conventions: testing as a standing habit, Git-every-Saturday, sacrifice priority order, alternating Sunday review. Starts only after Stage 1's Week 15 checkpoint — not concurrently.

---

## PART 1 — JavaScript for Full-Stack Engineers (Weeks 1–7, \~126 hrs)

### Week 1 — Fundamentals

*Focus: Syntactic differences from PHP. Logic carries over; focus on the engine quirks.*

| Day | Focus                                                                                                                                               |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mon | `let`/`const` block scoping vs PHP variable scopes. Primitive types, type coercion, `===` vs `==`.                                                  |
| Tue | Truthy/falsy values (watch out for empty arrays `[]` and objects `{}` being truthy in JS!). Logical operators.                                      |
| Wed | Loops (`for`, `while`, `for...of`). Template literals vs PHP double-quote string interpolation.                                                     |
| Thu | Debugging basics: Chrome DevTools, breakpoints, stepping through JS files, console.log tricks.                                                      |
| Fri | Small drills: data processing utility functions (string manipulation, math conversions).                                                            |
| Sat | **Build:** A standalone command-line JS script running in Node that processes a raw data payload, no framework/DOM. Commit using your Git workflow. |
| Sun | Review (Odd Week): Explain JS type coercion rules and block-scoping boundaries out loud from memory.                                                |

### Week 2 — Functions + Scope

*Focus: Shifting from PHP's class-heavy methods to JS first-class functional programming.*

| Day | Focus                                                                                                                       |
| --- | --------------------------------------------------------------------------------------------------------------------------- |
| Mon | Function declarations vs expressions vs arrow functions. Syntactic nuances.                                                 |
| Tue | Parameters, default parameters, rest parameters (`...args`), return values.                                                 |
| Wed | Lexical scope boundaries (Block vs Function vs Global). How execution context tracks variables.                             |
| Thu | Closures core session — don't rush. Map to PHP's anonymous functions inheriting parent scope via `use ($var)`.              |
| Fri | Callbacks and higher-order functions.                                                                                       |
| Sat | **Build:** Factory functions and closures maintaining private state (e.g., a counter/tracker factory).                      |
| Sun | Review (Even Week): 10 min on a random Phase 3 PostgreSQL topic from Stage 1. Then explain closures out loud without notes. |

### Week 3 — Arrays + Objects

*Focus: Mastering collection processing — maps directly to Laravel Collections.*

| Day | Focus                                                                                                             |
| --- | ----------------------------------------------------------------------------------------------------------------- |
| Mon | `.map()`, `.filter()`, `.reduce()`. Directly compare to Laravel's collection methods.                             |
| Tue | `.find()`, `.some()`, `.every()`, sorting arrays of objects.                                                      |
| Wed | Object properties, nested objects, reading/writing keys via bracket notation.                                     |
| Thu | References vs Values — how copying an array/object copies the reference, leading to accidental mutations.         |
| Fri | Mutating vs non-mutating array operations (`.push()` vs `.concat()`/spread).                                      |
| Sat | **Build:** Data transformation module cleaning/normalizing a complex nested JSON-like structure.                  |
| Sun | Review (Odd Week): Live-code a `.reduce()` mutation pattern mentally and explain how reference copy errors occur. |

### Week 4 — Modern JS + Light OOP

*Focus: Cleaning up data syntax. Skip old prototype theory — modern React relies entirely on functions.*

| Day | Focus                                                                                                                    |
| --- | ------------------------------------------------------------------------------------------------------------------------ |
| Mon | Destructuring arrays and objects. Extracting nested variables cleanly.                                                   |
| Tue | Spread operator, rest patterns, optional chaining (`?.`), nullish coalescing (`??`).                                     |
| Wed | ES Modules: `import`/`export` (default vs named). Organizing multi-file codebases.                                       |
| Thu | JS `class`, `extends`, `super()` — high level only, just grasp how JS mimics the classical OOP you know from PHP.        |
| Fri | Refactoring day: split Week 3's build into ES Modules.                                                                   |
| Sat | **Build:** Multi-file terminal utility (Node), structured with ES modules, destructuring, and classes where appropriate. |
| Sun | Review (Even Week): 10 min on a random Phase 2 Security topic (SQLi or CSRF). Then review ES modules and destructuring.  |

### Week 5 — Async JavaScript

*Focus: The single biggest mental shift for backend developers. JS does not block while waiting.*

| Day | Focus                                                                                                                                                                                                                                                                                                                                   |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mon | Synchronous vs asynchronous execution. JS's single-threaded nature.                                                                                                                                                                                                                                                                     |
| Tue | Promises — states (Pending, Fulfilled, Rejected), handling execution branches.                                                                                                                                                                                                                                                          |
| Wed | Consuming promises via `.then()`/`.catch()` chains.                                                                                                                                                                                                                                                                                     |
| Thu | `async`/`await` — writing async code that reads like synchronous PHP.                                                                                                                                                                                                                                                                   |
| Fri | `Promise.all()` for concurrent operations; catch-block handling in async code.                                                                                                                                                                                                                                                          |
| Sat | Trace the async lifecycle at the level you actually need: sync code → async op fires → op completes → callback/promise continuation queues → event loop picks it up. Explain the *consequence* (e.g., why code after an unawaited promise runs before it resolves), not the internal Call Stack/Microtask/Macrotask queue architecture. |
| Sun | Review (Odd Week): Explain what happens to an async database call when it leaves the main execution thread — consequence-level, not engine-internals-level.                                                                                                                                                                             |

### Week 6 — HTTP + APIs + Browser Fundamentals (Testing Habits Introduced)

*Focus: Connecting JavaScript to the network and the browser. Vitest introduced here, mandatory every Saturday from now on.*

| Day | Focus                                                                                                                                                                                                                                                                                  |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mon | Native `fetch()` API — GET requests, reading payload streams.                                                                                                                                                                                                                          |
| Tue | Mutations: POST, PUT, PATCH, DELETE via `fetch()`. Headers, stringified payloads.                                                                                                                                                                                                      |
| Wed | Auth from the client side: cookies (HttpOnly/Secure/SameSite) vs Authorization-header bearer tokens, and why each has different CSRF exposure. Tie back to Stage 1 Phase 2's server-side CORS/CSRF work rather than treating this as new ground.                                       |
| Thu | DOM basics: `querySelector`, event listeners, event propagation/delegation, form submission handling, `localStorage`/`sessionStorage` for token persistence. (Compressed client-side error handling — network dropouts vs `response.ok` failures — into the tail end of this session.) |
| Fri | **Testing intro:** install Vitest. Write unit tests for a function that formats API search payloads.                                                                                                                                                                                   |
| Sat | **Build:** Script requesting data from a Stage 1 mock API config. Definition of Done: committed via Git branches, includes Vitest unit tests for query-string construction.                                                                                                            |
| Sun | Review (Even Week): 10 min on Stage 1 Week 2 OOP core. Then explain CORS rules, the cookie-vs-bearer-token distinction, and client-side handling out loud.                                                                                                                             |

### Week 7 — Final Vanilla JS Build

*Focus: Capstone — prove your JS can cleanly speak to your PHP code.*

| Day     | Focus                                                                                                                                     |
| ------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Mon–Wed | Build a vanilla JS SPA dashboard connected to a running Laravel API: Login → Token/session persistence → Data table view → Creation Form. |
| Thu     | UI state protections: disabled submit buttons during transit, loading spinners, server-provided validation errors under inputs.           |
| Fri     | Automated Vitest tests asserting profile-formatting functions and request parsers hold under mocked network failures.                     |
| Sat     | Polish & log: finish edge cases, merge via clean PR workflow. Write a review log on what felt clumsy without a framework.                 |
| Sun     | Review (Odd Week): Full retention pass of all core JS themes.                                                                             |

---

## PART 2 — The React Engine (Weeks 8–11, \~72 hrs)

### Week 8 / React Week 1 — JSX + Component Architecture

*Focus: Transitioning UI thinking into Lego-style encapsulated logic components.*

| Day | Focus                                                                                                                                                                      |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mon | JSX syntax rules — why expressions live in `{}`, how it transpiles to `React.createElement`.                                                                               |
| Tue | Functional components and props. Unidirectional data flow.                                                                                                                 |
| Wed | List rendering with `.map()`. Necessity of unique, persistent `key` props.                                                                                                 |
| Thu | Conditional rendering (ternaries, short-circuit `&&`).                                                                                                                     |
| Fri | Set up Vite. Build a multi-file static tree with nested dummy props.                                                                                                       |
| Sat | **Build:** Complex UI mock (e.g., static invoice dashboard). DoD: entirely atomic subcomponents with typed props, zero state, zero deps outside React core, clean Git log. |
| Sun | Review (Even Week): 10 min on Stage 1 Week 3 SOLID patterns. Then explain why React requires unique keys in array rendering.                                               |

### Week 9 / React Week 2 — State Engine + Lifecycle

*Focus: The massive cognitive hurdle — how component data persists across renders.*

| Day | Focus                                                                                                                                                                           |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mon | `useState` — what triggers a re-render. Immutable updates.                                                                                                                      |
| Tue | Event handlers driving state. Controlled components (form inputs bound to state).                                                                                               |
| Wed | Lifting State Up — bubbling state to a shared parent so siblings can sync.                                                                                                      |
| Thu | `useEffect` — side effects, dependency array, cleanups. Don't skim; controls data-fetching lifecycle triggers.                                                                  |
| Fri | Install React Testing Library + Vitest. Write assertions for a button click updating on-screen text.                                                                            |
| Sat | **Build:** Interactive component with local state (e.g., multi-step onboarding quiz). DoD: zero DB integration, fully covered by RTL specs asserting validation and navigation. |
| Sun | Review (Odd Week): Explain the lifecycle stages of a `useEffect` with empty vs variable-populated dependencies.                                                                 |

### Week 10 / React Week 3 — Connecting to Your Backend

*Focus: Merging React's render timeline with your server's data stream.*

| Day | Focus                                                                                                                                                                                                              |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Mon | `fetch` + `useEffect` to load resources on mount.                                                                                                                                                                  |
| Tue | Mapping server JSON into dynamic component loops with loading/error gates.                                                                                                                                         |
| Wed | Mutation actions (POST/PATCH/DELETE) via React form submissions to real controllers.                                                                                                                               |
| Thu | Optimistic vs pessimistic state handling — update UI before vs after server confirmation.                                                                                                                          |
| Fri | Component mock tests asserting correct behavior when the Laravel backend returns a 422.                                                                                                                            |
| Sat | **Build:** React feature workspace pulling/pushing records against a running Laravel Sanctum API. DoD: listing, creation, validation rendering, automated mock test coverage.                                      |
| Sun | Review (Even Week): 10 min on Stage 1 Week 8 caching. Connect how React state behaves as a temporary client-side data holder (note: not the same problem caching solves — worth not over-stretching this analogy). |

### Week 11 / React Week 4 — Production Full-Stack Build

*Focus: Final integration checkpoint.*

| Day     | Focus                                                                                                                                                                        |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mon–Wed | **Final Project:** Loyalty Program frontend against your existing Laravel API — auth, purchase history, achievement/badge display, cashback calculations, protected routing. |
| Thu     | Optimistic updates on deletion, loading indicators for slow connections, secured form actions.                                                                               |
| Fri     | End-to-end tests (Vitest/RTL) covering auth states and layout rendering.                                                                                                     |
| Sat     | **Review & post-mortem:** self-critique log — where you fought the framework vs your own design. This becomes your gap ledger going forward.                                 |
| Sun     | Rest.                                                                                                                                                                        |

---

**Total: 11 weeks (7 JS + 4 React), starting after Stage 1's Week 15 checkpoint.**

**Changelog from v1:**

1. Week 5 Sat/Sun reworded from event-loop-internals framing to consequence-level async lifecycle framing.
2. Week 6 renamed to include "Browser Fundamentals"; Thursday now covers DOM/events/forms/storage (compressed original error-handling content into the same day).
3. Week 6 Wednesday's auth line expanded to explicitly name cookie (HttpOnly/Secure/SameSite) vs bearer-token distinction and tie it back to Stage 1 Phase 2.
4. Week 11 final project swapped from Task Board to Loyalty Program frontend, to avoid a third repetitive CRUD task-manager build.

*Open item: a Vite + React + Vitest boilerplate setup script was offered for a frictionless start at Week 8 — worth deciding on separately when that week gets closer.*
