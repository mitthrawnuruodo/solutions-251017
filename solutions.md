# Solutions

## 1 — Stringify with Space
```js
const book = {
  title: "The Pragmatic Programmer",
  author: "Hunt & Thomas",
  year: 1999
};

// 1) No formatting
const s1 = JSON.stringify(book);
console.log(s1);
/*
{"title":"The Pragmatic Programmer","author":"Hunt & Thomas","year":1999}
*/

// 2) 2-space indentation
const s2 = JSON.stringify(book, null, 2);
console.log(s2);
/*
{
  "title": "The Pragmatic Programmer",
  "author": "Hunt & Thomas",
  "year": 1999
}
*/

// 3) Tab indentation
const s3 = JSON.stringify(book, null, "\t");
console.log(s3);
/*
{
	"title": "The Pragmatic Programmer",
	"author": "Hunt & Thomas",
	"year": 1999
}
*/
```

## 2 — Stringify with Replacer (array)
```js
const user = {
  username: "lhasse",
  email: "lasse@example.com",
  age: 55,
  active: true
};

// Only include username + active
const json = JSON.stringify(user, ["username", "active"], 2);
console.log(json);
/*
{
  "username": "lhasse",
  "active": true
}
*/
```

## 3 — Stringify with Replacer (function)
```js
const student = {
  name: "Kari",
  grade: "b",
  passed: true,
  remarks: null,
  extra: undefined
};

const json = JSON.stringify(
  student,
  (key, value) => {
    // Skip null/undefined
    if (value === null || value === undefined) return undefined;
    // Uppercase strings
    if (typeof value === "string") return value.toUpperCase();
    return value;
  },
  2
);

console.log(json);
/*
{
  "name": "KARI",
  "grade": "B",
  "passed": true
}
*/
```

## 4 — Check for Empty Object
```js
function isEmpty(obj) {
  // Guard: must be a non-null object (but not an array)
  if (!obj || typeof obj !== "object" || Array.isArray(obj)) return false;
  // Own enumerable keys count
  return Object.keys(obj).length === 0;
}

// Tests
console.log(isEmpty({}));        // true
console.log(isEmpty({ a: 1 }));  // false
console.log(isEmpty([]));        // false
console.log(isEmpty(null));      // false
```

## 5 — Safe Text Handling
```js
function safeText(value) {
  // Treat null/undefined/empty-string as missing → "N/A"
  if (value === null || value === undefined || value === "") return "N/A";
  return value; // Keep 0, false, non-empty strings, etc.
}

// Tests
console.log(safeText("Hello"));   // "Hello"
console.log(safeText(""));        // "N/A"
console.log(safeText(null));      // "N/A"
console.log(safeText(0));         // 0
console.log(safeText(undefined)); // "N/A"
```

## 6 — Truthy vs Falsy Filter
```js
const items = [0, "Apple", "", null, "Banana", undefined, "Cherry"];

// Keep only truthy values
const truthyOnly = items.filter(Boolean);
console.log(truthyOnly); // ["Apple", "Banana", "Cherry"]
```

## 7 — Create and Describe a JSON Schema (Product)
Sample JSON (target shape):
```json
{
  "id": 101,
  "name": "Wireless Mouse",
  "price": 249.99,
  "categories": ["electronics", "accessories"],
  "inStock": true
}
```
JSON Schema:
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Product",
  "type": "object",
  "properties": {
    "id":       { "type": "integer" },
    "name":     { "type": "string", "minLength": 1 },
    "price":    { "type": "number", "minimum": 0 },
    "categories": {
      "type": "array",
      "items": { "type": "string" },
      "minItems": 1
    },
    "inStock":  { "type": "boolean" }
  },
  "required": ["id", "name", "price"]
}
```

## 8 — Find an Invalid JSON (and why)
Invalid example against the schema above:
```json
{
  "id": "101",
  "name": "",
  "price": -5,
  "categories": [],
  "inStock": "yes"
}
```

Why it fails:
* `"id"` should be **integer**, got string.
* `"name"` fails **minLength: 1**.
* `"price"` fails **minimum: 0**.
* `"categories"` fails **minItems: 1**.
* `"inStock"` should be **boolean**, got string.

## 9 — Nested Schema (manufacturer)
Extended schema with manufacturer:
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Product",
  "type": "object",
  "properties": {
    "id":       { "type": "integer" },
    "name":     { "type": "string", "minLength": 1 },
    "price":    { "type": "number", "minimum": 0 },
    "categories": {
      "type": "array",
      "items": { "type": "string" },
      "minItems": 1
    },
    "inStock":  { "type": "boolean" },
    "manufacturer": {
      "type": "object",
      "properties": {
        "name":    { "type": "string", "minLength": 2 },
        "country": { "type": "string", "minLength": 2 }
      },
      "required": ["name"]
    }
  },
  "required": ["id", "name", "price"]
}
```
Valid example (now with manufacturer):
```json
{
  "id": 202,
  "name": "Bluetooth Keyboard",
  "price": 499,
  "categories": ["electronics", "keyboards"],
  "inStock": false,
  "manufacturer": { "name": "KeyCo", "country": "NO" }
}
```
