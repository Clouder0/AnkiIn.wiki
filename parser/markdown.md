# Markdown Parser

Markdown Parser provides you with the utility to parse markdown text into Anki Notes.

It has two major methods: get_note and handle_post.

## Get Single Note

`get_note(text: str) -> Note` is the method used to generate a single note.

It first recognizes [[inlineconfig]] and calls [[config]] to parse the config text.

Then, it will call [[notetype_loader]] for all the current note types.

After that, it will call the note types one by one to check if the current text should fit in a certain type.

Once the type is confirmed, it will pass the text to that note type handler to generate a note.

Finally, it will call [[config]] to revert the config changes that the inline config has made.

## Handle Post

`handle_post(text: str)` will return a list of notes contained in a post.

The first step is to parse the post into a syntax tree.  
The syntax tree can help in grappling with [[inlineconfig]].

It splits the text by `\n\n`, and each markdown block is recognized as a tree node.

Then, the tree building function would maintain a path, which includes all the ancestors of the current node.

If the current block is a heading block, it will be added to the end of the path.  
It is notable that, if the heading block indicates a position higher in the tree, for example, the parent is `h5` and now is `h3`, it will pop the path till the heading find its true parent.

Then the node now will be connected to its parent found on the tree.

After the syntax tree is built, a Depth-First Search is started to generate notes from the tree.

There are three kinds of blocks: Heading, Note Block, and Config Block.

Only the Heading block will have sons, and if there exist config blocks that change the configuration, it will affect only the sons of the current heading block.

That is, all the configuration changes made in the current subtree will be reverted when exiting.
