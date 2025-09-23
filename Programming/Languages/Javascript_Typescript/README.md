# Javascript or Typescript

## Navigation

- [🏠️ Home](../../../README.md)
- [⤴️ Up](../README.md)

## Syntax Examples

```ts

// Typescript
function Greeting(username: string): void {
    console.log(`Hello, ${username}!`)
}
// Javascript
function Greeting(username){
    console.log(`Hello, ${username}!`)
}

// ES6+ Javascript
// you're advised to use `const` for everything and 
// drop to `let` to if you need to reassign the value 
// later
const Greeting = (username) => {
    console.log(`Hello, ${username}!`)
};

// ES6+ Typescript
const Greeting = (username: string): void => {
    console.log(`Hello, ${username}!`)
};
// ...or
const Greeting: (username: string) => string = (username) => {
    return `Hello, ${username}!`
};
// ...or
const Greeting = (username: string): string => {
    return `Hello, ${username}!`
};

const output: string = Greeting("Old gregg");

// Output: Hello, Old Greg!
Greeting("Old Greg")

```