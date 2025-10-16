# Lesson Tasks — JSON (Part 2)
## Task 1 — Stringify with Space
Create an object called `book` with at least three properties (e.g. `title`, `author`, `year`).
Use `JSON.stringify()` to convert it to a JSON string:
1. Without any formatting
2. With 2-space indentation
3. With a tab character ("\t") for indentation

**Goal**: See how the space argument changes readability.

## Task 2 — Stringify with Replacer (array)
Make an object `user` with properties like `username`, `email`, `age`, and `active`.
Convert it to JSON but include only `username` and `active` using a replacer array.

**Goal**: Practice filtering specific keys when stringifying.

## Task 3 — Stringify with Replacer (function)
Create an object `student` with properties `name`, `grade`, and `passed`.
Use a replacer function to:
* Omit any property whose value is `null` or `undefined`
* Convert all string values to uppercase

**Goal**: Use a function replacer to modify/skip values dynamically.

## Task 4 — Check for Empty Object
Write a function `isEmpty(obj)` that returns `true` if the object has no own properties.

Test it with:
```js
{}
{ a: 1 }
[]
null
```

**Goal**: Understand how to test for empty objects safely.

## Task 5 — Safe Text Handling
Write a function `safeText(value)` that returns `"N/A"` if the value is `null`, `undefined`, or `""`; otherwise returns the value.
Test with `"Hello"`, `""`, `null`, `0`, and `undefined`.

**Goal**: Prevent displaying “empty” or unsafe values when showing JSON data.

## Task 6 — Truthy vs Falsy Filter
Given this array:
```js
const items = [0, "Apple", "", null, "Banana", undefined, "Cherry"];
```
Write code that filters out all falsy values and logs only the truthy ones.

**Goal**: Apply truthy/falsy logic in practical data cleaning.

## Task 7 — Create and Describe a JSON Schema

Make up a JSON object describing a *product*, e.g.:
```json
{
  "id": 101,
  "name": "Wireless Mouse",
  "price": 249.99,
  "categories": ["electronics", "accessories"],
  "inStock": true
}
```
Then write a JSON Schema that:
* Requires `id`, `name`, and `price`
* Enforces correct types
* Uses `minimum` for price
* Uses `minItems` for the array

**Goal**: Learn how to describe valid JSON structures formally.

## Task 8 — Find an Invalid JSON
Write an example of a JSON object that would **fail** your schema from Task 7 and explain why.

Example failures: wrong type, missing key, too few items, etc.

**Goal**: Understand schema validation rules through examples.

## Task 9 (Challenge) — Nested Schema
Extend your schema to include a nested object called `manufacturer` with:
`"name"` (string, required) and `"country"` (string, optional).
Add at least one rule (e.g. `minLength: 2`) for validation.

**Goal**: Model and validate nested JSON objects.

