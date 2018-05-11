Adapted from the [Typescript project's coding guidelines](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines).

The linter (`tslint`) enforces many of these rules, and might even fix them for you with `tslint --fix`.

## Names
1. Use PascalCase for type names and enum values.
    ```typescript
    class FooBar { }
    enum BarFoo { }
    interface FarBoo { }
    ```
2. Use camelCase for function names, property names, and local variables.
    ```typescript
    class FooBar {
        fooBar: string;
        barFoo(farBoo: string) {
            const booFar = farBoo;
        }
    }
    ```
3. Use whole words in names when possible / reasonable.
    ```typescript
    // acceptable:
    for (let i = 0; i < arr.length; i += 2) { }

    // unacceptable:
    const basCnt = basic.length;

    // acceptable: (though unnecessary :) )
    const basicCount = basic.length;
    ```
4. Avoid using "\_" whenever possible.

## Types
1. Constructors with more than 3 parameters should use the `Partial<T>` pattern.
    ```typescript
    class Foo {
        foo1: number;
        foo2: number;
        foo3: number;
        constructor(init: Partial<Foo>) {
            Object.assign(this, init);
        }
    }
    ```

## `null` and `undefined`
1. Use strict equality checks when handling `null` and `undefined` at all times.
2. Avoid use of `null` whenever possible.

## Strings
1. Use double quotes (`"`) for string literals.
    ```typescript
    const query = "select * from `Foo` where `bar` is not null";
    ```
2. Use template strings (`` ` ``) whenever you need a `"` in a string literal.
    ```typescript
    const html = `<div class="foo"></div>`;
    ```

## Style
1. Use arrow functions over anonymous function expressions.
    ```typescript
    foo.on("bar", () => { });
    ```
2. Only surround arrow function parameters when necessary.
    ```typescript
    foo.on("bar", evt => { });
    ```
3. Always surround loop and conditional bodies (`for`, `if`, `while`, etc) with curly braces. Statements on the same line may omit braces.
    ```typescript
    // acceptable:
    for (const item of items) foo(item);
    for (const item of items) { foo(item); }
    for (const item of items) {
        foo(item);
    }

    // unacceptable:
    for (const item of items)
        foo(item);
    ```
4. Open curly braces should always go at the end of the line which requires them (not on their own line).
    ```typescript
    // acceptable:
    if (foo) {
        bar();
    }

    // unacceptable:
    if (foo)
    {
        bar();
    }
    ```
5. Always use `let` or `const` instead of `var`.
6. If possible, always explicitly declare a variable type instead of using `any`.<br />You may define an interface if needed.
7. Parenthesized constructs should have no surrounding whitespace.<br />A single space follows commas, colons, and semicolons in those constructs. For example:
    ```typescript
    for (let i: number = 0, n = str.length; i < 10; i++, n--) { }
    if (x < 10) { }
    function f(x: number, y: string): void { }
    ```
8. `else` goes on the same line as the preceding `}`.
    ```typescript
    if (foo) {
        bar();
    } else {
        baz();
    }
    ```
9. Use 4 spaces per indentation.
10. Do not use ternary operators for control flow.
    - Bad: `foo === 2 ? bar() : undefined;`
    - Good: `if (foo === 2) bar();`
11. Use `for ... of` structures when possible (in conjunction with `Object.keys()` or `Object.values()` if needed). Avoid `for ... in` loops.
12. Return early - avoid nesting if possible.
    ```typescript
    // unacceptable:
    if (foo) bar();
    else {
        lotsOfCode();
    }

    // acceptable:
    if (foo) {
        bar();
        return;
    }
    lotsOfCode();

    // even better:
    if (foo) return bar();
    lotsOfCode();
    ```
