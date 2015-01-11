
Javascript Coding Style
-----------------------

###Indentation

Use tabs size of 2 spaces.

If file have only one top level block, its content is not indented,
but it should be separated by blank lines.

```js
!function() {

window.something = 'something'

}()
```


###Semicolons

Not used, except in the following situations:

* `for (;;)` loops
* Empty loops `while (something);`
* `case 'foo': doSomething(); break`
* In front of symbols `(`, `[`, `-`, `+` and `/` at the start of the line.
This prevents expressions from being interpreted as a continuation of the previous line
(function call, property access, etc).


###Curly braces

Curly braces are on the same line as the thing that requires them.

When braces are optional, do not use them, if entire expression is on the same line.
If an expression is on the next line, braces are required.

```js
if (condition) doSomething()
if (condition) {
  doSomething()
}
```


###Whitespace

Do not use space:

* after opening and before closing round, square and curly brackets
* before round brackets in function calls and definitions
* before colons and commas

Use single space to separate all other keywords and binary operators.

```js
var arr = [1, 2, 3]
var obj = {a: 1, b: 2, c: 3}
var fn = function(a, b) {
  return a + b
}
if (arr[0] == obj.a) {
  fn(5, 6)
}
```


###Quotes

Use single quotes (`'`) for strings.


###Line length

Limit line lengths to 100 characters.


###Variables

When declaring several variables in one place use multiple `var` statements.

###Names

* `lowerCamelCase` for variables, methods, namespaces and **filenames**.
* `UpperCamelCase` for constructors.
* `CAPS_CASE` for constants.

###Comments

Comments for functions, properties and variables should use JSDoc style.
Descriptions in JSDoc must be full sentences.

```js
/**
 * Does something.
 * @param name {type} Some parameter.
 * @returns {type} Returns something.
 */
var doSomething = function(name) {
  // ...
}
```

Comments for code sections should use single-line style.
Text is indented from `//` with one space and starts with capital letter.

```js
// Good
//bad
```

If comment have more than one sentence, use periods at the end of sentences.

```js
// Does something.
// Then it does something else.
doSomething()
```

