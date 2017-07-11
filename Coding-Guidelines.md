Adapted from the [Typescript project's coding guidelines](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines).

## Names
1. Use PascalCase for type names and enum values.
2. Use camelCase for function names, property names, and local variables.
3. Do not use "_" as a prefix for private properties.
4. Use whole words in names when possible.

## Types
1. Constructors with more than 3 parameters should use the `Partial<T>` pattern.

## `null` and `undefined`
1. Use strict equality checks when handling null and undefined at all times.

## Strings
1. Use double quotes for strings.

## Style
1. Use arrow functions over anonymous function expressions. (`() => { }` instead of `function() { }`)
2. Only surround arrow function parameters when necessary.
3. Always surround loop and conditional bodies with curly braces. Statements on the same line may omit braces.
4. Open curly braces should always go at the end of the line which requires them (not on their own line).
5. Always use `let` instead of `var`.
6. Always explicitly declare the type of a variable, function return, or parameter (unless in an arrow function).<br />For instance, `let x = 2;` is incorrect, but the following are correct:
	1. `let x: number = 2;`
	2. `function foo(x: number): void { }`
7. If possible, always explicitly declare a variable type instead of using `any`.<br />You may define an interface if needed.
8. Parenthesized constructs should have no surrounding whitespace.<br />A single space follows commas, colons, and semicolons in those constructs. For example:
	1. `for (let i: number = 0, n = str.length; i < 10; i++) { }`
	2. `if (x < 10) { }`
	3. `function f(x: number, y: string): void { }`
9. `else` goes on the same line as the preceding `}`.
10. Use 4 spaces per indentation.