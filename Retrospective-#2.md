### Fake data
* **Issue:** need to test component with amount of data
* **Solution:** Use library [mocker-data-generator](https://www.npmjs.com/package/mocker-data-generator) to generate data
* **Ref:** `DataStreamGenerator` class in the project
### Recall two-way binding
* **Issue:** apply two-way binding with custom component `[(counter)]="someValue"`
* **Solution:** `[(counter)]` give us a convention property binding `@Input() counter` and event binding `@Output() counterChange: EventEmitter<>`
* **Ref:** https://blog.thoughtram.io/angular/2016/10/13/two-way-data-binding-in-angular-2.html
