# Stupid RegEx Tricks for quickly editing scenarios

As formats change, it can be really difficult to reformat scenarios with large numbers of entries. RegEx can really help, but it is difficult for most people to understand and write. So here are some handy RegEx that I use frequently:

## 0. What is RegEx? How can I use these?
You'll need a text editor that supports RegEx. There are many, but two that come to mind before any others are VS Code and Notepad++. If you install one of those and open a scenario file, you can do a RegEx find-and-replace using the tips below.

---
## 1. Encapsulate all of my entries
If you want to do the first step in converting prose to a formatted entry, you can do all your entries at once using the following:

FIND: `text: "(.*)"`

REPLACE: `text: "[$1]"`

This takes everything between the quotes of each `text:` line and wraps it in brackets inside the quotes.

But... what if *some* of your entries are encapsulated and some aren't? Just change your find (and leave the replace the same):

FIND: `text: "\[?(.*?)\]?"` This prevents creating double brackets by excluding any existing brackets from the replace text.

---
## 2. Change encapsulation
So you've been doing some research and it turns out that the encapsulation format has changed! It used to be `[foo]` and now it's `[ foo ]` or even `:[ foo ];`:

FIND: `text: "\[?\s*(.*)\s*\]"`

REPLACE: `text: ":[ $1 ];"`

This takes everything within the entry (skipping any brackets and spaces that are part of the existing encapsulation) and replaces it with the new encapsulation

But what if I'm going from AID Futureman to NAI?

---
## 3. Multiple encapsulations in an entry
So you have an entry formatted like `[foo]\n[bar]` and now you need it to be `:[ foo ];\n:[ bar ];`:

FIND: `[\s*(.*?)\s*]`

REPLACE: `:[ $1 ];`

This will replace the existing encapsulation style with a new one.

---
## 4. Futureman to brackets
You have an entry that looks like `<< foo>>>>` and you need it to look like `:[ foo ];`. This is identical to #3 above, but with different encpsulation:

FIND: `<<\s*(.*?)\s*>>>>`

REPLACE: `:[ $1 ];`

---
## 5. I need to remove a whole line
You are trying to migrate and AID scenario to NAI and it's full of lines that say "hidden: false" that are just cluttering up you data:

FIND: `\n\s*hidden:.*\n`

REPLACE: `\n`

This select the newline above each "hidden:" line, plus the whole line including the final newline and replaces it all with the single newline for the previous line.