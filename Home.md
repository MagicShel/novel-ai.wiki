# MagicShel's NovelAI Wiki

Here are my recommendations for optimizing Novel AI and my explanations of why.

## 1. Generation Settings
You can download my current [.generationset](https://raw.githubusercontent.com/MagicShel/novel-ai/main/_Default.generationset)

These are settings I'm currently using based on discussions. They may or may not be the "best" settings, if such a thing even exists.

Get more info here: [Generation Settings Info](Generation)

## 2. Lorebook
Here are my recommendations for Scenario/Lorebook settings:

| Order/Priority | Position | Content | Reserve | Trim | Note |
| --- | --- | --- | --- | --- | --- |
| > 0 | 0 | Background Lore | 200 if essential otherwise 0 | doNotTrim
| 0 | -1 | Story (default settings) | 512 | trimTop | Always Active
| -100 | -4 | "Memory" - use to summarize current scene | 512 | doNotTrim | Always Active
| -200 to -299 | -4 | Emphasized Lore | 200 | doNotTrim
| -300 to -399 | -4 | Genre / Author / Tags / etc. | 30 | doNotTrim | Force Active
| -400 to -499 | -4 | Pillar Lore (critical) | 200 | doNotTrim
| -500 | -4 | "Author's Note" - writing direction | 200 | doNotTrim | Always Active
| -501 | -4 | Signpost | 3 | doNotTrim | Force Active

This results in to following context:
- Background lore arranged from lowest to highest priority
- The bulk of the story
- Memory / current scene
- Emphasized Lore (stuff the AI gets wrong if it is in background lore)
- Story categorization
- Critical Lore (stuff the AI gets wrong if it is emphasized)
- Author's Note / writing direction
- Signpost : `***`
- The last 3 lines of the story
- Player input

Note: Feel free to experiment with having more or less story at the front of the context by changing all of the -4 insertion positions to -3, -5, or whatever seems to work best for your story.