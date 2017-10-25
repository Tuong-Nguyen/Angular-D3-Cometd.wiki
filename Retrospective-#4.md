## Test effect which is using store:
Effect gets data from store using select method

```typescript
a = store.select(getSomeData);
```

One important note to remember is that: The store's select method needs to be mocked before the effect instance is created. Otherwise, it is undefined and causes error.

## Angular Material library
We are moving to version 2.0.0-beta.12. This contains new components and the documents are for it.