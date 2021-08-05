# 1. Context

## 1.1 Describing context
Context is a block of text that is sent to the AI. It is created by combining the Memory, Author's Note, Story, and any triggered Lore text. The maximum size of this context is either 1024 or 2048 tokens, depending on subscription tier. Each time the context is sent, it is build from scratch using the system described below.

### 1.1.1 Clarifying 'top' and 'bottom'
People use two opposite visualizations to describe context. The first is to say that the top of the context is the closest to where the text is being generated. It imagines a sort of inverted story with the most important/current/relevant things at the top with older things decending from that top. I find this confusing because I visualize it like a novel, so I use the second way.

I think of reading/writing from top to bottom. The story begins at the top, perhaps with an introduction or prologue and then the story follows along with things happening at the beginning being more "stale" or less-relevant than more current things. At the beginning of the story, the protagonist may be a simple farm boy, but that is less important than the Jedi training he gets on page 67 which is less important than the bounty hunter who just jammed a gun into his ribs in the last sentence. So I describe context with the top/back being the furthest away from the current action and the bottom/front being closest to the action.

## 1.2 Building context
1. Context starts completely empty.
1. Each context candidate is evaluated one at a time in **insertion order** (budgetPriority in the JSON) from highest to lowest.
    1. Is it active?
        1. Story, Memory, Author's Note are always active.
        1. Any disabled entry is inactive
        1. Any forced active entry is active (unless disabled)
        1. Any entry with a key found in the story within `{search range}` of the last character is active. *Note: story doesn't have to be in context yet*
        1. Any entry flagged as `{non-story activatable}` and with a key found somewhere in the current context is active.
        1. Any ephemeral context which is enabled based on turn count is active.
        1. A rough outline is created of the context. If the total size of the context (plus maximum generated output tokens) is greater than the subscription allowance, then trimming will take place.
            1. *Note: I don't know whether these steps are perfomed in priority or reverse priority or something else*
            1. If the content of something is larger than the **reserved tokens** and trimming is allowed, then either the beginning **trim top** or the bottom **trim bottom** until it is below the reserved tokens threshold.
            2. If the context is still too large, then entries will be removed/inactivated (I presume in reverse priority order) until the remaining context is small enough to fit.
    1. With each (possibly trimmed) active candidate, it is inserted into the current context according to **insertion position**
        1. An insertion position of 0 will place it above/before everything else in the context so far.
        1. An insertion position of -1 will place it below/after everything else in the context so far.
        1. This means a higher insertion order is more likely to be placed in the context, but a lower insertion order is important for controlling exactly where.

## 1.3 Examples

### 1.3.1 Base
By default, Memory is inserted at priority 800, Story at 0, Authors note at -4. So context generation looks like this:

1. Memory is placed first. It is at Position 0, so it is inserted at the very top, above nothing.
2. Story is placed next. It is at Position -1, so it is inserted at the very bottom, below memory.
3. Author's Note is placed last. It is at Position -4, so it is inserted 3 newlines up from the very bottom, likely somewhere at the bottom of the story, but if the story is very short it could be shoved up into Memory or even above Memory if both are very small.

#### Result
    [Memory]
    [Partial Story]
    [Author's Note]
    [Last 2 lines of Story]

### 1.3.2 Lore Entry Priority 1000
Lets assume we have a lore entry that we have assigned a priority of 1000 to.

1. The LE is placed first. It doesn't matter what the position is because it is relative to nothing, so it is the only thing in context.
2. Memory is placed next. It is at Position 0, so it is inserted above the LE that was created.
3. Story is placed next. It is at Position -1, so it is inserted below the memory and LE.
4. Author's Note is placed last. It is at Position -4, so it is inserted 3 newlines up from the bottom of the story.

#### Result
    [Memory]
    [Lore]
    [Partial Story]
    [Author's Note]
    [Last 2 lines of Story]

### 1.3.3 Lore Entry Priority 500

1. Memory is placed first.
2. The LE is placed next. If it is at position 0, it will be placed above Memory. If it is at position -1, it will be placed below.
3. Same as #3 above.
4. Same as #4 above.

#### Result (Position 0)
    [Lore]
    [Memory]
    [Partial Story]
    [Author's Note]
    [Last 2 lines of Story]

#### Result (Position 1)
    [Memory]
    [Lore]
    [Partial Story]
    [Author's Note]
    [Last 2 lines of Story]