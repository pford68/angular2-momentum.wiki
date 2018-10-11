You write Angular applications by composing HTML templates with Angularized markup, writing component classes to manage those templates, adding application logic in services, and boxing components and services in modules.

Then you launch the app by bootstrapping the root module. Angular takes over, presenting your application content in a browser and responding to user interactions according to the instructions you've provided.


## Installation
1. Install the `angular-cli` NPM module globally.
   ```bash
   npm install -g @angular/cli
   ```
1. Use angular-cli to create a new project.
   ```bash
   ng new my-app
   ```
1. To serve the new skeletal application:
   ```bash
   cd my-app
   ng serve --open
   ```

## Quick Start
We need two things to launch the application:

1. Angular's ``platformBrowserDynamic().bootstrapModule`` function
1. An application root module.

Angular 2 doesn't have a bootstrap directive like `ng-app`. To launch the app in code, explicitly bootstrap the application's root module. 

```typescript
// Bootstrap file
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app.module';

platformBrowserDynamic().bootstrapModule(AppModule);
```

```typescript
// Root module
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

### The root module
* The root module would potentially import many other modules, like the application modules that we would create in Angular 1.x.
* It would potentially contain its own component(s), services, directives, filters (pipes) and templates.
* It would contain a `bootstrap` property in its `@NgModule` decoration, naming the component that bootstraps the application, like the `ng-app` value of Angular 1.x (that was a module name).

## Migration from Angular 1.x
### Why use Angular 2?
Angular 2 is simpler than Angular 1 and its fewer concepts make it easier to understand.  You can update the large data sets with minimal memory overhead.  It will speed up the initial load through server side rendering. 

### Advantages
* If an application is a heavy load, then Angular 2 keeps it fully UI responsive.
* It uses server side rendering for fast views on mobile.
* It works well with ECMAScript and other languages that compile to JavaScript.
* It uses dependency injection to maintain applications without writing too long code.
* Everything will be the component based approach.

## References
* https://angular.io/docs/ts/latest/cookbook/a1-a2-quick-reference.html
* https://www.tutorialspoint.com/angular2/angular2_overview.htm
* https://angular.io/docs/ts/latest/guide/architecture.html
* https://angular.io/guide/quickstart
