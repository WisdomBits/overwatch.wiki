# Core Concepts

## Stores

Create a reactive store:

```ts
const todoStore = createStore({ todos: [] })
```

## `set()`

Mutate state:

```ts
todoStore.set(state => {
  state.todos.push({ title: 'New Task' })
})
```

## `get()`

Access current state:

```ts
const state = todoStore.get()
```

## `subscribe()`

Listen for changes outside React:

```ts
const unsub = todoStore.subscribe((newState) => {
  console.log('Updated:', newState)
})
```
