## How to use ?

You only have to pass an `Inventory` object to the `inventory` parameter of the `EscapeGame` class constructor.

## Objects

`EscapeGameObject` are immutable items that can be added to the player inventory. Just call `Inventory.addObject(object)` to add an object to an inventory and `Inventory.removeObject(object)` to remove an object from an inventory.

## How to render ?

Like for rooms, you can change the inventory render settings by passing a custom `PositionedRenderSettings` object. Same for objects, they are rendered in the inventory using their property `inventoryRenderSettings` (which is a `RenderSettings` object). By default, the object asset should be `assets/objects/id.png` (where `id` is your object identifier). Therefore, don't forget to add the directory `assets/objects/` in your `pubspec.yaml` (see [example](https://github.com/Skyost/EscapeGameKit/blob/master/example/pubspec.yaml#L33)).


The inventory is rendered by default using the `InventoryButton` widget. You can change this behavior by passing a custom `inventoryWidgetBuilder` to your `EscapeGameWidget`.

## Example

```dart
EscapeGame escapeGame = EscapeGame(
  // ...
  inventory: Inventory(title: 'Objects found'),
);

// Later...
escapeGame.addObject(const EscapeGameObject(
  id: 'my-object',
  name: 'My object',
  inventoryRenderSettings: const RenderSettings(
    asset: 'assets/interactables/my-object.svg',
    height: 20,
  ),
));
```