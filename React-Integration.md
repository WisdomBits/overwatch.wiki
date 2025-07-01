# React Integration

## 🪝 `useStore()`

Hook to subscribe to state changes:

```tsx
const user = useStore(userStore, s => s.name)
```

## 🎯 Selector Support

- `useStore(store)` – subscribes to full state  
- `useStore(store, selector)` – subscribes to a slice  

Efficient re-renders with shallow compare.
