Angular Routing allows partial of the page is loaded instead of the whole page.

### Add router to a component

* Add router-outlet into the component template

```typescript
@Component({
  selector: "events-app",
  template: `
    <nav-bar></nav-bar>
    <router-outlet></router-outlet>
  `,
})
export class EventsAppComponent {

}
```

* Define routes

```typescript
export const appRoutes: Routes = [
  {path: "events", component: EventsListComponent },
  {path: "events/:id", component: EventDetailsComponent},
  {path: "", redirectTo: "events", pathMatch: "full"},
];
```

* Set Root routes in module file

```typescript
  imports: [
    BrowserModule,
    RouterModule.forRoot(appRoutes),
  ],
```

* Set base in index.html file (page contains the component)

```html
<base href="/">
```
### Accessing route's parameter

Component can access route's parameter using ActivatedRoute instance which is injected through constructor

```typescript
// for route
  {path: "events/:id", component: EventDetailsComponent}

// id parameter can be accessed as:
  id = this.route.snapshot.params["id"];
```

### Link to route

**routerLink** can be used for linking an element to a route.

```html
<div [routerLink]="['/events', event.id]" class="well hoverwell thumbnail">
</div>
```

### Navigating from code

Router instance can be used in Component for navigating to route

```typescript
export class CreateEventComponent {
  // inject Router instance
  constructor(private router:Router){}

  public cancel (){
    // navigate to a route
    this.router.navigate(["/events"]);
  }
}
```
