### Declaration

```typescript
@Injectable() // For allowing dependency injection for this Service
export class EventService {

  public getEvents() {
    return EVENTS;
  }
}
```

### Use the service

* Add the service into providers of module 

```typescript
@NgModule({
  providers: [EventService],
}
```

* Inject the service into the component

```typescript
export class EventsListComponent {
  // EventService is injected through constructor
  constructor(private eventList: EventService) {

  }

  public getEvents() {
    return this.eventList.getEvents();
  }
}
```

Note: eventList property is automatically declared and assigned to the EventService instance passed into the constructor.