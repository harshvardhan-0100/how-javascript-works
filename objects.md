# JavaScript Objects

## 1. Definition

An object literal is created using curly braces `{}`,
containing comma-separated key: value pairs.

## 2. Syntax

const student = {
    name: "John",
    age: 20,
    branch: "CSE"
};

## 3. Accessing Properties

- Dot notation: student.name
- Bracket notation: student["name"]

## 4. Important Observations

- Objects store properties as key-value pairs.
- Property values can be of different data types.
- Objects can contain nested objects.
- Functions can be assigned as object properties.

## 5. Experiments

[Link to corresponding JavaScript experiments]

## 6. Accessing Object Properties

JavaScript provides two primary ways to access object properties:

### 1. Dot Notation

Uses a period (`.`) between the object name and property name.

```javascript
const student = {
    name: "John",
    age: 20
};

console.log(student.age);  // 20
```

### 2. Bracket Notation

Uses square brackets (`[]`) around the property name, which is generally expressed as a string.

```javascript
console.log(student["age"]);  // 20
```

### Key Differences

- Dot notation requires a valid identifier as the property name.
- Bracket notation allows property names containing spaces or special characters.
- Bracket notation supports dynamic property access using variables or expressions.

### Example: Dynamic Property Access

```javascript
const property = "age";

console.log(student[property]);  // 20
```

Note that `student.property` attempts to access a property literally named "property", whereas `student[property]` accesses the property whose name is stored in the variable.

### Example: Property Names With Spaces

```javascript
const user = {
    "first name": "John"
};

console.log(user["first name"]);  // John
```


### Common Mistakes and Important Distinctions

Consider the following object:

```javascript
const student = {
    name: "John",
    age: 20
};
```

**1. Incorrect: Using arrow notation**

```javascript
student->age;  // SyntaxError
```

The `->` operator is not valid JavaScript property-access syntax.

**2. Understanding bracket notation and variables**

```javascript
student["age"];  // 20

const age = "name";

student[age];     // John
student["age"];  // 20
```

An important distinction:

- `student["age"]` accesses the property whose key is the string `"age"`.
- `student[age]` evaluates the variable `age` and uses its value as the property key.
- If `age` is not declared, `student[age]` results in a `ReferenceError`.

**3. Incorrect: Using parentheses**

```javascript
student(age);  // TypeError: student is not a function
```

Parentheses are generally used for function invocation, not property access.

### Key Takeaway

- `object.property` → Dot notation.
- `object["property"]` → Bracket notation with a literal string key.
- `object[variable]` → Bracket notation with a dynamically evaluated key.
- `object()` → Function invocation.


## 7. Further Reading

- MDN documentation