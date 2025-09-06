# React Props & Context Notes

## 📌 What is Prop Drilling?

* Prop Drilling is the process of passing data from a parent component to deeply nested child components through multiple layers of props.
* Problem: Unnecessary prop passing makes the code harder to maintain.

**Example:**

```jsx
function App() {
  const user = "Ramesh";
  return <Parent user={user} />;
}

function Parent({ user }) {
  return <Child user={user} />;
}

function Child({ user }) {
  return <GrandChild user={user} />;
}

function GrandChild({ user }) {
  return <h1>Hello {user}</h1>;
}
```

---

## 📌 What is Lifting the State Up?

* When multiple components need to share the same state, we **lift the state up** to their closest common parent.
* The parent manages the state and passes it down via props.

**Example:**

```jsx
function Parent() {
  const [count, setCount] = useState(0);

  return (
    <>
      <ChildA count={count} />
      <ChildB setCount={setCount} />
    </>
  );
}

function ChildA({ count }) {
  return <h1>Count: {count}</h1>;
}

function ChildB({ setCount }) {
  return <button onClick={() => setCount(c => c + 1)}>Increment</button>;
}
```

---

## 📌 What is Context Provider and Context Consumer?

* **Context** is used to avoid prop drilling by providing global state.
* **Provider**: Supplies the data to its children.
* **Consumer**: Reads the data inside child components.

**Example:**

```jsx
const UserContext = React.createContext("Guest");

function App() {
  return (
    <UserContext.Provider value="Ramesh">
      <Profile />
    </UserContext.Provider>
  );
}

function Profile() {
  return (
    <UserContext.Consumer>
      {(value) => <h1>Hello {value}</h1>}
    </UserContext.Consumer>
  );
}
```

✅ Instead of `Consumer`, we usually use `useContext` hook in modern React:

```jsx
function Profile() {
  const user = useContext(UserContext);
  return <h1>Hello {user}</h1>;
}
```

---

## 📌 If you don’t pass a value to the provider does it take the default value?

* Yes ✅. If no value is passed to the `Provider`, the `Consumer` (or `useContext`) will use the **default value** from `createContext()`.

**Example:**

```jsx
const UserContext = React.createContext("Default User");

function App() {
  return (
    <UserContext.Provider>
      <Profile />
    </UserContext.Provider>
  );
}

function Profile() {
  const user = useContext(UserContext);
  return <h1>Hello {user}</h1>;  // Output: Hello Default User
}
```

---

# 📖 Simple Summary

* **Prop Drilling** → Passing props through many components unnecessarily.
* **Lifting State Up** → Move state to closest common parent to share between children.
* **Context Provider/Consumer** → Provides and consumes global state without drilling props.
* **Default Value** → If no value is passed to Provider, `useContext` uses default from `createContext()`.
