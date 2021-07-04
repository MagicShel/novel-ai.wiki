# Lore Settings

## Text (text)
---
This is the text that gets injected into the story context

---
## Prefix (contextConfig/prefix)
---
This is injected into the story context immediately before the text
- Default: ""

---
## Suffix (contextConfig/suffix)
---
This is injected into the story context immediately after the text
- Default: "\n"

---
## Token Budget (contextConfig/tokenBudget)
---
The maximum amount of tokens of the context the entry may use. Decimal numbers between 0 and 1 (exclusive) will be interpreted as a percentage of the maximum context size (max tokens - output length)
- Default: 2048

---
## Reserved Tokens(contextConfig/reservedTokens)
---
The number of tokens of the context the entry may reserve for itself. All reservations are made before any entries are placed in context. It will not reserve more tokens than the entry actually contains. Decimal numbers between 0 and 1 (exclusive) will be interpreted as a percentage of the maximum context size (max tokens - output length)
- Default: 0

---
## Insertion Order (contextConfig/budgetPriority)
---
Entries are ordered by their insertion order before context is built. Entries with higher insertion order will reserve tokens and be inserted into the context first. If two entries share the same insertion order there is no guarantee which will be inserted first.
- Default: 400

---
## Trim Direction (contextConfig/trimDirection)
---
The direction the entry will be trimmed from when the entire entry will not fit in the context. If set to 'Do Not Trim' the entry will only be included if the entirety of its text will fit within the context.
- Options: trimTop, trimBottom, doNotTrim
- Default: trimBottom

---
## Insertion Type (contextConfig/insertionType)
---
Determines what units will be used to separate the context when inserting entries.
- Options: newline, sentence, token
- Default: newline

---
## Insertion Position (contextConfig/insertionPosition)
---
The location the entry will be inserted into the context. 0 is the very top of the context, 1 is 1 unit down, etc. Negative numbers will count from the bottom of the context starting with -1 at the very bottom, -2 is 1 unit up, etc.
- Default: -1

---
## Keys (keys)
--- 
A Lorebook entry is activated and its text placed in context whenever one of its keys is found in the recent story. Keys are case-insensitive. Keys that begin and end with '/' are evaluaged as regex. These regex keys are case-sensitive and support the following flags: i, s, m, and u

---
## Search Range (searchRange)
---
The number of characters of the story that will be searched for keys. Maximum of 10,000
- Default: 1000

---
## Enabled (enabled)
---
Disabled Lorebook entries will never activate and will not show in the Lorebook Quick Access
- Default: true

---
## Force Activation (forceActivation)
---
Causes the Lorebook entry to always activate regardless of whether a key was detected.
- Default: false