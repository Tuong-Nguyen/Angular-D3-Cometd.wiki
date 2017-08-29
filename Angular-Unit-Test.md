## Continuous testing
Angular-cli application runs unit test with command `npm test`  
This is continuous testing, ie: file update -> tests are run again.  
  
Test file are suffix with `spec.ts` and are generated automatically by Generator.

## TestBed
### Dependency Injection

```typescript
import { TestBed } from '@angular/core/testing';
describe('RaceService', () => {

  // Configure providers
  beforeEach(() => TestBed.configureTestingModule({
    providers: [RaceService]
  }));

  it('should return races when list() is called', () => {
    // get RaceService instance which is injected by dependencies.
    const raceService = TestBed.get(RaceService);
    expect(raceService.list().length).toBe(2);
  });
});
```
_Usage_:
    - Specify mock dependencies.

### async method

async use zones for keeping track all timeouts, listeners, callbacks ... It helps to not complete until all asynchronous actions are done.

```typescript
import { async, TestBed } from '@angular/core/testing';
describe('RaceService', () => {
  let service: RaceService;
  
  beforeEach(() => TestBed.configureTestingModule({
    providers: [RaceService]
  }));

  beforeEach(() => service = TestBed.get(RaceService));
  
  it('should return a promise of 2 races', async(() => {
    service.list().then(races => {
      expect(races.length).toBe(2);
    });
  }));
});
```

### Mock: jasmine spy
```typescript
// create an object with multiple spys
const localStorage = jasmine.createSpyObj('Name', ['get']);
```
## Component

## Form Testing

[Unit Test - Codecraft](https://codecraft.tv/courses/angular/unit-testing/overview/)
