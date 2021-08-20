# About my scaffolding

I've created some examples of how to do common things. These lorebooks can be imported directly into an existing story and immediately affect the context. These are all subcontexts with optional elements. If none of the elements are used, nothing is inserted, but if you use the elements (or add your own) then will be included in the subcontext.

## Style
This scaffolding brings in a subcontext with 3 entries:
- Author
- Tags
- Genre

It generates a subcontext of `[ Author: ${author}; Tags: ${tags}; Genre: ${genre}; ]`

## Focus
This scaffolding brings in a subcontext with multiple possible sub entries. Feel free to add your own. These are things that tend to change throughout the story and if they aren't brought to the front, the AI can forget or ignore them. They are:
- Time of day
- I am at
- I am feeling
- People wth me
- My outfit