# Overview

This is a **discussion draft** of a possible future for the EditorConfig project.  It is **not** official in any way.

> In this file, block quotes indicate informational material or open questions.

[Obligatory XKCD](https://xkcd.com/927/)

## Problems to be solved

- People want more out of EditorConfig than the format can support.  E.g., [#415](https://github.com/editorconfig/editorconfig/issues/415), [#481](https://github.com/editorconfig/editorconfig/issues/481), [#495](https://github.com/editorconfig/editorconfig/issues/495).
- The set of keys recognized in the wild is currently expanding radically, and without standardization.  E.g., [#478](https://github.com/editorconfig/editorconfig/issues/478).
- Users want to express properties that require language-specific knowledge.  E.g., [#437](https://github.com/editorconfig/editorconfig/issues/437).

## Prior efforts outside EditorConfig

- MS `.globalconfig` https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/configuration-files#global-analyzerconfig
- Tool-specific config files (see, e.g., https://github.com/DavidAnson/markdownlint/issues/1114)
- `pyproject.toml` files, which permit storing project-wide settings.  However, they do not have a unified way of representing per-file settings.
- [BSD UCL](https://github.com/vstakhov/libucl)

# Proposed solution

A new `.toolconfig.toml` file, standardized by the EditorConfig organization, that can be used instead of `.editorconfig` for use cases beyond the scope of `.editorconfig` files.

## Summary

- Cores shall recognize `.toolconfig.toml` (“toolconfig”) files in preference to `.editorconfig` files.
- Toolconfig files shall be valid [TOML 1.0.0](https://toml.io/en/v1.0.0).
- Toolconfig files shall initially use the same `root=true`, section-name, and lookup semantics as EditorConfig files.
- Toolconfig files shall support format versioning.
- Cores shall _ignore_ all keys in a toolconfig file except:
    - Those defined in the official specification; and
    - Those in reverse-DNS format with at least three components.

## Example toolconfig file

```toml
root = true
version = 2

['*']
indent_style = 'space'
indent_size = 8

['*.{c,h,cpp,hpp}']
indent_size = 4
# A custom property with a simple value --- a clang-format(1) option
org.llvm.clang.AlignOperands = 'AlignAfterOperator'

# A custom property with a multiline value (example from https://github.com/dotnet/roslyn/issues/43970)
io.github.dotnet.roslyn.msbuild_property.PropWithNewLine = '''
this
is
a
valid = property value
'''
```

## Core/plugin model

Cores and plugins have the same roles as in EditorConfig ([ref.](https://spec.editorconfig.org/#terminology)).
A core takes filename(s) and returns a TOML file with any or all of:
- Processing information
- Non-file-specific settings
- File-specific settings

### Processing information

Any key/value pairs at the top level of the returned TOML file relate to toolconfig itself.  Those pairs are called "processing information".

> Rationale: that way "how do I understand this file?" is clearly separate from "what is in this file?".

> Question: What does a plugin do when it receives a processing-information pair it does not understand?

#### Error reporting

A core can return, at the top level, a key called `errors` that has as its value a list of strings to be reported to the user.  Those strings must be presented to the user.  Each string should (but is not absolutely required to) reference a specific toolconfig file/line so the user knows what needs to be fixed.

> Question: would cores still report the properties they could even in the presence of an error, or would returning `errors` be mutually exclusive with returning values?  I am inclined towards the latter for simplicity, but there may be valid reasons to choose the former.

### Non-file-specific settings

A core can return a table called `project::`, under which are settings not specific to a particular file.

### File-specific setttings

A core returns a table for each filename processed.  The name of the table is the path to the file, exactly as given on the command line.
The contents of the table are the Toolconfig settings for that file.

A file-specific setting for a property overrides a non-file-specific setting for that property.

## File handling

### Basics

"Config files" are `.editorconfig` and `.toolconfig.toml`.

*Note:* Unlike for `.editorconfig` files, no alternative config-file names are allowed for `.toolconfig.toml` files.

### Toolconfig files shall be valid TOML

> Rationale:
> - TOML is by design the closest major format to our current INI-like format.
> - We don’t need to write TOML parsers!
> - The TOML [literal string](https://toml.io/en/v1.0.0#string) type can store, without escaping, all our current globs.
> - TOML supports values having multiline strings (requested in [#481](https://github.com/editorconfig/editorconfig/issues/481)), typed data, and structured data.

### Finding the project root

The project root is the deepest directory above the file of interest in which:
* There is a `.toolconfig.toml` with `root=true`, or
* There is no `.toolconfig.toml`, there is a `.editorconfig`, and the `.editorconfig` has `root=true`.

This means that if there is any `.toolconfig.toml` file in a directory, a `root` setting in a `.editorconfig` file in that directory will be ignored.

### Cores shall use toolconfig files in preference to editorconfig files

While looking for config files, cores shall:
* use the `.toolconfig.toml` file in a directory if present; otherwise
* use  the `.editorconfig` file in that directory if present.

> Rationale:
> - Since only one of `.editorconfig` and `.toolconfig.toml` will be processed in a directory, you don’t have to look at two files in a directory to see what will be used.
> - Projects that only need `.editorconfig` settings can continue using `.editorconfig` unchanged.
> - This permits a gradual transition from editorconfig to toolconfig files.

### Toolconfig files shall start with EditorConfig semantics, and shall support format versioning

EditorConfig semantics are well understood.  They aren’t broken, so let’s not fix them!  The first version of the toolconfig spec will use the EditorConfig semantics for file lookup, globs, and `root`.

To leave room for growth, a core shall process a `.toolconfig.toml` file using the `toolconfig_version` given in the preamble of the file, or a default version number (the earliest) if no `toolconfig_version`  is given.  This way we can expand the semantics over time, e.g., for [#236](https://github.com/editorconfig/editorconfig/issues/236), without breaking existing projects.

A `toolconfig_version` is only valid when given alongside `root=true`.  When processing a file, the core first looks for a `root=true` file and gets the version from that file (version 1 if no `toolconfig_version` is specified).  That way the toolconfig version can affect the lookup of files below the root file.

Cores shall reject `.toolconfig.toml` files having `version` values those cores do not recognize.

> Question: Would semantic features be more useful than discrete versions?

#### Versioning details

- Toolconfig version numbers shall be sequential integers starting from `1`.
- A core that supports version _x_ will reject a file with a `toolconfig_version` > _x_.
- The toolconfig version will _not_ be updated when new keys are added or the allowable values of those keys are changed.
    - A core is still fundamentally a filter of key-value pairs.  We want to easily be able to add new keys and values.
- The toolconfig version _will_ be updated when the semantics of lookup change.  E.g., if we were to add global fallback files or change the conflict-resolution rules, that would require a version bump.

In this way, a `toolconfig_version` is analogous to a `MAJOR` version in [semver 2.0.0](https://semver.org/).

## Keys

### Cores shall ignore keys except those meeting the criteria

This is a major change from EditorConfig files.  Cores shall accept keys that:
- are defined in the specification (bare keys); or
- are in [reverse-DNS](https://en.wikipedia.org/wiki/Reverse_domain_name_notation) form and have at least three components.

and no others.

> Rationale:
> - Restricting bare keys to those in the specification means the standard set of keys will not grow to include keys that we effectively have to support in all plugins because they are widely used (“Hyrum’s Law”).  [XKCD](https://xkcd.com/1172/)
> - Permitting reverse-DNS keys means that users can name their own keys using their own domain names and not collide with other users' keys.
> - Requiring three components in reverse-DNS keys increases the odds that people will use real domain names and thereby reduces the chance of collision.
> - Using reverse DNS (rather than forward) puts the most relevant information is just before the `=`, making it easier to read as `...key = value`.  E.g., `bar.foo.MagicHeaders = true` to set `MagicHeaders`, rather than `MagicHeaders.foo.bar = true`.

### Path to standardization

Cores shall store a map from reverse-DNS keys to bare keys.  When a property is accepted into the specification, the map will be updated.  That way a new property can start out as a reverse-DNS key and, when ready, be migrated to the specification without breaking existing uses of the reverse-DNS key.

### Specifying the type of a key

A key may be of the form `'${type}::${value}'` (split at the first `::`).  The default `type` is `glob`.

To specify a glob that includes a `::`, use `glob::` expressly, e.g., `['glob::*::txt']` to match all `*::txt` files.

### Key categories

Each key shall either be a "team" key or a "personal" key.  "Team" keys may affect the contents of the source-code repository containing a ToolConfig file.  "Personal" keys MUST NOT affect those contents.

Reverse-DNS keys MUST start with `t.` for team or `p.` for personal.

Personal fallback files (e.g., `~/.config/toolconfig`) override personal keys, but not team keys.

> Question: Are "team" and "personal" the right names?  Other options include:
> * "Team": repo, shared, persistent
> * "Personal": user, private, transitory, local
>
> )
>
> Note: "personal fallback files" are not currently specified in this draft :) but [#236](https://github.com/editorconfig/editorconfig/issues/236) makes me think they would be worth supporting if we can.  I think the team/personal distinction might make that possible.
> * For team keys, the file in the repo wins.  Keys from a personal fallback file are only added if they are not specified in the toolconfig files for a particular glob.
> * For personal keys, the personal fallback wins.  Keys from the personal fallback file are added after the toolconfig files are checked, and override any values from those files.
>
> That way you can still have consistency on disk of things like line ending, but people can pick their own editor themes and the like.

## Project-wide settings

Project-wide settings are under table `project::`.  

Example:
```toml
['project::'.tool.isort]
profile = "black"
```

> TBD: whether/how to standardize keys in the project-wide namespace.  Same rules as for other keys?

# Some pros and cons

## Pro

- Permits multiline keys, custom keys, … in a regular form
- No need for a custom parser
- Uses semantics users already understand
- Backward compatible — plugins don’t need to change (except if key names change)
- The “path to standardization” makes it easier to tell which properties are actually being used by OSS projects.

## Con

- Higher core complexity
- Quotation marks required around globs in Toolconfig files
- Chance of confusion about what file to use

# Examples

## .editorconfig straight port

* Rename each `.editorconfig` file to `.toolconfig.toml`.
* Wrap each glob and each string value in `''`.

## EditorConfig/ToolConfig coexistence

This is probably the most likely, at least at first.

* Do the "straight port" only on the root `.editorconfig` file to create a root `.toolconfig.toml` file.
* Add a `project::` table with your whole-project settings.
* Add top-level keys for imports or other changes to file discovery.

<!-- vim: set ft=markdown: -->