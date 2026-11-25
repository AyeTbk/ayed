# Nextcore analysis

## Brainstorm

### Commands

### Uncategorized

Registers
Buffer content properties
UI/UX
UI layout
Rendering Api


## Keep in mind throughout design and development

Panic safety / reduce potential panics / design to avoid panics.


## Overarching architecture

- Core
	- Plugins:
        * Registers all the stuff it offers/needs.
        * Can be unloaded, reloaded.
        - Commands
        - Hooks
        - Config modules
    - State
        * All command-accessible state, runtime borrowchecking for flexibility.
        * Dynamic, dynamic registration, think typeid hashmap.
        - AppliedConfigs
        - Buffers
        - Plugin registered data


## Plugins

The majority of features should be implemented as plugins. 
Plugins can have their own data that gets stored in the core.
Plugins can have their own config modules.
Plugins can be cleanly loaded and unloaded dynamically.
On load (most likely at startup), plugins register one by one their data,
config, commands, ...
On unload (most likely initated by user), core cleans things up.

Plugins interdependency could be explicitly modeled by having plugins inform code of the other plugins it depends on and then that information could be used to disable plugins lacking their dependencies and show errors, but *lets not do that for now*.


## DataStorage

All command-accessible state, runtime borrowchecking for flexibility.
Dynamic, dynamic registration, think typeid hashmap.

Buffers should be big and contains all or most of the data that pertains to them (except for plugins stuff, there should be buffer lifecycle events they can hook to in order to do cleanup) so things are mostly centralized and easy to cleanup.


## Panels

Keep doing whats being done in "nucore", dyn trait and all. Seems fine.
Panels have a "panel type" defined by a name string.
Panels have unique ids made up of their "panel type" and a monotonically increasing number (per archetype) (so its also a string).


### Panel focus

state focused-panel contains id of focused panel?
Controls?:
- Could have warpdrive-like panel focus selection.
- "arrow keys" navigation.
- c-w c-w auto-next

Panels can be marked as auto-focusable. This allows to move to it with just a generic "next focus" command. Think moving across editors without ending up in the file tree view or something.

Certain panels dont need nor want focus, what do?
- method/field saying whether panel can have focus. (focusable)
- if system tries to give such a panel focus (it shouldnt normally), it finds the best auto-focusable candidate instead (same as if focused panel got deleted).


## Multieditor

This implies layouting, config contexts...
TODO elaborate


## Workspaces

TODO 
How to identify a workspace? Needs an id? (WorkspaceId)

Do i need workspace lifecycle events? Could be useful to setup / teardown LSP


## Buffers

Buffers will be addressed uniquely with monotonically increasing ids.

Plz rename type Selections to SelectionSet.

Buffers should expose lifecycle events (opened, modified, reloaded, closed) so commands can hook on them.


### Markers

They will track "markers", positions within the buffer's content with an
identity of their own, which the buffer updates as its content is modified.

They will also track selections, so in order that have access to selections,
one must query the buffer.

Ranges will represent [start, end) static position pairs.
Selections are like ranges but with markers instead of positions, augmented with
whatever necessary for comfortable editing, like `desired_column`.

Positioning of the following elements will be handled by markers:
syntax highlighting, inline virtual content, ...

Care must be taken not to forget to clean up markers and selections that have
become unused. Either core handles this flawlessly somehow (and what about
plugins?), or some automatic scheme is used (ref counting).


### Virtual content

Virtual lines: insert themselves between lines. Positioned by a marker with 0-column.
Virtual inline spans: insert themselves within a line. Positioned by a marker.
Motions/cursors/selections ignore them. Line number display needs to adapt.
Virtual lines and spans can be used to implement a code diff view for example.

TODO other stuff to elaborate:
Hiding lines: for code folding?
Also, I feel like tabs should be handled separately as a different kind of virtual content, because they are also physical content.

TODO how does that work for line wrapping? Put it into words to make sure clear how it works and how virtual content is used to make it.


### Diffing

TODO how should this be done
I can figure this one out later, i dont think i have to wait for this to start implementing stuff.

Seems like virtual lines possibly need custom highlights, for ex. to make removed code have a red background or text color. Alternatively, highlights could be expressed in different "spaces"? Physical, logical, view...
TODO add a Highlight analysis to figure this out (above paragraph).


### Different buffer types?

Could be neat. Text, Bytes, Spreadsheet, ...
Allow opening the same file multiple times as different buffer types.
Syncing across these buffers of a same file of different buffer type would be
really neat.

How to use polymorphically? Do each type get their own commands (no!), or should
commands generally work with as many types as reasonable?(yes).


## Commands

Commands can fail and emit an error. A native commands should be atomic, so
either the command worked and its effects have happened, or it failed and only
an error message is emitted.

Scripted commands should be able to handle/ignore sub-command failures.
Example:
implicitly define anon command in config:
<s-o> ${
  cmd; cmd2;
  $try{ move u } $catch{ move d };
  $if state regex {
    cmd3; cmd4
  }
}

 becomes

defcmd __cmd_annon23947823 {
  cmd; cmd2;
  $try{ move u } $catch{ move d }; # catch block is optional
  $if state regex { # if is an in-script selector basically
    cmd3; cmd4
  }
}
<s-o> $[ __cmd_annon23947823 ]

Ive meant to have some kind of defcmd for a while, and this allows keeping
configs as lists of strings while allowing more complex scripting constructs.
This implies a more advanced script executor to handle constructs.
Command queueing still 'nests' command execution though.
defcmd scripts should be affected by selectors, that is: a defcmd in an
inactive selector is not accessible/executable.

For $(substitutions) (ex: in commands and modeline), see config section.


### More advanced script executor

Needs:
- Can run command sequences.
- Can run nested command sequences.
- Can handle $if state regex { etc }
- Can handle $try{} $catch{}
- Can handle executing hooked commands before, after and nested-after
  - How does that look like in config file? ex: hook { before:set  mycmd } . This can replace 'state-modified' and co. magic hooks by hooking around 'set'.
- Updated live as the config changes, of course.


### Async commands

There shouldn't be async commands, and anything that would greatly benefit
from them should just be purpose built in native code. Plugins should allow
this with hooks.

There should be an async executor included in core to avoid having every plugin
that might need one to bring one.


## Config

Entirely expressed as modules that can be loaded or unloaded cleanly.
Modules may come from disk or from memory.

The contexts have been chosen, and they are as follow:
- Global
  - extended by Workspaces (one context per)
    - extended by Views (one context per)

How to access contexts? ex:
- config.global() -> &AppliedConfig
- config.for_workspace(WorkspaceId) -> &AppliedConfig
- config.for_view(ViewId) -> &AppliedConfig


### Substitutions

Config should expand $(substitutions) as they are queried. This allows
substitutions to be late binding.

How should data be represented in config internally?:
- structured template strings
- as is text + records of substitution indices
- etc..?

In any case, the config's internal representation will no longer be a simple
Vec<String>, but config's public api can still present it as such.


### defcmd

Add a defcmd keyword to config format to allow defining scripted commands in
config. (See also Commands section)

Braces syntax ${} will be used to define inline an anonymous scripted command.
The config parser should support parsing $if and $try{} $catch{} constructs (
see Commands section).


## LSP

Do it better plz tyvm. also use asyn.
