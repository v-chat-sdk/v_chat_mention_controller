# V Chat Mention Controller

A Flutter `TextEditingController` that detects active `@` queries, styles inserted mentions, and keeps each display name tied to a user ID. Supply the suggestions from your own app or service.

## Requirements

Version 3.0.0 requires Flutter 3.50 or newer and Dart `>=3.14.0 <4.0.0`. The controller uses Flutter widgets and works with Material, Cupertino, and custom input widgets. The bundled example uses [Material UI](https://pub.dev/packages/material_ui).

## Installation

```sh
flutter pub add v_chat_mention_controller
```

## Add mentions to an input

Keep the controller in your widget's state and call `dispose()` when that state is disposed. Attach it to a `TextField` or an `EditableText`.

```dart
import 'package:flutter/widgets.dart';
import 'package:v_chat_mention_controller/v_chat_mention_controller.dart';

final controller = VChatTextMentionController(
  debounce: 300,
  mentionStyle: const TextStyle(
    color: Color(0xFF2196F3),
    fontWeight: FontWeight.w700,
  ),
);
```

Set `controller.onSearch` to update the suggestion list. The callback receives an empty string after the user types `@`, the query without `@` as they type, and `null` when there is no active query. When the user selects a result, call `addMention` while the query is active.

```dart
controller.addMention(MentionData(id: 'alice', display: 'Alice'));
final message = controller.markupText;
```

The field displays `@Alice` while `markupText` stores `[@Alice:alice]`. The [example](example/) uses `flutter_parsed_text` to render the stored mention as a tappable name.

## Run the example

```sh
cd example
flutter pub get --no-example
flutter run -d web-server --web-hostname 127.0.0.1 --web-port 8080
```

Open the reported URL, type `@user`, select a suggestion, and send the message. The bundled Apple examples target iOS 15 and macOS 12.
