# What is RxJS?

## RxJS = Observables + Operators + Schedulers  

## _Grammar_: onNext* (onCompleted | onError)?

# Diagram
![RxJS main players](https://yakovfain.files.wordpress.com/2017/04/push.png?w=760&h=303)

# Players
## Observable
An object or a function that emits sequences of data over time.
### Type
* **Hot observables** begin emitting items as soon as it is created, and so any observer who later subscribes to that Observable may start observing the sequence somewhere in the middle. (ex: watch livestream)
* **Cold observables** waits until an observer subscribes to it before it begins to emit items, and so such an observer is guaranteed to see the whole sequence from the beginning. (ex: watch video)
   * Cold observables usually refer to arrays or single values that have been converted to be used within RxJS.

### Examples:
- HTTP Requests.
- UI Events.

## Observer
* An object or a function that knows how to process the sequences of data
* Observer must implement three methods:
   * `next()` - here's a new value from the stream
   * `error()` - here's an error happened in the stream
   * `complete()` - the stream's over

## Subscription

A connection between `observer` and `observable`.  
It is used to **unsubscribe** an observer from an observable, ie: the observer no longer has item from observable.  

## Operator
* `Operators` are functions that can transform the stream data between the moments when the `Observable` sent them and the function `subscribe()` received them.
* Each operator is a function that takes an `Observable` as an argument, transforms it and returns another `Observable`
### Example
- Transform items of an Observable
`filter()`
![Filter marble diagram](https://yakovfain.files.wordpress.com/2017/04/marble.png?w=760&h=353)  

- Merge items of multiple Observables

- Observable -> Observables - Items

### Read more
* [Choose an operator](http://reactivex.io/rxjs/manual/overview.html#choose-an-operator)
* [A Decision Tree of Observable Operators](http://reactivex.io/documentation/operators.html#tree)
* [Operators By Category](http://reactivex.io/documentation/operators.html#categorized)

## Scheduler
Allowing us introduce *multithreading* into our cascade of `Observable` operators, so we can instruct the operators(or particular Observables) to operate on particular `Schedulers`

### `ObserveOn` operator
* The `ObserveOn` operator specifies a different `Scheduler` that a `Observable` will use to send notifications to its observers.
* Affects the thread that the Observable will use below where that operator appears.
* Can be called multiple times at various points during the chain of Observable operators in order to changes on which thread certain of those operators operate.

### `SubscribeOn` operator
* By default, `Observable` and the chain of operators wil do its work and notify its observer on the same thread which `Subscribe` method is called. The `SubscribeOn` operator changes this behavior by specifying a different `Scheduler` on which the `Observable` should operate.
* The `SubscribeOn` operator designates which thread the `Observable` will begin operating on, no matter at what point in the chain of operators that operator is called.

![Scheduler](http://reactivex.io/documentation/operators/images/schedulers.png)

Ref: http://reactivex.io/documentation/scheduler.html

# Marble diagram
All RxJS documentation accompanies its explanations with `marble diagram`, so we need to know it's legends

![Marble diagram](http://reactivex.io/assets/operators/legend.png)