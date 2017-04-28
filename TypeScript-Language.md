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

## Class

```typescript
class Car {  // class
   _engine: String; // field

   constructor(engine: Engine){  // constructor
      this.engine = engine;
   }
   
   // function
   start() {
      return "Started " + this._engine;
   }

   // Property
   get engine(): string {
      return this._engine;
   }

   set engine(value: string) {
      if(value == undefined) throw "Supply an Engine!";
      this._engine = value;
   }
}
```

### Interface

### Module

#### Export

External module is the preferred way for defining module (namespace or internal module is not recommended by ES6)  

```typescript
   class Rectangle {
       constructor(public height: number, public width: number) {
       }
   }

   export { Rectangle as RectangleShape };
}

var rect = new Shapes.Rectangle(2, 4);
```

- Export Rectangle class with new name RetangleShape.

#### Reference a module

```typescript
import { RectangleShape as Rect } from "./shapes.ts";
let rect = new Rect(2, 4);

import * as Shapes from "./shapes.ts";
let rect = new Shapes.Rect(2, 4);
```

_Note_: javascript must be included in correct order for running.

#### Default export

When there is only 1 item for exporting, we can use default export. When importing it, we can specify whatever name we like.

```typescript
   // Export
   export default class Rectangle {
       constructor(public height: number, public width: number) {
       }
   }

   // Import
   import Rect from "./Shapes.ts";
```

### Module loader
* AMD - using Require.js

```typescript
// import module
import gt from "./greeter.ts"

export function run() {
   return "Hello World!";
}

```
