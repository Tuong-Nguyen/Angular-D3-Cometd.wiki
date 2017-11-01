## Test effect which is using store:
Effect gets data from store using select method

```typescript
a = store.select(getSomeData);
```

One important note to remember is that: The store's select method needs to be mocked before the effect instance is created. Otherwise, it is undefined and causes error.

## Angular Material library
We are moving to version 2.0.0-beta.12. This contains new components and the documents are for it.

## rxjs concatMap
When testing with jasmine-marbles, remember to add complete (|) event to the marble of a service calls. Otherwise, the observable never complete after emitting an event.
In normal scenario, do not add (|) does not cause any error. However, with `concatMap`, it causes an error. 

```typescript
const source = cold(  '-a--a--a');
const child = cold(   '-bbbbb');
const expected = cold('--bbbbb-bbbbb-bbbbb');
const concatMap = source.concatMap(() => child);
expect(concatMap).toBeObservable(expected);
```
This test fails, the output is `'--bbbbb------'`. The reason is that the child never complete so that concatMap waits forever.  
The fix is `const child = cold(   '-bbbb(b|)');`

