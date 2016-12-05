## Contents
* [ngModule](#ngmodule)
* [Migration from Angular 1.x](#migration-from-angular-1x)

The module component is characterized by a block of code which can be used to perform a single task. You can export the value of something from the code such as a class. The Angular apps are called as modules and build your application using many modules. The basic building block of Angular 2 is a component class which can be exported from a module.

Some of the applications will have a component class name as AppComponent and you can find it in a file called app.component.ts. Use the `export` statement to export component class from module as shown below:

```typescript
export class AppComponent { }
```

The export statement specifies that it is a module and its AppComponent class is defined as public and can be accessible to other modules of the application.


## ngModule
NgModule is a decorator function that takes a single metadata object whose properties describe the module. The most important properties are:

* declarations - the view classes that belong to this module. Angular has three kinds of view classes: components, directives, and pipes.
   * This is equivalent to `module.controller()`, `module.directive()`, and `module.filter()` in Angular 1.x, respectively.
   * Note that one difference is that, say, the directives and filters (pipes) declared here, as not necessarily available to templates from other modules.  Only those declared in the `exports` property below are available to other module's templates.
* _exports_ - the subset of declarations that should be visible and usable in the component templates of other modules.
* _imports_ - other modules whose exported classes are needed by component templates declared in this module.
   * This appears to be like the dependencies parameter in `angular.module()`:  once you list another module here, it is available throughout the application.[1](#imports)
* _providers_ - creators of services that this module contributes to the global collection of services; they become accessible in all parts of the app.
   * This serves the same purpose as `module.service()` or `module.factory()` in Angular 1.x:  you declare the services that are part of the module, and when another module adds this module as a dependency, all of the latter's services are available to be injected elsewhere.
* _bootstrap_ - the main application view, called the root component, that hosts all other app views. Only the root module should set this bootstrap property.

A Simple Root Module
```typescript
import { NgModule }      from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
@NgModule({
  imports:      [ BrowserModule ],
  providers:    [ Logger ],
  declarations: [ AppComponent ],
  exports:      [ AppComponent ],
  bootstrap:    [ AppComponent ]
})
export class AppModule { }

```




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

## Migration from Angular 1.x
In both Angular 1 and Angular 2, Angular modules help you organize your application into cohesive blocks of functionality.
* In Angular 1, you write the code that provides the model and the methods for the view in a controller. 
* In Angular 2, you build a component.

Angular 1.x module
```javascript
angular.module("movieHunter", ["ngRoute"]);
```

Angular 2.x module
```typescript
import { NgModule }      from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import { AppComponent }  from './app.component';

@NgModule({
  imports: [ BrowserModule ],
  declarations: [ AppComponent ],
  bootstrap: [ AppComponent ]
})
export class AppModule { }
```



## References
* https://www.tutorialspoint.com/angular2/angular2_architecture.htm
* https://angular.io/docs/ts/latest/guide/dependency-injection.html
* https://angular.io/docs/ts/latest/cookbook/a1-a2-quick-reference.html


## Notes
1. <a name="imports"></a>https://angular.io/docs/ts/latest/guide/ngmodule.html#!#imports

   > Importing BrowserModule made all of its public components, directives and pipes visible to the component templates in AppModule. They are ready to use without further ado.
