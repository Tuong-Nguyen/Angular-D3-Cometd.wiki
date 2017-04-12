# 1. definition
>A web worker is a JavaScript that runs in the background, independently of other scripts, without affecting the performance of the page.

>The worker thread can perform tasks without interfering with the user interface. You can run whatever code you like inside the worker thread. 

>Data is sent between workers and the main thread via a system of messages. Send data with postMessage() method and receive it by "onmessage" event handler.

# 2. browser support

[wanna more? check here!](http://caniuse.com/#search=worker)

Check browser support the worker:

```javascript
if (typeof(Worker) !== "undefined") {
    // Yes! Web worker support!
    // Some code.....
} else {
    // Oh Sorry bae..!
}
```

or

```javascript
if(window.Worker){
    //Some code
}
```
# 3. types of web worker
> There are two types of web worker. Dedicated and Shared worker.

>A dedicated worker is only accessible from the script that first spawned it, whereas shared workers can be accessed from multiple scripts.

## 3.1 dedicated worker
* ### initialization

```javascript
var worker = new Worker('worker.js');
```
* ### termination

```javascript
worker.terminate();
//close();
```

* ### demonstration

## 3.2 shared worker

* ### initialization

```javascript
var worker = new SharedWorker('worker.js');
```
>One big difference is that with a shared worker you have to communicate via a port object — an explicit port is opened that the scripts can use to communicate with the worker (this is done implicitly in the case of dedicated workers).

* ### start 
```javascript
worker.port.start();  // called in parent thread
```
```javascript
port.start();  // called in worker thread
```
>When using the start() method to open the port connection, it needs to be called from both the parent thread and the worker thread if two-way communication is needed.

* ### termination

```javascript
worker.port.terminate();
//worker.port.close();
```

* ### demonstration
N/A
