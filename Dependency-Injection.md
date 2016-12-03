Dependency injection is wired into the Angular framework and used everywhere.
* The injector is the main mechanism.
* An injector maintains a container of service instances that it created.
* An injector can create a new service instance from a provider.
* A provider is a recipe for creating a service.
* Register providers with injectors.

## DI in Controllers
In Angular 2, you pass in dependencies as arguments to the component class constructor. 

```typescript
constructor(movieService: MovieService) {
}
```

This example injects a MovieService. The first parameter's TypeScript type tells Angular what to inject, even after minification.


## Why Dependency Injection

Take the example below:

```javascript
export class Car {
  public engine: Engine;
  public tires: Tires;
  public description = 'No DI';
  constructor() {
    this.engine = new Engine();
    this.tires = new Tires();
  }
  // Method using the engine and tires
  drive() {
    return `${this.description} car with ` +
      `${this.engine.cylinders} cylinders and ${this.tires.make} tires.`;
  }
}

```

Our Car needs an engine and tires. Instead of asking for them, the Car constructor instantiates its own copies from the very specific classes Engine and Tires.


Problems:

* What if the Engine class evolves and its constructor requires a parameter? Our Car is broken and stays broken until we rewrite it along the lines of this.engine = new Engine(theNewParameter). 
* What if we want to put a different brand of tires on our Car? Too bad. We're locked into whatever brand the Tires class creates. That makes our Car inflexible.
* Right now each new car gets its own engine. It can't share an engine with other cars. While that makes sense for an automobile engine, we can think of other dependencies that should be shared, such as the onboard wireless connection to the manufacturer's service center. Our Car lacks the flexibility to share services that have been created previously for other consumers.
* When we write tests for our Car we're at the mercy of its hidden dependencies. Is it even possible to create a new Engine in a test environment? What does Engine itself depend upon? What does that dependency depend on? Will a new instance of Engine make an asynchronous call to the server? We certainly don't want that going on during our tests.
* What if our Car should flash a warning signal when tire pressure is low? How do we confirm that it actually does flash a warning if we can't swap in low-pressure tires during the test?  We have no control over the car's hidden dependencies. When we can't control the dependencies, a class becomes difficult to test.

How can we make Car more robust, flexible, and testable?

That's super easy. We change our Car constructor to a version with DI:

```javascript
public description = 'DI';

constructor(public engine: Engine, public tires: Tires) { }

```

## References
* https://angular.io/docs/ts/latest/guide/architecture.html
* https://angular.io/docs/ts/latest/cookbook/a1-a2-quick-reference.html