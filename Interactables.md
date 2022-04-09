## How to use ?

Create a new `Interactable`. You can pass custom actions in `onTap` and `onHover`. You also have to give it an identifier. Be careful, this identifier should be unique across your interactables !

Feel free to extend the `Interactable` class if you want more control over the default behavior. You have some examples already built in the library :

* [Door](https://github.com/Skyost/EscapeGameKit/blob/master/lib/src/game/room/interactables/door.dart) which allow you to go to another room.
* [Pickable object](https://github.com/Skyost/EscapeGameKit/blob/master/lib/src/game/room/interactables/pickable_object.dart) which allow you to add an item to the [inventory](https://github.com/Skyost/EscapeGameKit/wiki/Inventory).
* [Clue](https://github.com/Skyost/EscapeGameKit/blob/master/lib/src/game/room/interactables/clue.dart) which allow to display a clue to the player when found.

## How to render ?

Like for rooms, you can change an interactable render settings (asset, width, height, animation, ...) by passing a custom `InteractableRenderSettings` object. By default, the interactable image should be located in the `assets/interactables/id.png` folder (where `id` is your interactable identifier). Therefore, don't forget to add the directory `assets/interactables/` in your `pubspec.yaml` (see [example](https://github.com/Skyost/EscapeGameKit/blob/master/example/pubspec.yaml#L33)).

Interactables are rendered by default using the `InteractableWidget` widget. You can change this behavior by passing a custom `interactableWidgetBuilder` to your `RoomWidget` (see [Room > How to render ?](https://github.com/Skyost/EscapeGameKit/wiki/Rooms#how-to-render-)).