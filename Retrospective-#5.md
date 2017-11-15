## debug operator for rxjs/Observable
`debug` operator is added to Observable for logging the item, error and complete event to console.

```typescript
cold('-a--').debug('Hello').subscribe();
```

Log: Hello a  
