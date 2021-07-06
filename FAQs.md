## Why isn't my page content changing?

You might need to add a key to a page for Flutter to detect a page has changed:

```dart
MaterialPage(key: ValueKey('id1'), child: MyPage())
MaterialPage(key: ValueKey('id2'), child: MyPage())
```

Also, all pages must be specifically rebuilt if some state changes. Don't rely on a parent page rebuilding, make sure every page that gets state properly depends on it.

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

## How do I make hero animations work?

Hero animations will work automatically on the top-level navigator (assuming you're using `MaterialApp` or `CupertinoApp`).

For any child navigators, you'll need to wrap `PageStackNavigator` in a `HeroControllerScope`, like this:

```dart
HeroControllerScope(
  controller: MaterialApp.createMaterialHeroController(),
  child: PageStackNavigator(
    stack: pageStack,
  )
)
```