# RoomInteractable: a base type for Hotspot, Object and Character

- **Issue:** https://github.com/adventuregamestudio/ags/issues/1228
- **Author:** @edmundito
- **Target branch:** `ags4`

Still under discussion. See the open questions below.

## Problem

Script has no type that means "a hotspot, object or character". Code that handles
whatever is under the cursor needs a separate path for each type, or has to track
type and ID pairs.

I ran into this while working towards two features I'd like the engine to have: a
list of everything the player can interact with in a room, and keyboard/gamepad
navigation between those things. Today they exist only as script modules, which need
separate code for each type. The room list module also has to sample `GetAtRoomXY`
over a grid of pixels.

Without a shared type, a built-in version would pass the same awkwardness on to
its own script API. The [ArrowSelect](https://github.com/ericoporto/arrowselect) and
my own private modules to determine what's interactable in the room are examples of this issue.

## Prior issues

- [#1228](https://github.com/adventuregamestudio/ags/issues/1228) proposes parent
  classes for game objects in general. This spec covers only one part: things with
  a script name, an ID and interactions. In
  [May 2025](https://github.com/adventuregamestudio/ags/issues/1228#issuecomment-2848855733)
  @ivan-mogilko suggested separating that hierarchy from the graphic one, but also
  said it was far too late for 4.0, needs careful planning, and should be done in one
  batch. This is a much smaller change, and 4.0 has gained `Anything` since then. See
  question 1.
- An [earlier comment](https://github.com/adventuregamestudio/ags/issues/1228#issuecomment-1109230598)
  there has nearly the same example as the one below: get whatever is at a screen
  position, then call `RunInteraction` on it.
- [#2665](https://github.com/adventuregamestudio/ags/pull/2665) and
  [#2693](https://github.com/adventuregamestudio/ags/pull/2693) added the dynamic cast
  (`as`), and [#3015](https://github.com/adventuregamestudio/ags/pull/3015)
  added `Anything` as the parent of all managed structs. This builds on both.

## Proposal

1. Add a built-in `RoomInteractable` struct. `Hotspot`, `Object` and `Character` extend
   it, the same way `Button` and `Label` extend `GUIControl`.
2. Move the members that are declared identically on all three types to it.
   Everything else stays where it is.
3. Add `Type` and `IsInteractable`. `IsInteractable` is true when the thing is enabled,
   visible and clickable, so the mouse can hit it if nothing is in front. Mouse
   hit-testing uses the same checks.
4. Add lookups to `Room` that return whatever the mouse would hit, or null.
   The screen version also returns null when a GUI is in the way.
5. Get back to the specific type with `as`, which gives null if the type is wrong.

### The struct

```ags
builtin managed struct RoomInteractable {
  // New
  /// eLocationHotspot, eLocationObject or eLocationCharacter.
  readonly import attribute LocationType Type;
  /// True if this is enabled, visible and clickable right now.
  readonly import attribute bool IsInteractable;

  // Moved from Hotspot, Object and Character
  readonly import attribute int ID;
  readonly import attribute String ScriptName;
  import attribute String DisplayName;
  import int    GetProperty(const string property);
  import String GetTextProperty(const string property);
  import bool   SetProperty(const string property, int value);
  import bool   SetTextProperty(const string property, const string value);
  import bool   IsInteractionAvailable(CursorMode);
  import void   RunInteraction(CursorMode);
};
```

`ID` keeps its current meaning: the index into `hotspot[]`, `object[]` or
`character[]`. `IsInteractable` is always false for hotspot 0. A character is global, but
is only interactable while it is in the current room. `Type` is never `eLocationNothing`
or `eLocationInvItem`.

### Inheritance

```
Anything
  RoomInteractable
    Hotspot
    Object
    Character
```

```ags
builtin managed struct Hotspot   extends RoomInteractable { /* hotspot-only members */ };
builtin managed struct Object    extends RoomInteractable { /* object-only members */ };
builtin managed struct Character extends RoomInteractable { /* character-only members */ };
```

### Lookups

```ags
builtin struct Room {
  // ... existing members ...
  import static RoomInteractable* GetInteractableAtScreenXY(int x, int y);
  import static RoomInteractable* GetInteractableAtRoomXY(int x, int y);
};
```

They are on `Room` because each of the three types already has its own
`GetAtScreenXY` and `GetAtRoomXY`, with different return types.

### Example

```ags
RoomInteractable* i = Room.GetInteractableAtScreenXY(mouse.x, mouse.y);
if (i != null) {
  i.RunInteraction(eModeLookat);
  Character* c = i as Character;
  if (c != null) c.FaceCharacter(player);
}
```

## Compatibility

- **Scripts:** existing calls such as `hotspot[3].RunInteraction(eModeLookat)` keep
  working. A script that already defines its own `RoomInteractable` would have to rename it.
- **Plugins and compiled scripts:** existing function names such as
  `Hotspot::RunInteraction^1` stay registered.
- **Projects and saved games:** no format changes.
- **Room changes:** a `Hotspot*` or `Object*` kept across a room change still refers
  to whatever has that ID in the new room, while a `Character*` stays the same
  character. `RoomInteractable*` behaves like whichever type it holds. This doesn't fix
  that or make it worse.

## Alternatives

A separate wrapper type, returned by the lookups and holding a type and ID, would
leave the existing types alone. But there would be no shared members, and two
different handles for the same thing.

Another option is to split the type in two, with `DisplayName` and the interaction
functions in a parent that `InventoryItem` could extend as well. Code that handles room
things and inventory items together, such as a verb coin, could then use one type. But
the extra level would serve only `InventoryItem`, and the lookups never return items. It
could be added later without scripts having to change.

## Out of scope

- Shared graphics or transform types.
- `Region`. It reacts to characters standing or walking on it, not to clicks, and its
  `RunInteraction` takes an event number instead of a `CursorMode`. The numbers mean
  different things: 1 is `eModeLookat`, but "walks onto" for a region. Adding
  `IsInteractionAvailable` to it would be a separate change.
- `GUI` and `GUIControl`. They are on the screen rather than in the room, and handle
  clicks through their own events. They have no `RunInteraction`.
- `InventoryItem`. It has interactions, but it isn't something seen in the room like a
  hotspot, object or character. What it shares beyond the general members in question 1
  is mainly the interaction functions. `GetInteractableAtScreenXY` therefore never
  returns an item, unlike `GetLocationType`: an item under the cursor is in an
  inventory window, which is part of a GUI, so the result is null. Its
  `IsInteractionAvailable` should return `bool` instead of `int`, like the others, but
  that is a separate small change.
- The room list and navigation described above. Those would be separate proposals.

## Open questions

1. How much of the hierarchy should this step include, and is it acceptable in 4.0?
   - **a.** Only `RoomInteractable`, as proposed above.
   - **b.** `RoomInteractable` and a `GameEntity` parent, as shown below.
   - **c.** Nothing yet. Do the whole hierarchy, including graphics, in one batch later.

   `GameEntity` would hold the members that aren't only about interaction: `ID`,
   `ScriptName` and the custom property functions. `Region`, `WalkableArea`,
   `InventoryItem`, `Dialog`, `GUI`, `GUIControl` and `AudioClip` have them too.
   `Walkbehind` has only `ID` and `ScriptName`, so it is left out. The name comes from
   @ivan-mogilko's experimental branch.

   ```ags
   builtin managed struct GameEntity {
     readonly import attribute int ID;
     readonly import attribute String ScriptName;
     import int    GetProperty(const string property);
     import String GetTextProperty(const string property);
     import bool   SetProperty(const string property, int value);
     import bool   SetTextProperty(const string property, const string value);
   };

   builtin managed struct RoomInteractable extends GameEntity {
     readonly import attribute LocationType Type;
     readonly import attribute bool IsInteractable;
     import attribute String DisplayName;
     import bool   IsInteractionAvailable(CursorMode);
     import void   RunInteraction(CursorMode);
   };
   ```

   ```
   Anything
     GameEntity
       RoomInteractable
         Hotspot
         Object
         Character
       Region
       WalkableArea
       InventoryItem
       Dialog
       GUI
       GUIControl
       AudioClip
   ```

   I prefer a, to keep this step small, with `GameEntity` added later. Scripts wouldn't
   need to change then, but the engine would have to keep the
   `RoomInteractable::GetProperty` names registered for scripts that are already
   compiled.
2. Is `RoomInteractable` a good name? It means something in the room that the player can
   use a cursor mode on. Plain `Interactable` would be misleading, because inventory
   items have interactions too, and `eHit_Interactable` also covers GUIs, inventory items
   and regions. `RoomEntity` would also describe regions and walkable areas, `RoomObject`
   is easily confused with `Object`, and `Location` matches `LocationType` but sounds
   like a place.
3. Is the dispatch described below acceptable until there is a common C++ parent?
4. Is `LocationType` right for `Type`? It is what `GetLocationType` returns, so existing
   checks carry over, but its name doesn't match and two of its values never apply.
   Renaming it would affect `GetLocationType` and existing scripts. Or should `Type` be
   left out, since `as` already gives the type?

## Implementation notes

Hotspots, objects and characters have no common C++ parent in the engine. Hotspot
and Object script handles are small reference objects (`ScriptObjectRef`), while
Character is exported directly.

**Dispatch.** Find the real type with `ccGetObjectManager(obj)`, as `Anything.TypeName`
and `SCMD_DYNAMICCAST` already do, then call the existing function for that type. A
common C++ parent would be cleaner in the long term, but first needs data and runtime
classes separated. Switching to it later wouldn't change the script API.

**Compiler.** To check first: calling a base member through `Hotspot*`, converting
`Hotspot*` to `RoomInteractable*`, and RTTI listing `RoomInteractable` as the parent. Any gap
is fixed in its own commit.

**Suggested order**

1. Engine: share the "is it interactable" checks between the existing hit-tests.
2. Compiler: only if the check above finds a gap.
3. Engine: add the dispatch.
4. Script API: add `RoomInteractable` and the `Room` functions.
5. Editor: declare them in `agsdefns.sh`.
6. Manual pages.

## Testing

- Compiler tests for the conversion to the base type, the `as` cast, and calls to
  inherited members.
- In a test game: `GetInteractableAtScreenXY` agrees with `GetLocationType` over a
  hotspot, an object, a character, empty space and a GUI. Over an item in an inventory
  window it returns null.
- Disabling a hotspot, or making an object not clickable, changes `IsInteractable`
  immediately.
- Existing scripts, and a plugin that imports the old names, still work.
