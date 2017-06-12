## New Scope

let - const vs var
Block scope {} vs Function scope & hoisting

```javascript
(function () {
    console.log(block);

    if(true){
        let block = "block";
    }
})();
```

- block variable is defined in the if block
- block variable can be used after its declaration.

## Default variable

```javascript
function logSomething(something = 'default message', somethingElse = something + ' with something') {
    console.log(something, somethingElse);
}

// do not pass argument - default values are used.
logSomething();
logSomething('hello', ' and overriding');
```

## Rest variable
Put arguments into an array

```javascript
function join(...items) {
        return items.join(' ');
    }

    console.log(join(1 , 2, 3));
```

## Spread operator `...`
Break an array into individual elements

```javascript
    function sum(a, b, c) {
        return a + b + c;
    }

    console.log(sum(...[1, 2, 3]));
```
