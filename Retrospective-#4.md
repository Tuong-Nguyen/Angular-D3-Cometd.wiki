## Test effect which is using store:
Effect gets data from store using select method

```typescript
a = store.select(getSomeData);
```

One important note to remember is that: The store's select method needs to be mocked before the effect instance is created. Otherwise, it is undefined and causes error.