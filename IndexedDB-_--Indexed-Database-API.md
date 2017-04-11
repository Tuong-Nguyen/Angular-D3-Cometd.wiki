# What?
* IndexedDB is a transactional database embedded in the browser
* The database is organised around the concept of collections of JSON objects similarly to **NoSQ**` databases `MongoDB` or `CouchDB`. Each object is identified with a key generated during insert.
* An indexing system optimizes access to stored objects
* IndexedDB API is mostly _asynchronous_

# Use cases
* Designed to work with significantly larger amounts of data.
* Can be used for browser implemented functions, such as bookmarks, as well as web applications, such as email.

# How to use
## Check IndexedDB support browser
```javascript
window.indexedDB = window.indexedDB || window.mozIndexedDB || window.webkitIndexedDB || window.msIndexedDB;
 
window.IDBTransaction = window.IDBTransaction || window.webkitIDBTransaction || window.msIDBTransaction;
window.IDBKeyRange = window.IDBKeyRange || window.webkitIDBKeyRange || window.msIDBKeyRange
 
if (!window.indexedDB) {
   window.alert("Your browser doesn't support a stable version of IndexedDB.")
}
```

## Open an IndexedDB database
```javascript
   var request = window.indexedDB.open("newDatabase", 1);
```
### `request`'s events
* onerror
```javascript
         request.onerror = function(event) {...};
```
* onsuccess
```javascript
         request.onsuccess = function(event) {
            db = request.result;
         };
```
* onupgradeneeded
```javascript
         request.onupgradeneeded = function(event) {
            var db = event.target.result;
            var objectStore = db.createObjectStore("employee", {keyPath: "id"});
            
            for (var i in employeeData) {
               objectStore.add(employeeData[i]);
            }
         }
```
