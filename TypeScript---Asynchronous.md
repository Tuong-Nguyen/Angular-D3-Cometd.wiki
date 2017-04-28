

## Callback function

```typescript

```

## Promise

- Required: target = ES2015  
- Simple API: then catch  
- May be chained  
- Created by passing a function to Promise constructor  

```typescript
function doAsyncWork(resolve, reject){
   // perform async calls
   if (success) resolve(data);
   else reject(reason);
}

let p: Promise<string> = new Promise<string>(doAsyncWork);

p.then(stringData => console.log(stringData))
 .catch(reason => console.log(reason));
```