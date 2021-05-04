# Migration from 0.6.0 to 0.7.0
## RouteData path property
The path property on RouteData no longer returns the full path, including query string, to match Dart's Uri object. The full including query string is now available from the fullPath property.

### Old
```dart
routeData.path == '/route?query=string'
```

### New
```dart
routeData.path == '/route'
routeData.fullPath == '/route?query=string'
```

## Guards
`Builder` now takes a `builder` property instead of `child`. This is to make sure the `child` doesn't get built when the guard fails.

### Old
```dart
Guard(
    validate: (info, context) => canShowPage(),
    child: MaterialPage<void>(child: MyPage()),
)
```

### New
```dart
Guard(
    validate: (info, context) => canShowPage(),
    builder: () => MaterialPage<void>(child: MyPage()),
)
```