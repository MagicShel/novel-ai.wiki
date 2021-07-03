# Scenarios
## Scenarios vs. Lorebooks vs. Generation Set
**What is the difference between a .scenario .lorebook and .generationset?**

In terms of file structure, `.lorebook` and `.generationset` are subsets of `.scenario` data.

In terms of usage:
- when you import a `.scenario` it will create a whole new story for you, applying all settings.
- When you import a `.generationset` it will replace the current generation settings of the current story.
  - See also: [Generation Settings Info](Generation)
  - **Note:** This provides a convenient way to experiment with different settings or have different settings to use for different AI models.
- When you import a `.lorebook` it will add the lore to the current story. If the lorebook contains any entries with the same *display key* as an existing entry, you will be offered the possibility to *overwrite* or *append* these new entrys.
  - See also: [Lore Settings Info](Lore)
  - **Note:** This provides a way to update the formatting and settings of entries, or even have differently formatted entires for different AI models.
