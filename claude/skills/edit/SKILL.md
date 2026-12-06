---
name: edit
description: Edit the user's video in the editing style of a reel from Comma's library (captions, cuts, zooms, transitions, overlays, sound, color, the steps in order and the moves beat by beat), fitted to their own script, footage and editing app, with the reel's key frames to look at. For a video they made from a Comma script, it starts from that script's own reel. Use for "/comma:edit", "edit the video I filmed", "edit my video like this reel", "give me the editing style of …", "how do I edit this in Edits / CapCut", "make an edit prompt for Premiere / an AI editor".
argument-hint: "[one of their Comma scripts, a reel, or a style]"
---

# Edit it like a reel that worked

$ARGUMENTS, if given, names one of their Comma scripts, a reel, or a style ("fast cuts with zooms").

1. Find the reel.
   - For a video they made from a Comma script ("the one I filmed", a title): `list_my_scripts` (stage `filmed` means
     they have a take on their phone, `posted` that it's out), then `get_script`. Its `based_on_reel_id` is the reel
     whose shape the script borrows: use that one. If it has none, go on as below.
   - If they named a reel, `search_breakdowns` for it.
   - Otherwise ask what their video is and search with a few words about it or the style they want; show three whose
     `edit_style` is filled in, one line each (title, creator, the edit in a few words), and let them pick.
2. `get_edit_prompt` with its id. If it has no cookbook yet, say so and offer another reel.
3. `get_reel_frames` with the same id to look at its key frames: framing, caption style, text, cuts. If your app
   can't show images, open the `frames` links from `get_edit_prompt` instead, or skip it.
4. Map the reel's beat-by-beat edit moves onto their beats by job (their hook gets the hook's moves, and so on), with
   their timings. Their script, their words, their topic: the reel lends only how it's cut, captioned and paced.
5. Ask which app they edit in, unless they said. Then follow `editors` from `get_edit_prompt`:
   - Instagram's Edits app or CapCut (no connector): numbered taps they make in that app, one move per step, at their
     beats' times.
   - Descript, Kapwing, invideo or Adobe, if its connector is on here: hand it the prompt with their footage.
   - Premiere, Final Cut, DaVinci by hand: menu names and settings. An AI video editor: one pasteable prompt. An editor
     they hire: plain instructions.
   Keep every concrete value from the cookbook (sizes, positions, timings).
6. Give it as one block they can copy. Their takes stay on their phone, so ask for the footage when a tool needs it.
   Copy the editing style only, never the original creator's content.

If a call answers `pro_required`, say Comma Pro (or its free trial) is needed and stop.
