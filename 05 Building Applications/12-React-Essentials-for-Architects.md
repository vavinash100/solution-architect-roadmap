# 12 React essentials for full-stack developers and architects

**Step 75 of 218** · [Stage 5: Building applications](../LEARNING-PATH.md#stage-5-building-applications) · about 4 h


> Information reflects December 2026 (React 19).

## 1. Title and learning goals
- Read and write a basic React component with data loading.
- Explain props, state, effects and re-rendering.
- Know the decisions an architect owns: framework, data, state and security.

## 2. Level path
Beginner: sections 5, 6 and 9. Architect: sections 8, 10 and 14.

## 3. Prerequisites
[Front-end foundations](11-Front-End-Foundations-for-Architects.md).

## 4. Why
React is one of the most widely used ways to build web interfaces, and it is a library: many choices around it are yours.

## 5. What it is
A library for building interfaces from **components**: functions that take data and return a description of the screen, written in **JSX** (HTML-like syntax inside JavaScript).

**Analogy.** A spreadsheet formula. You do not repaint the cell; you change the input and the result follows.

| Idea | Meaning |
|---|---|
| **Component** | A reusable piece of screen |
| **Props** | Inputs from the parent; read-only |
| **State** | Data the component remembers; changing it re-renders |
| **Hook** | A function such as `useState` that adds a feature to a component |
| **Effect** | Synchronises with something outside React, such as the network or a timer |
| **Context** | Passes a value to many components without passing it through each level |
| **Key** | A stable identity for each item in a list |

## 6. How it works
![Animated: state changes, React re-renders, the screen updates](../images/05-12-1.svg)

1. A user action or a server reply changes state.
2. React calls the component again with the new values.
3. It compares the new description with the previous one.
4. Only the differences are applied to the DOM.

Data flows **down** through props. Events flow **up** through functions passed as props.

The **React Compiler** (stable since October 2025) adds memoisation at build time, so much hand-written `useMemo` and `useCallback` is no longer needed. **Server Components** run on the server and send no component code to the browser; you normally use them through a framework such as Next.js.

## 7. Need and when to use it
Choose React for rich, interactive products, a large hiring pool, or when React Native is planned for mobile. Avoid it for a few static pages.

## 8. Alternatives comparison

| Point | React | Angular | Blazor |
|---|---|---|---|
| Kind | Library | Full framework | .NET framework |
| Language | JavaScript or TypeScript | TypeScript | C# |
| Routing, forms, HTTP | Choose libraries | Built in | Built in |
| Suits | Flexible product teams | Large teams wanting one way | .NET teams |

| Capability | Azure | AWS | GCP | Other |
|---|---|---|---|---|
| Host a React build | Static Web Apps | Amplify, S3 with CloudFront | Firebase Hosting | Vercel, Netlify |
| Sign-in library | MSAL React | Amplify Auth | Firebase Auth | OIDC client libraries |

## 9. How to use it (hands-on)
```bash
npm create vite@latest orders-web -- --template react-ts
cd orders-web && npm install && npm run dev
```
Vite suits a single-page app. Use a framework (Next.js, or React Router in framework mode) when you need SSR. Create React App is deprecated.

`OrdersPage.tsx`
```tsx
import { useEffect, useState } from 'react';

interface Order { id: string; total: number; status: 'open' | 'paid'; }

// custom hook: loading, data and error in one reusable place
function useOrders(status: Order['status']) {
  const [result, setResult] = useState<{ key: string; orders?: Order[]; error?: string }>({ key: '' });

  useEffect(() => {
    const abort = new AbortController();
    fetch(`/api/orders?status=${status}`, { signal: abort.signal })
      .then(res => {
        if (!res.ok) throw new Error(`Request failed: ${res.status}`);
        return res.json() as Promise<Order[]>;
      })
      .then(orders => setResult({ key: status, orders }))
      .catch((e: Error) => { if (e.name !== 'AbortError') setResult({ key: status, error: e.message }); });
    return () => abort.abort();               // stop the old request when status changes
  }, [status]);

  const loading = result.key !== status;      // the answer on screen belongs to an older filter
  return { loading, orders: result.orders ?? [], error: result.error };
}

// presentational component: props in, events out
function OrderRow({ order, onSelect }: { order: Order; onSelect: (id: string) => void }) {
  return (
    <li>
      <button onClick={() => onSelect(order.id)}>{order.id}</button> {order.total.toFixed(2)}
    </li>
  );
}

export default function OrdersPage() {
  const [status, setStatus] = useState<Order['status']>('open');
  const [selected, setSelected] = useState<string>();
  const { orders, loading, error } = useOrders(status);

  return (
    <main>
      <label>
        Status{' '}
        <select value={status} onChange={e => setStatus(e.target.value as Order['status'])}>
          <option value="open">Open</option>
          <option value="paid">Paid</option>
        </select>
      </label>
      {loading && <p role="status">Loading orders…</p>}
      {!loading && error && <p role="alert">{error}</p>}
      {!loading && !error && orders.length === 0 && <p>No orders.</p>}
      {!loading && !error && (
        <ul>
          {orders.map(o => <OrderRow key={o.id} order={o} onSelect={setSelected} />)}
        </ul>
      )}
      {selected && <p>Selected: {selected}</p>}
    </main>
  );
}
```
In real projects a data library such as **TanStack Query** replaces the custom hook and adds caching, retries and refresh.

### Sending data with a React 19 Action
```tsx
import { useActionState } from 'react';

export function AddNote({ orderId }: { orderId: string }) {
  const [message, submit, pending] = useActionState(async (_previous: string, form: FormData) => {
    const res = await fetch(`/api/orders/${orderId}/notes`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ text: form.get('text') }),
    });
    return res.ok ? 'Saved' : `Failed: ${res.status}`;
  }, '');

  return (
    <form action={submit}>
      <input name="text" aria-label="Note" required />
      <button disabled={pending}>{pending ? 'Saving…' : 'Add note'}</button>
      <p role="status">{message}</p>
    </form>
  );
}
```

## 10. Architecture patterns and a reference scenario

| Kind of state | Keep it in |
|---|---|
| One component | `useState`, `useReducer` |
| Server data | TanStack Query or the framework's loader |
| Filters worth sharing | The URL |
| Theme, signed-in user | Context |
| Large shared client state | Zustand or Redux Toolkit, only if needed |

**Structure** by feature (`features/orders/`), not by file type. Load routes lazily.

### Worked failure walkthrough: the list shows the wrong filter
1. **Symptom:** the user picks "paid" and sometimes sees open orders.
2. **Cause:** two requests in flight; the older one answered last and overwrote the newer.
3. **Find:** slow the network in developer tools and switch quickly.
4. **Fix:** abort the previous request in the effect's clean-up, or use a data library.
5. **Prevent:** a test that answers the requests in reverse order.

## 11. Well-Architected view

| Pillar | Point |
|---|---|
| Performance Efficiency | Split code by route; virtualise long lists; measure before memoising |
| Reliability | Error boundaries around features |
| Security | Keep React and framework packages patched |
| Operational Excellence | TypeScript, linting, component tests with Vitest and Testing Library, end-to-end tests with Playwright |
| Cost Optimization | Static hosting unless SSR is justified |

## 12. Security, governance and cost
React escapes text by default. `dangerouslySetInnerHTML` removes that protection; sanitise first. Do not build links from untrusted URLs without checking the scheme. Variables such as `VITE_*` are **public**. Server Components had serious security fixes during 2025 and 2026, so patch quickly if you use them.

## 13. Common pitfalls and anti-patterns
- Changing state directly (`list.push`) instead of creating a new value.
- Effects used to calculate values that could be computed while rendering.
- Array index as `key` in a list that reorders.
- A global store for everything.

## 14. Solution Architect decision lens
**Ask:** SPA or framework with SSR? Who keeps the chosen libraries current? How is design shared between teams? **Checklist:** [ ] starter and framework [ ] data library [ ] state rules [ ] auth [ ] testing [ ] upgrade owner.

## 15. Glossary
- **JSX:** HTML-like code inside JavaScript, used by React.
- **Component:** a reusable piece of user interface.
- **Props:** the values that a component receives.
- **State:** the information a program must remember between steps.
- **Hook:** a function that gives a React component state or other features.
- **Effect:** what a policy does: audit, deny, change or deploy.
- **Context:** shared information: values passed to many components, or the text given to a model.
- **Reconciliation:** React's way of finding what changed on the page.
- **Memoisation:** remembering a result so that it is not worked out again.
- **Server Component:** a React component that runs only on the server.

## 16. Self-check questions and an exercise
1. What causes a re-render?
2. Why return a clean-up function from an effect?
3. Where should a search filter live if users share links?

**Exercise.** Add a text search to `OrdersPage` without another request.

**Answers.** 1) A state change in the component or an ancestor, or a new context value. 2) To cancel work that is no longer wanted. 3) In the URL. **Exercise:** keep the text in state and filter `orders` while rendering; no effect is needed.

## 17. Further reading
- [react.dev](https://react.dev)
- [vite.dev](https://vite.dev)
- [tanstack.com/query](https://tanstack.com/query)

## 18. Gaps identified and filled
**Also covered:** this whole document. `OrdersPage` and `AddNote` compiled and rendered once on the server. They were not fully type-checked or run against a real API.

---
**Previous:** [Front-end foundations: browser, TypeScript, SPA and SSR](11-Front-End-Foundations-for-Architects.md) · **Next:** [Angular essentials](13-Angular-Essentials-for-Architects.md) · [Learning path](../LEARNING-PATH.md)
