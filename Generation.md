# 1. Generation
## 1.1. How does generation work in Novel AI?
---
### 1.1.1. **Context**

Context is a block of text that is sent to the AI. It is created by combining the Memory, Author's Note, Story, and any triggered Lore text. The maximum size of this context is either 1024 or 2048 tokens, depending on subscription tier. Each time the context is sent, it is build from scratch following the following rules:

*Note: Some elements are hypothetical and I'm establishing a baseline assumption to validate through testing. This is not final nor authoritative.*
1. Context starts completely empty.
1. Story, Memory, Author's Note, and **all** Lore entries are sorted by **insertion order** (also knows as budget priority) from highest to lowest. Entries with identical order are not guaranteed any particular order within that matched set.
1. Starting at the top of the list, each item is evaluated separately for adding to the context
    1. If it is Memory, Author's Note, Story, or a *forced active* Lore entry *and there is room in the context*, a slot is reserved in the context.
    1. If it is a Lore entry, the story is scanned for key matches within the last `search range` characters. If the key is found and there is room, a slot will be reserved in the context. *Verify this is characters and not tokens.*
    1. Finally, the insertions are performed one at a time.
        1. Each entry will be added to the context as long as there is room.
            1. If the entry won't fit in the context, it will be trimmed to *reserve tokens* unless 'do not trim'
            1. If it still doesn't fit, the entry will be dropped from context
        1. When something is added to context, it looks at the *current* (incomplete / under construction) context, and then inserts the current entry according to **insertion position**.
            1. If the insertion position is 0, the entry is placed at the very top of the current context.
            1. If the insertion position is greater than 0, it is moved down that number of (lines/sentences/tokens based on **insertion type**) from the first character.
            1. If the insertion position is -1, the entry is placed at the very bottom of the constructing context.
            1. If the insertion position is less than -1, it is moved up that number (less 1) of (lines/sentences/tokens based on insertion type) from the last character.
        1. **Note: this means insertion position is dependent on the current context at the time of insertion and the position will be supplanted by later insertions.**
            1. For example, lets say there are 2 lore entries, `A` and `B` to insert. `A` at priority 100 and position -1, and `B` at priority 200 and position -1. First, `B` will be inserted because it is the higher priority, and it will be inserted at the very bottom of the context. Next `A` will be inserted, and it will be inserted at the very bottom of the context *bumping `A` up from the bottom*.

# 2. Generation Settings
## 2.1. Randomness (temperature)
---
### Options
- Slider: 0.1 - 2.5
- Default: 0.55
### Tooltip
- Higher values make the AI more daring by selecting less likely outcomes. Can lead to nonsense of set too high.
### Discussion
---
## 2.2. Max Output Length (max_length)
---
### Options
- Slider: 10-60
- Default: 40
---
## 2.3. Min output Length (min_length)
---
### Options
- Slider: 1-60
- Default: 40
---
## 2.4. Top-K Sampling (top_k)
---
### Options
- Slider: 0 - 150
- Default: 140
- Disabled: 0
### Tooltip
- Increases consistency by only selecting the most likely tokens and redistributing the probabilities. Lower settings create a smaller pool of tokens, trading creativity for consistency.
### Discussion
In the UI, enabling this disables Tail-Free Sampling. An import can set both active, but this should be avoided

---
## 2.5. Nucleus Sampling (top_p)
---
### Options
- Slider: 0.05 = 0.975
- Default: 0.9
- Disabled: 1
### Tooltip
- Increases consistency by taking tokens from the top and adding up their probabilities until it reaches the percentage set. Lower settings create a smaller pool of tokens, trading creativity for consistency.
### Discussion
In the UI, enabling this disables Tail-Free Sampling. An import can set both active, but this should be avoided

---
## 2.6. Tail-Free Sampling (tail_free_sampling)
---
### Options
- Slider: 0.05 - 0.999
- Default: 0
- Disabled: 0
### Tooltip
- Increases the consistency of the output by working from the bottom and trimming the 'worst' possible tokens. Generally has a smaller effect on creativity than other sampling types.
### Discussion
In the UI, enabling this disables Top-K and Nucleus Sampling. An import can set them active, but this should be avoided

---
## 2.7. Repetition Penalty (repetition_penalty)
---
### Options
- Slider: 1.0 - 8.0
- Default: 3.5
### Tooltip
- Reduces the chances of a word appearing multiple times in the output. Can help reduce repetitive sentences. Due to model-specific behavior, when using GPT-J 6B this value is scaled linearly to a value between 1 and 1.525
---
## 2.8. Repetition Penalty Range (repetition_penalty_range)
---
### Options
- Slider: 0 - 2048
- Default: 1024
- Disabled: 0
### Tooltip
- How many tokens, starting from the last generated one, will be considered repeated if they appear in the next output.
---
## 2.9. Repetition Penalty Slope (repetition_penalty_slope)
---
### Options
- Slider: 0.00 - 9.99
- Default: 6.57
- Disabled: 0
### Tooltip
- Affects the ramping of the penalty's harshness, starting from the final token. Higher values penalize the final tokens more harshly, but are softer on the earlier tokens. Lower values cause a smoother reduction of probablily across all tokens.
---
## 2.10. Banned Token Sequences (bad_words_ids)
---
### Tooltip
- Prevents certain token sequences from being generated. Similar sequences (different capitalization, extra spaces) will be banned as well. Tokens can also be entered by ID: [123] or [123,124,125] for sequences. To prevent banning similar sequences, surround with brackets: [help] or {help}
