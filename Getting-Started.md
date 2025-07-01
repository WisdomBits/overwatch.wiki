# Getting Started

Install the library:

```bash
npm install overwatch-ts
```

### 🏗️ Create a Store

```ts
import { createStore } from 'overwatch-ts'

const counterStore = createStore({ count: 0 })

counterStore.set((state) => {
  state.count += 1
})
```

### ⚛️ Use with React

```tsx
import { useStore } from 'overwatch-ts/react'

function Counter() {
  const count = useStore(counterStore, s => s.count)
  return <div>Count: {count}</div>
}
```
