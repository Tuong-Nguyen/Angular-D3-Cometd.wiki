## Binding

1-way binding:
Display value in component in template:

`{{event.name}}`

## Component decorator
* selector: element name
* templateUrl: html view

```typescript
@Component({
  selector: "events-list",
  templateUrl: "app\events\events-list.component.html",
  styles:
  
})
```

## Communication between Components: Parent - Child
### Pass data from Parent component to Child component

**Input - @Input() decorator**

* Declare an input property in the component

```typescript
export class EventThumbnail {
  @Input() public event: any;
}
```
* Parent-component passes data to component

```html
<event-thumbnail [event]="parent-field"></event-thumbnail>
```

### Send data from Child Component to Parent Component
**@Output() decorator**

* Declare an output property (EventEmitter) - send event to Parent component by calling emit method and passing data

```typescript
  @Output() public eventClick = new EventEmitter();

  public handleClickMe() {
    this.eventClick.emit("data");
  }
```

* Parent component: set function to event ($event: convention)

```html
<event-thumbnail [event]="event" (eventClick)="handler($event)"></event-thumbnail>
```
