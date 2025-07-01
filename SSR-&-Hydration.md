# SSR & Hydration

Overwatch-ts is designed for frameworks like Next.js.

## 🧱 Server: `createServerStore`

```ts
const store = createServerStore({ user: null })
```

## Client: `hydrate`

```ts
store.hydrate(serverState)
```

## React: `useHydratedStore`

Automatically uses server data on mount:

```tsx
const user = useHydratedStore(userStore, s => s.name)
```
