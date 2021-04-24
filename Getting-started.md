Routemaster maps paths (URLs) to pages using a declarative routing map.

Here's a very simple example of a routing map:

```dart
final routeMap = RouteMap(
  routes: {
    '/': (routeData) => MaterialPage(child: PageOne()),
    '/two': (routeData) => MaterialPage(child: PageTwo()),
  },
);
```

This sets the root path of `'/'` to a `MaterialPage` with the child of `PageOne`. This is the default page shown when your app starts.

Here's how you pass the map on a `MaterialApp` on app startup: 

```dart
void main() {
  runApp(
    MaterialApp.router(
      routerDelegate: RoutemasterDelegate(routesBuilder: (context) => routeMap),
      routeInformationParser: const RoutemasterParser(),
    ),
  );
}
```

Now, here's the first page of the app:

```dart
class PageOne extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Page one')),
      body: ElevatedButton(
        onPressed: () => Routemaster.of(context).push('two'),
        child: Text('Push page two'),
      ),
    );
  }
}
```

This shows the core of how to navigate, by calling `Routemaster.of(context).push('path')`.

You either push a relative or absolute URL, similar to links in HTML. If the current route is `/foo`:

* Calling `.push('bar')` will navigate to `/foo/bar`.
* Calling `.push('/root')` (note the initial slash) will navigate to `/root`.

When running on the web, you might want to stop the user going back to the previous page. You can do this by calling `Routemaster.of(context).replace('path')`. 

# Parameters

There are two maps you can access to get path data: `queryParameters` for the query string, and `pathParameters` for the path itself.

## Query parameters

You can get any query string parameters from the `queryParameters` map:

```dart
'/search': (routeData) => MaterialPage(
    child: SearchPage(
        searchQuery: routeData.queryParameters['query'],
    ),
)
```

Navigating to `/search?query=hello` will pass 'hello' to `SearchPage`.

## Path parameters

You can use path parameters for dynamic paths. With this route map:

```dart
'/product/:id': (routeData) => MaterialPage(
    child: ProductPage(
        productId: routeData.pathParameters['id'],
    ),
)
```

Navigating to `/product/123` will pass '123' to `ProductPage`.