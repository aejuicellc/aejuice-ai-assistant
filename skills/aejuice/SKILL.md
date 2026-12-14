---
name: aejuice
description: Find, import, download and edit AEJuice animations, transitions, titles, effects and sound effects in After Effects, Premiere Pro or the AEJuice Standalone app through AEJuice Pack Manager, run AEJuice AI tools (dubbing, noise removal, volume, AI music and sound effects) and change Pack Manager settings. Use when the user asks to find, add, import or download AEJuice items, edit an imported item (text, font, colors), dub, clean or generate audio, or customize Pack Manager ("add a glitch transition", "import 3 lower thirds", "make the title say Hello in red", "dub this to Spanish", "remove the background noise", "make 30 seconds of lofi music", "download the whole pack", "hide trending").
---

# AEJuice Pack Manager

Works through the `aejuice` MCP tools. Pack Manager must be open (After Effects: Window > AEJuice Pack Manager 4,
Premiere Pro: Window > Extensions > AEJuice Pack Manager 4, or the AEJuice Pack Manager Standalone app).

## Tools

- `status` - which apps have Pack Manager open and whether the user is signed in. Call first
- `search_items {query, limit}` - search the whole library by description; returns pack, item, preview video, owned
- `list_owned_packs` - packs the user can use (purchased and free)
- `import_items {pack, items, host}` - import into the open comp / sequence; downloads the pack first if needed
- `import_status` - whether the import is still running
- `download_pack {pack}` + `download_status {pack}` - download a whole owned pack (state, percent)
- `get_item_controls` / `set_item_controls {changes}` - read and change the selected item: text, font, colors
  `[r,g,b]` 0-1, sliders, checkboxes. Matched by control name
- `get_settings` / `update_settings {packManager, advanced}` - Pack Manager settings
- `list_ai_tools` / `run_ai_tool {tool, settings}` - AEJuice AI tools: AI Dubbing, Remove Noise, Normalize Volume,
  AI Music, AI Sound Effects in After Effects; AI Dubbing, Auto Captions and Audio Visualizer in the Standalone app

`host`: `ae`, `ppro` or `standalone`. Leave it empty when only one app is open.

## How to work

1. `status`. Nothing open: tell the user how to open Pack Manager (above) and stop. Not signed in: ask them to sign in
   inside Pack Manager (Account)
2. Turn the request into 1-3 short search phrases ("glitch transition", "neon title", "fire overlay") and run
   `search_items` for each
3. Prefer items where `owned` is true. Show the user 3-5 options with pack, item and the preview link, then import
   what they pick. If they already named exact items, import directly
4. `import_items` with names exactly as `search_items` returned them. In After Effects the item lands in the active
   comp at the playhead; in Premiere Pro in the active sequence
5. Item not owned: say which pack it is in and that it can be bought at https://aejuice.com/all-access/ - never
   claim it was imported

## Editing an imported item

After `import_items`, wait until `import_status` says `running: false`; the new item is selected. `get_item_controls`,
then `set_item_controls` with the control names it returned. Change only what the user asked. Something else selected:
ask the user to select the item's layer (After Effects) or clip (Premiere Pro)

## AI tools

`list_ai_tools` first, then `run_ai_tool` with the settings it lists - the list depends on the app.
- After Effects: the tools work on the selected layers, or the whole work area when nothing is selected - the audio is
  already in the comp, never ask the user for a file unless they mention one
- Standalone app (no Adobe needed): AI Dubbing and Auto Captions of a file, pass its full path as `settings.file`.
  Auto Captions makes an SRT, and for videos a new video with the captions burned in. Audio Visualizer takes
  `settings.image` and `settings.audio` and makes a music video with moving bars. The result is
  saved and revealed, or added to EffectCraft / FilmCraft when Pack Manager is set to them. Path unknown: ask for it

They spend the user's AEJuice AI credits: for long jobs (dubbing over 5 minutes) say the
cost first. Dubbing takes about as long as the audio. Two languages = two `run_ai_tool` calls. Target language unknown:
ask before dubbing

## Settings

`get_settings` first, change only keys it returned. `packManager` keys: `Show*` toggle parts of the interface,
`EditAfterImport` 0 Smart, 1 Quick edit, 2 Edit window, 3 Nothing. Interface changes show after Pack Manager is reopened -
tell the user

## Notes

- Imports run one after another; several items from one pack go in one `import_items` call
- A pack that is not downloaded yet is downloaded first, so the first import from a pack can take a while
- Buying is not possible through these tools
