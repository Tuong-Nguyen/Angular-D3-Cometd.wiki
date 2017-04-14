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

### Guarding route

Route's **canActivate ** property can be used for not allowing to access the route. It can be set to a service (ex: EventRouteActivator) which implement CanActivate interface.

```typescript
// Service implements CanActivate interface for guarding the route
export class EventRouteActivator implements CanActivate {
  constructor(private eventService: EventService, private router:Router) {}

  public canActivate(route: ActivatedRouteSnapshot, state: RouterStateSnapshot):
    Observable<boolean> | Promise<boolean> | boolean {

    let eventExist = !!this.eventService.getEvent(route.params["id"]);
    if(!eventExist){
      this.router.navigate(["/404"]);
    }
    return eventExist;
  }
}
```

Route's **CanDeactivate** property is used for not allowing user to move out of the route.

```typescript
// Service implements CanActivate interface for guarding the route
export class EventRouteDeactivator implements CanDeactivate<Component> {
  constructor(private eventService: EventService, private router:Router) {}

  public canDeactivate(component: Component, route: ActivatedRouteSnapshot, state: RouterStateSnapshot):
    Observable<boolean> | Promise<boolean> | boolean {
     return true;
  }
}
```
