## Notes
* A main application module (representing the entire application) imports other modules that are part of the application.
   * It declares a particular component (the main application component) to be the "bootstrap" component:

     ```javascript
     @NgModule({
       imports: [BrowserModule, FormsModule],
       declarations: [CartComponent],
       bootstrap: [CartComponent]         // Bootstrap takes a Component, not a module
     })
     export class CartModule {
     }
     ```
     * In the example above, CartComponent is the main application component and is used to bootstrap the app.
    * It also imports other modules and makes them available to the entire application.
    * These module files with `@NgModule` genuinely serve the same purpose as those "module" files that I created in Angular 1 apps:  where we declare the module, and its services, controllers, directives, constants, filters, etc.
* A bootstrap file (e.g., main.ts) imports that main application module, and calls ``platformBrowserDynamic().bootstrapModule()`` on it.
