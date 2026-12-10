# Broke and Quiet design notes

## Identity

A hijacked broadcast. The wallpapers are the broadcast, in green-screen green. The windows are the dark studio around it: a green as dark as the shadows in the pictures, with old phosphor text. Then something that does not belong to the channel breaks in, and it is signal red. It takes the cold rooms of Mr. Robot and the masked speaker of Panic Carefully and puts them on the same station.

## Materials and roles

| Material | Color | Role |
| --- | --- | --- |
| Dark studio | `#15231d` | Main ground |
| Off air | `#0d1713` | Opaque bar, menus, popups and lock |
| Backstage | `#1e3028` | Raised surfaces |
| Tape bleed | `#252b52` | Everything selected: text, menu rows, the current line |
| Phosphor | `#dfe6d6` | Main text |
| Static | `#86988e` | Comments and quiet text |
| Tally | `#ff574e` | The break-in: chosen row, focus, active window corner, cursor line number, loudest bars |
| Nixie | `#ffb6ae` | Numbers, constants |
| Test card | `#c4f2ae` | Strings, warnings, terminal yellow |
| Hijack | `#ea3a1f` | Errors, removed lines |
| On air | `#5fd68f` | Keywords, success, added lines |
| Scanline | `#b5d9cb` | Terminal cyan |
| White noise | `#f7f8ea` | Functions, bright text |
| Ghosting | `#96a4f4` | Small details only: terminal magenta, attributes |
| Backdrop | `#3fa17e` | Types, changed lines, terminal blue, quiet end of bars |
| Burn-in | `#a10910` | Terminal brown |

## Terminal colors

There are two big color families, as in the wallpapers: the studio and the break-in. The third is small. Old tape smears color sideways, so every red light in the wallpapers has a trace of deep blue beside it. That trace is the selection, and one light step of it is the terminal magenta. The proportions follow the pictures: mostly green, a little red, a trace of blue. Yellow is a pale test card and the alarm red is a harder, darker one. Red and green stay different for color-blind readers; the palest red and the palest green do not.

## Surfaces

Menus and the launcher are an LED sign in the dark. The chosen row has no border: its text lights up red on the deep blue of the tape. The bar is opaque and only its active item is red. The active window has a thin border that is red in one corner and fades into the studio green, the others a dark green one.

Nothing is translucent, and the window border is the only gradient. Nothing in the interface glows. The glow belongs to the wallpapers.

## Wallpapers

Nine real pictures from two productions, reduced to light and one mask, then colored with two ramps: studio green and signal red. The tape effect pulls a thin blue edge out of the red. Chromoth prints them all with the same 32 inks, a fine noise dither, and a little worn video tape.

Seven walls move. What moves is something the picture already has: the sun moves through the blinds, the speaker turns their head, fine rain runs down the window, a searchlight crosses the door. The still parts stay still.

Switching to a wall is somebody at a remote. They press 0, search for the next button, press it, and the new channel rolls in and locks. The search is as long as the way on a real remote: 8 sits right above 0 and comes fast, 1 and 3 take longest. The whole switch takes a little over two seconds. On the first wall the old computer then turns on and types its line, and stays on.

## Avoid

- Red on large surfaces of the interface, blue grounds, or a fourth color family.
- Lighter green window grounds. On those the greens in the text melt together; the ground stays near the darkest shadow in the wallpapers.
- Red for ordinary text. If half the screen is red, nothing is breaking in.
- Flicker over the whole screen while a wall is at rest. Static and rolling pictures belong to the intros only.
- Signal damage that bends faces, door frames or letters.
- Single words that only make sense in the right order. A sign shows a whole sentence.
