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
>in **index.html** file:

```javascript
<!DOCTYPE html>
<html>
	<head>

	</head>
	<body>
		<h1>Hello Web Workers!</h1>
		<script>
			//Initial SharedWorker
			let worker = new SharedWorker('worker.js');
			//Start worker
			//With dedicated it work start implicit
			//With shared worker, u need to start worker explicit 
			worker.port.start();

			//Receive data
			worker.port.addEventListener('message', function (e) {
				console.log(e.data);
			});
			
		</script>
	</body>
</html>
```

>in **worker.js** file:

```javascript
let ports = [],
    i = 0;

this.addEventListener('connect', function (e) {
    let port = e.ports[0];
    ports.push(port);
    //Start port 

    //When using the start() method to open the port connection, 
    // it needs to be called from both the parent thread and the worker thread 
    // if two-way communication is needed.
    port.start();

    setInterval(function () {
        i++;
        ports.forEach(function (port) {
            //Send data back
            port.postMessage('Sending Message ' + i);
        });

        // if (i == 10) {
        //     this.close();
        // }
    }, 500);
});
```
# 4. how to run demo 
* I use http-server of nodejs
* Install `nodejs` (You can download it at https://nodejs.org). Install `http-server` by command `npm install -g http-server`
* Go to folder demo worker, use command `http-server` to start server. Generally, server is available on `localhost:8080`