# Mention Controller Example

This demo pairs the local controller with Material UI, a list of sample users, and a message preview that renders saved mention IDs.

```sh
flutter pub get --no-example
flutter run -d web-server --web-hostname 127.0.0.1 --web-port 8080
```

Type `@user` into the **Message** field. Select a user and press **Send**. Tap the rendered mention to see its user ID. The demo searches an in-memory user list.
