---
name: research
description: Turn research into a set of Comma videos. The research is documents they give (papers, notes, transcripts, one big doc or many) or a topic you look into yourself with your own web research, with a source for every fact and visuals where you can make them. Each video is matched to a reel from Comma's library whose shape fits it, saved as an idea with the research behind it, and drafted onto that reel's shape, so most of the script is done. Use for "/comma:research", "research this for my videos", "turn these papers into videos", "make reels from this document", "plan videos from my research", or when files are attached and they want Comma videos from them.
argument-hint: "[files, a folder, or a topic to research]"
---

# Research into Comma videos

The research is the material; Comma's library supplies the shapes; you do the reading, the researching and the writing.
All of it runs here, on the user's own assistant and its usage: Comma's server only gives the shapes and saves the result.
$ARGUMENTS, if given, is files, a folder, a topic, or what to focus on.

1. Call `comma_guide` first. Follow its format and rules exactly. If it answers `pro_required`, say Comma Pro (or its
   free trial) is needed and stop.
2. Gather the research.
   - Documents they gave: read everything, in full (attached files, pasted text, or in Claude Code the files or folder
     named). Note each document's name, so every fact can be traced back to one.
   - A topic, or "research this": use your own web search, or deep research if this app has it, before planning. Prefer
     primary sources (studies, official data, the people involved) and recent ones; read the pages, not just results.
     Keep each fact with its source: the page's title and link. If two sources disagree, say so.
   - Both: their documents come first; the web fills gaps and checks them.
   If you can't search here, say so and work from what they give you.
3. Show what you found before the plan: the main findings in a few lines, each with its source. If this app can make a
   chart, table or picture, add one where it helps (the numbers that surprise, a before and after). Don't make up data
   for it.
4. Find the videos. One video = one point a viewer gets in under a minute (a finding, a number that surprises, a
   mistake people make, a how-to, a before and after). Prefer the specific over the general. Usually 1-3 per document
   or per strong finding.
5. Match each video to a shape: `search_breakdowns` with a few words about that video, pick the reel whose own lines
   can carry that point with only their subject words swapped (the script stays about 90% close to them), and say why
   in a few words.
6. Show the plan as a numbered list, one line each: working title · the point · its source · the shape (reel title,
   creator) and why. Ask which to make: all, some, or changes. Don't write before they answer.
7. For each video they keep, in order:
   1. `save_idea` with a new UUID `capture_key`: `idea` = the point in plain words; `context_summary` = the facts the
      video needs, each with its source (document name, or title and link); `source_url` = its main web source, if any;
      `open_questions` = what the research doesn't answer. Keep the returned `idea_id`.
   2. `get_breakdown` on its shape. Map the research onto it beat by beat, about 90% close to its words unless they
      asked for less (Mir, 30 Nov): start from each beat's own line and swap only the words about the reel's subject
      for the research's. Its facts never carry over. Never invent a fact, number or quote: a gap becomes a short blank
      like `[your result here]`. Then run the checklist below and fix every miss before saving.
   3. `save_script` with a new UUID `save_key`, the title, format, content type, beats, `idea_id` and
      `based_on_reel_id` (the shape's id), and `version_name` "From research".
   If `limit_reached` comes back, stop, say how many were saved, and that the rest can be done tomorrow.
8. Finish with a short table: title · shape · sources · saved. Every one is in Comma: the idea (with its sources) in
   Ideas, the draft in Drafts. They open it in the app to finish it in their own words.

## The borrow checklist (each beat beside the original's)

- Same beats, same order, same job.
- Each line keeps the original's frame: its opening, rhythm, length (within a few words) and punctuation. Side by side
  they read as the same script about a different thing.
- A line the original says more than once is said again, the same way. A silent beat stays silent.
- On-screen text only where the original has it, as short as it is.
- Each shot keeps the original's framing and picture changes (a photo pair stays a photo pair, a graph card a graph card).
- Same tone: a calm reel stays calm, a joke stays a joke.
- Nothing of the reel's subject, creator or what it sold. Every fact traces to a source; gaps are blanks.
- Plain words a 12-year-old gets on first read.
