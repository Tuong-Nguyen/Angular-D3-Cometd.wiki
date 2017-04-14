# Diagram
![RxJS main players](https://yakovfain.files.wordpress.com/2017/04/push.png?w=760&h=303)

# Players
## Observable
An object or a function that emits sequences of data over time.
### Type
* **Hot observables** are pushing even when we are not subscribed to them (e.g, UI events)
* **Cold observables** start pushing only when we subscribe. They start over if we subscribe again.
   * Cold observables usually refer to arrays or single values that have been converted to be used within RxJS.

## Observer
* An object or a function that knows how to process the sequences of data
* Observer must implement three methods:
   * `next()` - here's a new value from the stream
   * `error()` - here's an error happened in the stream
   * `complete()` - the stream's over

## Subscriber
Connects `observer` and `observable`

## Operator
* `Operators` are functions that can transform the stream data between the moments when the `Observable` sent them and the function `subscribe()` received them.
* Each operator is a function that takes an `Observable` as an argument, transforms it and returns another `Observable`
### Example
`filter()`

![Filter marble diagram](https://yakovfain.files.wordpress.com/2017/04/marble.png?w=760&h=353)
### Read more
* [Alphabetical List of Observable Operators](http://reactivex.io/documentation/operators.html#alphabetical)
* [RxJS operators](http://reactivex.io/documentation/operators.html)

# Marble diagram
All RxJS documentation accompanies its explanations with `marble diagram`, so we need to know it's legends

![Marble diagram](http://reactivex.io/assets/operators/legend.png)