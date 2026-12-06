# Wardrobe Time Capsule - Forever

A photo album of your looks from level 1 to 60, replayed on your character model.

## Open

`/looks` or `/wtc`, the minimap icon, or a key (album footer, or Esc > Options > AddOns).

## Use

- **Save this look**: equipped items, transmog, level, date and place. Add a title and caption.
- `/looks save`: save without opening the album.
- **Save a look on each level up**: on for new characters, per character.
- Level-range filters, Previous / Next; drag the model to turn, wheel to zoom, **Fit** resets.
- **Show real gear** / **Show transmog**: the items under the look, or the look.
- **Remove**: click twice within 3 s.
- **Styles**: Current, Character Sheet, Adventurer's Tome, Scrapbook. **Skin lab**: ten skins, Set A / Set B.

Saved looks are equipment snapshots, not screenshots. Face and body use your current character. Looks saved before 1.0.5 have no transmog.

## Commands

| Command | |
|---|---|
| `/looks` | Album |
| `/looks save` | Save this look |
| `/wtc debug` | Transmog readings (written on /reload) |

## Data

`WardrobeTimeCapsuleDB.forever`, account-wide, one album per character.

## Test

From the client root, `lua5.1 Interface/AddOns/WardrobeTimeCapsule/tests/Behavior.lua`.

## Changes

- 1.3.3: a new album takes level-up saving from the last choice made on any character.
- 1.3.2: a failed save keeps its range; Remove confirm timer fix; lighter pet preview events; "1 memory".

[Details](docs/DETAILS.md)
