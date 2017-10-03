### Normalized state shape sample
```typescript
{
  ui: {
    loading: false,
    error: ''
  },
  entities: {
    users: {
      'admin': {
        id: 'admin',
        password: '123456'
      }
    },
    dashboards:{
      1: {
        id: 1,
        user: 'admin',
        name: '',
        tabIds: [1, 2, 3]
      },
      2: {
        id: 2,
        user: 'admin',
        name: '',
        tabIds: [4, 5]
      }
    },
    tabs: {
      1: {
        id: 1,
        name: '',
        rows: 12,
        columns: 12,
        widgetIds: {
          1: {
            id: 1,
            x: 0,
            y: 0,
            w: 2,
            h: 3
          },
          2: {
            id: 2,
            x: 0,
            y: 0,
            w: 2,
            h: 3
          }
        }
      }
    },
    widgets: {
      1: {
        id: 1,
        user: 'admin',
        name: 'Widget 1',
        dataStream: ''
      },
      2: {
        id: 2,
        user: 'admin',
        name: 'Widget 2',
        dataStream: ''
      }
    }
  }
}

```