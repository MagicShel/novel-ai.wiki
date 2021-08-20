# About my scaffolding

I've created some examples of how to do common things. These lorebooks can be imported directly into an existing story and immediately affect the context. These are all subcontexts with optional elements. If none of the elements are used, nothing is inserted, but if you use the elements (or add your own) they will be included in the subcontext.

## Style
This scaffolding creates a subcontext with 3 entries:
- Author
- Tags
- Genre

It inserts a subcontext of `[ Author: ${author}; Tags: ${tags}; Genre: ${genre}; ]` at the very top of the context.

## Focus
This scaffolding brings in a subcontext with multiple possible sub entries. Feel free to add your own. These are things that tend to change throughout the story and if they aren't brought to the front, the AI can forget or ignore them. They are:
- Time of day
- I am at
- I am feeling
- People wth me
- My outfit
- I am doing

It inserts a subcontext of `[ currently: time of day: ${tod}; I am at: ${location}; people with me: ${people}; I am doing: ${action}; my outfit: ${wearing}; I am feeling: ${feeling}; ]` 3 lines behind the front of the context. It will be pushed up by Author's Note and any other entry with a priority lower than -100 and an insertion position from -1 to -4.