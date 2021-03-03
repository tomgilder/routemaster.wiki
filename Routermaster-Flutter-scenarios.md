Routemaster is trying to support all the scenarios from this [Flutter storyboard PDF](https://github.com/flutter/uxr/files/5953028/PUBLIC.Flutter.Navigator.API.Scenarios.-.Storyboards.pdf).

## Deep Linking - Path Parameters

Supported by providing `:name` in the path, this can then be read by the route from `pathParameters`:

```
WidgetRoute(
    '/feed/profile/:id',
    (info) => ProfilePage(id: info.pathParameters['id']),
)
```

## Deep Linking - Query Parameters

Routes are provided by query string values from `queryParameters`:

```
WidgetRoute(
    '/search?text=hello',
    (info) => ProfilePage(id: info.queryParameters['hello']),
)
```

## Dynamic Linking

Supported by path parameters and dynamically generating routes on demand.

## Skipping Stacks

Supported by pushing any deep stack path.

If the current route is `/feed` and you call this:

`Routemaster.of(context).pushNamed('profile/1/photo')`

Then both the profile and photo pages are created and pushed.

## Validation (Login/Logout/Sign-up Routing)

The easiest way to do this is by swapping out the routing table based on the app's state. There's an example of this in the [example app](https://github.com/tomgilder/routemaster/blob/main/example/mobile_app/lib/main.dart). 

This could also be done using the route validation system:

```
WidgetRoute(
  '/home',
  (info) => HomePage();
  validate: (info) => state.isUserLoggedIn,
  onValidationFailed: (rm, info) {
    rm.replaceNamed('/login');
  },
),
```

...but I think swapping the route stack is by far the best and easiest option.

## Nested Routing

This is easily supported via the `TabRoute` type:

```
TabRoute(
    '/',
    (_, tabRoute) => HomePage(tabRoute: tabRoute),
    paths: [
      '/feed',
      '/search',
      '/notifications',
      '/settings',
    ],
)
```

See [HomePage](https://github.com/tomgilder/routemaster/blob/main/example/mobile_app/lib/pages/home_page.dart) from the example app of how pages can use this.

## Custom animations 

Supported by providing a custom `Page`. See `FancyAnimationPage` in [routes.dart](https://github.com/tomgilder/routemaster/blob/main/example/mobile_app/lib/routes.dart) for an example.