# Generation Settings
## Randomness (temperature)
---
### Options
- Slider: 0.1 - 2.5
- Default: 0.55
### Tooltip
- Higher values make the AI more daring by selecting less likely outcomes. Can lead to nonsense of set too high.
### Discussion
---
## Max Output Length (max_length)
---
### Options
- Slider: 10-60
- Default: 40
---
## Min output Length (min_length)
---
### Options
- Slider: 1-60
- Default: 40
---
## Top-K Sampling (top_k)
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
## Nucleus Sampling (top_p)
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
## Tail-Free Sampling (tail_free_sampling)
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
## Repetition Penalty (repetition_penalty)
---
### Options
- Slider: 1.0 - 8.0
- Default: 3.5
### Tooltip
- Reduces the chances of a word appearing multiple times in the output. Can help reduce repetitive sentences. Due to model-specific behavior, when using GPT-J 6B this value is scaled linearly to a value between 1 and 1.525
---
## Repetition Penalty Range (repetition_penalty_range)
---
### Options
- Slider: 0 - 2048
- Default: 1024
- Disabled: 0
### Tooltip
- How many tokens, starting from the last generated one, will be considered repeated if they appear in the next output.
---
## Repetition Penalty Slope (repetition_penalty_slope)
---
### Options
- Slider: 0.00 - 9.99
- Default: 6.57
- Disabled: 0
### Tooltip
- Affects the ramping of the penalty's harshness, starting from the final token. Higher values penalize the final tokens more harshly, but are softer on the earlier tokens. Lower values cause a smoother reduction of probablily across all tokens.
---
## Banned Token Sequences (bad_words_ids)
---
### Tooltip
- Prevents certain token sequences from being generated. Similar sequences (different capitalization, extra spaces) will be banned as well. Tokens can also be entered by ID: [123] or [123,124,125] for sequences. To prevent banning similar sequences, surround with brackets: [help] or {help}
