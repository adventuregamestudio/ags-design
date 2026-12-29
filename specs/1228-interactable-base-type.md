# Interactable: a base type for Hotspot, Object and Character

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

1. Add a built-in `Interactable` struct. `Hotspot`, `Object` and `Character` extend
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
builtin managed struct Interactable {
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
`character[]`. `IsInteractable` is always false for hotspot 0, and for a
character in another room.

### Inheritance

```
Anything
  Interactable
    Hotspot
    Object
    Character
```

```ags
builtin managed struct Hotspot   extends Interactable { /* hotspot-only members */ };
builtin managed struct Object    extends Interactable { /* object-only members */ };
builtin managed struct Character extends Interactable { /* character-only members */ };
```

### Lookups

```ags
builtin struct Room {
  // ... existing members ...
  import static Interactable* GetInteractableAtScreenXY(int x, int y);
  import static Interactable* GetInteractableAtRoomXY(int x, int y);
};
```

They are on `Room` because each of the three types already has its own
`GetAtScreenXY` and `GetAtRoomXY`, with different return types.

### Example

```ags
Interactable* i = Room.GetInteractableAtScreenXY(mouse.x, mouse.y);
if (i != null) {
  i.RunInteraction(eModeLookat);
  Character* c = i as Character;
  if (c != null) c.FaceCharacter(player);
}
```

## Compatibility

- **Scripts:** existing calls such as `hotspot[3].RunInteraction(eModeLookat)` keep
  working. A script that already defines its own `Interactable` would have to rename it.
- **Plugins and compiled scripts:** existing function names such as
  `Hotspot::RunInteraction^1` stay registered.
- **Projects and saved games:** no format changes.
- **Room changes:** a `Hotspot*` or `Object*` kept across a room change still refers
  to whatever has that ID in the new room. `Interactable*` behaves the same way.
  This doesn't fix that or make it worse.

## Alternatives

A separate wrapper type, returned by the lookups and holding a type and ID, would
leave the existing types alone. But there would be no shared members, and two
different handles for the same thing.

## Out of scope

- Shared graphics or transform types.
- `Region`. It reacts to characters standing or walking on it, not to clicks, and its
  `RunInteraction` takes an event number instead of a `CursorMode`.
- `GUI` and `GUIControl`. They are on the screen rather than in the room, and handle
  clicks through their own events. They have no `RunInteraction`.
- `InventoryItem`. It is shown in an inventory window, so it has no position in the
  room. It is close to fitting, though: it has all the shared members, and only
  `IsInteractionAvailable` is declared differently (`int` instead of `bool`). See
  question 4.
- The room list and navigation described above. Those would be separate proposals.

## Open questions

1. Is this narrow part acceptable as a first step, and in 4.0? Or should the whole
   hierarchy be done in one batch later?
2. Is `Interactable` a good name? It matches `eHit_Interactable`. A broader parent
   could still go above it later (see question 5).
3. Is the dispatch described below acceptable until there is a common C++ parent?
4. Should `InventoryItem` be an `Interactable` too? If so, is `IsInteractable` always
   true for an item, or only when the player has it? And should
   `GetInteractableAtScreenXY` return the item under the cursor, as `GetLocationType`
   does? That last part is best decided now, because returning items later would change
   how existing scripts behave.
5. Should there be a parent above `Interactable` for `ID`, `ScriptName` and the custom
   property functions? They aren't only about interaction: `Region`, `WalkableArea`,
   `InventoryItem`, `GUI`, `GUIControl` and `AudioClip` have them too. For example,
   using the name `GameEntity` from @ivan-mogilko's experimental branch:

   ```
   Anything
     GameEntity          ID, ScriptName, Get/SetProperty, Get/SetTextProperty
       Interactable      Type, IsInteractable, DisplayName,
         Hotspot         IsInteractionAvailable, RunInteraction
         Object
         Character
       Region, WalkableArea, InventoryItem, GUI, GUIControl, AudioClip
   ```

   I would add it later, to keep this step small. Scripts wouldn't need to change, but
   the engine would have to keep the `Interactable::GetProperty` names registered for
   scripts that are already compiled. Is that fine, or should it be part of this change?

## Implementation notes

Hotspots, objects and characters have no common C++ parent in the engine. Hotspot
and Object script handles are small reference objects (`ScriptObjectRef`), while
Character is exported directly.

**Dispatch.** Find the real type with `ccGetObjectManager(obj)`, as `Anything.TypeName`
and `SCMD_DYNAMICCAST` already do, then call the existing function for that type. A
common C++ parent would be cleaner in the long term, but first needs data and runtime
classes separated. Switching to it later wouldn't change the script API.

**Compiler.** To check first: calling a base member through `Hotspot*`, converting
`Hotspot*` to `Interactable*`, and RTTI listing `Interactable` as the parent. Any gap
is fixed in its own commit.

**Suggested order**

1. Engine: share the "is it interactable" checks between the existing hit-tests.
2. Compiler: only if the check above finds a gap.
3. Engine: add the dispatch.
4. Script API: add `Interactable` and the `Room` functions.
5. Editor: declare them in `agsdefns.sh`.
6. Manual pages.

## Testing

- Compiler tests for the conversion to the base type, the `as` cast, and calls to
  inherited members.
- In a test game: `GetInteractableAtScreenXY` agrees with `GetLocationType` over a
  hotspot, an object, a character, empty space and a GUI.
- Disabling a hotspot, or making an object not clickable, changes `IsInteractable`
  immediately.
- Existing scripts, and a plugin that imports the old names, still work.
