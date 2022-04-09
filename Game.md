## How to use ?

Create a new `EscapeGame` instance and pass your [rooms](https://github.com/Skyost/EscapeGameKit/wiki/Rooms) as well as your [inventory](https://github.com/Skyost/EscapeGameKit/wiki/Inventory). You can also set up a countdown.
It's possible to extend this class for a cleaner code (and for more control).

As it doesn't have anything to do with Flutter widgets, you can perfectly create it (and use it) before the `runApp` method.

Call `EscapeGame.start()` to start the game and `EscapeGame.stop()` to finish it. You can change the current room by calling `EscapeGame.goToRoom(roomId)`.

## How to render ?

Use the `EscapeGameWidget` widget and pass your `EscapeGame` instance. You have a lot of customization options, feel free to explore them !

## Example

```dart
EscapeGame escapeGame = EscapeGame(
  rooms: [
    myFirstRoom,
    mySecondRoom,
    // ...
  ],
);
```