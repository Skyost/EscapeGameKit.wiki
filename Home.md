Welcome to the **EscapeGameKit** wiki ! You will find here how this library works and how to create your own escape game using it.

## The library

The library is mainly articulated around five concepts : [Game](https://github.com/Skyost/EscapeGameKit/wiki/Game), [Rooms](https://github.com/Skyost/EscapeGameKit/wiki/Rooms), [Interactables](https://github.com/Skyost/EscapeGameKit/wiki/Interactables), [Inventory](https://github.com/Skyost/EscapeGameKit/wiki/Inventory) and [Padlocks](https://github.com/Skyost/EscapeGameKit/wiki/Padlocks).

| Name         | Class          | Description                                                                                                                                     |
|--------------|----------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Game         | `EscapeGame`   | The main class of the plugin. It controls the displayed room and a lot of other things (inventory, countdown, currently displayed dialog, ...). |
| Room         | `Room`         | Rooms are intended for display, and usually contain some interactables.                                                                         |
| Interactable | `Interactable` | An interactable is something the player can interact with. Visible or not. Locked or not.                                                       |
| Inventory    | `Inventory`    | Contains some objects picked up by the player.                                                                                                  |
| Padlock      | `Padlock`      | Allow to block actions when locked. The user can unlock them by entering the correct code.                                                      |

<p align="center">
<img src="https://user-images.githubusercontent.com/3882599/162576122-a4a82806-b805-47c8-8068-4ad96e1bcb95.svg">
</p>

Those things are implemented in pure Dart, without any Flutter widget. It is then rendered using the Flutter material library (see [`EscapeGameWidget`](https://github.com/Skyost/EscapeGameKit/blob/master/lib/src/widgets/game.dart) for example).

## Example

You'll find an example in the [`example`](https://github.com/Skyost/EscapeGameKit/tree/master/example)
directory. It's a little escape game called _ERROR 1980_ that I've created for my students. I've translated
it into english, so that you can try it [here](https://skyost.github.io/EscapeGameKit/game.html).

| Name         | Example                                                                                                                             |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------|
| Game         | [`game.dart`](https://github.com/Skyost/EscapeGameKit/blob/master/example/lib/game/game.dart)                                       |
| Room         | [`bedroom.dart`](https://github.com/Skyost/EscapeGameKit/blob/master/example/lib/game/rooms/bedroom.dart)                           |
| Interactable | [`linving_room.dart` (line 118)](https://github.com/Skyost/EscapeGameKit/blob/master/example/lib/game/rooms/linving_room.dart#L118) |
| Padlock      | [`qr_padlock.dart`](https://github.com/Skyost/EscapeGameKit/blob/master/example/lib/game/padlocks/qr_padlock.dart)                  |
