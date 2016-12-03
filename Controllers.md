In Angular 2, you no longer create a controller function.  Instead you create a component class.

## Angular 1.x Controller

```javascript
function MovieListCtrl(movieService) {
}
```

## Angular 2.x Component

```typescript
export class MovieListComponent {
}
```


## References
* https://angular.io/docs/ts/latest/cookbook/a1-a2-quick-reference.html  (See controller function)

## Related
* [Components](components)