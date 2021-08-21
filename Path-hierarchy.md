Path hierarchy affects where page are displayed. The best example of this is with dialogs and tabs.

Here is a routing table with two tabs, and a two dialog routes:

```dart
'/tabs': (_) => CupertinoTabPage(
          child: HomePage(),
          paths: ['/tabs/feed', '/tabs/settings'],
        ),
'/tabs/feed': (_) => MaterialPage(child: FeedPage()),
'/tabs/settings': (_) => MaterialPage(child: SettingsPage()),

// Dialog route one
'/tabs/dialog': (_) => DialogPage(),

// Dialog route two
'/tabs/feed/dialog': (_) => DialogPage(),
```

When showing `/tabs/feed/dialog`, the dialog will be inserted _between_ the tab and feed pages.

It will cover the feed page, but not the tab bar:

<img width="293" alt="Screenshot%202021-08-21%20at%2011 30 44" src="https://user-images.githubusercontent.com/756862/130316025-f57cbd79-c6f4-42f1-9001-636029fd0aa3.png">

If you want to show the dialog over the tab bar too, you need to use `/tabs/dialog`:

<img width="273" alt="Screenshot%202021-08-21%20at%2011 30 17" src="https://user-images.githubusercontent.com/756862/130316056-ca2aef97-140e-4a71-a5c9-557c256dbeab.png">
