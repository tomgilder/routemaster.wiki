## How do I pop multiple pages?

It's a bit counterintuitive, but you push! If you're on route `/one/two/three` and want to pop back to `/one`, you can just call either `Routemaster.of(context).push('/one')` or `Routemaster.of(context).replace('/one')`, depending if you want the user to be able to go back on the web. There's no `popUntil` method.

## How do I remove the '#' from the URL?

Call `Routemaster.setPathUrlStrategy()` on startup, _before_ you call runApp():

```dart
void main() {
  Routemaster.setPathUrlStrategy();
  runApp(MyApp());
}
```