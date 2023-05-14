This is just planning today.

# What I need

- Create billions of data samples out of some very simple template.
- Easy to use
- Easy to extend
- Easy to understand

# The idea

A template is just a text file made up of two parts:

- Header and Body are separated by an empty line
  - "empty" here means it can contain any space characters, so " \t\r\n" as this line is still recognized as empty line
- Header
  - The Header contains tabular data for the template
  - This includes settings etc. for the template engine
  - Lines starting with `#` are comments.  This keeps it fully compatible to usual SheBang shell scripts.
  - Allows to execute the template as `#!/usr/bin/env template`
- Body
  - This is the output
  - It is transformed according to settings in the Header
- (This was the easy part, because this is very straight forward)

The template engine, by default, interprets everything enclosed in `{{` `}}`,
but outputs everything else as-is.  The `{{` is called Start, `}}` is called End.

- Start and End can be changed to any string
  - Start and End must be unique but can share a common prefix
  - They can be used recursive but must be used symmetrical.
  - Then contents between Start and End can span multiple lines
  - Spaces after Start and Spaces before End are ignored
- There are no other escape characters other than Start and End

The first word (anything up to a space or End) after Start gives the Macro to execute,
the remainder up to End defines the argument or arguments to this Macro.

The Macro names consist of two parts:

- A Namespace
  - Namespace is just some prefix
  - There is no need that the Namespace ends in something like `.`
  - The Namespace defines, how the argument of the Macro are processed
  - The longest Namespace wins
  - The default (fallback) Namespace is the empty string
  - The only exception is the default namespace
- And the Name
  - The name uniquely defines the Macro from the Namespace
  - There is no polyformism (so the arguments cannot define what Macro is applied)
  - The Name need not be separated from the Namespace with something like a `.`
  - The Name can be empty

Also Macros execute within Scopes:

- Macros can enter a scope
- Macros can belong to a scope
  - If a Macro which has a scope does not belong to the current scope, this is a fatal error.
  - The same Macro can exist with different functionality in different scopes
- Macros can exit a scope
- In a Scope, processing can be enabled or disabled
- If a Macro belongs to the current scope, it always executes
- If a Macro does not belong to the current scope, it only executes if processing is enabled
- Also scopes have a state

Namespaces:

- The default Namespace is the empty string (``)
  - This is where you usually place your Macros
  - It recursively expands everything within embedded Start-End blocks
  - The result is passed as a single big string argument to the Macro
- The Comment Namespace is `#`
  - Note that you can change the prefix of a Namespace
  - Start-End blocks in the arguments to Comment Macros are not expanded and not interpreted
  - But the Comment Macro itself can process (and expand) the argument if you implement that
  - The Comment Namespace has a fallback Macro (which is executed if the Name is not found), which just ignores everything
- Libraries should place their own Macros in their own Namespace
  - This way the Namespace can be easily replaced by a prefix of your liking

Macros:

- `` is the empty Macro
  - hence `{{}}` or `{{ }}` outputs just nothing
  - can be used to remove a line break and indentations:  
    End line with `{{`, start next line with blanks followed by `}}`
- `#anything` is a comment
  - Actually it runs the fallback Macro of the Comment Namespace
  - The shortest comment is `{{#}}`
  - As usual, comments can have leading spaces: `{{ # comment }}`
  - As always, trailing spaces are removed (this is only interesting if you process the argument with a Comment Macro)
- Macro `{` outputs `{`
  - This is a convenience Macro:
  - `{{{}}` is interpreted as `{{` `{` `}}`, and hence outputs `{`  
    Use `{{{}}{{{}}` to quote `{{` if you cannot write it as `{ { ` to be sure it does not accidentally match Start
  - `{{}}}{{}}` is interpreted as `{{}}` `}` `{{}}`, and therefor outputs `}`  
    Use this to quote `}` to not make `}` accidentally match End
  - `{{{{}}}}` outputs nothing, because it is interpreted as `{{` `{{}}` `}}` which expands to `{{}}`
- `if`
  - Enters `if` scope
  - Disables execution, when the argument is empty
  - Else sets exec flag in scope
- `elif`
  - Belongs to `if` scope
  - Disable execution, when either the argument is empty or the exec flag of scope is set
  - Else sets exec flag in scope
- `else`
  - Belongs to `if` scope
  - Inverts the exec flag of scope
  - Disables execution, if exec flag is not set
  - You can have more than one `else`!
  - There can be `elif` after `else` (runs if `else` block did not run)!
- `fi`
  - Exits `if` scope
- `case`
  - Enters `case` scope
  - Remembers the argument
- `is`
  - Belongs to `case` scope
  - Disable execution if the argument does not match the `case` argument or exec flag of scope is set
  - Else enable execution and set exec flag in scope
- `or`
  - Belongs to `case` scope
  - Do nothing if the argument does not match the `case` argument or the exec flag of scope is set 
  - Else enable execution and set exec flag in scope
- `always`
  - Belongs to `case` scope
  - Enable execution (exec flag stays as-is)
- `else`
  - Belongs to `case` scope, too (see also: `if` scope)
  - Inverts the exec flag of scope
  - Disables execution, if exec flag is not set
- `esac`
  - Exits `case` scope

Notes:

- As soon as a Namespace is detected, the Namespace rules apply
  - Hence in `{{#{{x}}}}` the sequence `{{x}}` is not expanded
  - `#` is the Comment Namespace and this disables further expansion or interpretation.
  - The Name of the Macro searched in the Comment Namespace would be `{{x}}` here
  - As this probably isn't found, the Fallback Macro of the Comment Namespace is executed

A simple "hello world" might look like this (the comment in the header is only to display the blank line somewhat better):

```
#following line is an empty line to separate the header

hello world
```

# T.B.D

## Libs

- Math
- String
- IO
- System

etc.

## IO

By default, the output goes to stdout.

- Output redirected to a file.
  - If the file exists, it is compared with the output
  - If comparison fails, the process is aborted
  - Appending allowed
- Output can be redirected to some other command
- Must be simple and convenient

Includes are possible:

- Includes of other templates
- Includes of file (read into var)
- Includes from other commands (pipe in)
- Includes from network (but only authenticated / signed)

Loops:

- `for`, `while`
  - As things like `{{{{cmd}}}}` is possible, loops must re-interpret everything.
  - So we need a way to store the position within the template into the scope and reset to it.
  - Keep in mind that templates can be read from stdin and may be non-seekable.
- `for` loops etc. should mostly be implicite for template generation
  - Read: I do not like to write `for` just to create 1000 sample files
  - What I rather do is to define (implicitely) 1000 variants of the input variable which then creates 1 file, each
  - See also "IO":  If a file already exists (happens to be created multiple times) it is compared!
- This way you can have redundant definitions, like 2 different templates happen to create the same file with different input.
  - **I already needed that in a project** where files could stem from different sources, but the result must be the same.
- Also this allows to have some databases which share a lot of common things but got different updates with new data.
  - The common things must be kept equal.  So if something breaks apart, I want to get notified.
- Same true for things like refactoring
  - Perhaps you have an old code base with some complex templating
  - And you refactor it into more simple templating
  - However you want to keep things stable, so both ways must create the same output
  - It's a PITA if you are not able to run the templates against the same output and these different runs might harm each other
  - You can create variant A into dir A and variant B into dir B and then do a `diff -r A B`.
  - But much better to create variant A into dir X and then variant B into dir X as well and it breaks, as soon as things went south in B.
  - This allows to easily use a `Makefile` from `vim`, such that it immediately jumps to the wrong template line etc.

Data structures:

- `array` and `object`
- support `xml` and `json` out of the box

Networking:

- Access to web based DBs (like CouchDB) etc.
- Credential management
  - There is nothing more annoyingly, than to have credentials stored unscrambled
  - Support for credential manager (socket etc.)

Conversion:

- MSB, LSB, data structures, etc.
- Must be able to handle binary information on in- and output easily
- However it need not be able to parse complex things, it's a templater, not the opposite.

# Notes

There ain't no configuration.  No implicit `/etc/` config.  None in `$HOME`.  None in current directory.

- Configuration must not differ from the current environment or some external state
- This gives us always stable and reproducible output of the template.
- Configuration comes from commandline and environment only.
  - This allows to read in some file, of course.
  - But I hate "do not read .netrc" option or similar, because this is too error prone
- If you need config, wrap the command.

# What I do not like

https://github.com/zeromq/gsl

- It is good that it is able to process and understand XML natively
- But it always needs XML
- Today, things should either use JSON
- Or - as I like it much more - plain old text files with TABbed line structures, as of 1977.
