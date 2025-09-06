# React Redux Notes

## 📌 useContext vs Redux

* **useContext**:

  * Good for small-scale state sharing.
  * Simple and built-in React API.
  * Limited debugging and middleware support.
  * Not suitable for very complex or large apps.
* **Redux**:

  * Centralized state management.
  * Scales well for large apps.
  * Provides middleware (e.g., Redux Thunk, Saga).
  * Advanced debugging with Redux DevTools.

---

## 📌 Advantage of using Redux Toolkit over Redux

* **Redux (traditional)** requires boilerplate code (actions, reducers, constants).
* **Redux Toolkit (RTK)**:

  * Less boilerplate, more concise.
  * Built-in `createSlice` for reducers + actions.
  * Built-in `configureStore` for easier setup.
  * Comes with `Immer` for immutable state updates.
  * Provides `createAsyncThunk` for async logic.

✅ Recommended as the **standard way** to write Redux.

---

## 📌 Dispatcher

* The **Dispatcher** is used to send actions to the Redux store.
* When you call `dispatch(action)`, the store forwards the action to reducers.

**Example:**

```jsx
import { useDispatch } from "react-redux";

function Counter() {
  const dispatch = useDispatch();

  return (
    <button onClick={() => dispatch({ type: "INCREMENT" })}>
      Increment
    </button>
  );
}
```

---

## 📌 Reducer

* A **Reducer** is a pure function that takes `state` and `action`, and returns a new state.
* It describes how state should change when an action is dispatched.

**Example:**

```js
function counterReducer(state = { count: 0 }, action) {
  switch (action.type) {
    case "INCREMENT":
      return { count: state.count + 1 };
    case "DECREMENT":
      return { count: state.count - 1 };
    default:
      return state;
  }
}
```

---

## 📌 Slice

* A **Slice** is a collection of:

  * Reducer logic
  * Actions
  * Initial state

**Example:**

```js
import { createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
  name: "counter",
  initialState: { value: 0 },
  reducers: {
    increment: (state) => { state.value += 1 },
    decrement: (state) => { state.value -= 1 },
  },
});

export const { increment, decrement } = counterSlice.actions;
export default counterSlice.reducer;
```

---

## 📌 Selector

* A **Selector** is a function that extracts a specific part of the state from the Redux store.

**Example:**

```jsx
import { useSelector } from "react-redux";

function CounterDisplay() {
  const count = useSelector((state) => state.counter.value);
  return <h1>{count}</h1>;
}
```

---

## 📌 createSlice and its configuration

* `createSlice` simplifies Redux setup.
* Configuration options:

  * **name** → Name of the slice.
  * **initialState** → Default state.
  * **reducers** → Object containing reducer functions.
  * **extraReducers** → Handles actions from outside the slice (e.g., async thunks).

**Example:**

```js
const todoSlice = createSlice({
  name: "todos",
  initialState: [],
  reducers: {
    addTodo: (state, action) => {
      state.push({ id: Date.now(), text: action.payload });
    },
    removeTodo: (state, action) => {
      return state.filter(todo => todo.id !== action.payload);
    },
  },
});

export const { addTodo, removeTodo } = todoSlice.actions;
export default todoSlice.reducer;
```

---

# 📖 Simple Summary

* **useContext** → Simple, small apps.
* **Redux** → Scalable, centralized, better debugging.
* **Redux Toolkit** → Less boilerplate, modern standard.
* **Dispatcher** → Sends actions to store.
* **Reducer** → Pure function, returns new state.
* **Slice** → Bundle of reducer, actions, state.
* **Selector** → Extracts state.
* **createSlice** → Easiest way to configure Redux logic.
