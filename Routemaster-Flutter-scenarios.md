Routemaster is trying to support all the scenarios from this [Flutter storyboard PDF](https://github.com/flutter/uxr/files/5953028/PUBLIC.Flutter.Navigator.API.Scenarios.-.Storyboards.pdf).

## Deep Linking - Path Parameters

Supported by providing `:name` in the path, this can then be read by the route from `pathParameters`:

```dart
'/feed/profile/:id': (route) => MaterialPage(
    child: ProfilePage(search: route.pathParameters['id']),
)
```

## Deep Linking - Query Parameters

Routes are provided by query string values from `queryParameters`:

e.g. from route `/search?query=hello+world`:
```dart
'/search': (route) => MaterialPage(
    child: SearchPage(query: queryParameters['query']), // query is 'hello world'
)
```

## Dynamic Linking

Supported by path parameters and dynamically generating routes on demand.

## Skipping Stacks

Supported by pushing any deep stack path.

If the current route is `/feed` and you call this:

```dart
Routemaster.of(context).pushNamed('profile/1/photo');
```

Then both the profile and photo pages are created and pushed.

## Validation (Login/Logout/Sign-up Routing)

The easiest way to do this is by swapping out the routing table based on the app's state. There's an example of this in the [example app](https://github.com/tomgilder/routemaster/blob/main/example/mobile_app/lib/main.dart). 

This could also be done using the route validation system:

```dart
'/feed/profile/:id': (info) {
  return Guard(
    validate: (info) {
      return info.pathParameters['id'] == '1' ||
          info.pathParameters['id'] == '2';
    },
    onValidationFailed: (rm, info) => rm.replaceNamed('/feed'),
    child: MaterialPage(
      child: ProfilePage(
        id: info.pathParameters['id'],
        message: info.queryParameters['message'],
      ),
    ),
  );
},
```

...but I think swapping the route stack is by far the best and easiest option.

## Nested Routing

This is easily supported via several tab pages, such as `CupertinoTabPage`:

```dart
'/': (_) => CupertinoTabPage(
      child: HomePage(),
      paths: [
        '/feed',
        '/search',
        '/notifications',
        '/settings',
      ],
    ),
```

See [HomePage](https://github.com/tomgilder/routemaster/blob/main/example/mobile_app/lib/pages/home_page.dart) from the example app of how pages can use this.

## Custom animations 

Supported by providing a custom `Page`. See `FancyAnimationPage` in [routes.dart](https://github.com/tomgilder/routemaster/blob/main/example/mobile_app/lib/routes.dart) for an example.