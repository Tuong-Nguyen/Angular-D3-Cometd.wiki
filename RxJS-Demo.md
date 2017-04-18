# Description
Create a page allows user getting data by clicking on a button. If the retrieving is fail, retry with a strategy.

# Implementation
## index.html
There are a `button` and and output `div`

## loader.ts
### `retryStategy` function
It is a *notifier* that has 2 parameters
* `attempts`: retry times
* `delay`: time to delay between each retry

### `load` function
* Use `XMLHttpRequest` class to load `.json` file
* Return value is an `observable`

#### `retryWhen` method
Repeats the source `observable` *(in this case, it is `observable` was created in `load` function)* 

