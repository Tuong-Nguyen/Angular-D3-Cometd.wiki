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
export class EventsListComponent implements OnInit {
  public events: any[];
  // EventService is injected through constructor
  constructor(private eventList: EventService) {

  }
  // OnInit method is called when the component is initialized.
  public ngOnInit() {
    this.events = this.eventList.getEvents();
  }
}
```

Note: eventList property is automatically declared and assigned to the EventService instance passed into the constructor.