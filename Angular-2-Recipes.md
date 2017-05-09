## Integration test Service which depends on http

**Problem**: We need to test a service which uses Http for communicating with server  
**Solution**:  
1. Set up TestBed  

```typescript
  beforeEach(async(() => {
    TestBed.configureTestingModule({
      imports: [HttpModule], // HttpModule
      providers: [TopicApi]  // Service
    }).compileComponents();
  }));
```

2. Add asynchronous test  

```typescript
    it('return list topics which has "__consumer_offsets" topic', (done) => {
      // Create service instance from TestBed
      const service = TestBed.get(TopicApi);
      service.getTopics().subscribe((response) => {
          expect(response).toContain('__consumer_offsets');
          done();
        },
        HttpTestErrorHandlers.failOnError);
    });
```

_Note_: Do not use async function when testing with Observable. When the test fails, it is reported for another test.  

## Ignore CORS in Karma tests

**Problem**:
**Solution**: 