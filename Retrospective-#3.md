### Testing rules (updated)
* No need to test the connection between container and presentational component, ex: container pass widget as input of presentational component and we expect the presentational component has that widget as input.

### Attribute Directive
* **Issue:** Testing attribute directive with component in playground
* **Solution:** Declare both directive and component
```typescript
export default sandboxOf(PageHeaderComponent, {
  imports: [
    CommonModule,
    MdMenuModule,
    MdButtonModule,
    MdToolbarModule,
    MdIconModule
  ],
  declarations: [RwHighlightDirective, PageHeaderComponent]
}).add('display default', {
  template: `<app-page-header [pageTitle]="'Songoku'">`,
});
```
### State is undefined when navigate to other page
* **Issue:** slice of state is undefined when navigate to other page
* **Root cause:** Do not return old state in case the action is not defined
* **Solution:** Reducer must have default case which returns the old state.