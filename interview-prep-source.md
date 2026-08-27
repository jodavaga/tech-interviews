# Full-Stack JavaScript Interview Preparation Guide
### Position: JavaScript Fullstack Engineer (GraphQL · TypeScript · Next.js · Storybook)
### Source of Truth — HTML renders from this file

---

## 1. JavaScript Core & Advanced

---

### 1.1 Closures

#### What is it?

A **closure** is when a function "remembers" the variables from the scope where it was created, even after that outer scope has finished executing.

Normally, when a function finishes running, its local variables are destroyed. A closure breaks that rule: if an inner function references those variables, JavaScript keeps them alive — attached to the inner function — for as long as the inner function exists.

**Mental model:** Imagine you write a note inside a room, then leave and close the door. Normally everything disappears. But with a closure, the function takes a private copy of the room's variables with it.

#### Why it matters in interviews
- Powers **private state** — encapsulation without classes
- Foundation of **React hooks** — useState itself is built on closures
- Common source of subtle **bugs in loops** that interviewers love to test
- Used in **memoization**, event handlers, and module patterns

#### Basic Example

```javascript
function makeCounter(start = 0) {
  // `count` lives in makeCounter's scope.
  // Normally it would be gone after makeCounter returns.
  let count = start;

  // These inner functions CLOSE OVER `count` — they keep it alive.
  return {
    increment: () => ++count,
    decrement: () => --count,
    value:     () => count,
    reset:     () => { count = start; },
  };
}

const counter = makeCounter(10);
counter.increment(); // 11
counter.increment(); // 12
counter.value();     // 12

// `count` is NOT accessible from outside — it's private
console.log(counter.count); // undefined — true encapsulation
```

#### Classic Bug: Closures in Loops

```javascript
// BROKEN — all timeouts print "3"
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1000);
}
// Output: 3, 3, 3
// WHY: `var` is function-scoped. All 3 closures share the SAME `i`.
// By the time the timeout fires, the loop has finished and i = 3.

// FIX 1: use `let` — block-scoped, each iteration gets its own `i`
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1000);
}
// Output: 0, 1, 2 ✅

// FIX 2: IIFE — capture the current value in a new scope
for (var i = 0; i < 3; i++) {
  ((capturedI) => {
    setTimeout(() => console.log(capturedI), 1000);
  })(i);
}
// Output: 0, 1, 2 ✅
```

#### Real-World Scenario: Memoization

```javascript
function memoize(fn) {
  // `cache` is CLOSED OVER — persists between calls, invisible outside
  const cache = new Map();

  return function(...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key); // Cache HIT
    const result = fn(...args);
    cache.set(key, result);
    return result;
  };
}

const fastFib = memoize(fibonacci);
fastFib(40); // Slow — computed fresh
fastFib(40); // Instant — from cache
```

#### Real-World Scenario: Race Condition Prevention in Search

```javascript
function useSearch(query) {
  const [results, setResults] = useState([]);

  useEffect(() => {
    let cancelled = false; // Each effect gets its OWN copy — this is the closure

    async function search() {
      const data = await searchAPI(query);
      if (!cancelled) setResults(data); // Only update if still relevant
    }

    search();
    return () => { cancelled = true; }; // Cleanup: cancel stale effect
  }, [query]);

  return results;
}
```

---

### 1.2 Event Loop & Asynchronous JavaScript

#### What is it?

JavaScript is **single-threaded** — it has one call stack and can only execute one piece of code at a time. Yet it handles network requests, timers, and user events without freezing. The secret is the **Event Loop**.

The Event Loop continuously checks: is the Call Stack empty? If yes, pull the next task from the queue. There are TWO queues with different priorities:

- **Microtask Queue** — Promise callbacks (`.then`, `async/await`). Always drained *completely* before macrotasks.
- **Macrotask Queue** — `setTimeout`, `setInterval`, DOM events, I/O.

**Rule:** Run all synchronous code → drain ALL microtasks → pick ONE macrotask → repeat.

#### Execution Order — Classic Interview Question

```javascript
console.log('A'); // 1 — synchronous

setTimeout(() => console.log('B'), 0); // Macrotask (even with 0ms!)

Promise.resolve()
  .then(() => console.log('C'))  // Microtask
  .then(() => console.log('D')); // Microtask (chained)

console.log('E'); // 2 — synchronous

// OUTPUT: A, E, C, D, B
// A & E: synchronous → run immediately
// C & D: microtasks → run BEFORE any macrotask
// B: macrotask → runs last (even with 0ms delay!)
```

#### Real-World: Parallel vs Sequential Fetching

```javascript
// SEQUENTIAL — 3 seconds total
async function loadSlow(userId) {
  const user    = await fetchUser(userId);    // 1s
  const orders  = await fetchOrders(userId);  // 1s (starts after user)
  const metrics = await fetchMetrics(userId); // 1s (starts after orders)
  return { user, orders, metrics };
}

// PARALLEL — ~1 second total
async function loadFast(userId) {
  const [user, orders, metrics] = await Promise.all([
    fetchUser(userId),    // All 3 start simultaneously
    fetchOrders(userId),
    fetchMetrics(userId),
  ]);
  return { user, orders, metrics };
}

// SAFE PARALLEL — show partial results even if some fail
async function loadSafe(userId) {
  const results = await Promise.allSettled([
    fetchUser(userId),
    fetchOrders(userId),
  ]);
  return {
    user:   results[0].status === 'fulfilled' ? results[0].value : null,
    orders: results[1].status === 'fulfilled' ? results[1].value : [],
  };
}
```

---

### 1.3 Prototypal Inheritance & the `this` Keyword

#### What is it?

In JavaScript, objects inherit directly from other objects via a hidden `[[Prototype]]` link. When you access a property, JavaScript walks the **prototype chain** until it finds it or hits `null`. Modern `class` syntax is **syntactic sugar** — it still uses the same prototype chain underneath.

`this` refers to the **object that called the function** — determined at call time, not at definition time.

```javascript
// 1. Method call — `this` = the object before the dot
const user = {
  name: 'Alice',
  greet() { return `Hello, I'm ${this.name}`; }
};
user.greet(); // "Hello, I'm Alice" ✅

// 2. Detached function — `this` is LOST
const greet = user.greet;
greet(); // "Hello, I'm undefined" ❌

// 3. Arrow function — lexical `this` (inherited from enclosing scope)
class Timer {
  constructor() { this.ticks = 0; }
  start() {
    setInterval(() => {
      this.ticks++; // ✅ `this` is Timer instance
    }, 1000);
  }
}

// 4. Explicit binding
function introduce(greeting) {
  return `${greeting}, I'm ${this.name}`;
}
const person = { name: 'Bob' };
introduce.call(person, 'Hello');   // "Hello, I'm Bob"
const bound = introduce.bind(person);
bound('Hi'); // "Hi, I'm Bob"
```

---

### 1.4 Functional Patterns: map, filter, reduce

#### What are they?

Higher-order functions from functional programming. They transform data declaratively — describing *what* you want, not *how* to do it. No mutation, no explicit loops.

- **map** — Transform every item. Same count in and out.
- **filter** — Keep only items passing a test. Fewer or equal items out.
- **reduce** — Combine all items into ONE value: number, object, array, string.

```javascript
const orders = [
  { id: 1, product: 'Laptop', price: 1200, qty: 1, status: 'shipped',   category: 'Electronics' },
  { id: 2, product: 'Mouse',  price: 25,   qty: 3, status: 'pending',   category: 'Electronics' },
  { id: 3, product: 'Desk',   price: 450,  qty: 1, status: 'shipped',   category: 'Furniture'   },
];

// map — add a computed `total` field to each order
const withTotals = orders.map(o => ({ ...o, total: o.price * o.qty }));

// filter — only shipped orders
const shipped = orders.filter(o => o.status === 'shipped');

// reduce — total revenue from shipped orders
const revenue = orders
  .filter(o => o.status === 'shipped')
  .reduce((sum, o) => sum + o.price * o.qty, 0);
// 1200 + 450 = 1650

// Advanced reduce — group by category
const byCategory = orders.reduce((groups, order) => {
  const key = order.category;
  if (!groups[key]) groups[key] = [];
  groups[key].push(order);
  return groups;
}, {});
// { Electronics: [...], Furniture: [...] }
```

---

### 1.5 Modules & Tree Shaking

#### What are ES Modules?

Before ES Modules (pre-2015), all JavaScript ran in ONE global scope. Every script tag polluted `window`. Libraries clashed. Files had to load in exact order. ES Modules fixed this: every file is its own isolated scope, you explicitly `export` what you share and `import` only what you need. The browser and bundlers can analyze the dependency graph *statically* — before running any code.

#### What is Tree Shaking?

**Tree shaking** is a build optimization where a bundler (Webpack, Rollup, Vite) analyzes your `import`/`export` statements and **removes code that is never used anywhere in your app**.

The name is a metaphor: picture your codebase as a tree. You shake it. Dead branches — unused code — fall off. The result is a smaller JavaScript bundle that downloads and runs faster.

**Critical requirement:** Tree shaking ONLY works with ES Modules. It does NOT work with CommonJS (`require()`) because `require()` is dynamic — the bundler cannot know statically which exports will be used.

```javascript
// math-utils.js — library with 6 exports
export const add        = (a, b) => a + b;
export const subtract   = (a, b) => a - b;
export const multiply   = (a, b) => a * b;
export const squareRoot = (n) => Math.sqrt(n);
export const factorial  = (n) => n <= 1 ? 1 : n * factorial(n-1);

// app.js — only imports add
import { add } from './math-utils';
add(2, 3);

// After bundling:
//   add → imported and used → KEEP ✅
//   subtract, multiply, squareRoot, factorial → REMOVED ❌
// Final bundle contains ONLY add!
```

#### The Lodash Problem — Real Impact

```javascript
// BAD — CommonJS: pulls in ENTIRE lodash (~72KB gzipped)
const _ = require('lodash');
_.debounce(fn, 300);
// Used ONE function, shipped 300+ to every user!

// GOOD — ES Module import from lodash-es (tree-shakable)
import { debounce } from 'lodash-es';
// Bundler includes ONLY debounce (~2KB). Savings: ~70KB!

// Icon libraries: same principle
import { Home, Bell, User } from 'lucide-react';
// Only these 3 icons bundled — not the other 1000+
```

#### The Barrel File Problem

A barrel file (`index.js` that re-exports everything) can defeat tree shaking — bundler may pull in ALL exports even if you only need one.

```javascript
// ⚠️ components/index.js — barrel file
export { Button }      from './Button';
export { RichEditor }  from './RichEditor';  // Heavy — 50KB
export { VideoPlayer } from './VideoPlayer'; // Heavy — 200KB

// You only want Button but may get all 3!
import { Button } from './components';

// ✅ Fix: import directly from the file
import { Button } from './components/Button';

// ✅ Fix: mark as side-effect free in package.json
// { "sideEffects": false }
```

> **One-sentence interview summary:** "Tree shaking is dead-code elimination where bundlers like Vite and Webpack statically analyze ES Module import/export statements to identify which exports are actually used, then strip everything else — most visible impact is with large libraries where you might use one function but accidentally ship 300."

---

## 2. TypeScript

---

### 2.1 Why TypeScript?

JavaScript is dynamically typed — you find type errors at **runtime**, in production, affecting real users. TypeScript adds a static type system that catches these at **compile time**, in your editor, before you run the code. TypeScript also serves as **living documentation**.

```typescript
// Pure JavaScript — bugs only appear at runtime
function calculateDiscount(price, percentage) {
  return price * (percentage / 100);
}
calculateDiscount(100, "20"); // Returns NaN — no warning!
calculateDiscount();          // Returns NaN — no error!

// TypeScript — catches ALL of these in your editor
function calculateDiscount(price: number, percentage: number): number {
  return price * (percentage / 100);
}
calculateDiscount(100, "20"); // ERROR: string not assignable to number
calculateDiscount();          // ERROR: Expected 2 arguments, got 0
```

---

### 2.2 Core Types & Interfaces vs Type Aliases

```typescript
// interface — for object shapes; can be extended
interface User {
  id: number;
  name: string;
  email: string;
  role: 'admin' | 'editor' | 'viewer'; // Literal union type
  createdAt?: Date;                     // Optional field
}

// type — for unions, intersections, primitives, tuples
type ID = string | number;          // Union — only possible with `type`
type Point = [number, number];      // Tuple
type Status = 'active' | 'inactive' | 'banned';

// Rule of thumb:
// - `interface` for object shapes you'll extend or implement
// - `type` for everything else (unions, intersections, mapped types)
```

---

### 2.3 Generics

#### What is a Generic?

A generic is a **type-level variable** — a placeholder filled with a specific type when the function is actually called. It lets you write code that is both reusable AND type-safe.

```typescript
// Without generics — duplicated code
function getFirstString(arr: string[]): string { return arr[0]; }
function getFirstNumber(arr: number[]): number { return arr[0]; }

// With generics — one function, fully type-safe
function getFirst<T>(arr: T[]): T { return arr[0]; }
//              ^ T is the placeholder — TypeScript fills it at call time

const str  = getFirst(['hello', 'world']); // T=string → str: string
const num  = getFirst([1, 2, 3]);           // T=number → num: number
```

#### Real-World: Generic API Response Wrapper

```typescript
interface ApiResponse<T> {
  data: T | null;
  status: 'success' | 'error';
  error: string | null;
}

async function apiFetch<T>(url: string): Promise<ApiResponse<T>> {
  try {
    const res = await fetch(url);
    const data: T = await res.json();
    return { data, status: 'success', error: null };
  } catch (err) {
    return { data: null, status: 'error', error: (err as Error).message };
  }
}

const userRes = await apiFetch<User>('/api/users/1');
userRes.data?.name;   // TypeScript: string ✅
userRes.data?.price;  // ERROR: price does not exist on User ❌
```

---

### 2.4 Utility Types

TypeScript ships with built-in utility types that transform other types. Instead of redefining types from scratch, you compose new ones from existing ones.

```typescript
interface Product {
  id: string; name: string; price: number; inStock: boolean;
}

// Partial<T> — all fields optional. Use case: PATCH requests
type ProductUpdate = Partial<Product>;
updateProduct('abc', { price: 29.99 }); // Only price changed ✅

// Pick<T, Keys> — keep only specified fields
type ProductCard = Pick<Product, 'id' | 'name' | 'price'>;

// Omit<T, Keys> — exclude fields. Use case: new product (no id yet)
type NewProduct = Omit<Product, 'id'>;

// Readonly<T> — prevent mutation
const p: Readonly<Product> = { id: '1', name: 'Laptop', price: 1200, inStock: true };
p.price = 999; // ERROR: read-only property ❌

// Record<Keys, Value> — typed key-value map
type OrderStatus = 'pending' | 'shipped' | 'delivered' | 'cancelled';
const statusConfig: Record<OrderStatus, { label: string; color: string }> = {
  pending:   { label: 'Pending',   color: 'yellow' },
  shipped:   { label: 'Shipped',   color: 'purple' },
  delivered: { label: 'Delivered', color: 'green'  },
  cancelled: { label: 'Cancelled', color: 'red'    },
}; // Forget a status? TypeScript errors immediately ✅
```

---

### 2.5 Type Guards

When you have a union type, TypeScript doesn't know which specific type you have at runtime. A **type guard** is a runtime check that narrows the union.

```typescript
// Discriminated union — shared `kind` field identifies each type
type Shape =
  | { kind: 'circle';    radius: number }
  | { kind: 'rectangle'; width: number; height: number };

function area(shape: Shape): number {
  switch (shape.kind) {
    case 'circle':
      return Math.PI * shape.radius ** 2; // TypeScript KNOWS radius exists
    case 'rectangle':
      return shape.width * shape.height;  // TypeScript KNOWS width+height exist
  }
}

// Custom type guard function
interface AdminUser   { role: 'admin'; permissions: string[] }
interface RegularUser { role: 'user';  favoriteItems: string[] }
type AppUser = AdminUser | RegularUser;

function isAdmin(user: AppUser): user is AdminUser {
  return user.role === 'admin';
}

function renderNav(user: AppUser) {
  if (isAdmin(user)) {
    return AdminNav(user.permissions); // TypeScript: AdminUser ✅
  }
  return UserNav(user.favoriteItems); // TypeScript: RegularUser ✅
}
```

---

## 3. GraphQL

---

### 3.1 What is GraphQL & Why It Exists

#### The REST Problem

Imagine building a social media mobile app profile page. You need: user name, avatar, last 3 post titles, and follower count. In REST, you need **3 separate HTTP requests**:

```
GET /api/users/123      → 20 fields returned. You needed 3. → OVER-FETCHING.
GET /api/users/123/posts → full post objects. You needed titles. → OVER-FETCHING.
GET /api/users/123/followers → full user objects. You needed a count. → OVER-FETCHING.

Total: 3 round trips. On a slow mobile connection = 1-2 extra seconds.
```

This has two names: **over-fetching** (getting more data than you need) and **under-fetching** (needing multiple requests because one is not enough).

#### GraphQL's Solution: Ask For Exactly What You Need

GraphQL is a **query language** — the client describes the exact shape of the data it wants, and the server returns exactly that shape. One endpoint (`/graphql`) handles everything.

Think of REST as ordering from a fixed menu: "I'll have the User Combo #3 — comes with 20 fields whether you want them or not." GraphQL is like ordering à la carte: "I'll have name, avatar, followerCount, and just the titles of the last 3 posts please."

```graphql
# ONE request — exactly what the profile page needs
query GetProfilePage($userId: ID!) {
  user(id: $userId) {
    name           # ✓ included
    avatar         # ✓ included
    followerCount  # ✓ just the number, not full follower objects
    recentPosts(limit: 3) {
      title        # ✓ just the title, not the full content
    }
  }
}
```

**REST vs GraphQL comparison:**

| Topic | REST | GraphQL |
|-------|------|---------|
| Endpoints | Many (/users, /posts, /comments) | One (/graphql) |
| Data shape | Fixed by server | Defined by client |
| Over-fetching | Common | Eliminated |
| Multiple resources | Multiple round trips | One query, nested |
| Type system | Optional (OpenAPI) | Built-in, enforced |
| Real-time | Polling or SSE | Subscriptions (WebSocket) |
| Versioning | /v1, /v2, /v3... | Evolve schema, deprecate fields |

---

### 3.2 Schema Definition Language (SDL)

The schema is the **contract signed by both teams**. Frontend and backend agree on it first, then both sides develop in parallel. It also acts as **automatic documentation** — tools like GraphQL Playground read the schema and generate interactive API docs with zero extra work.

```graphql
# === SCALAR TYPES ===
# Built-in: Int, Float, String, Boolean, ID
scalar DateTime
scalar URL
scalar EmailAddress

# === OBJECT TYPES ===
type User {
  id:        ID!            # ID scalar, ! = NON-NULL (required)
  name:      String!
  email:     EmailAddress!
  avatar:    URL            # No ! = NULLABLE (optional field)
  bio:       String
  posts:     [Post!]!       # Non-null array of non-null Posts
  followers: [User!]!       # Self-referencing relationship
  createdAt: DateTime!
}

type Post {
  id:        ID!
  title:     String!
  content:   String
  published: Boolean!
  tags:      [String!]!
  author:    User!          # Relationship to User type
  createdAt: DateTime!
}

# === INPUT TYPES — for mutation arguments ===
input CreatePostInput {
  title:   String!
  content: String
  tags:    [String!]
}

# === ROOT TYPES ===
type Query {
  user(id: ID!): User
  posts(published: Boolean, page: Int): [Post!]!
}

type Mutation {
  createPost(input: CreatePostInput!): Post!
  updatePost(id: ID!, input: CreatePostInput!): Post
  deletePost(id: ID!): Boolean!
  publishPost(id: ID!): Post!
}

type Subscription {
  postPublished: Post!
  commentAdded(postId: ID!): Comment!
}
```

#### Understanding Non-Null vs Nullable

```graphql
name:  String!    # Server GUARANTEES a string. Client can use directly.
bio:   String     # May be null. Client must check: user.bio ?? 'No bio yet'

posts: [Post!]!   # Array always exists, each Post always exists
posts: [Post!]    # Array MAY be null, but each Post in it always exists
posts: [Post]!    # Array always exists, but individual Posts may be null
posts: [Post]     # Array may be null, individual Posts may be null
```

---

### 3.3 Queries, Mutations & Subscriptions

GraphQL has exactly three kinds of operations:
- **Query** — READ data. Like HTTP GET. Safe to repeat, can be cached.
- **Mutation** — WRITE data (create, update, delete). Like HTTP POST/PUT/DELETE. Runs sequentially.
- **Subscription** — LISTEN for real-time events. WebSocket connection that stays open.

```graphql
# --- QUERIES ---

# Basic query with variable
query GetUser($id: ID!) {
  user(id: $id) { id name email }
}

# Aliases — rename fields to avoid conflicts
query GetBothUsers {
  admin: user(id: "1") { name email }   # renamed to "admin"
  member: user(id: "2") { name email }  # renamed to "member"
}

# Fragments — reusable field selections (DRY principle)
fragment UserCard on User {
  id name avatar
}

query GetFeed {
  posts {
    title
    author { ...UserCard }    # reuse fragment
    comments {
      author { ...UserCard }  # same fragment, different context
    }
  }
}

# --- MUTATIONS ---

# Always return the updated object so client can sync its cache
mutation CreatePost($input: CreatePostInput!) {
  createPost(input: $input) {
    id          # Server-generated — client needs this
    title
    published
    createdAt   # Server-generated timestamp
  }
}

mutation PublishPost($id: ID!) {
  publishPost(id: $id) {
    id
    published   # Return new value so client knows state changed
  }
}

# --- SUBSCRIPTIONS ---

# Client opens a WebSocket — server pushes events
subscription OnNewComment($postId: ID!) {
  commentAdded(postId: $postId) {
    id body
    author { name avatar }
    createdAt
  }
}
# Use cases: chat, live notifications, collaborative editing,
# real-time dashboards, live sports scores
```

> **Interview tip:** Queries are **idempotent** (safe to repeat, can be cached). Mutations signal intent to change state, run sequentially in a request, and cannot be cached. Never use a query for a write operation.

---

### 3.4 Apollo Client in React

Apollo Client handles: sending queries, caching results, keeping UI in sync with server state, and loading/error states. When you fetch a user via a query, Apollo stores the result in a normalized cache — if you later update that user via a mutation, Apollo can automatically update every component that shows that user's data.

```typescript
// Setup
export const client = new ApolloClient({
  link: new HttpLink({ uri: '/graphql' }),
  cache: new InMemoryCache(),
});

// Wrap your app
function App() {
  return (
    <ApolloProvider client={client}>
      <Router />
    </ApolloProvider>
  );
}

// useQuery — fetching data
const GET_POSTS = gql`
  query GetPosts($page: Int!) {
    posts(page: $page, pageSize: 10) {
      id title published
      author { name avatar }
    }
  }
`;

function PostFeed() {
  const { data, loading, error, fetchMore } = useQuery(GET_POSTS, {
    variables: { page: 1 },
    fetchPolicy: 'cache-and-network',
    // cache-first:        use cache, only fetch if cache miss (default)
    // network-only:       always fetch, never use cache
    // cache-and-network:  show cache immediately, then update with fresh data
    // no-cache:           fetch always, don't store in cache
  });

  if (loading) return <Spinner />;
  if (error) return <ErrorMessage msg={error.message} />;

  return (
    <div>
      {data.posts.map(post => <PostCard key={post.id} post={post} />)}
      <button onClick={() => fetchMore({ variables: { page: 2 } })}>
        Load More
      </button>
    </div>
  );
}

// useMutation — writing data with optimistic update
const PUBLISH_POST = gql`
  mutation PublishPost($id: ID!) {
    publishPost(id: $id) { id published }
  }
`;

function PostCard({ post }) {
  const [publishPost, { loading }] = useMutation(PUBLISH_POST, {
    // OPTIMISTIC UPDATE: update the UI instantly before server responds
    // If the server fails, Apollo rolls this back automatically
    optimisticResponse: {
      publishPost: { __typename: 'Post', id: post.id, published: true },
    },
    update(cache, { data: { publishPost } }) {
      cache.modify({
        id: cache.identify(publishPost),
        fields: { published: () => true },
      });
    },
  });

  return (
    <button
      disabled={post.published || loading}
      onClick={() => publishPost({ variables: { id: post.id } })}
    >
      {loading ? 'Publishing...' : 'Publish'}
    </button>
  );
}
```

---

### 3.5 Resolvers — How GraphQL Fetches Data

When GraphQL receives a query, it does not magically know where data lives. **Resolvers** are the functions that actually fetch data for each field. Think of it like a restaurant: the menu (schema) describes what you can order. The kitchen (resolvers) is where the cooking happens.

Every resolver receives 4 arguments: `parent`, `args`, `context`, `info`.

```typescript
const resolvers = {
  Query: {
    // Resolver for: query { user(id: "123") { ... } }
    user: async (parent, { id }, context) => {
      if (!context.user) throw new AuthError('Must be logged in');
      return context.db.user.findUnique({ where: { id } });
    },

    posts: async (parent, { published }, context) => {
      return context.db.post.findMany({
        where: published !== undefined ? { published } : {},
        orderBy: { createdAt: 'desc' },
      });
    },
  },

  Mutation: {
    createPost: async (parent, { input }, context) => {
      if (!context.user) throw new AuthError('Must be logged in');
      return context.db.post.create({
        data: { ...input, authorId: context.user.id },
      });
    },
  },

  // FIELD RESOLVERS: run for every Post object in any response
  Post: {
    // parent is the Post row from the database
    author: async (parent, args, context) => {
      // parent.authorId is available from the Query resolver
      return context.db.user.findUnique({ where: { id: parent.authorId } });
      // ↑ This is the N+1 bug! Runs once per post. See next section.
    },
  },
};
```

#### How GraphQL Executes a Query — Step by Step

```
Query received:
query {
  posts {           ← 1. Query.posts resolver runs → returns array of 10 posts
    title           ← 2. Default resolver: post.title (no code needed)
    author {        ← 3. Post.author resolver runs FOR EACH of the 10 posts
      name          ← 4. Default resolver: user.name
    }
  }
}

Execution:
Step 1:  Query.posts runs ———— 1 DB query — returns [post1, post2, ..., post10]
Step 2:  Post.author(post1) —— 1 DB query — returns user for post1
Step 3:  Post.author(post2) —— 1 DB query — returns user for post2
...
Step 11: Post.author(post10) — 1 DB query — returns user for post10

Total: 11 DB queries. THIS IS THE N+1 PROBLEM.
```

---

### 3.6 The N+1 Problem & DataLoader

#### Building Intuition Before Code

Picture a school database. You want to print a list of 30 students and their teacher's name.

**The naive approach:**
1. Fetch all 30 students — **1 database query**
2. For student 1, fetch their teacher — **1 database query**
3. For student 2, fetch their teacher — **1 database query**
4. ... repeat 30 times total

Total: **31 queries** (1 + 30). With 1,000 students: **1,001 queries**. This is the N+1 problem: 1 query to get N items, then N more queries to get related data for each item.

**The smart approach:**
1. Fetch all 30 students — **1 database query**
2. Collect all teacher IDs: [5, 5, 12, 5, 8, 12, ...] (many duplicates)
3. Fetch teachers WHERE id IN (5, 8, 12) — **1 database query**
4. Match teachers to students in memory

Total: **2 queries**, regardless of how many students. That is DataLoader's entire job.

#### Seeing the Bug in Code

```typescript
// The Query resolver returns 10 posts in ONE query. Fine so far.
Query: {
  posts: async (_, __, ctx) => {
    return ctx.db.post.findMany(); // 1 query, returns 10 posts
  }
}

// The field resolver runs ONCE PER POST.
// GraphQL calls this function 10 times — once for each post in the list.
// Each call fires a separate database query.
Post: {
  author: async (post, _, ctx) => {
    return ctx.db.user.findUnique({
      where: { id: post.authorId } // ← different authorId each time
    });
    // Called 10 times = 10 separate DB queries
    // Total: 1 (posts) + 10 (authors) = 11 queries
    // With 100 posts: 101 queries
    // With 1000 posts: 1001 queries — your DB collapses
  }
}
```

#### How DataLoader Works — The Batching Mechanic

DataLoader solves N+1 using two techniques:

**1. Batching** — DataLoader waits for the current event loop tick to finish, collects ALL the `.load(id)` calls that happened during that tick, then fires ONE batch query with all the IDs at once. It's like a shuttle bus: instead of 10 taxis (10 queries), wait a moment and put everyone on one bus (1 query).

**2. Caching** — Within a single request, if two posts have the same author, DataLoader only fetches that author once. The second `.load(sameId)` returns the cached result instantly.

```
Event Loop Tick:

Post.author(post1) calls userLoader.load("user-5")   ← queued
Post.author(post2) calls userLoader.load("user-12")  ← queued
Post.author(post3) calls userLoader.load("user-5")   ← queued (duplicate!)
Post.author(post4) calls userLoader.load("user-8")   ← queued
... (10 total .load() calls)

Tick ends. DataLoader fires ONE batch function with unique IDs:
SELECT * FROM users WHERE id IN ("user-5", "user-12", "user-8")
                                  ^^^ only 3 unique IDs, not 10

Results distributed back to each resolver:
post1 author → user-5 result
post2 author → user-12 result
post3 author → user-5 result  ← served from cache, no extra query
post4 author → user-8 result
...

Total DB queries: 2 (1 for posts + 1 for all authors)
No matter if you have 10, 100, or 1000 posts.
```

#### DataLoader Implementation

```typescript
import DataLoader from 'dataloader';

// The batch function: receives an ARRAY of IDs, returns an ARRAY of results
// CRITICAL: result[i] MUST correspond to ids[i] — order must match!
function createUserLoader(db: PrismaClient) {
  return new DataLoader<string, User>(async (userIds: readonly string[]) => {
    // ONE query for ALL IDs collected this tick
    const users = await db.user.findMany({
      where: { id: { in: [...userIds] } },
    });

    // Build a map for O(1) lookup
    const userMap = new Map(users.map(u => [u.id, u]));

    // Return results in the SAME ORDER as input IDs (DataLoader requirement)
    return userIds.map(id =>
      userMap.get(id) ?? new Error('User ' + id + ' not found')
    );
  });
}

// IMPORTANT: Create NEW loaders per REQUEST, never share across requests!
// Sharing would serve user A's data to user B (security bug + stale data)
function createContext(req: Request) {
  return {
    user: getUserFromToken(req.headers.authorization),
    db,
    loaders: {
      userLoader: createUserLoader(db), // fresh per request
    },
  };
}
```

```typescript
// Fixed resolvers using DataLoader
Post: {
  // Before (N+1): separate DB query per post
  // author: async (post, _, ctx) => ctx.db.user.findUnique({ where: { id: post.authorId } })

  // After (batched): all 10 posts call .load(), DataLoader fires ONE query
  author: (post, _, ctx) => ctx.loaders.userLoader.load(post.authorId),
  // DataLoader collects ALL .load() calls from this tick,
  // then calls the batch function ONCE with all IDs
},

Comment: {
  // Same userLoader! If a post author and a comment author are the same person,
  // DataLoader serves the second one from cache — zero extra queries.
  author: (comment, _, ctx) => ctx.loaders.userLoader.load(comment.authorId),
},
```

#### Before vs After: The Numbers

| Scenario | Without DataLoader | With DataLoader |
|---|---|---|
| 10 posts, fetch authors | 11 queries | **2 queries** |
| 100 posts, fetch authors | 101 queries | **2 queries** |
| 100 posts + 500 comments, fetch authors | 601 queries | **2 queries** |
| Same author appears 50 times | 50 queries for same user | **1 query (cached)** |

> **Interview answer:** "The N+1 problem happens in GraphQL when a field resolver runs a separate database query for each item in a list. If you fetch 100 posts and each needs its author, you fire 101 queries instead of 2. DataLoader solves this by collecting all IDs requested during an event loop tick and firing one batched query for all of them. It also caches results within the request, so if the same ID appears multiple times, the database is only hit once."

---

## 4. Next.js

---

### 4.1 Rendering Strategies

Before writing any page, ask: **where and when is the HTML generated?** The answer determines performance, SEO, infrastructure cost, and data freshness.

#### CSR — Client-Side Rendering

The server sends an almost-empty HTML shell with a `<script>` tag. The browser downloads JS, runs it, fetches data from an API, and finally renders the UI. The user sees a blank or loading screen until all of this completes.

```
User visits /dashboard
  → Server returns: <html><div id="root"></div><script src="bundle.js"></script></html>
  → Browser downloads bundle.js (could be 200KB+)
  → JavaScript runs, calls fetch('/api/dashboard-data')
  → API responds with data
  → React renders the UI
  → User FINALLY sees something (could be 2-4 seconds on slow connection)

Good for:  Authenticated dashboards, real-time tools, apps where SEO doesn't matter
Bad for:   Marketing pages, blogs, anything that needs to be fast on first load
```

#### SSG — Static Site Generation

HTML is generated **once at build time**. The resulting HTML files are deployed to a CDN. Every user gets the same pre-built HTML file, served from the edge closest to them. This is the fastest possible delivery — no server computation per request.

```
Build time (happens once):
  → Next.js fetches data from your CMS/API
  → Generates HTML files for every page
  → Deploys to CDN in 30+ cities worldwide

User visits /blog/my-post:
  → CDN serves pre-built HTML in <50ms from nearest edge server
  → No database. No server. Just a file being served.
  → User sees content INSTANTLY

Good for:  Blog posts, marketing pages, docs, product landing pages
Bad for:   User-specific content, data that changes frequently
```

```typescript
// app/blog/[slug]/page.tsx

// Tells Next.js: "pre-build HTML for ALL these slugs at build time"
export async function generateStaticParams() {
  const posts = await fetch('https://cms.example.com/posts')
    .then(r => r.json());
  return posts.map((post) => ({ slug: post.slug }));
  // Returns: [{ slug: 'hello-world' }, { slug: 'learning-graphql' }, ...]
  // Next.js pre-builds /blog/hello-world, /blog/learning-graphql, etc.
}

// This function runs at BUILD TIME, not at request time
export default async function BlogPost({ params }) {
  const post = await fetch('https://cms.example.com/posts/' + params.slug, {
    cache: 'force-cache', // Cache forever — this is SSG behavior
  }).then(r => r.json());

  return <Article post={post} />;
}
```

#### SSR — Server-Side Rendering

HTML is generated **fresh on every single request**. When a user visits the page, your server fetches the latest data, renders the HTML, and sends it back. Every user can get different content (personalization).

```
User visits /dashboard (with their session cookie):
  → Request hits your Next.js server
  → Server reads the session cookie, identifies the user
  → Server fetches THAT USER's data from the database
  → Server renders HTML with personalized data
  → Server sends complete HTML to browser
  → User sees their personalized dashboard immediately (no blank screen!)

Good for:  Personalized pages, real-time data, A/B tests, auth-gated content
Bad for:   High-traffic pages where you don't need fresh data every request
```

```typescript
// cache: 'no-store' opts this page into SSR — always fetch fresh data
export default async function DashboardPage() {
  const session = await getServerSession(); // Reads cookie on the server
  if (!session) redirect('/login');

  // Runs on EVERY request — user always gets their latest data
  const data = await fetch('https://api.example.com/dashboard', {
    cache: 'no-store',
    headers: { Authorization: 'Bearer ' + session.token },
  }).then(r => r.json());

  return <Dashboard data={data} user={session.user} />;
}
```

#### ISR — Incremental Static Regeneration

ISR is the best of both worlds. Pages are statically generated (fast CDN delivery), but they automatically regenerate in the background when stale.

```
Build time: Pre-build /products/laptop-pro → HTML cached on CDN

10:00am  Visitor 1 → gets cached HTML (instant)
10:01am  Visitor 2 → gets cached HTML (instant)
...
11:00am  revalidate: 3600 window expires (1 hour has passed)
11:01am  Visitor 100 → gets old cached HTML (still instant, not broken!)
          → Next.js starts rebuilding the page IN THE BACKGROUND
11:01am  Background rebuild completes → CDN cache updated
11:02am  Visitor 101 → gets NEW HTML (instant) — fresh product data
```

```typescript
export default async function ProductPage({ params }) {
  const product = await fetch('https://api.example.com/products/' + params.id, {
    next: { revalidate: 3600 }, // Regenerate at most once per hour
  }).then(r => r.json());

  return <ProductDetail product={product} />;
}

// On-demand revalidation — trigger from a CMS webhook
// app/api/revalidate/route.ts
import { revalidatePath } from 'next/cache';

export async function POST(req: Request) {
  const { slug } = await req.json();
  revalidatePath('/products/' + slug); // Invalidate just this page's cache
  return Response.json({ revalidated: true });
}
```

#### Decision Guide

| Question | Answer | Use |
|---|---|---|
| Does every user see the same content? | Yes, and it rarely changes | SSG |
| Does every user see the same content? | Yes, but it changes regularly | ISR |
| Is the content personalized per user? | Yes | SSR |
| Does it require real-time data after load? | Yes | CSR (or SSR + client refresh) |
| Is it behind authentication? | Yes | SSR or CSR |

---

### 4.2 Server vs Client Components

All components are **Server Components by default** in the App Router. A Server Component runs *only on the server* — its output is plain HTML sent to the browser. No JavaScript for that component is shipped to the browser. A Client Component (`'use client'`) runs on the server first (initial HTML), and again in the browser (interactivity).

**What each type can and cannot do:**

| Capability | Server Component | Client Component |
|---|---|---|
| Access database directly | ✅ Yes | ❌ No |
| Read environment secrets | ✅ Yes | ❌ No (exposed to browser) |
| Use useState, useEffect | ❌ No | ✅ Yes |
| Handle onClick, onChange | ❌ No | ✅ Yes |
| Use browser APIs (window, localStorage) | ❌ No | ✅ Yes |
| Add JS to browser bundle | ❌ Never | ✅ Yes |
| async/await directly in component | ✅ Yes | ❌ No (use hooks) |

```typescript
// app/products/page.tsx
// No 'use client' = Server Component by default
import { db } from '@/lib/database';

export default async function ProductsPage() {
  // Direct database call — runs on server only
  // Database credentials NEVER reach the browser
  // No API route needed, no fetch() needed
  const products = await db.product.findMany({
    where: { published: true },
    orderBy: { createdAt: 'desc' },
    take: 20,
  });

  return (
    <main>
      <h1>Products</h1>
      {/* ProductGrid is also a Server Component -- static list */}
      <ProductGrid products={products} />

      {/* ProductSearch needs interactivity -- must be a Client Component */}
      <ProductSearch initialProducts={products} />
    </main>
  );
}
// No JavaScript from this component goes to the browser
```

```typescript
'use client'; // ← This directive marks the file as a Client Component
              //   Everything imported by this file also becomes client-side

import { useState, useTransition } from 'react';

export function ProductSearch({ initialProducts }) {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState(initialProducts);
  const [isPending, startTransition] = useTransition();

  function handleSearch(value: string) {
    setQuery(value);
    // startTransition marks this update as non-urgent
    // UI stays responsive while filtering happens
    startTransition(() => {
      const filtered = initialProducts.filter(p =>
        p.name.toLowerCase().includes(value.toLowerCase())
      );
      setResults(filtered);
    });
  }

  return (
    <div>
      <input
        value={query}
        onChange={(e) => handleSearch(e.target.value)}
        placeholder="Search products..."
      />
      {isPending && <span>Filtering...</span>}
      <ProductList products={results} />
    </div>
  );
}
```

#### The Composition Pattern

You CANNOT import a Server Component inside a Client Component. But you CAN pass a Server Component as `children` to a Client Component.

```typescript
// Client Component that wraps content in a collapsible panel
'use client';
function Collapsible({ children, title }) {
  const [open, setOpen] = useState(true);
  return (
    <div>
      <button onClick={() => setOpen(!open)}>{title}</button>
      {open && children}  {/* Server Components as children -- valid! */}
    </div>
  );
}

// Server Component page using the Client wrapper
async function Page() {
  const data = await db.getExpensiveData(); // Server-side
  return (
    <Collapsible title="Product Stats">
      <ServerDataTable data={data} />  {/* Server Component as children -- valid ✅ */}
    </Collapsible>
  );
}
```

---

### 4.3 App Router & File Structure

Next.js uses the **filesystem as the router**. The folder structure inside `app/` directly maps to URL paths. Special filenames have special meanings.

```
app/
  layout.tsx          ← Root layout (wraps ALL pages)
  page.tsx            ← Route: /
  loading.tsx         ← Shown while page.tsx loads (Suspense)
  error.tsx           ← Error boundary for this route
  not-found.tsx       ← 404 for this segment

  dashboard/
    layout.tsx        ← Layout for /dashboard/* (sidebar, nav)
    page.tsx          ← Route: /dashboard
    loading.tsx       ← Loading UI for /dashboard

    settings/
      page.tsx        ← Route: /dashboard/settings

  blog/
    [slug]/           ← Dynamic route segment
      page.tsx        ← Route: /blog/any-slug-here

  (auth)/             ← Route group — groups routes without affecting URL
    login/page.tsx    ← Route: /login (NOT /auth/login)
    register/page.tsx ← Route: /register

  api/
    users/
      route.ts        ← API Route: GET/POST /api/users
      [id]/
        route.ts      ← API Route: GET/PATCH/DELETE /api/users/123
```

```typescript
// Suspense streaming — show content progressively
export default async function Dashboard() {
  return (
    <main>
      <DashboardHeader />  {/* Renders immediately */}

      <Suspense fallback={<MetricsSkeleton />}>
        <SlowMetrics />    {/* Streams in when ready */}
      </Suspense>

      <Suspense fallback={<ChartSkeleton />}>
        <SlowChart />      {/* Streams in independently */}
      </Suspense>
    </main>
    // Without Suspense: user waits for ALL data before seeing ANYTHING
    // With Suspense: user sees header instantly, sections pop in as ready
  );
}
```

---

### 4.4 API Routes & Middleware

```typescript
// app/api/posts/[id]/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function GET(request: NextRequest, { params }: { params: { id: string } }) {
  const post = await db.post.findUnique({ where: { id: params.id } });
  if (!post) return NextResponse.json({ error: 'Not found' }, { status: 404 });
  return NextResponse.json(post);
}

export async function PATCH(request: NextRequest, { params }: { params: { id: string } }) {
  const session = await getServerSession();
  if (!session) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  const body = await request.json();
  const updated = await db.post.update({ where: { id: params.id }, data: body });
  return NextResponse.json(updated);
}

export async function DELETE(_: NextRequest, { params }: { params: { id: string } }) {
  await db.post.delete({ where: { id: params.id } });
  return new Response(null, { status: 204 });
}
```

Middleware runs **before every request is processed**. It runs at the Edge — extremely close to the user, before any database calls. Perfect for fast auth checks.

```typescript
// middleware.ts (must be at the project root)
import { NextRequest, NextResponse } from 'next/server';
import { verifyToken } from '@/lib/auth';

export async function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;

  // Auth guard for dashboard routes
  if (pathname.startsWith('/dashboard')) {
    const token = request.cookies.get('auth-token')?.value;

    if (!token) {
      const loginUrl = new URL('/login', request.url);
      loginUrl.searchParams.set('redirect', pathname); // Remember where they were going
      return NextResponse.redirect(loginUrl);
    }

    try {
      const user = await verifyToken(token);
      const res = NextResponse.next();
      res.headers.set('x-user-id', user.id);   // Inject user info for the page
      res.headers.set('x-user-role', user.role);
      return res;
    } catch {
      return NextResponse.redirect(new URL('/login', request.url));
    }
  }

  // Admin-only guard
  if (pathname.startsWith('/admin')) {
    const role = request.headers.get('x-user-role');
    if (role !== 'admin') {
      return NextResponse.redirect(new URL('/403', request.url));
    }
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*', '/admin/:path*', '/api/:path*'],
};
```

---

## 5. Storybook

---

### 5.1 What Storybook Solves

#### The Problem Without Storybook

Imagine you are building a `<Modal>` component. It has many states: open, closed, with a long title, with a short title, with a destructive action, with a form inside, in a loading state, with an error. Without Storybook, to see any of these you must:

1. Navigate to the right page in your running app
2. Perform the actions to trigger the modal (click a button, fill a form, wait for an API call)
3. Hope the state you want is easy to trigger
4. Repeat for each of the 8+ states

Edge cases like error states, empty states, or loading states are nearly impossible to trigger consistently. And when a designer asks "can I see what the modal looks like with a 200-character title?", you have to manually hack the data.

#### What Storybook Gives You

Storybook is an **isolated component workshop** that runs separately from your app. Each "story" is a named snapshot of one component in one specific state. You open Storybook and instantly see every variant of every component, side by side, with interactive controls to change props in real time.

- **Develop components in isolation** — no need to run the full app or navigate to a specific page
- **Visual documentation** — auto-generated from stories, always up to date
- **Interactive controls** — change any prop via UI sliders, dropdowns, text inputs
- **Interaction tests** — simulate clicks, typing, and navigation and assert on outcomes
- **Visual regression testing** — catch accidental UI changes with screenshot diffs
- **Accessibility testing** — built-in a11y addon flags violations per story

> **Mental model:** If your app is a finished house, Storybook is the workshop where you build and inspect each individual brick, door, and window before installing them.

---

### 5.2 Core Concepts: Meta, Stories, Args

#### The Three Parts of Every Story File

Every `.stories.tsx` file has three parts that work together:

1. **Meta** — the configuration object (exported as `default`). Defines which component this file is for, how it appears in the sidebar, and shared settings like argTypes.
2. **Args** — the props passed to the component. Args are the single source of truth for a story's state. The Controls panel reads from args. The play function reads from args.
3. **Stories** — individual named exports. Each one is a specific state of the component.

```typescript
// components/Button/Button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from './Button';

// ── 1. META ──────────────────────────────────────────────────────
const meta: Meta<typeof Button> = {
  title: 'Design System/Button',   // Sidebar path: Design System > Button
  component: Button,
  tags: ['autodocs'],              // Auto-generate a /docs page from stories

  // argTypes describe each prop to Storybook's Controls panel
  argTypes: {
    variant: {
      description: 'Visual style of the button',
      control: 'select',
      options: ['primary', 'secondary', 'danger', 'ghost'],
      table: { defaultValue: { summary: 'primary' } },
    },
    size: {
      control: 'radio',
      options: ['sm', 'md', 'lg'],
    },
    disabled: { control: 'boolean' },
    loading:  { control: 'boolean' },
    onClick:  { action: 'clicked' }, // logs to Actions panel when called
  },

  // Default args shared across ALL stories in this file
  args: {
    variant: 'primary',
    size: 'md',
    disabled: false,
    loading: false,
  },
};

export default meta;
type Story = StoryObj<typeof Button>;

// ── 2. STORIES ───────────────────────────────────────────────────
// Each export = one named state. Override only what differs from meta.args.

export const Primary: Story = {
  args: { children: 'Submit form' },
};

export const Secondary: Story = {
  args: { children: 'Cancel', variant: 'secondary' },
};

export const Danger: Story = {
  args: { children: 'Delete account', variant: 'danger' },
};

export const Ghost: Story = {
  args: { children: 'Learn more', variant: 'ghost' },
};

export const Small: Story = {
  args: { children: 'Save', size: 'sm' },
};

export const Large: Story = {
  args: { children: 'Get started', size: 'lg' },
};

export const Disabled: Story = {
  args: { children: 'Unavailable', disabled: true },
};

export const Loading: Story = {
  args: { children: 'Saving...', loading: true },
};

// Edge case — very long label, tests text overflow handling
export const LongLabel: Story = {
  args: {
    children: 'Submit the entire quarterly performance review form',
    variant: 'primary',
  },
};
```

---

### 5.3 The Play Function — Interaction Testing

#### What is the Play Function?

The `play` function runs after a story renders. It simulates real user interactions — clicking, typing, hovering — and makes assertions about what happened. This turns stories into automated interaction tests that run inside Storybook's own test runner.

**Why this matters:** You can catch regressions like "the modal no longer closes when you press Escape" or "the form submit button fires twice" — all inside Storybook, without needing a separate test file.

```typescript
// components/LoginForm/LoginForm.stories.tsx
import { within, userEvent, expect, fn } from '@storybook/test';
import { LoginForm } from './LoginForm';

const meta: Meta<typeof LoginForm> = {
  title: 'Forms/LoginForm',
  component: LoginForm,
  args: {
    onSuccess: fn(), // fn() is Storybook's mock function — like jest.fn()
    onError:   fn(),
  },
};
export default meta;

// Story 1 — just renders the empty form
export const Empty: Story = {};

// Story 2 — simulate filling in and submitting a valid form
export const SuccessfulLogin: Story = {
  play: async ({ canvasElement, args }) => {
    const canvas = within(canvasElement);

    // Type into the email field
    await userEvent.type(
      canvas.getByLabelText(/email/i),
      'alice@example.com'
    );

    // Type into the password field
    await userEvent.type(
      canvas.getByLabelText(/password/i),
      'correct-password'
    );

    // Click the submit button
    await userEvent.click(
      canvas.getByRole('button', { name: /sign in/i })
    );

    // Assert the success callback was called
    await expect(args.onSuccess).toHaveBeenCalledOnce();
    await expect(args.onError).not.toHaveBeenCalled();
  },
};

// Story 3 — simulate submitting with empty fields
export const ValidationErrors: Story = {
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement);

    // Submit without filling anything in
    await userEvent.click(
      canvas.getByRole('button', { name: /sign in/i })
    );

    // Both error messages should appear
    await expect(
      canvas.getByText(/email is required/i)
    ).toBeInTheDocument();

    await expect(
      canvas.getByText(/password is required/i)
    ).toBeInTheDocument();
  },
};

// Story 4 — simulate a server error response
export const ServerError: Story = {
  play: async ({ canvasElement, args }) => {
    const canvas = within(canvasElement);

    await userEvent.type(canvas.getByLabelText(/email/i), 'alice@example.com');
    await userEvent.type(canvas.getByLabelText(/password/i), 'wrong-password');
    await userEvent.click(canvas.getByRole('button', { name: /sign in/i }));

    // The error alert should be visible
    await expect(
      canvas.getByRole('alert')
    ).toHaveTextContent(/invalid credentials/i);

    await expect(args.onError).toHaveBeenCalledOnce();
  },
};
```

---

### 5.4 Decorators — Wrapping Stories with Context

#### What is a Decorator?

A **decorator** is a wrapper function that wraps every story in a file (or globally) with additional context. Use them when your component depends on a provider — a theme, a router, a Redux store, an Apollo client, a modal portal — that needs to exist in the tree above it.

Without decorators, stories for components that use `useRouter()` or `useTheme()` would crash because those hooks need their providers to be present.

```typescript
// stories/decorators — reusable decorator definitions

// 1. Router decorator — wraps story in a MemoryRouter
import { MemoryRouter } from 'react-router-dom';

export const withRouter = (Story) => (
  <MemoryRouter initialEntries={['/']}>
    <Story />
  </MemoryRouter>
);

// 2. Theme decorator — wraps story in a ThemeProvider
import { ThemeProvider } from '@/contexts/ThemeContext';

export const withTheme = (Story) => (
  <ThemeProvider defaultTheme="light">
    <Story />
  </ThemeProvider>
);

// 3. Apollo decorator — wraps story in a mocked Apollo client
import { MockedProvider } from '@apollo/client/testing';

export const withApollo = (mocks = []) => (Story) => (
  <MockedProvider mocks={mocks} addTypename={false}>
    <Story />
  </MockedProvider>
);
```

```typescript
// Using decorators in a story file
import { withRouter, withTheme } from '../decorators';

const meta: Meta<typeof UserProfileCard> = {
  title: 'Cards/UserProfileCard',
  component: UserProfileCard,

  // Apply to every story in this file
  decorators: [withRouter, withTheme],
};

// Or apply globally in .storybook/preview.ts
// export const decorators = [withRouter, withTheme];
```

---

### 5.5 Example: DataTable Component with Multiple States

This example shows a realistic, complex component with loading, empty, error, and populated states — exactly the kind of component where Storybook shines most.

```typescript
// components/DataTable/DataTable.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { within, expect } from '@storybook/test';
import { DataTable } from './DataTable';

const meta: Meta<typeof DataTable> = {
  title: 'Data Display/DataTable',
  component: DataTable,
  parameters: {
    layout: 'padded', // Give the table some breathing room
  },
  argTypes: {
    isLoading: { control: 'boolean' },
    isError:   { control: 'boolean' },
  },
};
export default meta;
type Story = StoryObj<typeof DataTable>;

// Shared test data
const columns = [
  { key: 'name',   header: 'Name' },
  { key: 'email',  header: 'Email' },
  { key: 'role',   header: 'Role' },
  { key: 'status', header: 'Status' },
];

const rows = [
  { id: '1', name: 'Alice Smith',   email: 'alice@example.com',   role: 'Admin',   status: 'Active' },
  { id: '2', name: 'Bob Johnson',   email: 'bob@example.com',     role: 'Editor',  status: 'Active' },
  { id: '3', name: 'Carol Williams',email: 'carol@example.com',   role: 'Viewer',  status: 'Inactive' },
  { id: '4', name: 'David Brown',   email: 'david@example.com',   role: 'Editor',  status: 'Pending' },
];

// ── State 1: Normal populated table
export const Default: Story = {
  args: { columns, rows, isLoading: false, isError: false },
};

// ── State 2: Loading skeleton
export const Loading: Story = {
  args: { columns, rows: [], isLoading: true },
};

// ── State 3: Empty state (no data)
export const Empty: Story = {
  args: {
    columns,
    rows: [],
    isLoading: false,
    emptyMessage: 'No users found. Invite your first team member.',
  },
};

// ── State 4: Error state
export const ErrorState: Story = {
  args: {
    columns,
    rows: [],
    isLoading: false,
    isError: true,
    errorMessage: 'Failed to load users. Please try again.',
  },
};

// ── State 5: Single row (edge case)
export const SingleRow: Story = {
  args: { columns, rows: [rows[0]] },
};

// ── State 6: Many rows (pagination test)
export const ManyRows: Story = {
  args: {
    columns,
    rows: Array.from({ length: 50 }, (_, i) => ({
      id: String(i + 1),
      name: `User ${i + 1}`,
      email: `user${i + 1}@example.com`,
      role: ['Admin', 'Editor', 'Viewer'][i % 3],
      status: ['Active', 'Inactive', 'Pending'][i % 3],
    })),
  },
};

// ── Interaction test: row click fires callback
export const RowClickable: Story = {
  args: {
    columns,
    rows,
    onRowClick: fn(),
  },
  play: async ({ canvasElement, args }) => {
    const canvas = within(canvasElement);

    // Click the first data row
    const firstRow = canvas.getAllByRole('row')[1]; // [0] is header
    await userEvent.click(firstRow);

    // Assert the callback fired with the correct row data
    await expect(args.onRowClick).toHaveBeenCalledWith(rows[0]);
    await expect(args.onRowClick).toHaveBeenCalledTimes(1);
  },
};
```

---

### 5.6 Example: Modal Component with Keyboard & Focus Testing

This example demonstrates accessibility testing and keyboard interaction — a common interview topic when Storybook comes up.

```typescript
// components/Modal/Modal.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { within, userEvent, expect, fn } from '@storybook/test';
import { Modal } from './Modal';

const meta: Meta<typeof Modal> = {
  title: 'Overlays/Modal',
  component: Modal,
  parameters: {
    layout: 'centered',
    // Accessibility addon — runs axe on every story automatically
    a11y: { config: { rules: [{ id: 'color-contrast', enabled: true }] } },
  },
  args: {
    isOpen:    true,
    title:     'Confirm action',
    onClose:   fn(),
    onConfirm: fn(),
  },
};
export default meta;
type Story = StoryObj<typeof Modal>;

// ── State 1: Basic open modal
export const Default: Story = {
  args: {
    children: 'Are you sure you want to continue? This action cannot be undone.',
  },
};

// ── State 2: Destructive action (red confirm button)
export const Destructive: Story = {
  args: {
    title:       'Delete account',
    variant:     'destructive',
    confirmLabel:'Delete permanently',
    children:    'This will permanently delete your account and all associated data. This action cannot be undone.',
  },
};

// ── State 3: Modal with a form inside
export const WithForm: Story = {
  args: {
    title:    'Edit profile',
    children: (
      <form>
        <label htmlFor="name">Display name</label>
        <input id="name" type="text" defaultValue="Alice Smith" />
        <label htmlFor="bio">Bio</label>
        <textarea id="bio" rows={3} defaultValue="Frontend engineer" />
      </form>
    ),
  },
};

// ── State 4: Loading state (async confirm)
export const ConfirmLoading: Story = {
  args: {
    children:  'Sending request...',
    isLoading: true,
  },
};

// ── Interaction test 1: Close button dismisses the modal
export const CloseButton: Story = {
  args: {
    children: 'This modal should close when you click X.',
  },
  play: async ({ canvasElement, args }) => {
    const canvas = within(canvasElement);

    // Modal should be visible
    expect(canvas.getByRole('dialog')).toBeInTheDocument();

    // Click the close button (aria-label="Close modal")
    await userEvent.click(
      canvas.getByRole('button', { name: /close modal/i })
    );

    await expect(args.onClose).toHaveBeenCalledOnce();
  },
};

// ── Interaction test 2: Escape key closes the modal
export const EscapeKey: Story = {
  args: {
    children: 'Press Escape to close this modal.',
  },
  play: async ({ canvasElement, args }) => {
    const canvas = within(canvasElement);

    // Focus somewhere inside the modal
    canvas.getByRole('dialog').focus();

    // Press Escape
    await userEvent.keyboard('{Escape}');

    await expect(args.onClose).toHaveBeenCalledOnce();
  },
};

// ── Interaction test 3: Focus trap — Tab key stays inside the modal
export const FocusTrap: Story = {
  args: {
    children: 'Tab through this modal. Focus should never leave it.',
    confirmLabel: 'Confirm',
    cancelLabel:  'Cancel',
  },
  play: async ({ canvasElement }) => {
    const canvas = within(canvasElement);
    const dialog = canvas.getByRole('dialog');

    // All focusable elements inside the modal
    const focusable = Array.from(
      dialog.querySelectorAll('button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])')
    );

    // Focus the first element
    (focusable[0] as HTMLElement).focus();
    expect(document.activeElement).toBe(focusable[0]);

    // Tab through all elements — none should escape the dialog
    for (let i = 1; i < focusable.length; i++) {
      await userEvent.tab();
      expect(dialog.contains(document.activeElement)).toBe(true);
    }

    // Tab from last element should wrap back to the first
    await userEvent.tab();
    expect(document.activeElement).toBe(focusable[0]);
  },
};
```

---

### 5.7 Storybook Addons Ecosystem

Addons extend Storybook with panels, tools, and behaviors. These are the ones most relevant to your interview:

| Addon | What it does | Why it matters |
|---|---|---|
| `@storybook/addon-essentials` | Controls, Actions, Docs, Backgrounds, Viewport | Installed by default — covers 80% of needs |
| `@storybook/addon-a11y` | Runs axe-core accessibility audit on every story | Catch color contrast, missing labels, focus issues |
| `@storybook/addon-interactions` | Visualizes play function step-by-step | Debug interaction tests inside Storybook UI |
| `@storybook/test-runner` | Runs all play functions as Jest tests in CI | Turn stories into CI-blocking automated tests |
| `@storybook/addon-coverage` | Code coverage for stories | Know which component code paths your stories test |
| `chromatic` | Cloud visual regression testing | Screenshot every story, flag visual diffs in PRs |

```bash
# Install and configure the test runner
npm install --save-dev @storybook/test-runner

# Run all interaction tests (play functions) as a test suite
npx test-storybook

# Run in CI alongside Jest
# package.json
{
  "scripts": {
    "test": "jest",
    "test:storybook": "test-storybook",
    "test:all": "jest && test-storybook"
  }
}
```

---

### 5.8 Storybook in a Design System Workflow

The most powerful use of Storybook in a real team is as the **single source of truth for your design system**. Designers, developers, and product managers all use Storybook to see what components exist, what states they support, and how they behave.

```typescript
// .storybook/preview.ts — global configuration
import type { Preview } from '@storybook/react';
import { withTheme, withRouter } from './decorators';
import '../src/styles/globals.css'; // Your design tokens

const preview: Preview = {
  // Global decorators applied to EVERY story in the project
  decorators: [withTheme, withRouter],

  parameters: {
    // Default backgrounds matching your app's themes
    backgrounds: {
      default: 'dark',
      values: [
        { name: 'dark',  value: '#0f1117' },
        { name: 'light', value: '#f0f4f8' },
      ],
    },

    // Viewport presets for responsive testing
    viewport: {
      viewports: {
        mobile:  { name: 'Mobile',  styles: { width: '390px',  height: '844px'  } },
        tablet:  { name: 'Tablet',  styles: { width: '768px',  height: '1024px' } },
        desktop: { name: 'Desktop', styles: { width: '1440px', height: '900px'  } },
      },
      defaultViewport: 'desktop',
    },

    // All stories run accessibility checks by default
    a11y: { config: { runOnly: { type: 'tag', values: ['wcag2a', 'wcag2aa'] } } },
  },
};

export default preview;
```

> **Interview answer on Storybook:** "We use Storybook as a living design system. Every component has stories for its main states plus edge cases like empty, loading, and error. The play function lets us write interaction tests that run in both Storybook and our CI pipeline via the test-runner. Chromatic catches visual regressions on every PR. This means designers can review components before they ever land in the app, and we catch broken states that would otherwise slip through."

---

## 6. Testing Strategy

---

### 6.1 The Testing Trophy

The **Testing Trophy** recommends investing most in **integration tests** — they give the best return on investment. They test how components work together with real behavior, without the slowness and fragility of full E2E tests.

**Core principle:** Write tests that resemble how users actually use your software. Test behavior, not implementation details.

| Layer | Tool | Tests what | Speed |
|---|---|---|---|
| Static | TypeScript, ESLint | Type errors, lint rules | Instant |
| Unit | Jest | Pure functions, utilities | Fast |
| Integration | Jest + RTL | Components with real behavior | Medium |
| E2E | Cypress | Full user journeys in browser | Slow |

---

### 6.2 Unit & Integration Tests with RTL

React Testing Library queries by **what the user sees** — roles, labels, text — not implementation details.

```typescript
// LoginForm.test.tsx
describe('LoginForm', () => {
  const user = userEvent.setup();

  it('shows validation errors for empty submission', async () => {
    render(<LoginForm onSuccess={jest.fn()} />);
    await user.click(screen.getByRole('button', { name: /sign in/i }));
    expect(await screen.findByText(/email is required/i)).toBeInTheDocument();
  });

  it('calls login and fires onSuccess on valid submit', async () => {
    const onSuccess = jest.fn();
    (login as jest.Mock).mockResolvedValueOnce({ userId: '123' });
    render(<LoginForm onSuccess={onSuccess} />);
    await user.type(screen.getByLabelText(/email/i), 'alice@example.com');
    await user.type(screen.getByLabelText(/password/i), 'password123');
    await user.click(screen.getByRole('button', { name: /sign in/i }));
    await waitFor(() => {
      expect(login).toHaveBeenCalledWith({ email: 'alice@example.com', password: 'password123' });
      expect(onSuccess).toHaveBeenCalled();
    });
  });
});
```

---

### 6.3 E2E Testing with Cypress

E2E tests simulate a real user in a real browser. Use them for **critical paths only** — checkout, registration, core user journeys.

```typescript
describe('Checkout Flow', () => {
  beforeEach(() => {
    cy.loginByApi({ email: 'test@example.com', password: 'pass' });
    cy.visit('/products');
  });

  it('completes a full purchase', () => {
    cy.findByRole('button', { name: /add to cart/i }).first().click();
    cy.findByRole('link', { name: /checkout/i }).click();
    cy.url().should('include', '/checkout');
    cy.findByLabelText(/card number/i).type('4242424242424242');
    cy.findByRole('button', { name: /place order/i }).click();
    cy.findByRole('heading', { name: /order confirmed/i }).should('be.visible');
  });

  it('handles payment failure gracefully', () => {
    cy.intercept('POST', '/api/payments', { statusCode: 400, body: { error: 'Card declined' } });
    cy.visit('/checkout');
    cy.findByRole('button', { name: /place order/i }).click();
    cy.findByText(/card declined/i).should('be.visible');
  });
});
```

---

## 7. Frontend Architecture

---

### 7.1 Component Design — Separation of Concerns

Split large components into three layers: **data layer** (custom hook), **presentational component** (pure UI), **container component** (wires them together). Each is independently testable and reusable.

```typescript
// 1. Data layer — custom hook, testable in isolation
function useUsers(filters: UserFilters) {
  return useQuery(GET_USERS, { variables: filters });
}

// 2. Presentational — pure, receives props, no side effects
function UserTable({ users, onDelete }: { users: User[], onDelete: (id: string) => void }) {
  return (
    <table>
      {users.map(u => <UserRow key={u.id} user={u} onDelete={() => onDelete(u.id)} />)}
    </table>
  );
}

// 3. Container — wires data to UI
function UserDashboard() {
  const [filters, setFilters] = useState(defaultFilters);
  const { data, loading, error } = useUsers(filters);

  if (loading) return <TableSkeleton />;
  if (error)   return <ErrorMessage message={error.message} />;
  return <UserTable users={data.users} onDelete={handleDelete} />;
}
```

### State Management Decision Tree

| State type | Best tool |
|---|---|
| Component UI state (modal, tab) | useState |
| Shared between 2-3 siblings | Lift state up |
| App-wide (theme, auth, locale) | Context API |
| Server/GraphQL data with caching | Apollo Client / React Query |
| Complex client state | Zustand / Redux Toolkit |

---

## 8. Observability & Performance

---

### 8.1 What are Core Web Vitals?

#### Why They Were Created

Before Core Web Vitals, "performance" was vague. Developers could argue endlessly about which numbers to optimize. Google needed a standardized, user-centric way to measure whether a page *feels* fast to real users — not just whether it technically loads quickly.

Core Web Vitals are a set of **specific, measurable metrics** that capture three aspects of user experience:
1. **Loading** — does content appear quickly?
2. **Interactivity** — does the page respond to input quickly?
3. **Visual stability** — does the page jump around as it loads?

They matter for two reasons: they directly affect **user satisfaction** (slow pages get abandoned), and since 2021 they are a **Google Search ranking signal** — poor scores can hurt your SEO.

#### The Four Core Web Vitals

| Metric | Measures | Good | Needs Improvement | Poor |
|---|---|---|---|---|
| **LCP** Largest Contentful Paint | Loading speed | < 2.5s | 2.5–4s | > 4s |
| **INP** Interaction to Next Paint | Overall responsiveness | < 200ms | 200–500ms | > 500ms |
| **CLS** Cumulative Layout Shift | Visual stability | < 0.1 | 0.1–0.25 | > 0.25 |
| **FCP** First Contentful Paint | When first content appears | < 1.8s | 1.8–3s | > 3s |

> **Note:** FID (First Input Delay) was replaced by INP in March 2024. INP is a better metric because it measures ALL interactions during the page visit, not just the first one.

---

### 8.2 LCP — Largest Contentful Paint

#### What it measures

LCP measures the time from when the user navigates to a page until the **largest visible content element** is rendered. The "largest element" is usually a hero image, a large heading, or a video thumbnail.

LCP is the metric most closely tied to what users perceive as "the page has loaded" — the moment they can see and start reading the main content.

#### What counts as the LCP element?

- `<img>` elements
- `<image>` inside an `<svg>`
- `<video>` with a poster image
- Elements with a CSS `background-image`
- Block-level elements containing large text

#### Common causes of poor LCP

1. **Slow server response** — the HTML itself takes too long to arrive
2. **Render-blocking resources** — CSS or JS in `<head>` that blocks parsing
3. **Slow image load time** — the hero image takes too long to download
4. **Client-side rendering** — content is blank until JavaScript runs

#### How to fix LCP

```typescript
// 1. Prioritize the LCP image — tells browser to fetch it immediately
// Without priority, the browser discovers the image late (after parsing CSS)
import Image from 'next/image';

export function HeroSection() {
  return (
    <Image
      src="/hero.jpg"
      alt="Hero"
      width={1200}
      height={600}
      priority           // Adds rel="preload" — critical for LCP
      fetchPriority="high"
    />
  );
}

// 2. Avoid lazy loading the LCP element
// BAD — loading="lazy" on above-the-fold images delays LCP
<img src="/hero.jpg" loading="lazy" />  // Never do this for LCP candidate

// GOOD — only lazy load images below the fold
<Image src="/card.jpg" loading="lazy" />  // Fine for cards further down

// 3. Use SSR/SSG so content is in HTML, not rendered by JS
// CSR apps have bad LCP because the page is blank until JS runs
export default async function Page() {
  const data = await fetchData(); // Runs on server
  return <HeroSection data={data} />; // HTML arrives ready to render
}

// 4. Optimize image size — serve right size for each viewport
<Image
  src="/hero.jpg"
  sizes="(max-width: 768px) 100vw, 1200px"
  // Browser downloads only the size it needs
/>
```

---

### 8.3 INP — Interaction to Next Paint

#### What it measures

INP measures the **responsiveness of ALL user interactions** on the page — clicks, taps, keyboard inputs. It finds the worst interaction (the one with the longest delay) and uses that as the score.

Why the worst? Because users remember the one time something felt sluggish. If 99 clicks are instant but one took 800ms, that 800ms is what sticks.

**What counts as an interaction:** Mouse clicks, touch taps, keyboard key presses.
**What does NOT count:** Scrolling, hovering, CSS-only animations.

#### The three phases of an interaction

```
User clicks button
    |
[Input delay]         <- Browser is busy (long task running on main thread)
    |
[Processing time]     <- Your event handler runs (JS execution)
    |
[Presentation delay]  <- Browser paints the updated UI
    |
Next frame visible

INP = Input delay + Processing time + Presentation delay
```

#### How to fix INP

```typescript
// 1. Use useTransition for non-urgent state updates
import { useTransition, useState } from 'react';

function SearchBox() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [isPending, startTransition] = useTransition();

  function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
    setQuery(e.target.value); // Urgent — update input immediately

    startTransition(() => {
      // Non-urgent — React can defer this if user keeps typing
      setResults(filterResults(e.target.value));
    });
  }

  return (
    <div>
      <input value={query} onChange={handleChange} />
      {isPending ? <Spinner /> : <ResultsList results={results} />}
    </div>
  );
}

// 2. Break up long tasks — yield to let the browser handle other work
async function handleSearch(query: string) {
  // BAD: runs all work synchronously, blocks the main thread
  // const results = expensiveSearch(query); // Takes 300ms

  // GOOD: yield so browser can paint loading state first
  await scheduler.yield(); // or: await new Promise(r => setTimeout(r, 0))
  const results = await expensiveSearchAsync(query);
  setResults(results);
}

// 3. Debounce expensive operations triggered by user input
import { useMemo } from 'react';
import { debounce } from 'lodash-es';

function SearchWithDebounce() {
  const [query, setQuery] = useState('');

  const debouncedSearch = useMemo(
    () => debounce((q: string) => fetchSearchResults(q), 300),
    []
  );

  function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
    setQuery(e.target.value);       // Instant — UI stays responsive
    debouncedSearch(e.target.value); // Delayed — fires 300ms after stop typing
  }

  return <input value={query} onChange={handleChange} />;
}

// 4. Virtualize long lists — only render visible items
import { FixedSizeList } from 'react-window';

function ProductList({ products }: { products: Product[] }) {
  // BAD: rendering 10,000 DOM nodes causes slow layout/paint
  // return <>{products.map(p => <ProductCard key={p.id} p={p} />)}</>

  // GOOD: only ~10 rows rendered at a time, regardless of list size
  return (
    <FixedSizeList height={600} itemCount={products.length} itemSize={80} width="100%">
      {({ index, style }) => (
        <div style={style}>
          <ProductCard product={products[index]} />
        </div>
      )}
    </FixedSizeList>
  );
}
```

---

### 8.4 CLS — Cumulative Layout Shift

#### What it measures

CLS measures **how much the page layout jumps around** while loading. Every time an element shifts position unexpectedly — pushing content the user was reading or trying to click — that is a layout shift.

Classic example: you are about to tap a "Sign Up" button, but an ad loads above it just as you tap, pushing the button down — and you accidentally tap "Cancel" instead. That is the pain CLS measures.

CLS = Impact fraction x Distance fraction, summed over all shifts.

#### Common causes of layout shift

- Images without explicit `width` and `height` (browser reserves no space)
- Ads or embeds injected dynamically above existing content
- Web fonts loading and swapping (text reflow)
- Content changing size after fetch (e.g. "Loading..." replaced by longer text)

#### How to fix CLS

```typescript
// 1. ALWAYS specify image dimensions — browser reserves space before load
// BAD — browser has no idea how tall the image will be
<img src="/product.jpg" alt="Product" />
// Everything below shifts down when the image loads

// GOOD — browser reserves 300x400 before image loads
<Image
  src="/product.jpg"
  alt="Product"
  width={300}
  height={400}      // Explicit height prevents layout shift
  placeholder="blur" // Shows blurred preview while loading
/>

// 2. Reserve space for dynamic content with skeleton screens
function ProductCard() {
  const { data, loading } = useProduct();

  // BAD — renders nothing, then suddenly renders full card -> shift
  if (loading) return null;

  // GOOD — skeleton has the SAME dimensions as the real card
  if (loading) return (
    <div className="product-card skeleton" style={{ height: 280 }}>
      <div className="skeleton-image" style={{ height: 200 }} />
      <div className="skeleton-text" />
      <div className="skeleton-price" />
    </div>
  );

  return <div className="product-card">...</div>;
}

// 3. Use CSS aspect-ratio to reserve space for images
// .image-container { aspect-ratio: 16 / 9; overflow: hidden; }
// Without this, image container has 0 height until image loads

// 4. Avoid inserting content above existing content
// BAD — banner at top pushes everything down
// document.body.prepend(cookieBanner);

// GOOD — use fixed positioning so it doesn't affect layout flow
// .cookie-banner { position: fixed; bottom: 0; left: 0; right: 0; }
```

---

### 8.5 FCP — First Contentful Paint

#### What it measures

FCP measures the time from navigation until the browser renders **any** visible content — text, image, SVG, or non-white canvas. It tells users the page is alive and something is happening, even if the main content hasn't arrived yet.

FCP matters because users will abandon a completely blank page after ~3 seconds. Showing even a spinner or navigation bar at 0.5s dramatically reduces bounce rates.

#### How to improve FCP

```html
<!-- 1. Remove render-blocking CSS -->
<!-- BAD — blocks HTML parsing until CSS is downloaded and parsed -->
<link rel="stylesheet" href="/heavy-styles.css">

<!-- GOOD — load non-critical CSS asynchronously -->
<link rel="stylesheet" href="/non-critical.css" media="print" onload="this.media='all'">

<!-- 2. Inline critical CSS in <head> — styles for above-the-fold content -->
<style>
  /* Only CSS needed to render the visible viewport */
  body { margin: 0; font-family: Inter, sans-serif; }
  .hero { height: 100vh; background: #0f1117; }
</style>

<!-- 3. Preconnect to critical origins early -->
<!-- Browser opens the connection before it's actually needed -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://api.example.com">

<!-- 4. Use SSR/SSG so HTML arrives with content, not an empty shell -->
<!-- CSR apps show a blank page until JS downloads + runs + fetches data -->
<!-- SSR/SSG apps have the content IN the initial HTML response -->
```

---

### 8.6 Measuring & Monitoring Web Vitals

#### In the lab (during development)

```
Chrome DevTools > Lighthouse tab
  > Run audit > See scores for LCP, INP, CLS, FCP
  > "Opportunities" tells you exactly what to fix and the expected gain

Chrome DevTools > Performance tab
  > Record a page load
  > Look for "Long Tasks" (red blocks > 50ms) — these hurt INP
  > Find "Layout Shifts" events — these hurt CLS
  > LCP is marked with a flag on the timeline

PageSpeed Insights (pagespeed.web.dev)
  > Lab data (Lighthouse) + Field data (real users via Chrome UX Report)
  > Shows your real-world percentile scores
```

#### In the field (real users)

```typescript
// web-vitals — Google's official measurement package
import { onLCP, onINP, onCLS, onFCP, onTTFB } from 'web-vitals';

function sendToAnalytics(metric: { name: string; value: number; rating: string; id: string }) {
  fetch('/api/vitals', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      name:   metric.name,
      // CLS is a unitless score (0.05), multiply by 1000 for consistency
      value:  Math.round(metric.name === 'CLS' ? metric.value * 1000 : metric.value),
      rating: metric.rating,   // 'good' | 'needs-improvement' | 'poor'
      id:     metric.id,       // Unique per page visit — for deduplication
      url:    window.location.pathname,
    }),
    keepalive: true, // Request completes even if page unloads
  });
}

onLCP(sendToAnalytics);   // Largest Contentful Paint
onINP(sendToAnalytics);   // Interaction to Next Paint
onCLS(sendToAnalytics);   // Cumulative Layout Shift
onFCP(sendToAnalytics);   // First Contentful Paint
onTTFB(sendToAnalytics);  // Time to First Byte (server response time)

// In Next.js — built-in hook (Pages Router)
// pages/_app.tsx
export function reportWebVitals(metric: NextWebVitalsMetric) {
  sendToAnalytics(metric);
}

// Alert on regressions
function sendToAnalytics(metric: { name: string; value: number; rating: string }) {
  const thresholds = { LCP: 2500, INP: 200, CLS: 0.1, FCP: 1800, TTFB: 800 };
  const limit = thresholds[metric.name as keyof typeof thresholds];

  if (limit && metric.value > limit) {
    monitoring.alert({
      severity: metric.rating === 'poor' ? 'high' : 'medium',
      message: `${metric.name} regression: ${metric.value} on ${window.location.pathname}`,
    });
  }

  analytics.track('web-vital', { ...metric, page: window.location.pathname });
}
```

---

### 8.7 React Performance Optimization

#### Why unnecessary renders happen

By default, when a React component's state or props change, React re-renders that component **and all its children**. For large trees with expensive rendering, unnecessary re-renders accumulate into janky UI. The three tools are `React.memo`, `useMemo`, and `useCallback`.

```typescript
// React.memo — prevent re-render if props haven't changed
const ExpensiveList = React.memo(function ExpensiveList({
  items,
  onItemClick,
}: {
  items: Item[];
  onItemClick: (id: string) => void;
}) {
  return (
    <ul>
      {items.map(item => (
        <li key={item.id} onClick={() => onItemClick(item.id)}>
          {item.name}
        </li>
      ))}
    </ul>
  );
});

// useMemo — cache the result of an expensive computation
function DataGrid({ rows, filters, themeColor }) {
  const processedRows = useMemo(() => {
    return rows
      .filter(r => matchesFilters(r, filters))
      .sort((a, b) => a.name.localeCompare(b.name));
  }, [rows, filters]);
  // themeColor changing does NOT trigger recalculation

  return <Grid rows={processedRows} />;
}

// useCallback — stable function reference across renders
// Without useCallback: handleDelete is a NEW function every render
// This defeats React.memo because ExpensiveList sees a "new" prop every time
function UserDashboard({ users }) {
  const handleDelete = useCallback((id: string) => {
    deleteUser(id);
  }, []); // Stable reference — only changes if deps change

  return <ExpensiveList items={users} onItemClick={handleDelete} />;
}
```

#### Finding bottlenecks with the Profiler

```typescript
// Wrap suspected slow subtrees in a Profiler
import { Profiler } from 'react';

function onRenderCallback(
  id: string,
  phase: 'mount' | 'update',
  actualDuration: number, // Time spent rendering
) {
  if (actualDuration > 16) { // 16ms = one frame at 60fps
    console.warn(`Slow render: ${id} took ${actualDuration.toFixed(1)}ms (${phase})`);
  }
}

function App() {
  return (
    <Profiler id="Dashboard" onRender={onRenderCallback}>
      <Dashboard />
    </Profiler>
  );
}
// Then: React DevTools > Profiler tab > Record > interact > stop
// Look for components with large bars — those are your bottlenecks
```

---

### 8.8 Frontend Error Monitoring

Performance monitoring tells you about slow pages. Error monitoring tells you about **broken** pages — JS errors affecting real users that never appear in local testing.

```typescript
// Global error boundary — catches render errors in the React tree
import { Component, ErrorInfo, ReactNode } from 'react';

class ErrorBoundary extends Component<
  { children: ReactNode; fallback: ReactNode },
  { hasError: boolean }
> {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    // Send to Sentry, Datadog, or your error tracker
    errorTracker.captureException(error, {
      extra: { componentStack: info.componentStack },
      tags:  { page: window.location.pathname },
    });
  }

  render() {
    if (this.state.hasError) return this.props.fallback;
    return this.props.children;
  }
}

// Wrap different sections independently
// — one broken widget does not kill the whole page
function Dashboard() {
  return (
    <main>
      <DashboardHeader />
      <ErrorBoundary fallback={<MetricsError />}>
        <MetricsPanel />
      </ErrorBoundary>
      <ErrorBoundary fallback={<TableError />}>
        <DataTable />
      </ErrorBoundary>
    </main>
  );
}

// Capture unhandled Promise rejections (not caught by ErrorBoundary)
window.addEventListener('unhandledrejection', (event) => {
  errorTracker.captureException(event.reason, {
    extra: { type: 'unhandledrejection' },
  });
});
```

---

### 8.9 Performance Budget

A performance budget is a set of limits you enforce to prevent gradual performance degradation — the slow death of a fast app as features accumulate.

```javascript
// Lighthouse CI — run Lighthouse on every PR, fail if scores drop
// lighthouserc.js
module.exports = {
  ci: {
    assert: {
      assertions: {
        'categories:performance':    ['error', { minScore: 0.8 }], // Must score >= 80
        'largest-contentful-paint':  ['error', { maxNumericValue: 2500 }],
        'cumulative-layout-shift':   ['error', { maxNumericValue: 0.1 }],
        'total-blocking-time':       ['warn',  { maxNumericValue: 300 }],
        'first-contentful-paint':    ['error', { maxNumericValue: 2000 }],
      },
    },
    upload: { target: 'temporary-public-storage' },
  },
};

// Bundle size limits — fail CI if bundles grow too large
// package.json
{
  "bundlesize": [
    { "path": ".next/static/chunks/main-*.js",       "maxSize": "150 kB" },
    { "path": ".next/static/chunks/pages/index-*.js","maxSize": "50 kB"  }
  ],
  "scripts": { "size": "bundlesize" }
}
```

> **Interview answer on Observability:** "We track Core Web Vitals from real users using the web-vitals library. LCP tells us if hero images or server responses are slow — fixed by prioritizing the LCP image and using SSR. INP tells us if click handlers block the main thread — fixed with useTransition, debouncing, and list virtualization. CLS catches layout jumps from images without dimensions or dynamically injected content. We run Lighthouse CI on every PR so regressions are caught before production, and we have error boundaries with Sentry to capture JS exceptions real users hit that never show up in tests."

---

## 9. Technical Debt & Code Quality

---

### 9.1 Prioritization Framework

```
High Impact + Low Effort   → Fix now
High Impact + High Effort  → Plan as a project sprint
Low Impact  + Low Effort   → Fix when you touch the file (Boy Scout Rule)
Low Impact  + High Effort  → Document and accept
```

### 9.2 The Boy Scout Rule

Always leave the code a little better than you found it. When touching a file for a feature, do a small cleanup:

```typescript
// BEFORE (what you found):
if (user.role === 2) { setAdmin(true); } // Magic number — what is 2?
var userData = fetch('/user');

// AFTER (what you leave):
const USER_ROLES = { ADMIN: 'admin', EDITOR: 'editor', VIEWER: 'viewer' } as const;
if (user.role === USER_ROLES.ADMIN) { setAdmin(true); }
const userData = await fetch('/api/users');
```

### 9.3 What Great Code Reviews Focus On

1. **Correctness** — does it actually work for edge cases?
2. **Readability** — can a teammate understand this in 6 months?
3. **Performance** — any N+1 queries, unnecessary re-renders?
4. **Security** — XSS, injection, exposed secrets?
5. **Tests** — are critical paths covered?
6. **Breaking changes** — any shared contracts or APIs changed?

---

## 10. Leadership & Mentoring

---

### 10.1 STAR Method for Behavioral Questions

**S**ituation, **T**ask, **A**ction, **R**esult

> **Example: "Tell me about a time you led an architectural decision"**
> "Our API had grown to 47 REST endpoints and mobile reported 800ms over-fetching on 3G (S). I was asked to lead the API modernization effort (T). I wrote an ADR comparing GraphQL, gRPC, and OData; ran a 2-week POC with Apollo; presented trade-offs including DataLoader for N+1 prevention (A). We adopted GraphQL. Mobile page loads dropped 40% within 3 months and API integration time halved (R)."

### 10.2 Mentoring Junior Engineers

```
DO: Explain the WHY, not just the HOW
  WRONG: "Use useCallback here."
  RIGHT: "Use useCallback here — without it, handleClick is a NEW function
          reference on every render, causing ExpensiveChild to re-render
          unnecessarily. Let me show you in the profiler."

DO: Give actionable code review feedback
  WRONG: "This could be cleaner."
  RIGHT: "This forEach mutates an external array — hard to test and reason
          about. A map() returning a new array would be safer."

DO: Ask guiding questions instead of giving answers
  "What do you think happens if two requests arrive before the first resolves?"
  "What does this test failure tell us about expected vs. actual behavior?"
```

---

## 11. Interview Q&A Bank

---

### 11.1 Questions by Topic

**JavaScript:**
- Explain the event loop. Difference between microtasks and macrotasks?
- What is a closure? Give a real use case.
- What is tree shaking? Why does it require ES Modules?
- Explain `this` in arrow vs regular functions.

**TypeScript:**
- What are generics and why are they useful?
- Difference between `interface` and `type`?
- Give 3 utility types with real use cases.
- How do you handle `unknown` vs `any`?

**GraphQL:**
- What is the N+1 problem and how do you solve it?
- When would you choose GraphQL over REST?
- Difference between query, mutation, and subscription?
- How does Apollo Client caching work?

**Next.js:**
- When do you choose SSG vs SSR vs ISR?
- Difference between Server and Client Components?
- How does Next.js middleware work?
- How do you handle code splitting?

**Testing:**
- What is the Testing Trophy? Why is it shaped that way?
- How do you test a component that fetches data?
- What makes a test brittle vs. resilient?
- Difference between unit and integration tests?

**Architecture & Leadership:**
- How do you approach breaking down a large feature?
- Tell me about a time you identified and addressed technical debt.
- How do you handle disagreements in code reviews?
- How do you mentor junior engineers?

---

### 11.2 Pre-Interview Checklist

- [ ] Closures: can explain with the loop bug example (var vs let)
- [ ] Event Loop: know output order of mixed sync/async code (A, E, C, D, B)
- [ ] Tree Shaking: can explain WHY it requires ES Modules (static analysis)
- [ ] TypeScript Generics: can write a generic fetch wrapper from scratch
- [ ] Utility Types: can use Partial, Pick, Omit, Record with real examples
- [ ] GraphQL N+1: can explain the problem AND the DataLoader solution
- [ ] Next.js rendering: know when to use SSG vs SSR vs ISR
- [ ] Server vs Client Components: know when to add 'use client'
- [ ] Testing Trophy: know why integration tests give best ROI
- [ ] STAR stories: have 3-4 ready (architecture, tech debt, mentoring, incident)
- [ ] Questions for the interviewer: have 3-5 ready

---

### 11.3 Questions to Ask the Interviewer

1. "What does the current GraphQL schema look like — schema-first or code-first?"
2. "How does the team balance shipping features vs. paying down tech debt?"
3. "What is your current test coverage and what are the pain points?"
4. "How are architectural decisions made — ADRs, RFCs, or informal discussions?"
5. "What would a successful first 90 days look like in this role?"

---

*Source of Truth — v3.0 — All content lives here. HTML renders from this file.*

---

## 12. AI Engineering & LLMs

---

### 12.1 What is an LLM and How Does It Work?

#### The Intuition

A **Large Language Model (LLM)** is a neural network trained on massive text corpora to predict the next token (word fragment) given all the tokens before it. Through this single, simple objective — predict what comes next — models learn grammar, facts, reasoning patterns, code, and even common-sense knowledge.

The key insight: **predicting the next token well requires understanding the world**. A model that reliably predicts "the capital of France is ___" must have encoded the concept of capitals, countries, and geography.

Modern LLMs (GPT-4, Claude, Gemini, Llama) are **transformer-based** and have billions of parameters. They are not lookup tables — they generalize from patterns seen in training to new situations never seen before.

#### Tokens — what the model actually processes

LLMs do not work with words or characters — they work with **tokens**, which are roughly 3-4 characters on average.

```
"Hello, world!"  →  ["Hello", ",", " world", "!"]     → 4 tokens
"the United States of America" → ~7 tokens
1 page of English text ≈ 750 words ≈ 1,000 tokens

Practical implication: a model with a 200,000-token context window
can process roughly 150,000 words — about the length of a long novel —
in one request.
```

#### The Transformer Architecture (simplified)

```
Input tokens
     |
[Embedding Layer]       ← converts tokens to vectors (numbers)
     |
[Attention Layers x N]  ← each token "looks at" all other tokens
     |                     and decides which are relevant to it
[Feed-Forward Layers]   ← processes attended information
     |
[Output Layer]          ← predicts probability distribution over all tokens
     |
Sample from distribution → next token
```

**Attention** is the key innovation. It lets the model relate "it" to "the cat" across long distances in a sentence — something previous models (RNNs) struggled with.

#### Inference vs Training

```
Training  → model learns from billions of examples; costs millions of dollars;
            takes weeks on thousands of GPUs; produces model weights
            (you rarely do this — you use pre-trained models)

Fine-tuning → additional training on a smaller, domain-specific dataset
             to specialize the model (e.g., train on insurance documents
             so the model understands underwriting terminology)

Inference → using a trained model to generate responses; what you do
            every time you call an API; fast, cheap, scalable
```

#### Temperature and Sampling

```typescript
// Temperature controls randomness in token selection
// Lower = more deterministic, higher = more creative/varied

const response = await anthropic.messages.create({
  model: 'claude-opus-4-6',
  temperature: 0,    // Always picks the most probable token
                     // Good for: code generation, data extraction, factual Q&A
  // temperature: 0.7  // Balanced — good for: writing, summarization
  // temperature: 1.0  // More creative — good for: brainstorming, fiction
  messages: [{ role: 'user', content: 'What is 2 + 2?' }],
  max_tokens: 100,
});
```

---

### 12.2 Prompt Engineering

#### What is Prompt Engineering?

Prompt engineering is the practice of crafting inputs to an LLM to reliably produce the outputs you need. It is not magic — it is applied communication: the better you describe the task, the constraints, and the expected output format, the better the model performs.

Think of it like writing a detailed specification for a very capable but literal contractor. Vague specs produce vague results. Precise specs produce precise results.

#### The Core Techniques

#### 1. Zero-shot vs Few-shot Prompting

```
Zero-shot: just describe the task, no examples
  "Classify this insurance claim as APPROVED or REJECTED."

Few-shot: provide 2-3 examples of input → output pairs
  "Classify this claim. Examples:
   Input: 'Car damaged in flood, policy includes flood cover' → APPROVED
   Input: 'Laptop stolen, policy is home-only'               → REJECTED
   Input: 'Roof damage from storm, exclusion clause applies' → REJECTED
   Now classify: 'Water damage from burst pipe, standard home policy'"

Few-shot is dramatically more accurate for classification, extraction,
and formatting tasks because the model learns the exact format you expect.
```

#### 2. Chain-of-Thought (CoT) Prompting

CoT dramatically improves reasoning by making the model think step by step before answering. It reduces errors on math, logic, and multi-step problems.

```typescript
// BAD — ask for the answer directly
const prompt = `
A policyholder has a deductible of $500. 
Their claim is for $3,200. 
How much does the insurer pay?
`;
// Model might output: $2,700 (correct) OR $3,200 (wrong, ignored deductible)

// GOOD — ask the model to reason first
const promptWithCoT = `
A policyholder has a deductible of $500.
Their claim is for $3,200.
How much does the insurer pay?

Think through this step by step before giving your final answer.
`;
// Model output:
// Step 1: The claim amount is $3,200
// Step 2: The deductible is $500 which the policyholder pays first
// Step 3: Insurer pays claim minus deductible: $3,200 - $500 = $2,700
// Answer: $2,700
```

#### 3. System Prompt vs User Prompt

```typescript
// System prompt: sets the model's role, persona, rules, and constraints
// User prompt: the actual request or question

const response = await anthropic.messages.create({
  model: 'claude-opus-4-6',
  system: `You are an expert insurance underwriter assistant for GlobalRe.
           You help underwriters evaluate commercial property submissions.
           
           Rules:
           - Always assess risk in terms of: exposure, hazard, and moral risk
           - Flag any information gaps that would affect underwriting decision
           - Never approve or reject — only recommend and explain reasoning
           - Respond in structured JSON unless asked otherwise
           - Maximum response: 500 words`,
  
  messages: [{
    role: 'user',
    content: 'Submission: 5-story office building, 1985 construction, downtown Seattle. Requested limit: $10M. Occupancy: tech startup, 200 employees.'
  }],
  max_tokens: 1024,
});
```

#### 4. Output Format Control

```typescript
// Specify exact output format to make responses parseable
const extractionPrompt = `
Extract the following information from this insurance document.
Return ONLY valid JSON matching this exact schema. No explanation, no markdown.

Schema:
{
  "policy_number": string,
  "insured_name": string,
  "coverage_type": string,
  "premium_amount": number,
  "effective_date": "YYYY-MM-DD",
  "expiry_date": "YYYY-MM-DD",
  "coverage_limits": { "property": number, "liability": number }
}

Document:
${documentText}
`;

const response = await anthropic.messages.create({
  model: 'claude-opus-4-6',
  messages: [{ role: 'user', content: extractionPrompt }],
  max_tokens: 512,
});

// Parse the structured output
const extracted = JSON.parse(response.content[0].text);
```

#### 5. The CRISPE Framework for Complex Prompts

```
C — Capacity:    What role should the model play?
                 "You are a senior insurance data analyst..."

R — Request:     What exactly do you want?
                 "Analyse this claims dataset and identify fraud patterns..."

I — Input:       What data or context are you providing?
                 "Here is the CSV with 500 claims from Q1 2025..."

S — Steps:       What process should the model follow?
                 "Step 1: Look for duplicate claim IDs. Step 2: Flag..."

P — Purpose:     Why does this matter? What is the end goal?
                 "This will be used by the fraud team to prioritize cases..."

E — Examples:    Show what good output looks like
                 "Output should look like: {'flag': true, 'reason': '...'}"
```

---

### 12.3 AI in the Software Development Lifecycle (AI SDLC)

#### What does "AI in the SDLC" mean?

It means embedding AI tools and techniques at every stage of software delivery — not just in the final product, but in the *process* of building it. The goal is to accelerate delivery, reduce cognitive load on engineers, and improve quality.

```
Traditional SDLC:   Requirements → Design → Code → Test → Deploy → Monitor
AI-augmented SDLC:  Each stage gets an AI co-pilot that helps generate,
                    review, validate, and document work faster
```

#### Stage-by-Stage: AI in the SDLC

```
1. REQUIREMENTS & PLANNING
   - AI reads business documents and drafts user stories
   - LLM identifies ambiguities and asks clarifying questions
   - Generates acceptance criteria from feature descriptions
   Tool: Claude, GPT-4 with structured prompts

2. DESIGN
   - AI suggests architecture patterns based on requirements
   - Reviews proposed designs for common pitfalls
   - Generates ERDs, API contracts, and sequence diagrams from descriptions
   Tool: Claude, GitHub Copilot Chat

3. CODING
   - AI autocompletes functions, classes, and test cases
   - Explains unfamiliar codebases instantly
   - Generates boilerplate (CRUD APIs, DB migrations, config)
   - Translates between languages (Python → TypeScript)
   Tool: GitHub Copilot, Cursor, Claude Code

4. CODE REVIEW
   - AI reviews PRs for bugs, security issues, and style violations
   - Explains what a diff does in plain English
   - Suggests refactoring opportunities
   Tool: GitHub Copilot, custom Claude integration

5. TESTING
   - Generates unit tests from function signatures
   - Creates edge-case tests that humans miss
   - Writes E2E test scenarios from user stories
   Tool: Copilot, Claude with test framework prompts

6. DOCUMENTATION
   - Generates README files, API docs, inline comments
   - Updates docs when code changes (docstring generation)
   - Creates runbooks and postmortem templates
   Tool: Claude, Mintlify

7. DEPLOYMENT & MONITORING
   - Explains error logs and stack traces in plain English
   - Suggests fixes for common deployment failures
   - Summarizes incidents and generates postmortems
   Tool: Claude, Datadog AI, PagerDuty AI
```

#### Real-World Example: AI-Assisted PR Review

```typescript
// GitHub Action that calls Claude to review every PR
// .github/workflows/ai-review.yml

// The prompt sent to Claude for each PR
const reviewPrompt = `
You are a senior software engineer reviewing a pull request.

PR Title: ${prTitle}
PR Description: ${prDescription}

Changed files and diff:
${diff}

Review for:
1. Bugs or logic errors
2. Security vulnerabilities (SQL injection, XSS, exposed secrets)
3. Performance issues (N+1 queries, missing indexes, memory leaks)
4. Missing error handling
5. Test coverage gaps

Format your response as:
SEVERITY: [BLOCKING | WARNING | SUGGESTION]
FILE: [filename]
LINE: [line number]
ISSUE: [description]
FIX: [suggested fix]

Only flag real issues. Do not nitpick style.
`;
```

---

### 12.4 Building with LLM APIs

#### The Anthropic Claude API

```typescript
import Anthropic from '@anthropic-ai/sdk';

const anthropic = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY,
});

// Basic message
const response = await anthropic.messages.create({
  model: 'claude-opus-4-6',
  max_tokens: 1024,
  system: 'You are a helpful insurance assistant.',
  messages: [
    { role: 'user', content: 'What is the difference between term and whole life insurance?' }
  ],
});

console.log(response.content[0].text);

// Streaming — show response as it generates (better UX for long outputs)
const stream = anthropic.messages.stream({
  model: 'claude-opus-4-6',
  max_tokens: 2048,
  messages: [{ role: 'user', content: 'Summarize this 50-page insurance policy...' }],
});

for await (const chunk of stream) {
  if (chunk.type === 'content_block_delta') {
    process.stdout.write(chunk.delta.text); // Stream to UI in real time
  }
}
```

#### Multi-turn Conversations (Chat History)

```typescript
// LLMs are stateless — you must send the full conversation history each time
// This is fundamental to how all chat applications work

class InsuranceAssistant {
  private history: Array<{ role: 'user' | 'assistant'; content: string }> = [];

  async chat(userMessage: string): Promise<string> {
    // Add user message to history
    this.history.push({ role: 'user', content: userMessage });

    const response = await anthropic.messages.create({
      model: 'claude-opus-4-6',
      max_tokens: 1024,
      system: 'You are an insurance underwriting assistant.',
      messages: this.history,  // Send FULL history every time
    });

    const assistantMessage = response.content[0].text;

    // Add assistant response to history for next turn
    this.history.push({ role: 'assistant', content: assistantMessage });

    return assistantMessage;
  }

  clearHistory() {
    this.history = [];
  }
}

const assistant = new InsuranceAssistant();
await assistant.chat('What is a deductible?');
await assistant.chat('How does it affect my premium?'); // Has full context
await assistant.chat('What about in commercial policies?'); // Still has context
```

#### Structured Output with Tool Use

Tool use (also called function calling) lets you force the model to output structured data by declaring functions it can call. This is more reliable than asking for JSON in the prompt.

```typescript
const response = await anthropic.messages.create({
  model: 'claude-opus-4-6',
  max_tokens: 1024,
  tools: [
    {
      name: 'extract_claim_data',
      description: 'Extract structured claim information from an insurance document',
      input_schema: {
        type: 'object',
        properties: {
          claim_id:      { type: 'string', description: 'The unique claim identifier' },
          incident_date: { type: 'string', description: 'Date of incident (YYYY-MM-DD)' },
          claim_amount:  { type: 'number', description: 'Total claimed amount in USD' },
          incident_type: {
            type: 'string',
            enum: ['fire', 'flood', 'theft', 'accident', 'other'],
          },
          policy_number: { type: 'string' },
        },
        required: ['claim_id', 'incident_date', 'claim_amount', 'incident_type'],
      },
    },
  ],
  tool_choice: { type: 'tool', name: 'extract_claim_data' }, // Force this tool
  messages: [{ role: 'user', content: `Extract claim data from: ${claimDocument}` }],
});

// The model is forced to return structured data
if (response.content[0].type === 'tool_use') {
  const claimData = response.content[0].input;
  // claimData is fully typed and validated against the schema
  await saveClaimToDatabase(claimData);
}
```

---

### 12.5 Retrieval-Augmented Generation (RAG)

#### What is RAG and Why Do You Need It?

LLMs have a knowledge cutoff — they do not know about your company's internal documents, recent policy changes, or proprietary insurance data. RAG solves this by retrieving relevant information from your own data store and injecting it into the prompt before calling the LLM.

```
Without RAG:
User: "What is our underwriting guideline for coastal flood risk?"
LLM: "I don't have access to your specific guidelines..." (useless)

With RAG:
1. Search your internal docs for "coastal flood risk underwriting"
2. Retrieve the top 3 most relevant document chunks
3. Inject them into the prompt: "Based on these guidelines: [chunks]..."
4. LLM: "According to your guidelines, coastal flood risk requires..."
                                                                (useful!)
```

#### RAG Pipeline Architecture

```
                    User Question
                         |
              [Embedding Model]           ← converts question to vector
                         |
              [Vector Database]           ← finds similar document chunks
              (Pinecone, Weaviate,        ← uses cosine similarity search
               pgvector, Chroma)
                         |
              [Retrieved Chunks]          ← top-K most relevant passages
                         |
              [Prompt Assembly]           ← question + context + instructions
                         |
              [LLM (Claude/GPT)]         ← generates answer grounded in docs
                         |
                    Response
```

#### Building a RAG System

```python
# Python — the standard language for AI/ML pipelines
import anthropic
from sentence_transformers import SentenceTransformer
import numpy as np

# Step 1: Index your documents at startup (one-time)
def build_index(documents: list[str]) -> tuple:
    model = SentenceTransformer('all-MiniLM-L6-v2')
    embeddings = model.encode(documents)
    return model, embeddings, documents

# Step 2: For each user question, find relevant chunks
def retrieve(question: str, model, embeddings, documents, top_k=3) -> list[str]:
    question_vec = model.encode([question])
    # Cosine similarity between question and all document chunks
    scores = np.dot(embeddings, question_vec.T).flatten()
    top_indices = np.argsort(scores)[::-1][:top_k]
    return [documents[i] for i in top_indices]

# Step 3: Assemble prompt with retrieved context
def build_rag_prompt(question: str, context_chunks: list[str]) -> str:
    context = "\n\n---\n\n".join(context_chunks)
    return f"""You are an insurance underwriting assistant.
Use ONLY the information in the context below to answer the question.
If the context doesn't contain the answer, say "I don't have that information."

Context:
{context}

Question: {question}

Answer:"""

# Step 4: Call LLM with the assembled prompt
def ask(question: str, model, embeddings, documents) -> str:
    chunks = retrieve(question, model, embeddings, documents)
    prompt = build_rag_prompt(question, chunks)
    
    client = anthropic.Anthropic()
    response = client.messages.create(
        model="claude-opus-4-6",
        max_tokens=1024,
        messages=[{"role": "user", "content": prompt}],
    )
    return response.content[0].text
```

#### Why RAG beats fine-tuning for most use cases

| | RAG | Fine-tuning |
|---|---|---|
| Add new knowledge | Instant — just update the document store | Requires full retraining |
| Cost | Cheap — just embedding + retrieval | Expensive — GPU training |
| Transparency | Can cite source chunks | Model internalized, opaque |
| Accuracy for facts | High — grounded in actual docs | Can hallucinate if facts conflict |
| Best for | Dynamic internal knowledge bases | Changing writing style/behavior |

---

### 12.6 AI Agents and Tool Use

#### What is an AI Agent?

An LLM on its own just generates text. An **AI agent** is an LLM connected to **tools** — functions it can call to take actions in the world. Tools can be anything: run a search query, read a database, call an API, write a file, send an email.

The agent loop:
```
User Goal
    |
[LLM reasons about what to do]
    |
[Decides to use a tool] → [Tool executes] → [Result returned to LLM]
    |
[LLM reasons about result]
    |
[Done?] → Yes → Return final answer to user
        → No  → Use another tool
```

#### Building an Agent for Insurance Workflow Automation

```python
import anthropic
import json

client = anthropic.Anthropic()

# Define the tools the agent can use
tools = [
    {
        "name": "search_policy_database",
        "description": "Search for a customer's active insurance policies by policy number or name",
        "input_schema": {
            "type": "object",
            "properties": {
                "query": {"type": "string", "description": "Policy number or insured name"},
                "policy_type": {"type": "string", "enum": ["auto", "home", "commercial", "life"]}
            },
            "required": ["query"]
        }
    },
    {
        "name": "get_claim_history",
        "description": "Retrieve claim history for a policy",
        "input_schema": {
            "type": "object",
            "properties": {
                "policy_number": {"type": "string"},
                "years_back": {"type": "integer", "description": "How many years of history to retrieve"}
            },
            "required": ["policy_number"]
        }
    },
    {
        "name": "calculate_renewal_premium",
        "description": "Calculate the renewal premium for a policy based on claims history and risk factors",
        "input_schema": {
            "type": "object",
            "properties": {
                "policy_number": {"type": "string"},
                "adjustments": {"type": "object", "description": "Manual risk adjustments"}
            },
            "required": ["policy_number"]
        }
    },
    {
        "name": "create_renewal_quote",
        "description": "Create and send a renewal quote to the customer",
        "input_schema": {
            "type": "object",
            "properties": {
                "policy_number": {"type": "string"},
                "premium": {"type": "number"},
                "notes": {"type": "string"}
            },
            "required": ["policy_number", "premium"]
        }
    }
]

def run_tool(tool_name: str, tool_input: dict) -> str:
    """Execute the actual tool — connects to real systems"""
    if tool_name == "search_policy_database":
        return json.dumps(search_db(tool_input["query"]))
    elif tool_name == "get_claim_history":
        return json.dumps(get_claims(tool_input["policy_number"]))
    elif tool_name == "calculate_renewal_premium":
        return json.dumps(calculate_premium(tool_input["policy_number"]))
    elif tool_name == "create_renewal_quote":
        return json.dumps(create_quote(**tool_input))

def run_agent(user_request: str) -> str:
    """The agent loop — keeps calling tools until task is complete"""
    messages = [{"role": "user", "content": user_request}]

    while True:
        response = client.messages.create(
            model="claude-opus-4-6",
            max_tokens=4096,
            system="You are an insurance underwriting agent. Use the available tools to complete tasks. Always verify policy details before making changes.",
            tools=tools,
            messages=messages,
        )

        # If model is done — return the final answer
        if response.stop_reason == "end_turn":
            return response.content[0].text

        # If model wants to use a tool — execute it and continue
        if response.stop_reason == "tool_use":
            messages.append({"role": "assistant", "content": response.content})
            tool_results = []

            for block in response.content:
                if block.type == "tool_use":
                    result = run_tool(block.name, block.input)
                    tool_results.append({
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": result,
                    })

            messages.append({"role": "user", "content": tool_results})

# Usage
result = run_agent(
    "Process the renewal for policy HOM-2024-445521. "
    "Check their claim history, calculate the new premium, and send a quote."
)
```

---

### 12.7 Document Processing with AI

#### Why It Matters for Insurance

Insurance runs on documents: policy wordings, submissions, claims forms, broker emails, survey reports, certificates of insurance. Processing these manually is slow, error-prone, and expensive. AI can extract, classify, and validate documents in seconds.

```python
import anthropic
import base64
from pathlib import Path

client = anthropic.Anthropic()

def extract_from_pdf(pdf_path: str) -> dict:
    """Extract structured data from an insurance document (PDF or image)"""
    
    # Read and encode the PDF/image
    file_bytes = Path(pdf_path).read_bytes()
    encoded = base64.standard_b64encode(file_bytes).decode("utf-8")
    
    response = client.messages.create(
        model="claude-opus-4-6",
        max_tokens=2048,
        messages=[{
            "role": "user",
            "content": [
                {
                    "type": "document",
                    "source": {
                        "type": "base64",
                        "media_type": "application/pdf",
                        "data": encoded,
                    },
                },
                {
                    "type": "text",
                    "text": """Extract all insurance information from this document.
Return ONLY valid JSON with this structure:
{
  "document_type": "policy | claim | submission | certificate | other",
  "insured": { "name": "", "address": "", "contact": "" },
  "policy": {
    "number": "",
    "type": "commercial_property | liability | auto | life | other",
    "effective_date": "YYYY-MM-DD",
    "expiry_date": "YYYY-MM-DD",
    "premium": 0
  },
  "coverage": {
    "property_limit": 0,
    "liability_limit": 0,
    "deductible": 0,
    "exclusions": []
  },
  "missing_fields": []
}"""
                }
            ],
        }],
    )
    
    return json.loads(response.content[0].text)

# Process a batch of incoming submissions
def process_submissions(file_paths: list[str]) -> list[dict]:
    results = []
    for path in file_paths:
        data = extract_from_pdf(path)
        # Flag incomplete submissions automatically
        if data["missing_fields"]:
            data["status"] = "incomplete"
            data["action_required"] = f"Missing: {', '.join(data['missing_fields'])}"
        else:
            data["status"] = "ready_for_underwriting"
        results.append(data)
    return results
```

#### Document Classification Pipeline

```python
def classify_and_route_document(document_text: str) -> dict:
    """Classify inbound documents and route them to correct workflow"""
    
    response = client.messages.create(
        model="claude-opus-4-6",
        max_tokens=512,
        system="""You are an insurance document routing system.
Classify documents accurately and suggest the correct workflow queue.
Return only valid JSON.""",
        messages=[{
            "role": "user",
            "content": f"""Classify this document and return JSON:
{{
  "type": "new_submission | renewal | claim | endorsement | cancellation | enquiry",
  "urgency": "high | medium | low",
  "department": "underwriting | claims | policy_admin | accounts",
  "summary": "one sentence summary",
  "key_dates": {{"effective": "YYYY-MM-DD", "expiry": "YYYY-MM-DD"}},
  "estimated_value": 0,
  "flags": []
}}

Document:
{document_text[:3000]}"""  # Truncate to avoid token limits
        }],
    )
    
    routing = json.loads(response.content[0].text)
    # Automatically route to the right system
    send_to_queue(routing["department"], routing)
    return routing
```

---

### 12.8 Prompt Engineering Patterns for Enterprise

#### Pattern 1: Guardrails and Content Validation

```python
def safe_underwriting_response(user_input: str) -> str:
    """Add safety guardrails to prevent hallucination and out-of-scope responses"""
    
    response = client.messages.create(
        model="claude-opus-4-6",
        max_tokens=1024,
        system="""You are an insurance underwriting assistant.

STRICT RULES — never violate these:
1. Never approve or reject a policy — only provide analysis and recommendations
2. Never quote specific premium figures unless pulled from the provided data
3. Never cite regulatory requirements unless explicitly provided in context
4. If you are unsure, say "I need more information about X" — never guess
5. If asked about topics outside insurance underwriting, respond:
   "I'm focused on underwriting assistance. Please contact the relevant team."
6. Always end your response with: "Please verify this analysis with a licensed underwriter."
""",
        messages=[{"role": "user", "content": user_input}],
    )
    return response.content[0].text

# Input validation before sending to LLM
def validate_and_clean_input(user_input: str) -> str:
    """Remove PII and sensitive data before sending to external API"""
    import re
    # Redact social security numbers
    cleaned = re.sub(r'\b\d{3}-\d{2}-\d{4}\b', '[SSN REDACTED]', user_input)
    # Redact credit card numbers
    cleaned = re.sub(r'\b\d{4}[\s-]?\d{4}[\s-]?\d{4}[\s-]?\d{4}\b', '[CC REDACTED]', cleaned)
    # Redact email addresses
    cleaned = re.sub(r'\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b', '[EMAIL REDACTED]', cleaned)
    return cleaned
```

#### Pattern 2: Evaluation and Self-Consistency

```python
def get_reliable_answer(question: str, runs: int = 3) -> str:
    """Run the same question multiple times and pick the most consistent answer.
    Reduces hallucination for factual queries."""
    
    responses = []
    for _ in range(runs):
        response = client.messages.create(
            model="claude-opus-4-6",
            max_tokens=512,
            temperature=0.5,  # Some variance to get different responses
            messages=[{"role": "user", "content": question}],
        )
        responses.append(response.content[0].text)
    
    # Ask Claude to evaluate the responses and pick the most accurate
    evaluation_prompt = f"""
You asked a question and got {runs} different responses.
Pick the most accurate and well-reasoned response.

Question: {question}

Responses:
{chr(10).join(f'{i+1}. {r}' for i, r in enumerate(responses))}

Return ONLY the text of the best response, with no prefix or explanation.
"""
    
    final = client.messages.create(
        model="claude-opus-4-6",
        max_tokens=512,
        temperature=0,  # Deterministic for the selection
        messages=[{"role": "user", "content": evaluation_prompt}],
    )
    return final.content[0].text
```

#### Pattern 3: Prompt Versioning and Testing

```python
# Treat prompts like code — version them, test them, measure them
PROMPT_REGISTRY = {
    "claim_classifier_v1": {
        "version": "1.0",
        "system": "You are an insurance claim classifier...",
        "template": "Classify this claim: {claim_text}",
        "expected_format": "JSON",
    },
    "claim_classifier_v2": {
        "version": "2.0",
        "system": "You are an expert insurance claims analyst with 20 years experience...",
        "template": "Analyse and classify this claim. Think step by step.\nClaim: {claim_text}",
        "expected_format": "JSON",
    },
}

def test_prompt_version(prompt_key: str, test_cases: list[dict]) -> dict:
    """Evaluate a prompt version against labelled test cases"""
    prompt = PROMPT_REGISTRY[prompt_key]
    correct = 0
    
    for case in test_cases:
        response = client.messages.create(
            model="claude-opus-4-6",
            max_tokens=512,
            system=prompt["system"],
            messages=[{
                "role": "user",
                "content": prompt["template"].format(**case["input"])
            }],
        )
        prediction = json.loads(response.content[0].text)
        if prediction["type"] == case["expected"]["type"]:
            correct += 1
    
    accuracy = correct / len(test_cases)
    print(f"{prompt_key}: {accuracy:.1%} accuracy on {len(test_cases)} test cases")
    return {"prompt": prompt_key, "accuracy": accuracy}
```

---

### 12.9 UiPath & RPA Integration with AI

#### What is RPA and Where AI Fits

**RPA (Robotic Process Automation)** automates repetitive, rules-based tasks by mimicking human interactions with software — clicking buttons, copying data between systems, filling forms. UiPath is the leading enterprise RPA platform.

**The limitation:** Traditional RPA breaks when interfaces change or when it encounters unstructured data (PDF documents, emails, scanned forms). This is where AI fills the gap.

```
Traditional RPA:     Good at structured, repetitive, rules-based tasks
AI (LLMs):          Good at unstructured data, judgment, language
AI + RPA together:   Handles the full spectrum — from messy inputs to system actions
```

#### The Integration Pattern

```
Unstructured Input (email, PDF, image)
         |
    [AI/LLM Layer]
    - Extract structured data
    - Classify document type
    - Make judgment decisions
    - Summarize long text
         |
    Structured data + decision
         |
    [RPA Layer (UiPath)]
    - Log into legacy system
    - Enter extracted data into fields
    - Navigate multi-step workflows
    - Generate and send reports
    - Update CRM/Salesforce records
         |
    Business outcome completed
```

#### Example: Automated Submission Processing

```python
# AI extracts and validates, RPA executes in legacy systems

def process_incoming_submission(email_body: str, attachments: list[str]) -> dict:
    """
    Full pipeline:
    1. AI reads email and extracts submission details
    2. AI processes attached documents
    3. AI validates completeness and flags issues
    4. RPA robot logs into rating system and enters the data
    5. RPA creates task in workflow management system
    """
    
    # Step 1 & 2: AI extraction
    email_data = extract_from_email(email_body)
    doc_data = [extract_from_pdf(f) for f in attachments]
    
    # Step 3: AI validation
    validation = client.messages.create(
        model="claude-opus-4-6",
        max_tokens=512,
        messages=[{
            "role": "user",
            "content": f"""Validate this insurance submission for completeness.
Required fields: insured name, address, coverage type, limit, effective date, premium.

Email data: {json.dumps(email_data)}
Document data: {json.dumps(doc_data)}

Return JSON: {{"complete": true/false, "missing": [], "issues": [], "ready_for_rpa": true/false}}"""
        }],
    )
    
    validation_result = json.loads(validation.content[0].text)
    
    if validation_result["ready_for_rpa"]:
        # Step 4 & 5: Trigger UiPath robot via Orchestrator API
        trigger_uipath_process(
            process_name="SubmissionEntry",
            input_data={
                "insured_name": email_data["insured"],
                "submission_data": {**email_data, **doc_data[0]},
                "routing": "commercial_underwriting"
            }
        )
        return {"status": "submitted_to_rpa", "data": email_data}
    else:
        # Auto-reply requesting missing information
        send_incomplete_notification(email_data["broker_email"], validation_result["missing"])
        return {"status": "incomplete", "issues": validation_result["issues"]}
```

---

### 12.10 AI in Salesforce and Enterprise Systems

#### The Integration Architecture

Most enterprises use Salesforce as their CRM and workflow hub. AI can be integrated at multiple layers:

```
Layer 1 — Salesforce Einstein (native):
  - Predictive scoring built into Salesforce
  - Einstein Copilot for AI-assisted actions
  - No code changes needed, limited customization

Layer 2 — Custom AI via Apex/Flow + External API:
  - Call your LLM API from Salesforce Apex code
  - Best for domain-specific AI that Einstein can't do
  - Full control over prompts and logic

Layer 3 — External AI Platform + Salesforce Integration:
  - AI runs outside Salesforce, writes results back via API
  - Most flexible, best for complex pipelines
  - Use when AI needs data from multiple non-Salesforce sources
```

#### Practical Example: AI-Enriched Lead Scoring

```python
# External AI service that enriches Salesforce leads
# Called via Salesforce Flow or Apex

from flask import Flask, request, jsonify
import anthropic

app = Flask(__name__)
client = anthropic.Anthropic()

@app.route('/api/score-submission', methods=['POST'])
def score_submission():
    """
    Called by Salesforce when a new commercial insurance submission arrives.
    Returns AI-generated risk score and summary for the underwriter.
    """
    data = request.json
    submission = data['submission']
    
    response = client.messages.create(
        model="claude-opus-4-6",
        max_tokens=1024,
        system="""You are a commercial insurance risk scoring system.
Score submissions from 1-10 (10 = highest risk) and provide a brief rationale.
Return only valid JSON.""",
        messages=[{
            "role": "user",
            "content": f"""Score this commercial property submission:

Business: {submission['business_name']}
Industry: {submission['industry_class']}
Location: {submission['address']}
Building age: {submission['construction_year']}
Coverage requested: ${submission['requested_limit']:,}
Prior claims (3yr): {submission['prior_claims']}
Revenue: ${submission['annual_revenue']:,}

Return JSON:
{{
  "risk_score": 1-10,
  "risk_level": "low|medium|high|decline",
  "rationale": "2-3 sentences",
  "underwriting_notes": ["note1", "note2"],
  "information_gaps": ["gap1"],
  "recommended_action": "quote|refer_to_senior|decline|request_info"
}}"""
        }],
    )
    
    result = json.loads(response.content[0].text)
    
    # The result gets written back to Salesforce by the caller
    return jsonify(result)

# Salesforce Apex calls this endpoint, then updates the Opportunity record
# with AI_Risk_Score__c, AI_Rationale__c, AI_Recommended_Action__c fields
```

---

### 12.11 AI Engineering Best Practices

#### Reliability and Hallucination Reduction

```
1. Ground responses in retrieved data (RAG) rather than model memory
2. Ask for citations: "Quote the exact sentence from the document that supports this"
3. Use temperature=0 for factual/extraction tasks
4. Add "if you are not certain, say so" to system prompts
5. Validate structured outputs against a schema before using them
6. Run evals: test prompts against labelled datasets regularly
```

#### Security and Compliance

```
1. PII Handling:
   - Never send raw customer PII to external LLM APIs
   - Redact or anonymize before the API call
   - Use local/private models for highly sensitive data

2. Prompt Injection:
   - User inputs can contain instructions to override your system prompt
   - Sanitize inputs: strip or escape instruction-like patterns
   - Use separate system/user roles correctly (never concatenate them)

3. Data Residency:
   - Know which region your API calls are processed in
   - Enterprise API tiers often offer data residency guarantees
   - Log all API calls for audit trails

4. Access Control:
   - Gate AI features behind authentication
   - Log who asked what and what the AI responded
   - Implement rate limiting to prevent abuse
```

#### Cost Management

```python
# Token counting before calling the API
import anthropic

client = anthropic.Anthropic()

def estimate_cost(prompt: str, model: str = "claude-opus-4-6") -> dict:
    """Estimate cost before making the call"""
    # Count tokens without making a full API call
    token_count = client.messages.count_tokens(
        model=model,
        messages=[{"role": "user", "content": prompt}],
    )
    
    # Pricing (approximate, check current pricing)
    pricing = {
        "claude-opus-4-6":   {"input": 15.00,  "output": 75.00},   # per million tokens
        "claude-sonnet-4-6": {"input": 3.00,   "output": 15.00},
        "claude-haiku-4-5":  {"input": 0.25,   "output": 1.25},
    }
    
    rates = pricing.get(model, pricing["claude-sonnet-4-6"])
    input_cost = (token_count.input_tokens / 1_000_000) * rates["input"]
    
    return {
        "input_tokens": token_count.input_tokens,
        "estimated_input_cost_usd": round(input_cost, 6),
        "model": model,
    }

# Use cheaper models for simple tasks, expensive models for complex ones
def route_to_model(task_type: str) -> str:
    routing = {
        "classification":  "claude-haiku-4-5",   # Fast and cheap
        "extraction":      "claude-haiku-4-5",   # Structured output, cheap
        "summarization":   "claude-sonnet-4-6",  # Balanced
        "complex_analysis":"claude-opus-4-6",    # Best reasoning, expensive
        "code_generation": "claude-sonnet-4-6",  # Balanced for code
    }
    return routing.get(task_type, "claude-sonnet-4-6")
```

---

### 12.12 Interview Q&A — AI Engineering

#### Questions to Prepare For

**LLMs & Fundamentals:**
- What is a token and why does it matter for LLM applications?
- What is the difference between training, fine-tuning, and inference?
- What is temperature and when would you set it to 0 vs 0.7?
- What is RAG and when would you choose it over fine-tuning?
- What is a context window and what are its practical limitations?

**Prompt Engineering:**
- What is chain-of-thought prompting and when does it help?
- What is few-shot prompting? Give an example for an insurance use case.
- How do you prevent an LLM from hallucinating in production?
- What is tool use / function calling and why is it more reliable than asking for JSON in a prompt?
- How do you test and version prompts?

**AI in the SDLC:**
- How does AI change the software development lifecycle?
- What AI tools would you use at the code review stage?
- How would you use an LLM to accelerate test generation?
- What are the risks of AI-assisted coding and how do you mitigate them?

**AI in Insurance (Domain-specific):**
- How would you use AI to automate document processing for insurance submissions?
- How would you build an underwriting assistant using RAG?
- What are the compliance risks of using LLMs in insurance decisioning?
- How would you integrate AI with a legacy underwriting system?

**Architecture & Engineering:**
- What is the agent loop and when would you use an agent vs a single prompt?
- How do you handle PII when calling external LLM APIs?
- How do you manage costs when calling LLM APIs at scale?
- How would you design a system to process 10,000 insurance documents per day with AI?

---

### 12.13 Pre-Interview Checklist — AI Engineering Role

- [ ] Can explain what an LLM is and how it works (tokens, attention, temperature)
- [ ] Can explain RAG: problem it solves, architecture, when to use vs fine-tuning
- [ ] Can write a well-structured system prompt for an insurance use case
- [ ] Can explain chain-of-thought prompting with a concrete example
- [ ] Understand tool use / function calling and when it beats JSON prompting
- [ ] Can describe AI in the SDLC at each stage (requirements through monitoring)
- [ ] Know the agent loop: when to use agents vs single-shot prompts
- [ ] Can describe a document processing pipeline for insurance submissions
- [ ] Know the AI + RPA integration pattern (AI for unstructured, RPA for execution)
- [ ] Understand prompt injection and how to defend against it
- [ ] Know PII handling best practices before sending to external APIs
- [ ] Can explain cost management: model routing, token counting, caching
- [ ] Have a STAR story: "I used AI to solve [problem] and it resulted in [outcome]"

---

## 13. Angular

---

### 13.1 What is Angular and How It Differs from React

#### What is Angular?

Angular is a **full-featured, opinionated framework** built and maintained by Google. Unlike React (a UI library) or Vue (a progressive framework), Angular ships everything you need out of the box: routing, HTTP client, forms, animations, testing utilities, and a CLI — all built in, versioned together, and designed to work as a cohesive system.

This makes Angular the dominant choice in **enterprise environments** — large teams, complex applications, long-lived codebases — where consistency, structure, and built-in tooling matter more than flexibility.

**Current version (2025): Angular 19/20** — the framework has undergone a major modernization since v16, replacing many legacy patterns with a cleaner, signal-based reactivity model.

#### Angular vs React vs Vue — Mental Model

```
React:    A library. You assemble your own stack.
          (React + React Router + Zustand + React Query + Vite + ...)
          Pro: maximum flexibility. Con: decision fatigue, inconsistency.

Angular:  A framework. Everything is included and integrated.
          (Angular Router, HttpClient, RxJS, Forms, Angular CLI — all built in)
          Pro: consistency, enterprise-ready. Con: steeper learning curve.

Vue:      Sits between the two. Progressive framework.
          Core is light; ecosystem integrates optionally.
```

#### Key Characteristics

- **TypeScript-first** — TypeScript is not optional in Angular; it is the language
- **Component-based** — the entire UI is built from components (just like React)
- **Dependency Injection** — a built-in IoC container; services are injected, not imported directly
- **RxJS** — reactive streams are used throughout Angular's core (Router, HttpClient, Forms)
- **Signals** — introduced in v16, graduated to stable in v20; the new reactivity primitive that co-exists with RxJS
- **Standalone components** — the default since v19; NgModules are now optional/legacy

---

### 13.2 Components — The Building Block

#### What is a Component?

A component is a self-contained piece of UI with its own template (HTML), styles (CSS), and logic (TypeScript). Every piece of visible UI in an Angular app is a component.

Since Angular 19, components are **standalone by default** — they do not need to be declared inside an NgModule.

```typescript
// product-card.component.ts
import { Component, input, output, computed } from '@angular/core';
import { CurrencyPipe } from '@angular/common';

interface Product {
  id: number;
  name: string;
  price: number;
  inStock: boolean;
}

@Component({
  selector: 'app-product-card',   // Used as <app-product-card> in parent templates
  standalone: true,               // Default since Angular 19 — no NgModule needed
  imports: [CurrencyPipe],        // Import pipes, directives, other components here
  template: `
    <div class="product-card" [class.out-of-stock]="!product().inStock">
      <h3>{{ product().name }}</h3>
      <p class="price">{{ product().price | currency }}</p>

      @if (product().inStock) {
        <button (click)="addToCart()">Add to Cart</button>
      } @else {
        <p class="badge">Out of Stock</p>
      }

      <p class="savings">Save {{ savingsPercent() }}% today</p>
    </div>
  `,
  styles: [`
    .out-of-stock { opacity: 0.5; }
    .badge { color: red; }
  `]
})
export class ProductCardComponent {
  // Signal-based inputs (modern API — replaces @Input() decorator)
  product  = input.required<Product>();  // required — throws if not provided
  discount = input<number>(0);           // optional with default value

  // Signal-based output (modern API — replaces @Output() + EventEmitter)
  addedToCart = output<Product>();

  // Computed signal — automatically updates when inputs change
  savingsPercent = computed(() => Math.round(this.discount() * 100));

  addToCart() {
    this.addedToCart.emit(this.product());
  }
}
```

#### Using the Component in a Parent

```typescript
// product-list.component.ts
@Component({
  selector: 'app-product-list',
  standalone: true,
  imports: [ProductCardComponent],  // Import the child component
  template: `
    @for (product of products; track product.id) {
      <app-product-card
        [product]="product"
        [discount]="0.15"
        (addedToCart)="onAddedToCart($event)"
      />
    }
  `
})
export class ProductListComponent {
  products: Product[] = [
    { id: 1, name: 'Laptop Pro', price: 1299, inStock: true },
    { id: 2, name: 'Wireless Mouse', price: 49, inStock: false },
  ];

  onAddedToCart(product: Product) {
    console.log('Added:', product.name);
  }
}
```

---

### 13.3 Signals — Angular's Modern Reactivity

#### What is a Signal?

A **signal** is a reactive value that notifies Angular when it changes, so only the parts of the UI that depend on it re-render. Signals were introduced in Angular 16 and graduated to fully stable in Angular 20.

Before signals, Angular used Zone.js to detect changes — it monkey-patched browser APIs and triggered change detection on every async operation in the entire app. This was often too broad and slow. Signals let Angular know *exactly* which components need updating and *when*.

```typescript
import { Component, signal, computed, effect } from '@angular/core';

@Component({
  selector: 'app-counter',
  standalone: true,
  template: `
    <h2>Count: {{ count() }}</h2>
    <h3>Doubled: {{ doubled() }}</h3>
    <button (click)="increment()">+1</button>
    <button (click)="decrement()">-1</button>
    <button (click)="reset()">Reset</button>
  `
})
export class CounterComponent {
  // signal() — a writable reactive value
  count = signal(0);

  // computed() — a derived signal; auto-updates when `count` changes
  // Read-only — you cannot call doubled.set(...)
  doubled = computed(() => this.count() * 2);

  // effect() — runs a side effect whenever signals it reads change
  // Useful for: logging, localStorage sync, analytics
  constructor() {
    effect(() => {
      console.log('Count changed to:', this.count());
      localStorage.setItem('count', String(this.count()));
    });
  }

  increment() { this.count.update(c => c + 1); }
  decrement() { this.count.update(c => c - 1); }
  reset()     { this.count.set(0); }
}
```

#### Signal API Summary

```typescript
// Creating signals
const name    = signal('Alice');        // WritableSignal<string>
const items   = signal<string[]>([]);   // WritableSignal<string[]>

// Reading a signal — always called as a function
console.log(name()); // 'Alice'

// Writing a signal
name.set('Bob');                        // Replace value entirely
name.update(current => current + '!'); // Derive new value from current

// Immutable update for objects/arrays — always return NEW references
items.update(list => [...list, 'new item']); // correct
// items().push('new item');  // BAD — mutating in place, Angular won't detect

// Computed — read-only derived signal
const greeting = computed(() => `Hello, ${name()}!`);
// greeting() → 'Hello, Bob!'

// linkedSignal (Angular 19+) — a writable signal that resets when source changes
import { linkedSignal } from '@angular/core';
const selectedIndex = linkedSignal({
  source: items,
  computation: () => 0, // Reset to 0 whenever `items` changes
});
```

#### Signals vs RxJS — When to Use Each

```
Signals are best for:
  - Local component state (counters, form values, toggles)
  - Derived/computed values
  - Template binding
  - Replacing @Input()/@Output() with input()/output()

RxJS Observables are best for:
  - HTTP requests (HttpClient returns Observables)
  - WebSocket streams
  - Complex event processing (debounce, switchMap, retry)
  - Anything that needs multiple subscribers or operators

In practice: use Signals for state, RxJS for async — bridge them with:
  toSignal(observable$)       — converts Observable → Signal
  toObservable(mySignal)      — converts Signal → Observable
```

```typescript
import { toSignal, toObservable } from '@angular/core/rxjs-interop';
import { HttpClient } from '@angular/common/http';
import { inject } from '@angular/core';

@Component({ standalone: true, template: `
  @if (users.isLoading()) { <p>Loading...</p> }
  @for (user of users.value(); track user.id) { <p>{{ user.name }}</p> }
`})
export class UsersComponent {
  private http = inject(HttpClient);

  // toSignal wraps the Observable — auto-subscribes, auto-unsubscribes
  users = toSignal(
    this.http.get<User[]>('/api/users'),
    { initialValue: [] }
  );
}
```

---

### 13.4 Template Syntax — The Modern Way

Angular templates have been modernized significantly in v17+. The new **`@if`, `@for`, `@switch`** control flow syntax replaces the older `*ngIf`, `*ngFor` structural directives and is more readable, faster, and type-safe.

```html
<!-- ── CONTROL FLOW (Angular 17+ — stable in v18) ── -->

<!-- @if / @else if / @else — replaces *ngIf -->
@if (user.isAdmin) {
  <admin-panel />
} @else if (user.isEditor) {
  <editor-panel />
} @else {
  <p>You don't have access.</p>
}

<!-- @for — replaces *ngFor — track is REQUIRED (better performance) -->
@for (product of products; track product.id) {
  <app-product-card [product]="product" />
} @empty {
  <p>No products found.</p>   <!-- shown when the array is empty -->
}

<!-- @switch — replaces ngSwitch -->
@switch (userRole) {
  @case ('admin')  { <admin-dashboard /> }
  @case ('editor') { <editor-dashboard /> }
  @default         { <viewer-dashboard /> }
}

<!-- ── @defer — lazy load components ── -->
<!-- The component and its deps are NOT in the initial bundle -->
@defer (on viewport) {
  <heavy-chart-component />   <!-- loaded only when it enters viewport -->
} @placeholder {
  <div class="chart-skeleton" style="height: 400px"></div>
} @loading (minimum 500ms) {
  <spinner />
} @error {
  <p>Failed to load chart.</p>
}

<!-- @let — define template variables (Angular 18.1+, stable in 19) -->
@let fullName = user.firstName + ' ' + user.lastName;
@let userStream = user$ | async;

<h1>Welcome, {{ fullName }}</h1>
<p>Email: {{ userStream?.email }}</p>

<!-- ── DATA BINDING ── -->
<!-- Property binding — component input or DOM property -->
<img [src]="imageUrl" [alt]="product.name">
<button [disabled]="isLoading">Submit</button>

<!-- Event binding -->
<button (click)="save()">Save</button>
<input (input)="onInput($event)" (keyup.enter)="submit()">

<!-- Two-way binding with ngModel (requires FormsModule) -->
<input [(ngModel)]="searchQuery">

<!-- Template reference variable -->
<input #emailInput type="email">
<button (click)="submit(emailInput.value)">Submit</button>

<!-- Pipes — transform values in templates -->
{{ product.price | currency:'USD':'symbol':'1.2-2' }}
{{ createdAt | date:'mediumDate' }}
{{ description | slice:0:100 }}{{ description.length > 100 ? '...' : '' }}
{{ user | json }}   <!-- great for debugging -->
```

---

### 13.5 Dependency Injection

#### What is Angular's DI System?

Angular has a built-in **Inversion of Control (IoC) container**. Instead of components importing and creating their dependencies directly, they declare what they need and Angular provides it.

The modern way to inject a dependency is the `inject()` function — cleaner than constructor injection and works in more contexts.

```typescript
// ── CREATING A SERVICE ──
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';
import { catchError, map } from 'rxjs/operators';

@Injectable({
  providedIn: 'root'  // Singleton — one instance for the whole app
  // providedIn: 'any'  — new instance per lazy-loaded module
})
export class ProductService {
  // Modern inject() function — replaces constructor injection
  private http = inject(HttpClient);
  private baseUrl = '/api/products';

  getAll(): Observable<Product[]> {
    return this.http.get<Product[]>(this.baseUrl).pipe(
      catchError(err => { throw new Error('Failed to load products: ' + err.message); })
    );
  }

  getById(id: number): Observable<Product> {
    return this.http.get<Product>(`${this.baseUrl}/${id}`);
  }

  create(product: Partial<Product>): Observable<Product> {
    return this.http.post<Product>(this.baseUrl, product);
  }

  update(id: number, changes: Partial<Product>): Observable<Product> {
    return this.http.patch<Product>(`${this.baseUrl}/${id}`, changes);
  }

  delete(id: number): Observable<void> {
    return this.http.delete<void>(`${this.baseUrl}/${id}`);
  }
}

// ── USING THE SERVICE IN A COMPONENT ──
@Component({
  selector: 'app-products',
  standalone: true,
  template: `
    @if (loading()) { <spinner /> }
    @for (product of products(); track product.id) {
      <app-product-card [product]="product" />
    }
  `
})
export class ProductsComponent implements OnInit {
  // inject() instead of constructor parameter
  private productService = inject(ProductService);

  products = signal<Product[]>([]);
  loading  = signal(false);
  error    = signal<string | null>(null);

  ngOnInit() {
    this.loading.set(true);
    this.productService.getAll().subscribe({
      next:  (data) => { this.products.set(data); this.loading.set(false); },
      error: (err)  => { this.error.set(err.message); this.loading.set(false); }
    });
  }
}
```

#### The Injector Hierarchy

Angular has a tree of injectors that mirrors the component tree. This controls service scoping:

```
Root Injector (providedIn: 'root')
  └── Shared singleton — one instance across the whole app
      e.g., AuthService, ProductService, LoggerService

Environment Injector (lazy-loaded route providers)
  └── Lives as long as the lazy-loaded route — destroyed when you leave
      e.g., ShoppingCartService — only needed in the checkout flow

Component Injector (providers: [] in @Component)
  └── New instance per component — isolated, destroyed with the component
      e.g., FormStateService — local to one form

// Setting component-level scope:
@Component({
  providers: [LocalStateService] // New instance for THIS component and its children
})
export class CheckoutFormComponent {}
```

---

### 13.6 Routing

#### Basic Route Setup (Standalone, Modern)

```typescript
// app.routes.ts
import { Routes } from '@angular/router';

export const routes: Routes = [
  {
    path: '',
    redirectTo: 'home',
    pathMatch: 'full'
  },
  {
    path: 'home',
    loadComponent: () => import('./home/home.component').then(m => m.HomeComponent),
    // title: 'Home'  — sets document.title automatically
  },
  {
    path: 'products',
    loadComponent: () => import('./products/product-list.component').then(m => m.ProductListComponent),
  },
  {
    path: 'products/:id',
    loadComponent: () => import('./products/product-detail.component').then(m => m.ProductDetailComponent),
  },
  {
    // Lazy load an entire child route config
    path: 'admin',
    canMatch: [authGuard, adminGuard],  // Gate lazy loading itself
    loadChildren: () => import('./admin/admin.routes').then(m => m.ADMIN_ROUTES),
  },
  {
    path: '**',
    loadComponent: () => import('./not-found/not-found.component').then(m => m.NotFoundComponent),
  }
];

// main.ts — bootstrapping with routing
import { bootstrapApplication } from '@angular/platform-browser';
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { provideHttpClient } from '@angular/common/http';
import { AppComponent } from './app/app.component';
import { routes } from './app/app.routes';

bootstrapApplication(AppComponent, {
  providers: [
    provideRouter(routes, withComponentInputBinding()), // binds route params to @Input
    provideHttpClient(),
  ]
});
```

#### Route Parameters and Navigation

```typescript
// product-detail.component.ts
import { Component, inject, input, OnInit, signal } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { ProductService } from '../services/product.service';

@Component({
  selector: 'app-product-detail',
  standalone: true,
  template: `
    @if (product()) {
      <h1>{{ product()!.name }}</h1>
      <p>{{ product()!.price | currency }}</p>
      <button (click)="goBack()">Back to Products</button>
    }
  `
})
export class ProductDetailComponent implements OnInit {
  // With withComponentInputBinding(), route params auto-bind to inputs
  id = input.required<string>(); // bound from URL :id param automatically

  private productService = inject(ProductService);
  private router = inject(Router);

  product = signal<Product | null>(null);

  ngOnInit() {
    this.productService.getById(Number(this.id())).subscribe(
      p => this.product.set(p)
    );
  }

  goBack() {
    this.router.navigate(['/products']);
    // Or with query params:
    // this.router.navigate(['/products'], { queryParams: { page: 1 } });
  }
}
```

#### Functional Route Guards (Modern — Angular 15+)

```typescript
// guards/auth.guard.ts
import { inject } from '@angular/core';
import { Router, CanActivateFn, CanMatchFn } from '@angular/router';
import { AuthService } from '../services/auth.service';

// canActivate — runs when navigating to an already-loaded route
export const authGuard: CanActivateFn = (route, state) => {
  const auth   = inject(AuthService);
  const router = inject(Router);

  if (auth.isAuthenticated()) {
    return true;
  }

  // Redirect to login, preserve the intended URL as a query param
  return router.createUrlTree(['/login'], {
    queryParams: { returnUrl: state.url }
  });
};

// canMatch — runs BEFORE lazy loading — more efficient than canActivate
// The JS bundle for the route is never downloaded if this returns false
export const adminGuard: CanMatchFn = (route, segments) => {
  const auth = inject(AuthService);
  return auth.hasRole('admin');
};

// canDeactivate — warn user about unsaved changes
export const unsavedChangesGuard: CanDeactivateFn<unknown> = (component) => {
  if (component instanceof ProductEditComponent && component.hasUnsavedChanges()) {
    return confirm('You have unsaved changes. Leave anyway?');
  }
  return true;
};

// Applying guards in routes:
{
  path: 'admin',
  canMatch: [authGuard, adminGuard],      // Checked before loading
  canDeactivate: [unsavedChangesGuard],   // Checked before leaving
  loadChildren: () => import('./admin/admin.routes'),
}
```

---

### 13.7 RxJS in Angular

#### Why Angular Uses RxJS

Angular's HttpClient, Router events, and Forms all return or expose Observables. RxJS gives you a powerful toolkit for transforming and combining those async streams.

**Observable mental model:** An Observable is a lazy stream of values over time. Nothing happens until you `subscribe()`. When you're done, you must `unsubscribe()` to avoid memory leaks.

```typescript
import { Component, inject, signal, OnDestroy } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import {
  Subject, Observable, combineLatest, of
} from 'rxjs';
import {
  switchMap, debounceTime, distinctUntilChanged,
  takeUntilDestroyed, catchError, map
} from 'rxjs/operators';

// ── THE MOST IMPORTANT RXJS OPERATORS IN ANGULAR ──

// switchMap — cancel the previous request when a new one comes in
// Perfect for search: user keeps typing, only care about the LAST request
const search$ = searchQuery$.pipe(
  debounceTime(300),          // Wait 300ms after user stops typing
  distinctUntilChanged(),     // Skip if query hasn't changed
  switchMap(query =>          // Cancel previous HTTP call, start new one
    this.http.get<Product[]>(`/api/search?q=${query}`).pipe(
      catchError(() => of([]))  // Return empty array on error — don't break stream
    )
  )
);

// mergeMap — run concurrent requests, keep ALL results
// Perfect for: fire-and-forget operations where order doesn't matter
const saveAll$ = itemsToSave$.pipe(
  mergeMap(item => this.http.post('/api/items', item))
);

// concatMap — run requests one after another, preserve order
// Perfect for: sequential uploads, ordered operations
const uploadQueue$ = filesToUpload$.pipe(
  concatMap(file => this.uploadService.upload(file))
);

// combineLatest — emit when ALL sources have emitted, re-emit when ANY changes
// Perfect for: combining user filters, selected items, pagination
const filteredProducts$ = combineLatest([
  this.products$,
  this.selectedCategory$,
  this.searchQuery$,
]).pipe(
  map(([products, category, query]) =>
    products
      .filter(p => !category || p.category === category)
      .filter(p => p.name.toLowerCase().includes(query.toLowerCase()))
  )
);
```

#### Memory Leak Prevention — The Modern Way

```typescript
// The problem: subscriptions that outlive the component cause memory leaks
// Three solutions, in order of preference:

// ── BEST: async pipe in template (auto-subscribes AND auto-unsubscribes) ──
@Component({
  template: `
    @for (product of products$ | async; track product.id) {
      <app-product-card [product]="product" />
    }
  `
})
export class ProductsComponent {
  products$ = inject(ProductService).getAll();
  // No manual subscribe(). No unsubscribe(). No memory leak.
}

// ── MODERN: takeUntilDestroyed (Angular 16+) ──
// Works in any injection context — inject it in constructor or as field
export class ProductsComponent {
  private destroyRef = inject(DestroyRef);

  ngOnInit() {
    this.productService.getAll()
      .pipe(takeUntilDestroyed(this.destroyRef)) // auto-unsubscribes on destroy
      .subscribe(products => this.products.set(products));
  }
}

// ── CLASSIC: manual unsubscribe with Subject ──
export class ProductsComponent implements OnDestroy {
  private destroy$ = new Subject<void>();

  ngOnInit() {
    this.productService.getAll()
      .pipe(takeUntil(this.destroy$))
      .subscribe(products => this.products.set(products));
  }

  ngOnDestroy() {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

---

### 13.8 Forms

Angular has two form approaches. Choose based on complexity:

```
Template-driven forms  → simple, uses ngModel, less code, less testable
Reactive forms         → complex, imperative API, fully testable, preferred for enterprise
```

#### Reactive Forms (Preferred)

```typescript
import { Component, inject } from '@angular/core';
import {
  FormBuilder, FormGroup, Validators,
  ReactiveFormsModule, AbstractControl
} from '@angular/forms';

// Custom validator
function strongPassword(control: AbstractControl) {
  const value: string = control.value || '';
  const hasUpper   = /[A-Z]/.test(value);
  const hasLower   = /[a-z]/.test(value);
  const hasNumber  = /[0-9]/.test(value);
  const hasSpecial = /[!@#$%]/.test(value);
  const valid = hasUpper && hasLower && hasNumber && hasSpecial && value.length >= 8;
  return valid ? null : { weakPassword: true };
}

@Component({
  selector: 'app-register-form',
  standalone: true,
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="onSubmit()">

      <label>Email</label>
      <input formControlName="email" type="email">
      @if (form.get('email')?.invalid && form.get('email')?.touched) {
        @if (form.get('email')?.errors?.['required']) {
          <span class="error">Email is required</span>
        }
        @if (form.get('email')?.errors?.['email']) {
          <span class="error">Enter a valid email</span>
        }
      }

      <div formGroupName="passwordGroup">
        <label>Password</label>
        <input formControlName="password" type="password">
        @if (form.get('passwordGroup.password')?.errors?.['weakPassword']) {
          <span class="error">Password must have 8+ chars, upper, lower, number, special char</span>
        }

        <label>Confirm Password</label>
        <input formControlName="confirmPassword" type="password">
        @if (form.get('passwordGroup')?.errors?.['mismatch']) {
          <span class="error">Passwords do not match</span>
        }
      </div>

      <button type="submit" [disabled]="form.invalid || loading()">
        {{ loading() ? 'Registering...' : 'Register' }}
      </button>
    </form>
  `
})
export class RegisterFormComponent {
  private fb = inject(FormBuilder);
  loading = signal(false);

  form = this.fb.group({
    email: ['', [Validators.required, Validators.email]],
    passwordGroup: this.fb.group({
      password:        ['', [Validators.required, strongPassword]],
      confirmPassword: ['', Validators.required],
    }, { validators: this.passwordsMatch }),
  });

  passwordsMatch(group: AbstractControl) {
    const pass    = group.get('password')?.value;
    const confirm = group.get('confirmPassword')?.value;
    return pass === confirm ? null : { mismatch: true };
  }

  onSubmit() {
    if (this.form.invalid) return;
    this.loading.set(true);
    // this.form.value has full typed access
    console.log(this.form.value);
  }
}
```

---

### 13.9 HTTP Interceptors

Interceptors sit in the middle of every HTTP request/response cycle. Use them for: auth tokens, logging, error handling, loading indicators, request caching.

```typescript
// interceptors/auth.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { catchError, throwError } from 'rxjs';
import { Router } from '@angular/router';
import { AuthService } from '../services/auth.service';

// Modern functional interceptor (Angular 15+)
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth   = inject(AuthService);
  const router = inject(Router);

  // Clone the request and add Authorization header
  const token = auth.getToken();
  const authReq = token
    ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } })
    : req;

  return next(authReq).pipe(
    catchError(err => {
      if (err.status === 401) {
        auth.logout();
        router.navigate(['/login']);
      }
      return throwError(() => err);
    })
  );
};

// interceptors/loading.interceptor.ts
export const loadingInterceptor: HttpInterceptorFn = (req, next) => {
  const loadingService = inject(LoadingService);
  loadingService.show();

  return next(req).pipe(
    finalize(() => loadingService.hide())
  );
};

// Register interceptors in bootstrap
bootstrapApplication(AppComponent, {
  providers: [
    provideHttpClient(
      withInterceptors([authInterceptor, loadingInterceptor])
    ),
  ]
});
```

---

### 13.10 Change Detection — Zone.js vs Zoneless

#### The Problem with Zone.js

Traditionally, Angular used Zone.js to detect changes. Zone.js patches every browser async API (`setTimeout`, `Promise`, event listeners, `fetch`, etc.) so Angular knows when to run change detection. The problem: it runs change detection on the **entire component tree** after every async event — even if nothing relevant changed.

```typescript
// OnPush — opt into manual change detection for better performance
// The component only re-renders when:
// 1. An @Input() reference changes
// 2. An event fires inside the component
// 3. An async pipe emits a new value
// 4. Change detection is manually triggered

@Component({
  selector: 'app-product-card',
  standalone: true,
  changeDetection: ChangeDetectionStrategy.OnPush, // opt-in to smarter CD
  template: `<h3>{{ product.name }}</h3>`
})
export class ProductCardComponent {
  @Input() product!: Product; // Only re-renders if product REFERENCE changes
}
```

#### Zoneless Angular (v18+ experimental, stable in v20)

With signals and zoneless mode, Angular no longer needs Zone.js at all. Change detection happens precisely when signals change — targeted, minimal, fast.

```typescript
// main.ts — enabling zoneless (Angular 20+, stable)
bootstrapApplication(AppComponent, {
  providers: [
    provideExperimentalZonelessChangeDetection(), // No zone.js needed
  ]
});

// Remove zone.js from angular.json polyfills:
// "polyfills": []  (remove "zone.js")

// With signals, components automatically re-render only when
// their signals change — no need for ChangeDetectionStrategy.OnPush
@Component({
  template: `<h3>{{ product().name }}</h3>` // signals drive precise updates
})
export class ProductCardComponent {
  product = input.required<Product>();
}
```

---

### 13.11 @defer — Lazy Loading in Templates

`@defer` is one of Angular's most powerful performance features. It lets you lazy load a component — and all its dependencies — directly in the template, triggered by a condition.

```html
<!-- ── DEFER TRIGGERS ── -->

<!-- on viewport — load when the element enters the viewport -->
@defer (on viewport) {
  <app-heavy-chart />
}

<!-- on interaction — load when user clicks or focuses -->
@defer (on interaction) {
  <app-comment-section />
}

<!-- on idle — load during browser idle time (after main content renders) -->
@defer (on idle) {
  <app-recommendations />
}

<!-- on timer — load after a delay -->
@defer (on timer(3000)) {
  <app-newsletter-popup />
}

<!-- on hover — load when mouse enters the area -->
@defer (on hover) {
  <app-tooltip />
}

<!-- when — conditional, based on a boolean expression -->
@defer (when userIsLoggedIn()) {
  <app-dashboard />
}

<!-- prefetch — controls when to START downloading (separate from when to render) -->
@defer (on viewport; prefetch on idle) {
  <app-product-details />
  <!-- Starts downloading during idle, renders only when viewport intersection -->
}

<!-- ── DEFER STATES ── -->
@defer (on viewport) {
  <app-heavy-component />     <!-- Rendered when loaded AND triggered -->
} @placeholder (minimum 200ms) {
  <div class="skeleton" style="height: 400px"></div>  <!-- Shown before trigger -->
} @loading (minimum 500ms; after 100ms) {
  <spinner />     <!-- Shown while downloading dependencies -->
} @error {
  <p>Failed to load component.</p>     <!-- Shown if download fails -->
}
```

---

### 13.12 Angular CLI & Tooling

The Angular CLI is a first-class tool. Knowing it well impresses interviewers.

```bash
# ── INSTALLATION ──
npm install -g @angular/cli
ng version   # Check installed version

# ── PROJECT CREATION ──
ng new my-app                    # Create new project
ng new my-app --standalone       # All components standalone (default in v19)
ng new my-app --routing --style scss   # With routing + SCSS

# ── CODE GENERATION ──
ng generate component features/products/product-list
# Shorthand:
ng g c features/products/product-list --standalone
ng g s services/product          # Generate service
ng g guard guards/auth           # Generate guard
ng g interceptor interceptors/auth  # Generate interceptor
ng g pipe pipes/currency-format  # Generate pipe
ng g interface models/product    # Generate interface

# ── DEVELOPMENT ──
ng serve                         # Start dev server (localhost:4200)
ng serve --port 4201             # Custom port
ng serve --open                  # Auto-open browser

# ── BUILDING ──
ng build                         # Development build
ng build --configuration production  # Production build (optimized)
# Produces: dist/my-app/ — static files ready for deployment

# ── TESTING ──
ng test                          # Run unit tests (Karma + Jasmine)
ng test --watch=false --browsers ChromeHeadless  # CI mode
ng e2e                           # Run E2E tests

# ── LINTING ──
ng lint                          # Run ESLint

# ── ANALYSIS ──
ng build --stats-json            # Generate bundle stats
npx webpack-bundle-analyzer dist/my-app/stats.json  # Visualize bundle

# ── MIGRATIONS ──
ng update @angular/core @angular/cli   # Update Angular
ng update                              # Check available updates
```

---

### 13.13 Angular Interview Q&A

#### Questions to Prepare

**Fundamentals:**
- What is the difference between Angular and React?
- What is a standalone component and why was it introduced?
- What is the Angular component lifecycle? List the hooks in order.
- What is the difference between `@Input()` and `input()`?

**Signals:**
- What is a Signal in Angular and how does it differ from RxJS Observable?
- What is `computed()` and when would you use it?
- What is `effect()` and what are the rules around it?
- What is `linkedSignal` (Angular 19+)?
- When should you use Signals vs RxJS?

**Change Detection:**
- What is Zone.js and why is it being replaced?
- What is `ChangeDetectionStrategy.OnPush` and when would you use it?
- What is Zoneless Angular and how does it work?

**RxJS:**
- What is the difference between `switchMap`, `mergeMap`, and `concatMap`?
- How do you prevent memory leaks from subscriptions? Name three ways.
- What is `takeUntilDestroyed` and how does it work?
- When would you use `combineLatest` vs `forkJoin`?

**Routing:**
- What is the difference between `canActivate` and `canMatch`?
- What is lazy loading and how do you implement it with standalone components?
- How does `withComponentInputBinding()` work?

**Forms:**
- What is the difference between Template-driven and Reactive forms?
- How do you create a custom validator?
- How do you implement cross-field validation (e.g., password match)?

**Architecture:**
- What is Angular's Dependency Injection hierarchy?
- How does `providedIn: 'root'` differ from providing in a component?
- What is an HTTP interceptor and what are common use cases?
- What is `@defer` and what triggers are available?

---

### 13.14 Component Lifecycle — Reference

```typescript
// Order of lifecycle hooks:
// constructor()        — DI setup; do NOT access DOM or inputs here
// ngOnChanges()        — called BEFORE ngOnInit; called every time @Input changes
// ngOnInit()           — called ONCE after first ngOnChanges; safe to use inputs
// ngDoCheck()          — called every change detection cycle (use sparingly)
// ngAfterContentInit() — called ONCE after ng-content is projected
// ngAfterContentChecked() — called every time projected content is checked
// ngAfterViewInit()    — called ONCE after component's view (and children) initialize
// ngAfterViewChecked() — called every time the view is checked
// ngOnDestroy()        — called just before the component is removed; clean up here

@Component({ selector: 'app-lifecycle-demo', template: '' })
export class LifecycleDemoComponent implements OnInit, OnDestroy, OnChanges {
  @Input() title: string = '';
  private subscription?: Subscription;

  // NOT signal-based inputs — @Input with ngOnChanges
  ngOnChanges(changes: SimpleChanges) {
    // changes is an object keyed by input name
    if (changes['title']) {
      console.log('title changed from', changes['title'].previousValue,
                  'to', changes['title'].currentValue);
    }
  }

  ngOnInit() {
    // Safe to access @Input values here
    // Good place to start subscriptions
    this.subscription = this.service.getData().subscribe();
  }

  ngAfterViewInit() {
    // Safe to access @ViewChild elements here
    // The DOM is fully rendered
  }

  ngOnDestroy() {
    // ALWAYS clean up subscriptions, timers, event listeners
    this.subscription?.unsubscribe();
  }
}

// With signal-based inputs, ngOnChanges is less needed:
@Component({ selector: 'app-signal-demo', template: '' })
export class SignalDemoComponent {
  title = input<string>('');  // Always reactive — no ngOnChanges needed

  constructor() {
    // effect() reacts automatically to signal changes
    effect(() => {
      console.log('title changed to:', this.title());
    });
  }
}
```

---

### 13.15 Pre-Interview Checklist — Angular

- [ ] Can explain what makes Angular different from React (framework vs library, DI, RxJS)
- [ ] Know standalone components: what they are and why NgModules are legacy
- [ ] Can explain Signals: signal(), computed(), effect() with real examples
- [ ] Know the difference between Signals and RxJS Observables — and when to use each
- [ ] Understand toSignal() and toObservable() for bridging the two
- [ ] Know the new template syntax: @if, @for, @switch, @defer, @let
- [ ] Can use inject() function vs constructor injection — know why inject() is preferred
- [ ] Know the DI hierarchy: root vs environment vs component scope
- [ ] Can set up routing with loadComponent (lazy loading) and functional guards
- [ ] Know canActivate vs canMatch — and why canMatch is more efficient
- [ ] Understand RxJS: switchMap, mergeMap, concatMap, combineLatest — use cases
- [ ] Can prevent memory leaks: async pipe, takeUntilDestroyed, or takeUntil
- [ ] Know Reactive Forms: FormBuilder, Validators, custom validators, cross-field validation
- [ ] Know HTTP interceptors and how to register them with provideHttpClient()
- [ ] Understand ChangeDetectionStrategy.OnPush and why Zoneless is the future
- [ ] Know @defer triggers: on viewport, on idle, on interaction, when condition
- [ ] Know Angular CLI commands: generate, build, serve, test, update

---

## 14. NestJS + Node.js + TypeORM

---

### 14.1 What is NestJS?

NestJS is a **TypeScript-first backend framework** built on top of Node.js and Express (or Fastify). It brings Angular-style architecture to the server side: modules, controllers, services, decorators, and a built-in IoC container. This makes it the natural backend complement when the frontend is Angular.

**Why NestJS over plain Express?**

```
Express:   Unopinionated. You wire everything yourself: routing, DI, validation,
           middleware, error handling. Freedom is fast to start, painful to scale.

NestJS:    Opinionated. Every concern has a defined pattern — modules, guards,
           interceptors, pipes, filters. Teams stay consistent as codebases grow.
           Architecture enforced by the framework, not by convention.
```

**Core building blocks at a glance:**

| Building Block | Role | Decorator |
|---|---|---|
| Module | Groups related code, defines the scope | `@Module()` |
| Controller | Handles HTTP requests, routes | `@Controller()` |
| Service / Provider | Business logic, data access | `@Injectable()` |
| Guard | Auth / authorization gates | `@UseGuards()` |
| Interceptor | Transform requests/responses, logging | `@UseInterceptors()` |
| Pipe | Validate / transform input | `@UsePipes()` |
| Filter | Handle exceptions globally | `@UseFilters()` |
| Middleware | Run before route handler | `app.use()` |

---

### 14.2 Modules

Every NestJS app has at least one module — the root `AppModule`. As the app grows you split functionality into **feature modules**, each owning its own controllers, services, and dependencies.

```typescript
// cats/cats.module.ts
import { Module } from '@nestjs/common';
import { CatsController } from './cats.controller';
import { CatsService } from './cats.service';

@Module({
  imports:     [],             // other modules this module depends on
  controllers: [CatsController], // handles HTTP for /cats
  providers:   [CatsService],    // services available to inject within this module
  exports:     [CatsService],    // expose CatsService to OTHER modules that import CatsModule
})
export class CatsModule {}

// app.module.ts — root module wires everything together
@Module({
  imports:     [CatsModule, DatabaseModule, ConfigModule.forRoot()],
  controllers: [AppController],
  providers:   [AppService],
})
export class AppModule {}
```

**Module scoping rules:**
- By default, providers are **private** to their module. Another module cannot inject `CatsService` unless `CatsModule` exports it and the consuming module imports `CatsModule`.
- Mark a module `@Global()` to make its exports available everywhere without importing — use sparingly (only for truly app-wide singletons like logging or config).

---

### 14.3 Controllers

Controllers handle incoming HTTP requests and return responses. They declare the route and HTTP method; the actual logic lives in services.

```typescript
// cats/cats.controller.ts
import { Controller, Get, Post, Put, Delete, Patch,
         Param, Body, Query, HttpCode, HttpStatus,
         ParseIntPipe, ValidationPipe } from '@nestjs/common';
import { CatsService } from './cats.service';
import { CreateCatDto } from './dto/create-cat.dto';
import { UpdateCatDto } from './dto/update-cat.dto';

@Controller('cats')               // maps to /cats
export class CatsController {
  constructor(private readonly catsService: CatsService) {}

  @Get()                          // GET /cats?breed=siamese&limit=10
  findAll(
    @Query('breed') breed?: string,
    @Query('limit', ParseIntPipe) limit = 20,
  ) {
    return this.catsService.findAll({ breed, limit });
  }

  @Get(':id')                     // GET /cats/42
  findOne(@Param('id', ParseIntPipe) id: number) {
    return this.catsService.findOne(id);
  }

  @Post()                         // POST /cats
  @HttpCode(HttpStatus.CREATED)
  create(@Body(ValidationPipe) dto: CreateCatDto) {
    return this.catsService.create(dto);
  }

  @Patch(':id')                   // PATCH /cats/42
  update(
    @Param('id', ParseIntPipe) id: number,
    @Body(ValidationPipe) dto: UpdateCatDto,
  ) {
    return this.catsService.update(id, dto);
  }

  @Delete(':id')                  // DELETE /cats/42
  @HttpCode(HttpStatus.NO_CONTENT)
  remove(@Param('id', ParseIntPipe) id: number) {
    return this.catsService.remove(id);
  }
}
```

---

### 14.4 Services and Dependency Injection

Services hold business logic. The `@Injectable()` decorator registers them with NestJS's IoC container. NestJS resolves and injects dependencies automatically at startup.

```typescript
// cats/cats.service.ts
import { Injectable, NotFoundException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Cat } from './entities/cat.entity';
import { CreateCatDto } from './dto/create-cat.dto';

@Injectable()
export class CatsService {
  constructor(
    // @InjectRepository injects the TypeORM repository for Cat
    @InjectRepository(Cat)
    private readonly catRepo: Repository<Cat>,
  ) {}

  async findAll(filters: { breed?: string; limit: number }): Promise<Cat[]> {
    const qb = this.catRepo.createQueryBuilder('cat');
    if (filters.breed) {
      qb.where('cat.breed = :breed', { breed: filters.breed });
    }
    return qb.take(filters.limit).getMany();
  }

  async findOne(id: number): Promise<Cat> {
    const cat = await this.catRepo.findOneBy({ id });
    if (!cat) throw new NotFoundException(`Cat #${id} not found`);
    return cat;
  }

  async create(dto: CreateCatDto): Promise<Cat> {
    const cat = this.catRepo.create(dto); // creates instance, does NOT save
    return this.catRepo.save(cat);        // persists to DB
  }

  async update(id: number, dto: Partial<CreateCatDto>): Promise<Cat> {
    await this.catRepo.update(id, dto);
    return this.findOne(id); // return the updated entity
  }

  async remove(id: number): Promise<void> {
    const cat = await this.findOne(id);
    await this.catRepo.remove(cat);
  }
}
```

**Provider scopes:**

| Scope | Behaviour | Use case |
|---|---|---|
| `SINGLETON` (default) | One instance, shared across the entire app | Stateless services, DB repos |
| `REQUEST` | New instance per HTTP request, destroyed after | Per-request context (user, tenant) |
| `TRANSIENT` | New instance every time it is injected | Rare — lightweight state objects |

---

### 14.5 Guards, Interceptors & Pipes

```typescript
// ── GUARD — controls access BEFORE the route handler runs ──
import { Injectable, CanActivate, ExecutionContext } from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';

@Injectable()
export class JwtAuthGuard implements CanActivate {
  constructor(private jwt: JwtService) {}

  canActivate(ctx: ExecutionContext): boolean {
    const request = ctx.switchToHttp().getRequest();
    const token = request.headers.authorization?.split(' ')[1];
    if (!token) return false;
    try {
      request.user = this.jwt.verify(token);
      return true;
    } catch {
      return false;
    }
  }
}

// Apply at controller level, method level, or globally
@UseGuards(JwtAuthGuard)
@Get('profile')
getProfile(@Request() req) { return req.user; }

// ── INTERCEPTOR — wraps the handler for logging, transformation, etc. ──
@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(ctx: ExecutionContext, next: CallHandler): Observable<any> {
    const now = Date.now();
    const req = ctx.switchToHttp().getRequest();
    return next.handle().pipe(
      tap(() => console.log(`${req.method} ${req.url} → ${Date.now() - now}ms`))
    );
  }
}

// ── PIPE — validate and transform input ──
// NestJS ships with ValidationPipe which uses class-validator decorators
import { IsString, IsInt, Min, Max, IsOptional } from 'class-validator';

export class CreateCatDto {
  @IsString()
  name: string;

  @IsInt()
  @Min(0)
  @Max(30)
  age: number;

  @IsString()
  @IsOptional()
  breed?: string;
}

// Register globally in main.ts so every endpoint validates automatically
app.useGlobalPipes(new ValidationPipe({
  whitelist:        true,  // strip unknown properties
  forbidNonWhitelisted: true, // throw if unknown properties sent
  transform:        true,  // auto-convert string params to declared types
}));
```

---

### 14.6 Node.js Fundamentals

NestJS runs on Node.js. Understanding Node's internals matters for performance, debugging, and interview questions.

#### The Event Loop (Node.js perspective)

```
Node.js is single-threaded but non-blocking. It achieves concurrency through
the event loop — the mechanism that allows async I/O without threads.

Phases of the event loop (in order):
1. timers         — setTimeout / setInterval callbacks
2. pending I/O    — I/O errors from previous iteration
3. idle/prepare   — internal use
4. poll           — retrieve new I/O events (blocking if queue empty)
5. check          — setImmediate callbacks
6. close          — close event callbacks

Between each phase: process.nextTick queue (highest priority microtask)
                    Promise microtask queue (after nextTick)

This is why: process.nextTick fires before setTimeout(fn, 0)
             Promise.resolve() fires before setTimeout(fn, 0)
```

#### Streams — Memory-efficient I/O

```typescript
import { createReadStream, createWriteStream } from 'fs';
import { pipeline } from 'stream/promises';
import { createGzip } from 'zlib';

// Process a 10GB file without loading it into memory
// Each chunk flows through the pipeline without buffering the whole file
async function compressLargeFile(input: string, output: string) {
  await pipeline(
    createReadStream(input),   // read chunk by chunk
    createGzip(),              // compress each chunk
    createWriteStream(output), // write each chunk
  );
}

// Streaming HTTP response in NestJS (for large exports / file downloads)
@Get('export')
@Header('Content-Type', 'text/csv')
@Header('Content-Disposition', 'attachment; filename="data.csv"')
exportData(@Res() res: Response) {
  const stream = this.dataService.createExportStream();
  stream.pipe(res);
}
```

---

### 14.7 TypeORM — Entities and Relations

TypeORM is the most popular ORM in the NestJS ecosystem. It maps TypeScript classes (entities) to database tables using decorators.

```typescript
// entities/user.entity.ts
import {
  Entity, PrimaryGeneratedColumn, Column, CreateDateColumn,
  UpdateDateColumn, OneToMany, ManyToMany, JoinTable, Index
} from 'typeorm';

@Entity('users')        // maps to the "users" table
@Index(['email'])       // database index on email for fast lookups
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ length: 100 })
  name: string;

  @Column({ unique: true })
  email: string;

  @Column({ select: false })   // never returned in queries by default
  passwordHash: string;

  @Column({ default: true })
  isActive: boolean;

  @CreateDateColumn()
  createdAt: Date;

  @UpdateDateColumn()
  updatedAt: Date;

  // ── RELATIONS ──

  // One user has many orders
  @OneToMany(() => Order, order => order.user)
  orders: Order[];

  // Many users belong to many roles
  @ManyToMany(() => Role)
  @JoinTable()             // @JoinTable goes on the OWNING side — creates the join table
  roles: Role[];
}

// entities/order.entity.ts
@Entity('orders')
export class Order {
  @PrimaryGeneratedColumn()
  id: number;

  @Column('decimal', { precision: 10, scale: 2 })
  total: number;

  @Column({ type: 'enum', enum: ['pending', 'shipped', 'delivered', 'cancelled'] })
  status: string;

  @CreateDateColumn()
  createdAt: Date;

  // Many orders belong to one user
  @ManyToOne(() => User, user => user.orders, { onDelete: 'CASCADE' })
  user: User;

  @Column()
  userId: number;          // foreign key column
}
```

#### Repository Pattern and QueryBuilder

```typescript
// The repository pattern — inject and use per-entity
@Injectable()
export class OrdersService {
  constructor(
    @InjectRepository(Order)
    private readonly orderRepo: Repository<Order>,
  ) {}

  // Simple find methods
  findByUser(userId: number): Promise<Order[]> {
    return this.orderRepo.findBy({ userId, status: Not('cancelled') });
  }

  // Complex queries — use QueryBuilder
  async getRevenueByMonth(year: number): Promise<{ month: number; revenue: number }[]> {
    return this.orderRepo
      .createQueryBuilder('order')
      .select('EXTRACT(MONTH FROM order.createdAt)', 'month')
      .addSelect('SUM(order.total)', 'revenue')
      .where('EXTRACT(YEAR FROM order.createdAt) = :year', { year })
      .andWhere('order.status = :status', { status: 'delivered' })
      .groupBy('month')
      .orderBy('month', 'ASC')
      .getRawMany();
  }

  // Transactions — wrap multiple operations atomically
  async transferOrder(orderId: number, newUserId: number): Promise<void> {
    await this.orderRepo.manager.transaction(async (em) => {
      const order = await em.findOneByOrFail(Order, { id: orderId });
      order.userId = newUserId;
      await em.save(order);
      // If any statement here throws, the entire transaction rolls back
    });
  }
}
```

#### Migrations — The Right Way

```bash
# NEVER use synchronize: true in production
# synchronize: true auto-alters tables on startup — dangerous with real data

# Step 1: Generate a migration from your entity changes
npx typeorm migration:generate src/migrations/AddOrderStatus -d src/data-source.ts

# Step 2: REVIEW the generated UP and DOWN SQL before committing
# Step 3: Commit the migration file alongside the entity change
# Step 4: Run migrations before deploying new code
npx typeorm migration:run -d src/data-source.ts

# Rollback if something goes wrong
npx typeorm migration:revert -d src/data-source.ts
```

```typescript
// A generated migration looks like this
export class AddOrderStatus1704067200000 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.addColumn('orders', new TableColumn({
      name: 'status',
      type: 'enum',
      enum: ['pending', 'shipped', 'delivered', 'cancelled'],
      default: "'pending'",
    }));
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.dropColumn('orders', 'status');
    // DOWN must perfectly undo UP — used for rollbacks
  }
}
```

> **Interview answer:** "We use TypeORM with NestJS for database access. Entities are TypeScript classes with decorators that map to tables. We use the repository pattern for CRUD and QueryBuilder for complex joins and aggregations. In production, `synchronize` is always `false` — schema changes go through versioned migrations that are reviewed, committed with the code, and run before each deployment."

---

## 15. Docker

---

### 15.1 What is Docker and Why It Matters

Docker packages an application and all its dependencies — code, runtime, libraries, config — into a **container**: a portable, isolated process that runs identically on any machine.

**The problem it solves:**

```
Without Docker:          With Docker:
"Works on my machine"    Works on every machine — dev, CI, staging, prod
Node 16 on dev,          Same Node 20 everywhere — locked in the image
Node 20 on prod
3-hour onboarding        docker compose up — running in 5 minutes
setup ritual
"Did you install          Everything is in the Dockerfile
postgres 15.3?"
```

**Key concepts:**

| Term | What it is |
|---|---|
| Image | A read-only template — the blueprint for a container |
| Container | A running instance of an image |
| Dockerfile | Instructions to build an image layer by layer |
| Registry | Where images are stored (Docker Hub, AWS ECR, GitHub Container Registry) |
| Layer | Each Dockerfile instruction creates a cached layer |
| Volume | Persistent storage that survives container restarts |
| Network | Virtual network letting containers talk to each other |

---

### 15.2 Dockerfile — Production-Ready Patterns

#### Multi-Stage Build (the most important pattern)

A multi-stage build uses multiple `FROM` statements. The early stages (build, test) can install all tools needed to compile and test — those tools NEVER make it into the final image. Only the compiled output is copied to the lean runtime stage.

```dockerfile
# ── Stage 1: Install dependencies & build ────────────────────────────────
FROM node:20-alpine AS builder
WORKDIR /app

# Copy package files FIRST — exploits layer caching
# If package.json didn't change, npm ci is skipped on the next build
COPY package.json package-lock.json ./
RUN npm ci                          # ci = clean install, deterministic

# Now copy source code (changes more often than package.json)
COPY . .
RUN npm run build                   # compiles TypeScript → dist/

# ── Stage 2: Production runtime — lean and minimal ───────────────────────
FROM node:20-alpine AS production
WORKDIR /app

# Create a non-root user — running as root is a security risk
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Only copy what we need to run the app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev               # production deps only — no dev tools

COPY --from=builder /app/dist ./dist  # compiled output from builder stage

# Healthcheck — Docker knows if the app is actually working
HEALTHCHECK --interval=30s --timeout=10s --start-period=15s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:3000/health || exit 1

USER appuser                        # drop root privileges
EXPOSE 3000
CMD ["node", "dist/main.js"]

# Result: builder stage ~500MB (with devDeps + TypeScript)
# Production image: ~120MB (Alpine + production deps + compiled JS only)
```

#### .dockerignore — always include this

```
# .dockerignore
node_modules/        # always reinstall fresh inside the container
dist/                # will be rebuilt by the Dockerfile
.git/
.env                 # secrets must never be baked into images
*.md
coverage/
.nyc_output/
Dockerfile*
docker-compose*
.dockerignore
```

---

### 15.3 Docker Compose — Multi-Container Development

Compose describes your entire local stack in one YAML file. One command starts everything.

```yaml
# docker-compose.yml (no version: field — deprecated in modern Compose)
services:
  api:
    build:
      context: .
      target: builder          # use the builder stage during development
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: development
      DATABASE_URL: postgres://postgres:password@db:5432/appdb
      REDIS_URL: redis://redis:6379
    volumes:
      - .:/app                 # mount source code for hot reload
      - /app/node_modules      # exclude node_modules from the mount
    depends_on:
      db:
        condition: service_healthy    # wait until DB passes healthcheck
      redis:
        condition: service_started
    command: npm run start:dev

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data   # persist data across restarts
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 3

volumes:
  postgres_data:       # named volume — persists between `docker compose down` runs
```

```bash
# Essential Compose commands
docker compose up -d          # start all services in background
docker compose up -d --build  # rebuild images before starting
docker compose logs -f api    # follow logs for the api service
docker compose exec api sh    # open a shell inside the running api container
docker compose down           # stop and remove containers (volumes preserved)
docker compose down -v        # stop and remove containers AND volumes (wipes DB)
docker compose ps             # show status of all services

# Useful one-off commands
docker compose run --rm api npm run migration:run   # run migrations
docker compose run --rm api npm test                # run tests in container
```

---

### 15.4 Essential Docker Commands Reference

```bash
# Images
docker build -t myapp:1.0 .           # Build image from current directory
docker build --target production .     # Build a specific stage
docker images                          # List local images
docker rmi myapp:1.0                   # Remove an image
docker pull postgres:16-alpine         # Pull image from registry
docker push myregistry.io/myapp:1.0   # Push image to registry

# Containers
docker run -d -p 3000:3000 --name api myapp:1.0  # Run detached
docker run --rm -it myapp:1.0 sh      # Run interactive (deleted on exit)
docker ps                              # List running containers
docker ps -a                           # List all containers (including stopped)
docker stop api && docker rm api       # Stop and remove
docker logs -f api                     # Follow logs
docker exec -it api sh                 # Open shell in running container

# Cleanup (important — Docker accumulates disk usage)
docker system prune                    # Remove stopped containers, unused images, caches
docker system prune -a --volumes       # Aggressive cleanup including volumes
docker volume ls                       # List volumes
docker volume rm my_data              # Remove a specific volume

# Image inspection
docker inspect myapp:1.0              # Full metadata
docker history myapp:1.0             # Show layers and sizes
```

> **Interview answer on Docker:** "We use multi-stage builds to separate build-time tools from the runtime image — keeping production images under 150MB compared to 600MB+ without it. Dockerfile layer ordering puts package.json copies before source code copies so the npm install layer is cached and skipped on most builds. We never run as root — every Dockerfile creates a non-root user. Health checks let the orchestrator and Compose know when a service is genuinely ready, not just started."

---

## 16. Redis + SignalR

---

### 16.1 Redis — What it is and Why You Need It

Redis (Remote Dictionary Server) is an **in-memory data store** — all data lives in RAM, which is why read/write operations complete in sub-millisecond time. It is used as a cache, message broker, session store, rate limiter, and distributed lock manager.

According to Stack Overflow's 2025 Developer Survey, Redis is the most used database among professional developers for caching workloads — for the fifth consecutive year.

**When to use Redis vs a primary database:**

```
Primary database (Postgres, MySQL):
  Durability — data survives crashes
  Complex queries — JOINs, transactions, aggregations
  Source of truth
  Use for: permanent business data

Redis:
  Speed — sub-millisecond, in-memory
  Ephemeral or derivable data
  Shared state across multiple server instances
  Use for: caches, sessions, rate limiting, real-time pub/sub, queues
```

---

### 16.2 Core Data Structures

Redis is not just key-value. It has data structures with dedicated commands, each optimised for specific use cases.

```bash
# ── STRINGS — atomic counters, simple values ──
SET user:1:name "Alice" EX 3600   # set with 1-hour TTL
GET user:1:name                    # "Alice"
INCR page:home:views               # atomic increment (no race conditions)
SETNX lock:payment:99 1            # NX = only set if Not eXists (distributed lock)

# ── HASHES — structured objects, more memory-efficient than JSON strings ──
HSET user:1 name "Alice" email "alice@example.com" age "30"
HGET user:1 name                   # "Alice"
HGETALL user:1                     # { name: "Alice", email: "...", age: "30" }
HINCRBY user:1 age 1               # atomically increment the age field

# ── LISTS — ordered sequences, queues, recent items ──
LPUSH notifications:user:1 "New message"    # push to left (head)
RPUSH notifications:user:1 "System alert"   # push to right (tail)
LRANGE notifications:user:1 0 9             # get first 10 items
LLEN notifications:user:1                   # list length
BRPOP queue:emails 30                       # blocking pop (wait up to 30s)

# ── SETS — unique members, tags, membership checks ──
SADD user:1:roles "admin" "editor"
SISMEMBER user:1:roles "admin"             # 1 (true)
SUNION user:1:roles user:2:roles           # union of two users' roles

# ── SORTED SETS — ranked data, leaderboards ──
ZADD leaderboard 1500 "Alice" 2300 "Bob" 980 "Carol"
ZRANGE leaderboard 0 2 WITHSCORES REV     # top 3: Bob, Alice, Carol
ZINCRBY leaderboard 200 "Carol"           # Carol +200 points → 1180
ZRANK leaderboard "Bob"                   # rank 0 (top)
```

---

### 16.3 Cache-Aside Pattern — The Most Common Pattern

```typescript
import { Injectable } from '@nestjs/common';
import { InjectRedis } from '@nestjs-modules/ioredis';
import Redis from 'ioredis';
import { UsersRepository } from './users.repository';

@Injectable()
export class UsersService {
  private readonly TTL = 3600; // 1 hour in seconds

  constructor(
    @InjectRedis() private readonly redis: Redis,
    private readonly usersRepo: UsersRepository,
  ) {}

  async findById(id: number): Promise<User> {
    const cacheKey = `user:${id}`;

    // 1. Check cache first
    const cached = await this.redis.get(cacheKey);
    if (cached) {
      return JSON.parse(cached); // CACHE HIT — skips DB entirely
    }

    // 2. Cache miss — fetch from database
    const user = await this.usersRepo.findById(id);
    if (!user) throw new NotFoundException(`User ${id} not found`);

    // 3. Store in cache for next time
    await this.redis.setex(cacheKey, this.TTL, JSON.stringify(user));

    return user;
  }

  async update(id: number, dto: UpdateUserDto): Promise<User> {
    const updated = await this.usersRepo.update(id, dto);

    // INVALIDATE cache after write — stale cache is worse than no cache
    await this.redis.del(`user:${id}`);

    return updated;
  }
}
```

---

### 16.4 Pub/Sub — Real-Time Messaging Across Services

Redis Pub/Sub lets any number of processes subscribe to a channel and receive messages published by any other process — with no direct coupling between publisher and subscriber.

**Important:** Pub/Sub requires **two separate Redis clients** — one for publishing, one for subscribing. A subscribing client is blocked in listener mode and cannot issue other commands.

```typescript
import Redis from 'ioredis';

// subscriber.ts — one dedicated connection for listening
const sub = new Redis({ host: 'redis', port: 6379 });

await sub.subscribe('notifications', 'orders');

sub.on('message', (channel: string, message: string) => {
  const payload = JSON.parse(message);

  if (channel === 'notifications') {
    console.log('New notification:', payload);
  }

  if (channel === 'orders') {
    console.log('Order event:', payload);
    processOrderEvent(payload);
  }
});

// publisher.ts — separate connection for publishing
const pub = new Redis({ host: 'redis', port: 6379 });

async function publishOrderCreated(order: Order) {
  await pub.publish('orders', JSON.stringify({
    event: 'order.created',
    orderId: order.id,
    userId: order.userId,
    total: order.total,
    timestamp: Date.now(),
  }));
}
```

---

### 16.5 Rate Limiting with Redis

```typescript
// Sliding window rate limiter using Redis INCR + EXPIRE
// Thread-safe because INCR is an atomic Redis operation

async function isRateLimited(
  redis: Redis,
  identifier: string,  // e.g., "ip:192.168.1.1" or "user:42"
  limit: number,       // max requests
  windowSeconds: number,
): Promise<boolean> {
  const key = `ratelimit:${identifier}`;
  const count = await redis.incr(key);

  if (count === 1) {
    // First request in this window — set the expiry
    await redis.expire(key, windowSeconds);
  }

  return count > limit; // true = rate limited
}

// In a NestJS guard:
@Injectable()
export class RateLimitGuard implements CanActivate {
  constructor(@InjectRedis() private redis: Redis) {}

  async canActivate(ctx: ExecutionContext): Promise<boolean> {
    const req = ctx.switchToHttp().getRequest();
    const ip = req.ip;
    const limited = await isRateLimited(this.redis, `ip:${ip}`, 100, 60);
    if (limited) throw new HttpException('Too Many Requests', 429);
    return true;
  }
}
```

---

### 16.6 Distributed Locks

When multiple server instances might update the same resource simultaneously, a distributed lock ensures only one does at a time.

```typescript
// Atomic lock with SET NX PX — the only correct way
// SET key value NX PX ttl = Set only if Not eXists, with ttl in milliseconds
async function withLock<T>(
  redis: Redis,
  lockKey: string,
  ttlMs: number,
  work: () => Promise<T>,
): Promise<T | null> {
  const lockValue = `${process.pid}-${Date.now()}-${Math.random()}`;

  // Acquire the lock atomically
  const acquired = await redis.set(lockKey, lockValue, 'PX', ttlMs, 'NX');
  if (!acquired) return null; // someone else holds the lock

  try {
    return await work();
  } finally {
    // Release: ONLY if we still own the lock
    // Lua script is atomic — prevents releasing someone else's lock
    const releaseLua = `
      if redis.call("get", KEYS[1]) == ARGV[1] then
        return redis.call("del", KEYS[1])
      else
        return 0
      end
    `;
    await redis.eval(releaseLua, 1, lockKey, lockValue);
  }
}

// Usage — prevent double-processing a payment
async function processPayment(orderId: number) {
  const result = await withLock(
    redis, `lock:payment:order:${orderId}`, 30_000,
    async () => {
      // Only one server instance runs this at a time
      return paymentGateway.charge(orderId);
    }
  );
  if (!result) throw new ConflictException('Payment already in progress');
  return result;
}
```

---

### 16.7 SignalR — Real-Time Communication

SignalR is an event-driven technology that enables real-time features in .NET applications by managing persistent connections between the server and connected clients. It negotiates the most efficient transport available, prioritizing WebSockets, and falling back to Server-Sent Events (SSE) or long polling when necessary.

#### WebSocket vs SignalR — the key distinction

```
Raw WebSocket:    Low-level protocol. You handle serialization,
                  routing, reconnection, groups, and error recovery yourself.
                  Works with any language/platform.

SignalR:          Library built on top of WebSocket (+ SSE + long polling fallback).
                  Hub abstraction — call server methods from client and vice versa.
                  Built-in groups, connection tracking, automatic reconnection.
                  Server must be ASP.NET Core. Clients: JavaScript, C#, Java.
```

Automatic transport negotiation: SignalR tries WebSocket first, falls back to Server-Sent Events, then Long Polling. For corporate environments with restrictive proxies, this fallback matters. Groups: Built-in broadcasting to named groups without maintaining your own connection registry.

#### SignalR Server — ASP.NET Core Hub

```csharp
// ChatHub.cs
using Microsoft.AspNetCore.SignalR;

public class ChatHub : Hub
{
    // Called by client: connection.invoke("SendMessage", user, text)
    public async Task SendMessage(string user, string message)
    {
        // Broadcast to ALL connected clients
        await Clients.All.SendAsync("ReceiveMessage", user, message);
    }

    // Send to a specific user by their connection ID
    public async Task SendPrivateMessage(string targetConnectionId, string message)
    {
        await Clients.Client(targetConnectionId)
                     .SendAsync("ReceiveMessage", "Private", message);
    }

    // Groups — named channels (e.g. chat rooms, per-user notifications)
    public async Task JoinRoom(string roomName)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, roomName);
        await Clients.Group(roomName)
                     .SendAsync("ReceiveMessage", "System", $"{Context.ConnectionId} joined");
    }

    public async Task LeaveRoom(string roomName)
    {
        await Groups.RemoveFromGroupAsync(Context.ConnectionId, roomName);
    }

    public async Task SendToRoom(string roomName, string user, string message)
    {
        // Send to all members of the group except the sender
        await Clients.OthersInGroup(roomName)
                     .SendAsync("ReceiveMessage", user, message);
    }

    // Lifecycle events
    public override async Task OnConnectedAsync()
    {
        Console.WriteLine($"Client connected: {Context.ConnectionId}");
        await base.OnConnectedAsync();
    }

    public override async Task OnDisconnectedAsync(Exception? exception)
    {
        Console.WriteLine($"Client disconnected: {Context.ConnectionId}");
        await base.OnDisconnectedAsync(exception);
    }
}

// Program.cs — register and map the hub
builder.Services.AddSignalR();
// For scale-out across multiple server instances — use Redis backplane
builder.Services.AddSignalR()
    .AddStackExchangeRedis("redis:6379");

app.MapHub<ChatHub>("/chatHub");
```

#### SignalR JavaScript Client

```typescript
// client.ts — using @microsoft/signalr npm package
import * as signalR from '@microsoft/signalr';

const connection = new signalR.HubConnectionBuilder()
  .withUrl('https://api.example.com/chatHub', {
    accessTokenFactory: () => localStorage.getItem('jwt') ?? '',
  })
  .withAutomaticReconnect([0, 1000, 5000, 10000]) // retry delays in ms
  .configureLogging(signalR.LogLevel.Warning)
  .build();

// Register handlers BEFORE starting
connection.on('ReceiveMessage', (user: string, message: string) => {
  console.log(`${user}: ${message}`);
  appendMessageToUI(user, message);
});

connection.onreconnecting(error => {
  console.log('Reconnecting...', error);
  showReconnectingBanner();
});

connection.onreconnected(connectionId => {
  console.log('Reconnected:', connectionId);
  hideReconnectingBanner();
});

connection.onclose(error => {
  console.log('Connection closed:', error);
  showOfflineBanner();
});

// Start connection
await connection.start();
console.log('Connected to SignalR hub');

// Join a room
await connection.invoke('JoinRoom', 'room-general');

// Send a message
async function sendMessage(text: string) {
  await connection.invoke('SendToRoom', 'room-general', 'Alice', text);
}

// Send message with error handling
async function sendMessageSafe(text: string) {
  try {
    await connection.invoke('SendToRoom', 'room-general', 'Alice', text);
  } catch (err) {
    console.error('Failed to send:', err);
  }
}
```

#### SignalR Scaling — the Redis Backplane

SignalR provides built-in support for scaling out using backplanes like Redis or Azure SignalR Service, which simplifies scaling across multiple servers.

```
Problem: With multiple server instances (load balanced), each instance
         only knows about its own WebSocket connections.
         Client A connects to Server 1. Client B connects to Server 2.
         If Server 1 calls Clients.All.SendAsync(), Client B never gets it!

Solution: Redis backplane
         All SignalR instances connect to Redis.
         When Server 1 broadcasts, it publishes to Redis.
         Redis distributes to all instances.
         Server 2 delivers to its connected clients.

Redis ←→ Server 1 ←→ Client A
      ←→ Server 2 ←→ Client B   (all clients receive the broadcast)
```

| Scenario | Use |
|---|---|
| Single server, small scale | SignalR self-hosted (no backplane needed) |
| Multiple servers, medium scale | SignalR + Redis backplane |
| Large scale, global distribution | Azure SignalR Service (managed) |
| Polyglot clients (Python, Go, iOS) | Raw WebSocket or MQTT |
| Insurance dashboards, live notifications | SignalR with Redis backplane |

---

## 17. OpenTelemetry

---

### 17.1 What is OpenTelemetry?

OpenTelemetry (OTel) is a **vendor-neutral, open-source observability framework** standardized by the CNCF. It defines how to collect, process, and export three types of telemetry — the "three pillars of observability":

```
Logs    → what happened ("Error: User 42 not found at 14:32:01")
Metrics → aggregated numbers (requests per second, error rate, CPU %)
Traces  → the journey of one request across all services

Alone:   Logs tell you something failed.
         Metrics tell you something is degraded.
         Traces tell you WHERE time was spent and what caused it.

Together: A span's traceId links to its logs. The trace timestamp
          correlates with a metrics spike. This is full observability.
```

**Why OTel vs vendor-specific SDKs:**

```
Before OTel: Instrument with Datadog SDK. Switch to Grafana? Rewrite all instrumentation.
After OTel:  Instrument once with OTel. Point the exporter at any backend:
             Jaeger, Grafana Tempo, Datadog, AWS X-Ray, Honeycomb.
             Change backends by changing config, not code.
```

---

### 17.2 Traces, Spans and Context Propagation

```
TRACE — the full journey of one request across ALL services

    Browser
       │
       ▼
 ┌─────────────────────────────────────────────────────┐
 │ Trace ID: a1b2c3d4e5f6...                          │
 │                                                     │
 │ [Span: HTTP GET /orders]──────────────── 245ms      │
 │    │                                                │
 │    ├─[Span: auth.verify]────── 12ms                │
 │    │                                                │
 │    ├─[Span: db.query orders]── 180ms  ← bottleneck │
 │    │    └─[Span: db.connect]── 150ms  ← root cause │
 │    │                                                │
 │    └─[Span: redis.get cache]── 3ms                 │
 └─────────────────────────────────────────────────────┘

Each span records: name, start time, duration, status, attributes (key-value pairs)
```

**Context propagation** is how trace context travels across service boundaries. When Service A calls Service B, it injects the current trace context into the HTTP headers using the W3C `traceparent` header:

```
traceparent: 00-a1b2c3d4e5f6789012345678abcdef01-0123456789abcdef-01
             ^^ ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ ^^^^^^^^^^^^^^^^ ^^
             version      trace ID (128-bit)        span ID (64-bit) flags
```

Service B reads this header, creates a child span with the same `traceId`, and the two spans appear in the same trace in your observability tool.

---

### 17.3 Instrumentation in Node.js / NestJS

```typescript
// instrumentation.ts — MUST be loaded before your app code
// Run with: node --import ./instrumentation.js dist/main.js

import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { Resource } from '@opentelemetry/resources';
import { SEMRESATTRS_SERVICE_NAME, SEMRESATTRS_SERVICE_VERSION }
  from '@opentelemetry/semantic-conventions';

const sdk = new NodeSDK({
  resource: new Resource({
    [SEMRESATTRS_SERVICE_NAME]:    'orders-service',
    [SEMRESATTRS_SERVICE_VERSION]: '1.4.2',
    'deployment.environment':      process.env.NODE_ENV ?? 'development',
  }),

  // Auto-instrumentation: zero code changes needed for
  // Express, NestJS HTTP, PostgreSQL, Redis, gRPC, fetch, etc.
  instrumentations: [getNodeAutoInstrumentations({
    '@opentelemetry/instrumentation-fs': { enabled: false }, // too noisy
  })],

  // Export traces to a collector (Jaeger, Grafana Tempo, Datadog, etc.)
  traceExporter: new OTLPTraceExporter({
    url: process.env.OTEL_EXPORTER_OTLP_ENDPOINT ?? 'http://localhost:4318/v1/traces',
  }),
});

sdk.start();
console.log('OpenTelemetry instrumentation started');

// Graceful shutdown
process.on('SIGTERM', () => sdk.shutdown());
```

---

### 17.4 Manual Spans — Instrumenting Business Logic

Auto-instrumentation covers HTTP, DB, Redis. For YOUR business logic you add custom spans.

```typescript
import { trace, SpanStatusCode, context, propagation } from '@opentelemetry/api';

const tracer = trace.getTracer('orders-service', '1.4.2');

@Injectable()
export class OrdersService {
  async processOrder(orderId: number, userId: number): Promise<OrderResult> {

    // Create a span for the entire business operation
    return tracer.startActiveSpan('orders.process', async (span) => {
      try {
        // Add structured context to the span
        span.setAttributes({
          'order.id':   orderId,
          'user.id':    userId,
          'app.module': 'orders',
        });

        // Nested span for a sub-operation
        const payment = await tracer.startActiveSpan('payment.charge', async (paySpan) => {
          try {
            paySpan.setAttribute('payment.amount', 99.99);
            const result = await this.paymentService.charge(orderId);
            paySpan.setStatus({ code: SpanStatusCode.OK });
            return result;
          } catch (err) {
            paySpan.setStatus({ code: SpanStatusCode.ERROR, message: err.message });
            paySpan.recordException(err);     // records stack trace on the span
            throw err;
          } finally {
            paySpan.end();                    // ALWAYS end spans
          }
        });

        span.setStatus({ code: SpanStatusCode.OK });
        return { orderId, payment };

      } catch (err) {
        span.setStatus({ code: SpanStatusCode.ERROR, message: err.message });
        span.recordException(err);
        throw err;
      } finally {
        span.end();                           // ALWAYS end the parent span too
      }
    });
  }
}
```

---

### 17.5 Correlating Logs with Traces

The most powerful observability pattern is embedding the active `traceId` and `spanId` into every log line. Then in your observability tool you can jump from a failing span directly to its logs.

```typescript
import { trace } from '@opentelemetry/api';
import winston from 'winston';

// Custom Winston format that injects trace context into every log entry
const traceContextFormat = winston.format((info) => {
  const activeSpan = trace.getActiveSpan();
  if (activeSpan) {
    const ctx = activeSpan.spanContext();
    info['traceId'] = ctx.traceId;
    info['spanId']  = ctx.spanId;
  }
  return info;
});

const logger = winston.createLogger({
  format: winston.format.combine(
    winston.format.timestamp(),
    traceContextFormat(),    // inject traceId + spanId
    winston.format.json(),
  ),
  transports: [new winston.transports.Console()],
});

// Now every log includes trace context:
// {
//   "level": "info",
//   "message": "Order processed",
//   "orderId": 42,
//   "traceId": "a1b2c3d4e5f6789012345678abcdef01",
//   "spanId": "0123456789abcdef"
// }
// → In Grafana: click the traceId to jump directly to the trace
logger.info('Order processed', { orderId: 42 });
```

> **Interview answer on OpenTelemetry:** "We instrument our Node.js services with OTel. Auto-instrumentation covers HTTP, database, and Redis calls with zero code changes. For business logic we add custom spans manually. Every log entry includes the active traceId via a custom Winston format, so we can correlate a slow trace directly with its logs. Traces export to Grafana Tempo via OTLP. This is vendor-neutral — we can switch observability backends by changing the exporter config, not the instrumentation code."

---

## 18. FHIR Medical Resource Specifications

---

### 18.1 What is FHIR?

FHIR (Fast Healthcare Interoperability Resources) is an open healthcare data standard from HL7 International. It defines how clinical and administrative health data — patients, observations, prescriptions, encounters — is structured and exchanged between systems using REST APIs, JSON, and XML.

**The problem before FHIR:**

```
Hospital A uses: HL7 v2 (pipe-delimited text messages, created 1987)
Hospital B uses: C-CDA (XML documents, verbose, hard to parse)
Lab C uses:      Proprietary JSON API

None of them can talk to each other without expensive custom integration.
Patient data is siloed. Doctors lack complete records. Outcomes suffer.
```

**FHIR's solution:**

```
One standard. RESTful APIs. JSON or XML. 150+ typed Resources.
GET /fhir/Patient/42        → returns the patient
GET /fhir/Observation?patient=42&code=29463-7  → returns weight observations
POST /fhir/Bundle           → submit multiple resources atomically

Any system implementing FHIR speaks the same language.
```

The 2024 State of FHIR Survey revealed that 22 out of 38 respondents use FHIR R4 as their primary version, demonstrating its market dominance. R4 is the standard to build to in 2025 — mandated by the US 21st Century Cures Act for certified EHRs.

---

### 18.2 The FHIR Resource Model

Everything in FHIR is a **Resource** — a typed, versioned, RESTful object with a defined schema. Resources are the atomic units of health data.

```
FHIR Resource categories:

CLINICAL:
  Patient          — demographics, identifiers, contact info
  Observation      — measurements, lab results, vital signs
  Condition        — diagnoses, problems, health concerns
  MedicationRequest — prescriptions
  Procedure        — surgical procedures, treatments
  DiagnosticReport — lab panels, imaging reports
  AllergyIntolerance — allergies and intolerances
  Encounter        — a visit, admission, or appointment

WORKFLOW:
  Appointment      — scheduled visits
  Task             — work items in a workflow
  ServiceRequest   — orders for procedures, labs, referrals
  Claim            — insurance claims

INFRASTRUCTURE:
  Bundle           — container for multiple resources (like a transaction)
  OperationOutcome — error and validation responses
  CapabilityStatement — describes what a server supports
  ValueSet / CodeSystem — terminology definitions (LOINC, SNOMED, ICD-10)
```

---

### 18.3 Core Resources in Depth

```json
// Patient resource (R4) — the central entity everything links to
{
  "resourceType": "Patient",
  "id": "patient-001",
  "meta": {
    "versionId": "1",
    "lastUpdated": "2025-06-01T10:00:00Z"
  },
  "identifier": [
    {
      "system": "http://hospital.example.org/patients",
      "value": "MRN-12345"
    }
  ],
  "name": [
    {
      "use": "official",
      "family": "Smith",
      "given": ["John", "William"]
    }
  ],
  "gender": "male",
  "birthDate": "1985-04-23",
  "telecom": [
    { "system": "phone", "value": "+1-555-867-5309", "use": "mobile" },
    { "system": "email", "value": "john.smith@example.com" }
  ],
  "address": [
    {
      "use": "home",
      "line": ["123 Main St"],
      "city": "Springfield",
      "state": "IL",
      "postalCode": "62701",
      "country": "US"
    }
  ],
  "communication": [
    {
      "language": {
        "coding": [{ "system": "urn:ietf:bcp:47", "code": "en-US" }]
      },
      "preferred": true
    }
  ]
}
```

```json
// Observation resource — lab result, vital sign, assessment score
// Uses LOINC codes for standardized meaning (critical for interoperability)
{
  "resourceType": "Observation",
  "id": "obs-blood-pressure-001",
  "status": "final",
  "category": [
    {
      "coding": [{
        "system": "http://terminology.hl7.org/CodeSystem/observation-category",
        "code": "vital-signs",
        "display": "Vital Signs"
      }]
    }
  ],
  "code": {
    "coding": [{
      "system": "http://loinc.org",
      "code": "85354-9",            // LOINC code for blood pressure panel
      "display": "Blood pressure panel"
    }]
  },
  "subject": {
    "reference": "Patient/patient-001"  // links back to the Patient
  },
  "effectiveDateTime": "2025-06-01T09:30:00Z",
  "component": [
    {
      "code": {
        "coding": [{ "system": "http://loinc.org", "code": "8480-6", "display": "Systolic BP" }]
      },
      "valueQuantity": { "value": 120, "unit": "mmHg", "system": "http://unitsofmeasure.org", "code": "mm[Hg]" }
    },
    {
      "code": {
        "coding": [{ "system": "http://loinc.org", "code": "8462-4", "display": "Diastolic BP" }]
      },
      "valueQuantity": { "value": 80, "unit": "mmHg", "system": "http://unitsofmeasure.org", "code": "mm[Hg]" }
    }
  ]
}
```

---

### 18.4 The FHIR RESTful API

FHIR defines a standard REST API that every FHIR server must implement. This is what makes interoperability possible — any client knows how to talk to any FHIR server.

```bash
# Base URL structure
https://fhir.server.example.org/fhir/R4/[ResourceType]/[id]

# ── CRUD operations ──
GET    /fhir/Patient/42                         # Read one patient
POST   /fhir/Patient                            # Create (server assigns ID)
PUT    /fhir/Patient/42                         # Full update (replace)
PATCH  /fhir/Patient/42                         # Partial update
DELETE /fhir/Patient/42                         # Delete

# ── Search — rich parameter system ──
GET /fhir/Patient?name=Smith                    # Search by name
GET /fhir/Patient?birthdate=1985-04-23          # By birth date
GET /fhir/Patient?identifier=MRN-12345          # By identifier
GET /fhir/Observation?patient=42&code=29463-7   # Patient's weight obs
GET /fhir/Observation?patient=42&date=ge2025-01-01  # Obs since Jan 2025

# ── Chaining — traverse references in one query ──
GET /fhir/Observation?patient.name=Smith        # Obs for patients named Smith

# ── Include — fetch related resources in one call ──
GET /fhir/MedicationRequest?patient=42&_include=MedicationRequest:medication
# Returns: the MedicationRequest AND the referenced Medication resource

# ── History — view all versions of a resource ──
GET /fhir/Patient/42/_history
GET /fhir/Patient/42/_history/3                 # specific version

# ── Capability statement — discover what a server supports ──
GET /fhir/metadata
```

---

### 18.5 Bundle — Atomic Multi-Resource Transactions

A Bundle groups multiple resources into a single request. The `transaction` type executes all entries atomically — all succeed or all fail.

```json
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "request": { "method": "POST", "url": "Patient" },
      "resource": {
        "resourceType": "Patient",
        "name": [{ "family": "Smith", "given": ["John"] }],
        "birthDate": "1985-04-23"
      }
    },
    {
      "request": { "method": "POST", "url": "Condition" },
      "resource": {
        "resourceType": "Condition",
        "subject": { "reference": "urn:uuid:patient-temp-id" },
        "code": {
          "coding": [{
            "system": "http://hl7.org/fhir/sid/icd-10",
            "code": "I10",
            "display": "Essential hypertension"
          }]
        },
        "clinicalStatus": {
          "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/condition-clinical", "code": "active" }]
        }
      }
    }
  ]
}
```

---

### 18.6 Terminology — LOINC, SNOMED CT, ICD-10

Codes are what make FHIR semantically interoperable. Without standard codes, "weight" in System A might mean something different than "weight" in System B.

| Code System | What it codes | Example |
|---|---|---|
| LOINC | Lab tests, observations, vital signs | `29463-7` = Body weight |
| SNOMED CT | Clinical concepts, diagnoses, procedures | `73211009` = Diabetes mellitus |
| ICD-10 | Diagnoses for billing and reporting | `I10` = Essential hypertension |
| RxNorm | Drug names and dose forms | `1049502` = Metformin 500mg |
| UCUM | Units of measure | `kg` = kilogram, `mm[Hg]` = mmHg |

---

### 18.7 Working with FHIR in Node.js

```typescript
// Using the fhirclient or @medplum/core library

import Medplum from '@medplum/core';

const client = new MedplumClient({
  baseUrl: 'https://fhir.server.example.org/fhir/R4/',
  clientId:     process.env.FHIR_CLIENT_ID,
  clientSecret: process.env.FHIR_CLIENT_SECRET,
});

// Read a patient
const patient = await client.readResource('Patient', 'patient-001');
console.log(patient.name?.[0]?.family); // "Smith"

// Search for observations
const observations = await client.search('Observation', {
  patient: 'Patient/patient-001',
  code:    '29463-7',               // LOINC: body weight
  _sort:   '-date',                 // most recent first
  _count:  '10',
});
console.log(observations.entry?.length, 'weight observations');

// Create a new patient
const newPatient = await client.createResource({
  resourceType: 'Patient',
  name: [{ family: 'Jones', given: ['Mary'] }],
  birthDate: '1990-07-15',
  gender: 'female',
});
console.log('Created patient:', newPatient.id);

// Post a transaction Bundle
const bundle = await client.executeBatch({
  resourceType: 'Bundle',
  type: 'transaction',
  entry: [
    {
      request: { method: 'POST', url: 'Patient' },
      resource: { resourceType: 'Patient', name: [{ family: 'Brown' }] }
    }
  ]
});
```

---

### 18.8 FHIR Interview Q&A

**What is FHIR and why does it exist?**
FHIR is a healthcare data standard by HL7 International that defines how health data — patients, observations, medications, encounters — is structured as typed Resources and exchanged via RESTful APIs using JSON or XML. It exists to solve healthcare interoperability: before FHIR, every system used proprietary formats (HL7 v2, C-CDA, custom JSON) that required expensive point-to-point integration. FHIR gives every system a common language.

**What version is current and what does that mean for you?**
FHIR R4 (2018) is the production standard mandated by the US 21st Century Cures Act and dominant in 31+ countries. R5 (2023) adds features but has limited adoption. Build to R4 for any production integration today.

**What is a LOINC code and why does it matter?**
LOINC is a standardized coding system for lab tests and observations. A LOINC code like `29463-7` (body weight) means the same thing in every system that uses it — regardless of how the local system labels the field. Without standard codes, two systems might both record "weight" but mean different units or measurement methods. LOINC makes data semantically interoperable.

**What is a Bundle and when would you use it?**
A Bundle is a container for multiple FHIR resources. A `transaction` Bundle submits all resources atomically — useful when creating a patient and their initial condition must either both succeed or both fail. A `searchset` Bundle is what a FHIR search returns — an envelope containing all matching resources and pagination links.

---

*Backend Technologies section — Based on official docs: NestJS docs, Docker docs, TypeORM docs, OpenTelemetry Node.js docs, Redis docs, SignalR ASP.NET Core docs, HL7 FHIR R4 specification.*

