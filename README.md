1. What is JSX, and why is it used?
JSX (JavaScript XML) is a syntax extension that allows writing HTML-like code inside JavaScript. It makes React components more readable and allows combining UI and logic in one place. JSX is later compiled into JavaScript function calls.

2. What is the difference between State and Props?
Props are used to pass data from a parent component to a child component and are immutable (cannot be changed by the child). State, on the other hand, is managed within a component itself and can change over time using functions like setState or useState. Props make components reusable, while state makes them interactive and dynamic.

3. What is the useState hook, and how does it work?
The useState hook allows functional components to have state. It returns an array with two values: the current state and a function to update it. When the update function is called, React re-renders the component with the new state.

4. How can you share state between components in React?
To share state between components, the common pattern is lifting state up. This means moving the state to the closest common parent and passing it down as props to child components. For more complex cases, React’s Context API or state management libraries like Redux can be used.

5. How is event handling done in React?
In React, events are handled using camelCase syntax and functions are passed inside curly braces. Unlike HTML where event handlers are written as strings, React requires a function reference. React also uses synthetic events for cross-browser compatibility.
