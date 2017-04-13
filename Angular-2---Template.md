### Add many element with *ngFor
Structure directive: add - remove dom elements.

```html
<event-thumbnail *ngFor="let event of events" [event]="event"></event-thumbnail>
```

### Remove element with *ngIf
Remove location div if event?.location is undefined.
Remove Online div if event?onlineUrl is undefined.

```html
    <div *ngIf="event?.Location">
      <span>Location: {{event?.location?.address}}</span>
      <span class="pad-left">{{event?.location?.city}}, {{event?.location?.country}}</span>
    </div>
    <div *ngIf="event?.onlineUrl">
      Online URL: {{event?.onlineUrl}}
    </div>
```
### Hide element [hidden]
Hide/Show the div depending on event.hidden property

```html
    <div [hidden]="event.hidden">
      <div>Date: {{event.date}}</div>
      <div>Time: {{event.time}}</div>
      <div>
        <span>Location: {{event?.location?.address}}</span>
        <span class="pad-left">{{event?.location?.city}}, {{event?.location?.country}}</span>
      </div>
    </div>
```
### ngSwitch

### class binding [class.green] ngClass

### ngStyle

