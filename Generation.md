# 1. Generation
## 1.1. How does generation work in Novel AI?
---
### 1.1.1. **Context**

Context is a block of text that is sent to the AI. It is created by combining the Memory, Author's Note, Story, and any triggered Lore text. The maximum size of this context is either 1024 or 2048 tokens, depending on subscription tier. Each time the context is sent, it is build from scratch following the following rules:

1. Context starts completely empty.
1. Story, Memory, Author's Note, and each Lore entry is sorted by **insertion order** (also knows as budget priority) from highest to lowest. Entries with identical order are not guaranteed any particular order relative to each other.
1. Starting at the top of the list and going down, each item is evaluated to see if it is active
    1. Story, Memory, A/N, and any Forced Active Lore entries are *always* active.
    1. Disabled Lore entries are *never* active.
    1. All other Lore entries are active if a key is matched in the last `search range` characters of the story.
1. Starting at the top of the list, each item is inserted into the context according to **insertion position**.
    1. Position 0 puts it at the top of everything in the context *so far*
    1. Position -1 puts it at the bottom of everything in the context *so far*
    1. **This means:** *Note: the following assumes the story context settings are not changed.*
        1. Everything with a priority higher than 0 will be above the top of the story regardless of *anything else*.
        1. In order to position something relative to the story, it *must* have a negative budget priorty.
            1. Also, most likely the intent is to position it close to the front of the context, so the insertion position should also be negative
        1. Everything with a priority higher than Memory will be *between memory and story* (if memory insertion position remains at 0)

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
