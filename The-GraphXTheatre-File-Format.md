# Introduction to GraphXTheatre Files
### What *are* GraphXTheatre Files?
GraphXTheatre files are what the engine use to create Theatres, and Theatres are pretty much just GraphX's version of game scenes, levels, maps, etc. I created the GraphXTheatre file format to replace my old method of making and loading Theatres... using header files.
> Wait, you made a file format?

Well, kinda. `.gt` files are pretty much just `.txt` files that are red, parsed, and interpreted by custom code in the engine. What I really made was a parser/interpreter and a bunch of rules that `.gt` files need to follow. Speaking of which, that brings us to the next section.

### The Filename and Load Order
The first and one of the most important rules to follow involves what you actually name the `.gt` file itself. Well, ironically, the actual "name" of the file doesn't really matter at all, but what comes *before* it is pretty important. Every `.gt` file **must** begin with a number and a period; that number is the load-order of that Theatre. Under the hood, Theatre files are embedded into the engine as reeeeeally long strings inside of a map called `embedded_theatres`; the key values in that map are `long` numbers that are taken from the filename. Because the engine uses a map instead of an unordered map, if a Theatre has the same load-order number as a Theatre that's already been embedded, it will actually replace that other Theatre. This is by design, as it allows users to replace the default Theatres that come pre-embedded into GraphX. In layman's terms: it lets you replace the game's default "levels" with your own.

Well, with all that out of the way, it's time to move on to the meat and potatoes of this page.
# GraphXTheatre File Syntax