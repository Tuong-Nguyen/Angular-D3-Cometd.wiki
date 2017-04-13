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

## Communication between Component and Parent-component
### Input - @Input() decorator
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

### Output