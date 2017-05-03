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

### Dependency Injection

**How many instances of a service is created for each component?**  
_Hierarchical Injector_: providers may be set up in different 'level' - single instance is used for that level.

* Component level: A single service instance is used for each component instance.

```typescript
@Component({
    //...
    providers: [MyService]
});
```

If the component contains child components and these child components need MyService, a single instance of MyService is used for all child components.

* Module: a single service instance is used for all instances that depend on the service.

```typescript
@NgModule({
    //...
    providers: [MyService]
});
```

