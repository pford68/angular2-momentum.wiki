The module component is characterized by a block of code which can be used to perform a single task. You can export the value of something from the code such as a class. The Angular apps are called as modules and build your application using many modules. The basic building block of Angular 2 is a component class which can be exported from a module.

Some of the applications will have a component class name as AppComponent and you can find it in a file called app.component.ts. Use the `export` statement to export component class from module as shown below:

```typescript
export class AppComponent { }
```

The export statement specifies that it is a module and its AppComponent class is defined as public and can be accessible to other modules of the application.


## Example:  Main Application Module with Dependencies

Here's our AppModule where we register a Logger, a UserService, and an APP_CONFIG provider.

```javascript
@NgModule({
  imports: [
    BrowserModule
  ],
  declarations: [
    AppComponent,
    CarComponent,
    HeroesComponent,
    HeroListComponent,
    InjectorComponent,
    TestComponent,
    ProvidersComponent,
    Provider1Component,
    Provider3Component,
    Provider4Component,
    Provider5Component,
    Provider6aComponent,
    Provider6bComponent,
    Provider7Component,
    Provider8Component,
    Provider9Component,
    Provider10Component,
  ],
  providers: [
    UserService,
    { provide: APP_CONFIG, useValue: HERO_DI_CONFIG }
  ],
  bootstrap: [ AppComponent ]
})
export class AppModule { }
```


## References
* https://www.tutorialspoint.com/angular2/angular2_architecture.htm
* https://angular.io/docs/ts/latest/guide/dependency-injection.html

