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

logSomething();
logSomething('hello', ' and overriding');
```