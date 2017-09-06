# Resolver
Interface that class can implement to be a **data provider**.
## How To Use
* Create a service that fetch data from server.
```typescript
// mock service
class Backend {
  fetchTeam(id: string) {
    return 'someTeam';
  }
}
```
* Create a class resolver that implements `Resolve<T>`, `T` is model class or interface
   * Decorate with `@Injectatble()`
   * Override `resolve` function
```typescript
@Injectable()
class TeamResolver implements Resolve<Team> {
  constructor(private backend: Backend) {}
 
  resolve(
    route: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): Observable<any>|Promise<any>|any {
    return this.backend.fetchTeam(route.params.id);
  }
}
```
* Apply resolver to Module
```typescript
@NgModule({
  imports: [
    RouterModule.forRoot([
      {
        path: 'team/:id',
        component: TeamComponent,
        resolve: {
          team: TeamResolver
        }
      }
    ])
  ],
  providers: [TeamResolver]
})
class AppModule {}
```
# Child Routing
* Create a child routing
```typescript
export const teamRouting = RouterModule.forChild([
      {
        path: 'team/:id',
        component: TeamComponent,
        resolve: {
          team: TeamResolver
        }
      }
    ]);
```
* Use child routing and apply resolver to child module
```typescript
@NgModule({
  imports: [
    teamRouting
  ],
  declarations: [  
  ],
  exports: [
    TeamComponent
  ],
  providers: [ TeamResolver ]
})
export class TeamModule { }
```