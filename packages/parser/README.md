# GameMaker Language (GML) Parser (`gml-parser`)

A parser, project model, and meta-programming tool for [GameMaker](https://gamemaker.io/) projects, which provides the core project-management features provided by [Stitch for VSCode](https://marketplace.visualstudio.com/items?itemName=bscotch.bscotch-stitch-vscode).

This package can also be used independently of Stitch for VSCode to create automations and pipelines for working with GameMaker projects.

**⚠️💀 Use at your own risk, and use source control! This is a meta-programming tool, so it _will_ make changes to and _might_ completely break your project! 💀⚠️**

Stitch is developed by [Butterscotch Shenanigans](https://www.bscotch.net) ("Bscotch"). Support this project by buying [our games](https://www.bscotch.net), [reporting issues](https://github.com/bscotch/stitch/issues), and [contributing](https://github.com/bscotch/stitch/tree/develop/packages/parser).

## Overview

This package was developed to replaced our [Stitch CLI](https://github.com/bscotch/stitch/tree/develop/packages/core), so that we could support newer versions of GameMaker and provide underlying features for using VSCode as an alternate GameMaker IDE via [Stitch for VSCode](https://marketplace.visualstudio.com/items?itemName=bscotch.bscotch-stitch-vscode).

Unlike the Stitch CLI, which is focused on high-level project management, this parser fully models an entire project, including reference and resource tracking.

## Requirements

- [Node.js](https://nodejs.org) v20+
- Windows. Might partially work on other operating systems, but it is developed and tested only on Windows.

⚠️ This project supports a narrow set of GameMaker versions. It does not try to be backwards-compatible with every version of GameMaker, and may not properly handle changes in the most recent versions either. It may break your project if your GameMaker version isn't fully compatible.

## Installation

This package does not provide a CLI, but it can be imported into Node.js projects to make your own pipelines and automations for GameMaker projects.

If you have Node installed, you can use this package by:

1. Opening a terminal
2. Changing the working directory to wherever your scripts live
3. Adding a `package.json` file if you don't already have one (by running `npm init`)
4. Installing this package via `npm install @bscotch/gml-parser` (or the equivalent with another package manager)

Then you can import things from this package (ESM-style):

```js
import { Project } from '@bscotch/gml-parser';

const project = await Project.initialize('path/to/your/project.yyp');
```

## Usage

This package provides a lot of features, which are mostly exposed via instances of the `Project` class. Some examples are provided here, but these docs are incomplete. You can use Typescript's inference/autocomplete and [peruse this package's source code](https://github.com/bscotch/stitch/tree/develop/packages/parser) to discover more parts of the API.

### (Re)load a project

When the parser loads a project it has to discover every asset and parse every line of code, so it can take a while for large projects!

However, once it's been loaded it'll stay up to date whenever you manipulate your project using the Project instance's methods. So you only have to load things once, unless you manipulate your project externally to the Project instance's methods.

```ts
import { Project } from '@bscotch/gml-parser';

// Load a project into memory, which will parse all of the code,
// discover all assets,
// and create a model of the project you can then interact with.
const project = await Project.initialize('path/to/your/project.yyp');

// If you've changed something in the project's files *externally*
// to the Project model, you can do a full reload of the project
// to make sure you're up to date.
await project.reload();
```

### Semantic dependency updates

Changes to declared symbols refresh their existing readers before the updated diagnostics are published. This includes members of anonymous returned structs and aliases passed through other functions. Repeated semantic visits to the same parsed literal share its type identity; a new parse creates new sites and rebinds affected readers. Selecting the same effective configuration avoids redundant macro parsing.

Dependency updates compare declaration locations, member bindings, constructor inheritance and types using an iterative shared-graph representation. This preserves deep annotations and shared return types without expanding them into recursive trees. An unstable update is reported as an analysis failure. Unresolved-name discovery and general assignments that change another file's declaration retain the existing inference limits.

Object YY `properties` contribute pre-creation instance declarations, including inherited properties independent of Create-event inheritance. Metadata supplies primitive types and multi-select list arrays; expression and asset values use conservative `Any` types. Analysis prefers an object's own GML definition, then an inherited GML definition when its Create event is inherited, then the metadata fallback. Assignments to these YY-backed variables on a child establish a child-owned definition, including qualified writes from another event. Removing that assignment restores the effective inherited definition or metadata fallback. Explicit annotations retain their typing behavior. These symbols carry `resourceDefinition` metadata and reject GML-only renames.

### Static declarations

Functions and constructors support comma-separated static initializers, such as `static title = undefined, style = undefined, runs = [];`. Each declared variable retains its own type, definition and static binding in the enclosing function or constructor. Initializers may contain arrays, structs, calls and nested functions with their own comma-separated contents.

### Blocks and control statements

Standalone and nested blocks retain GML's function-local variable scope. Code blocks, switch containers, struct literals and enum bodies accept `{` or `begin` as their opening delimiter and `}` or `end` as their closing delimiter, including mixed pairs. Function and constructor bodies require an opening `{` and accept either closing delimiter. Template interpolation uses its own `{...}` delimiters.

Both `if` and `else if` accept optional `then`. A `for` header accepts trailing semicolons after a nonempty third operation, such as `for (var i = 0; i < 3; i++;)`. An empty third operation uses the normal two separators: `for (;;)`. Enum initializer expressions retain their existing syntax restrictions.

### Expression roots and postfix access

Calls, member access and array indexing apply to complete expression values: `(record).member`, `[10, 20][index]`, `({member: 1}).member`, `(compute)(value)` and `(function(value) { return value * 2; })(2)`. Constructor values support `new (Constructor)(value)` and `new (select_constructor())(value)`. Literal assignment bindings are retained only when the complete right-hand side is that literal; immediate calls and indexing expose their result type instead. Both slots of legacy two-dimensional array and grid access contribute references. At the start of a statement, `{` or `begin` opens a block; parenthesize a struct receiver there, for example `({member: 1}).member = 2;`.

Word-shaped keywords can be dot properties, such as `record.if` or `record.end`. Bare struct keys accept the supported word keywords except `end`, `and`, `or`, `xor`, `not`, `mod`, `div`, `enum` and `function`. A bare `begin` key requires its member colon and does not open a block.

The analysis follows the verified GameMaker 2026 Windows VM boundaries for these new forms. Parenthesized receivers allow array reads and dot-based writes, including `(record).values[0] = value`; direct indexed writes such as `(values)[0] = value` and direct data-structure access such as `(map)[? key]` produce error-severity `INVALID_OPERATION` diagnostics. New parenthesized or literal constructor values require their own following argument list. Broader statement and assignment-target checking retains its existing limits.

### Diagnostics and recovery

`Code.getDiagnostics()` exposes lexical and parser errors in `SYNTAX_ERROR` and annotation errors in `JSDOC`. `Code.reload()` updates these collections together with the recovered symbol model. Malformed annotation components are diagnosed locally while recognizable types and subsequent annotations remain available.

File-level recovery advances through unexpected tokens without changing their absolute source coordinates or the grammar's nested recovery rules. Empty buffers, partial calls and recovered declarations have finite ranges; cursor-like scope and argument ranges can end at EOF. Editor adapters should validate their end-exclusive projections against the target document. A missing block boundary can leave the intended scope ambiguous, and an unexpected internal-analysis failure is reported as a diagnostic rather than silently presenting complete results.

### Comments and annotations

GML comments are transparent to expression parsing, including `///` and `/** ... */` forms. Annotation consumers retain leading statement, call-argument and struct-member documentation. Comments inside expressions or formal parameter lists remain trivia; use `@param` above a function to document its parameters. Adjacent line-style annotations retain their original grouping and UTF-16 source positions. The returned lexer token vector still contains JSDoc tokens even though the parser excludes them from its grammar input.

A backslash in block-comment text does not escape `*/`. An unfinished block comment extends to EOF during editing. Region directives consume their entire LF-terminated line, including trailing punctuation; use LF or CRLF line endings for regions.

### Macro analysis and source positions

Project loading collects GML macros across scripts and object events before interpreting their uses. Select the configuration explicitly when needed:

```ts
const project = await Project.initialize('path/to/your/project.yyp', {
  configuration: 'Debug', // Must exist in this project's configuration tree.
});
project.setAnalysisConfiguration('Release'); // Refreshes affected code synchronously.
console.log(project.analysisConfiguration);
```

When omitted, selection follows the build default: the first child configuration, or the root when there are no children. Macro definitions inherit along the selected configuration's ancestor chain; the nearest override wins. `Code.reload()`, `Asset.reload()` and `Project.reloadYyp()` refresh affected macro users after text or resource changes. External resource retirement removes its analysis without deleting its files.

`Code.content` and public cursor queries use the original UTF-16 source text. Analysis ranges can refer to expanded text; use `Range.source` for author-written spelling and `Range.invocation` for the calling macro's diagnostic anchor. `Code.getReferenceCandidatesAt()` returns every binding at a shared physical spelling. `getReferenceAt()` returns a reference only when those candidates identify one symbol.

`Project.renameEdits()` validates a complete physical edit plan before any write. `Project.renameSignifier()` applies that plan across affected files; `Code.renameSignifier()` uses the same project-wide operation, since a local binding can be spelled in another file's macro body. Ambiguous shared bindings, name capture, non-editable spellings and overlapping edits are rejected. An inactive macro with ordinary code uses must be activated through configuration selection before it can be renamed safely. Filesystem writes are not atomic across files: failed writes are reported after all started writes settle and successful writes have been reanalyzed. Keep source control backups for filesystem operations.

See [macro-aware editing](../vscode/README.md#macro-aware-editing) for replacement syntax, editor behavior and analysis limits.

### View/Manage Project metadata

```ts
// Get the project's directory
project.dir;

// Get the config (see https://github.com/bscotch/stitch/tree/develop/packages/config)
project.stitchConfig;

// Get the names of each GameMaker config
project.configs;

// List the included files
project.datafiles;

// List the folders defined in the resource tree in the IDE as POSIX paths.
project.folders;
```

### Programmatically manage assets

A `Project` instance provides methods for adding and removing assets, which you can use to build pipelines and other programmatic tools.

```ts
// Get a GML file in its parsed state. Returns a Code instance,
// which includes various methods for querying/modifying them.
const code = project.getGmlFile(
  '/path/to/my/project/scripts/some_script/some_script.gml',
);

// Find an asset. Assets are represented by Asset instances,
// which include a variety of methods to query and manipulate them.
const asset = project.getAssetByName('a_room_or_sprite_or_whatever_name');

// List the assets found in a given asset-tree folder
await project.listAssetsInFolder('some/folder', { recursive: true });

// Rename an asset-tree folder (equivalent to "moving" it)
await project.renameFolder('old/folder/path', 'new/folder/path');

// Create an asset-tree folder
await project.createFolder('new/folder/path');

// Rename an asset, including all of its references in code and by other asset definitions.
await project.renameAsset('old_name', 'new_name');

// Delete an asset from the project. This does not remove code
// references, but does try to clean up other kinds of references.
// E.g. removing a sprite will also remove references to that sprite
// in Object definitions, and removing an object asset will remove
// its references as a parent to any of its children.
await project.removeAssetByName('unwanted_asset_name');

// Create a sound asset from an audio file
await project.createSound(
  'folder/subfolder/my_new_sound',
  '/path/to/source/file.wav',
);

// Create a sprite asset from an image
await project.createSprite(
  'folder/subfolder/sp_my_sprite',
  '/path/to/source/file.png',
);

// And so on and so on. You can create new objects, rooms, etc.
// Each asset is modeled by an Asset instance, which will allow
// you to do further queries and manipulations (like adding a sprite
// to a room, or adding a new object event, or setting the code
// for a script, or adding a sprite to an object, or setting an
// object's parent, etc)

// Import assets from another project into this one
await project.import(someOtherProject, {
  /* import options */
});

// Sync the project's Included Files with the files found on disk
await project.syncIncludedFiles();

// Ensure that a discovered asset's yy file is represented
// by an entry in the project's yyp file. Useful for recovering
// orphaned assets!
await project.addAssetToYyp('paty/to/orphaned/resource.yy');
```
