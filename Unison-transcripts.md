You can create a specially-formatted markdown file, which we call a _transcript_, to demonstrate usage or issues with UCM.

When starting `ucm transcript <transcript>.md`, ucm will process the stanzas and create a `<transcript>.output.md` file with the results.

A ```` ```unison ```` code block simulates a scratch file, providing new code to ucm.

A ```` ```ucm ```` code block simulates the CLI, sending commands to ucm.

For example:

Input:
````
Adding to your codebase is easy, just save the definition in your scratch file:
```unison
type Suit = Hearts | Diamonds | Clubs | Spades
trump = Spades
```

and then `add` it:

```ucm
.> add
```
````

Output:
````
Adding to your codebase is easy, just save the definition in your scratch file:
```unison
type Suit = Hearts | Diamonds | Clubs | Spades
trump = Spades
```

```ucm

  Loading changes detected in scratch.u.

  I found and typechecked these definitions in scratch.u. If you
  do an `add` or `update`, here's how your codebase would
  change:
  
    ⍟ These new definitions are ok to `add`:
    
      type Suit
      trump : Suit

```
and then `add` it:

```ucm
.> add

  ⍟ I've added these definitions:
  
    type Suit
    trump : Suit

```
````

If you anticipate an error, you can flag it in a ```` ```ucm:error ```` or ```` ```unison:error ```` block:

Input:
````
This code won't typecheck:
```unison:error
a = ))))
```

and therefore I can't add it:
```ucm:error
.> add a
```
````

Output:
````
This code won't typecheck:
```unison
a = ))))
```

```ucm

  Loading changes detected in scratch.u.

  I found a closing ')' here without a matching '('.
  
      1 | a = ))))
  

```
and therefore I can't add it:
```ucm
.> add a

  😶
  
  There's nothing for me to add right now.
  
  Hint: I'm currently watching for definitions in .u files under
        the
        /private/var/folders/rr/tdb_8nr96xl2v4t8n2f2x40w0000gn/T/transcript-9e4b8b4f1b95a240
        directory. Make sure you've updated something there
        before using the `add` or `update` commands, or use
        `load` to load a file explicitly.

```
````