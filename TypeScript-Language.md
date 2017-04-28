## Type annotation and inference

```typescript
// type inference: number
var num = 2;

var a; // a is "any" type

// type annotation: number
var num: number = 2;

// init is a function type which accept 1 string parameter and return void.
var init: (s: string) => void;
```

* Ambient declaration

```typescript
// reference to external library
/// <reference path="jquery.d.ts" />

// declare a variable which is defined in external library
declare var $;

$("div").text("john");
```