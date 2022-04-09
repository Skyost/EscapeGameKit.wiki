## How to use ?

Create a new `Room` instance and pass your [interactables](https://github.com/Skyost/EscapeGameKit/wiki/Interactables). You also have to give it an identifier. Be careful, this identifier should be unique across your rooms !

## How to render ?

You can change a room render settings (asset, width, height, ...) by passing a custom `RenderSettings` object. By default, the room background should be located in the `assets/backgrounds/id.png` folder (where `id` is your room identifier). Therefore, don't forget to add the directory `assets/backgrounds/` in your `pubspec.yaml` (see [example](https://github.com/Skyost/EscapeGameKit/blob/master/example/pubspec.yaml#L33)).

Rooms are rendered by default using the `RoomWidget` widget. You can change this behavior by passing a custom `roomWidgetBuilder` to your `EscapeGameWidget`.

## Example

```dart
Room myRoom = Room(
  id: 'room-1',
  interactables: [
    myFirstInteractable,
    mySecondInteractable,
    // ...
  ],
);

EscapeGame escapeGame = EscapeGame(
  rooms: [
    myRoom,
    // ...
  ],
);
```