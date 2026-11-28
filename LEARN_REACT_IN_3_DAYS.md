# Learn React in 3 Days

This plan is designed to give you a practical React foundation. Spend about 5–7 focused hours each day: learn a concept, build a small example, then practice without copying.

## Before you start

You should know the basics of:

- HTML and CSS
- JavaScript variables, functions, arrays, and objects
- `map`, `filter`, and basic ES modules
- `npm` and running commands in a terminal

If needed, create a React project with Vite:

```bash
npm create vite@latest react-practice -- --template react
cd react-practice
npm install
npm run dev
```

## Day 1 — React foundations

### Learn

- What React components are
- JSX syntax
- Component composition
- Props for passing data
- `useState` for changing data
- Event handlers
- Conditional rendering
- Rendering lists with `.map()` and `key`

### Example

```jsx
import { useState } from 'react';

function Counter({ name }) {
  const [count, setCount] = useState(0);

  return (
    <section>
      <h2>Hello, {name}</h2>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Add
      </button>
    </section>
  );
}

export default Counter;
```

### Build

Create a small todo list with:

- An input field
- An Add button
- A list of todo items
- A way to mark items complete
- A way to remove items
- A message when the list is empty

### Practice questions

1. Which data belongs in state?
2. Which data should be passed as props?
3. Why does every list item need a `key`?
4. What happens when state changes?

## Day 2 — Forms, effects, and APIs

### Learn

- Controlled form inputs
- Updating arrays and objects immutably
- `useEffect`
- Fetching data from an API
- Loading, error, and empty states
- Reusable components
- Basic React Router navigation

### API example

```jsx
import { useEffect, useState } from 'react';

function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState('');

  useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/users')
      .then((response) => {
        if (!response.ok) throw new Error('Request failed');
        return response.json();
      })
      .then(setUsers)
      .catch(() => setError('Could not load users'))
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>{error}</p>;

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}

export default Users;
```

### Build

Create a searchable user or movie app with:

- Search input
- API request
- Loading indicator
- Error message
- Empty results message
- Reusable card component
- Navigation between a list page and a detail page

### Important rule

Do not put every value into state. Store only values that change and are needed for rendering. Calculate simple derived values during rendering.

## Day 3 — Complete a real project

Choose one project:

- Expense tracker
- Notes app
- Habit tracker
- Product catalog
- Recipe finder
- Personal dashboard

### Required features

- At least four components
- A form with validation
- State updates
- Search or filtering
- Data stored in local storage or loaded from an API
- Loading, error, and empty states where appropriate
- Responsive CSS
- Clear folder and component structure

### Suggested structure

```text
src/
  components/
    Header.jsx
    ItemForm.jsx
    ItemList.jsx
    ItemCard.jsx
  pages/
    Home.jsx
  App.jsx
  main.jsx
  index.css
```

### Final checklist

- Can you explain every component?
- Can you explain where each piece of state lives?
- Can you add a feature without duplicating code?
- Does the app handle invalid input?
- Does it work after refreshing the page?
- Is the interface usable on a small screen?

## React concepts to remember

| Concept | Purpose |
| --- | --- |
| Component | Reusable piece of UI |
| JSX | JavaScript syntax for describing UI |
| Props | Data passed into a component |
| State | Data that changes over time |
| Event handler | Function that responds to user interaction |
| `useEffect` | Synchronizes with external systems |
| `key` | Identifies list items for React |
| Router | Handles navigation between views |

## After the 3 days

Continue by learning:

1. React Router in depth
2. Custom hooks
3. Context and state management
4. Testing with Vitest and React Testing Library
5. TypeScript with React
6. Performance and accessibility
7. A full-stack framework such as Next.js

The best next step is to rebuild your Day 3 project from memory, then add one feature you have not seen in a tutorial.

