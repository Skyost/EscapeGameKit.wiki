## How to use ?

Create a new `Interactable` instance. You can pass custom actions using the `onTap` and `onHover` parameters. You also have to give it an identifier. Be careful, this identifier should be unique across your interactables !

Feel free to extend the `Interactable` class if you want more control over the default behavior. You have some examples already built in the library :

* `Door` which allow you to go to another room.
* `PickableObject` which allow you to add an item to the [inventory](https://github.com/Skyost/EscapeGameKit/wiki/Inventory) when tapped.
* `Clue` which allow to display a clue to the player when found.

## How to render ?

Like for rooms, you can change an interactable render settings (asset, width, height, animation, ...) by passing a custom `InteractableRenderSettings` object. By default, the interactable image should be `assets/interactables/id.png` (where `id` is your interactable identifier). Therefore, don't forget to add the directory `assets/interactables/` in your `pubspec.yaml` (see [example](https://github.com/Skyost/EscapeGameKit/blob/master/example/pubspec.yaml#L33)). If the asset can't be found, then the interactable will be invisible.

Interactables are rendered by default using the `InteractableWidget` widget. You can change this behavior by passing a custom `interactableWidgetBuilder` to your `RoomWidget` (see [Room > How to render ?](https://github.com/Skyost/EscapeGameKit/wiki/Rooms#how-to-render-)).

## Example

```dart
Interactable(
  id: 'my-tooltip':
  renderSettings: InteractableRenderSettings(
    top: 50,
    left: 50,
    height: 200,
    width: 200,
  ),
  onHover: (escapeGame) => const ActionResult.success(object: InteractableTooltip(text: 'Is this a tooltip ?')),
);
```