# definition
>A web worker is a JavaScript that runs in the background, independently of other scripts, without affecting the performance of the page.

>The worker thread can perform tasks without interfering with the user interface. You can run whatever code you like inside the worker thread. 

>Data is sent between workers and the main thread via a system of messages. Send data with postMessage() method and receive it by "onmessage" event handler.

# browser support
[Reference here!](http://caniuse.com/#search=worker)

Check browser support the worker:

`if (typeof(Worker) !== "undefined") {
    // Yes! Web worker support!
    // Some code.....
} else {
    // Oh Sorry bae..!
}`

or

`if(window.Worker){
    //Some code
}`
# types of web worker
> There are two types of web worker. Dedicated and shared worker.

>A dedicated worker is only accessible from the script that first spawned it, whereas shared workers can be accessed from multiple scripts.

## Dedicated Worker

## Shared Worker
