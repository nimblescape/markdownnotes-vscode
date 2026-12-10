<!--
SPDX-License-Identifier: MIT
© 2026 Hannes Stauss (scalarion@nimblescape.com)
Licensed under the MIT License. See LICENSE in the repository root for details.
-->

# Requirements

This document lists what nimblescape Markdown Notes must do. Each requirement
has an ID as its heading, so that code, tests and pull requests can link to
it, for example `[R-NOTE-001](docs/requirements.md#r-note-001)`.

The extension adds notes to Markdown files. A note is a footnote of the
Markdown text ([decision 8](#decisions)), so the file stays plain Markdown:
GitHub, the main target, and other Markdown tools show each note as a
footnote at the end of the page. Several authors can answer a note and each
other, so a note is a tree of answers. VS Code shows the text of the notes in
one place, the side view "Notes" of the extension, next to the text that each
note is about: its highlight in the text editor and in the Markdown preview,
as the highlights of a marker pen on paper.

This document holds the full text of each requirement and the decisions of
Hannes; no other file of the repository repeats them
([decision 69](#decisions)). The decisions that wait for Hannes are in the
Claude document [One plan of all products](https://claude.ai/artifact/SatbygA2FkJiW3ob623NEy)
([decision 66](#decisions)).

## Plan

The plan of Markdown Notes is a part of the Claude document
[One plan of all products](https://claude.ai/artifact/SatbygA2FkJiW3ob623NEy) ([decision 66](#decisions)). It lists
the decisions on Markdown Notes that wait for Hannes, among them the first
release, each with a short description and a recommendation. The built steps 1 to 93 keep the numbers that
the code, the tests and the documents name; their list is in the
[last version of the plan file](https://github.com/nimblescape/markdown/blob/23c2c0a/docs/plan.md#72-nimblescape-markdown-notes) in the
history of nimblescape Markdown.

## General

### R-GEN-001

**Built-in editors.** The extension extends the editors that VS Code has for
Markdown files: the text editor and the Markdown preview. It adds one view of
its own, the side view of [R-SIDE-001](#r-side-001), and uses no comment
threads of VS Code and no Comments view ([R-GEN-009](#r-gen-009)). It
changes no other part of a Markdown file than the parts of a note: its
definition, its reference and its start marker, and the comment of the format
at the top of a file with notes ([R-NOTE-007](#r-note-007)).

The visual editor of VS Code (`vscode.markdown.editor`, which VS Code names
"Markdown Editor" too) offers extensions no stable API to show or edit
content there: it renders
with its own engine, `@vscode/markdown-editor`, which takes no markdown-it
plugin; its comments come from the proposed API `agentEditorComments`, which
only extensions of VS Code may use; and its only contribution point is
`markdown.codeBlockEditorProviders` for code blocks. Until VS Code offers a
stable API, the extension does not show notes in the visual editor of VS
Code ([R-GEN-002](#r-gen-002)), and the view "Markdown Editor" of a
Markdown file is the editor of a whole file of the extension instead
([R-PREV-006](#r-prev-006)). The notes stay in the file there as they are,
and the side view works with it.

### R-GEN-002

**Marketplace rules.** The extension follows the rules of the Visual Studio
Marketplace. It uses no proposed VS Code API, because the Marketplace does
not accept extensions that use one. It supports VS Code 1.125 and later.

### R-GEN-003

**Restricted Mode and privacy.** The extension works in Restricted Mode and in
virtual workspaces. It runs no program and collects no telemetry. Its own code
connects to no address; the sign-in of [R-GEN-006](#r-gen-006) goes through the
GitHub authentication of VS Code. It changes a file only when the user saves,
adds, answers or deletes a note; the save of a file with notes formats it and
adds the comment of the format ([R-FMT-001](#r-fmt-001),
[R-NOTE-007](#r-note-007)). A file that an editor only shows keeps its text.

### R-GEN-004

**Licenses.** `THIRD-PARTY-NOTICES.md` names every package that the build
bundles into the package, with its version, its license and the place of its
source code, and holds the text of each license.

### R-GEN-005

**Name and release.** The name is `nimblescape-markdownnotes`, the display
name "nimblescape Markdown Notes", and the extension ID
`nimblescape.nimblescape-markdownnotes`. The repository is
`nimblescape/markdownnotes-vscode`; Hannes renamed it from
`nimblescape/nimblescape-markdown-notes` on 2026-10-30, and GitHub forwards
the earlier addresses to it. Its sister
extension nimblescape Markdown Paper is
`nimblescape.nimblescape-markdownpaper` in
`nimblescape/markdownpaper-vscode`. All other names have no hyphen in
"markdownnotes" either ([decision 33](#decisions)): the npm package
`@nimblescape/markdownnotes` and its command `markdownnotes`
([R-FMT-004](#r-fmt-004)), the name `nimblescape-markdownnotes` of the
format in the comment of the format ([R-NOTE-007](#r-note-007)) and the
scheme `markdownnotes` of the clean editing view. The settings and commands
keep the form `nimblescape.markdownNotes.*`. The repository got its new
name before the first publish of the npm package, because the trusted
publisher of npmjs.com names the repository. The federated credential of the
Marketplace also names the repository, so its
[setup](../CONTRIBUTING.md#setup-of-a-repository) runs again before the
first release. The publisher is `nimblescape`.
The release uses the same workflows as the other extensions of the
publisher (`release.yml`, `marketplace-identity.yml`) and follows the
[release rules](../CONTRIBUTING.md#release-rules) of the publisher. Nobody
publishes the extension until Hannes asks for it, and nothing is published
before the release ([R-GEN-017](#r-gen-017)). For now there is no release
([decision 48](#decisions)): the extension and the npm package are not
published, and the npm package is installed from GitHub only.

### R-GEN-006

**GitHub sign-in.** The extension requires a sign-in with GitHub, so that the
author of every note and every answer is always known. It uses the GitHub
authentication of VS Code (the accounts menu of VS Code). Before the user adds
or answers a note, the extension asks for the sign-in when the user is not
signed in; without a sign-in, it writes no new note and no answer. The
author of a new note or answer is the GitHub login of the signed-in account.
The user cannot type another author. Reading, editing and deleting need no
sign-in ([decision 3](#decisions)).

### R-GEN-007

**Only additions.** The extension only adds to the Markdown support of VS
Code, as an overlay, and replaces no part of it. The text editor, the
Markdown preview and the Markdown extensions of other publishers work as
without it, for example the extensions of Matt Bierner for Mermaid diagrams,
emoji, footnotes, checkboxes and the GitHub styles of the preview. The
extension adds:

- decorations, folding ranges, hovers and warnings in the text editor;
- a markdown-it plugin that changes only the footnotes that are notes, with
  their references and start markers, and gives every other token to the
  rules of the preview and of the other plugins;
- styles and a script of the preview that apply only to its own elements;
- the side view ([R-SIDE-001](#r-side-001));
- a formatter of Markdown files ([R-FMT-001](#r-fmt-001)), which the user can
  replace with another one.

The tests render the notes together with the markdown-it plugins of these
extensions, in both orders of the plugins: markdown-it-footnote,
markdown-it-emoji and markdown-it-task-lists in the major versions of the
extensions, the fences of Mermaid, and the frame of the GitHub styles around
the page. The rules of the notes run before the rules of markdown-it-footnote,
so that plugin never shows a note as a footnote, and the plugin of the
extension never renders the other footnotes itself: two footnote plugins
would write the list of the footnotes twice. A footnote in the text of a note
is a footnote of the page. A check in VS Code 1.143 with the five extensions
of Matt Bierner showed the emoji, the footnotes, the checkboxes, a Mermaid
diagram and the GitHub styles in the text.

### R-GEN-008

**Footnotes in the preview.** The Markdown preview of VS Code shows no
footnotes without an extension. The extension therefore names the extension
"Markdown Footnotes" of Matt Bierner (`bierner.markdown-footnotes`) in its
`extensionPack`: VS Code installs it together with the extension, and the
user can disable or uninstall it on its own. The extension works without it;
the preview then shows the other footnotes of a file as text. A repository of
documents can recommend the extension to everyone who opens it, in its file
`.vscode/extensions.json` ([user guide](guide.md#recommend-the-extension-in-a-repository)).

### R-GEN-009

**Where the text of the notes shows.** The text of the notes shows in one
place only, the side view ([R-SIDE-001](#r-side-001),
[decision 15](#decisions)):

- The text editor never shows the text of a note and its markers: the notes
  are always collapsed ([R-TEXT-005](#r-text-005)), and the start markers
  and the references are hidden ([R-NOTE-006](#r-note-006)). It shows no
  boxes of comments, no `+` for a new note and no icons in the left margin.
- The Markdown preview shows no icon and no callout of a note, only the
  highlights ([R-PREV-001](#r-prev-001)).
- The text editor and the preview show the highlight of each note, the text
  that the note is about, also while the side view is closed
  ([R-GEN-011](#r-gen-011)), and a click on a highlight selects its note,
  opens the side view and scrolls it to the note
  ([R-SIDE-007](#r-side-007), [decision 86](#decisions)).

The side view shows the whole text of a note also as the file holds it, in
its text view ([R-SIDE-002](#r-side-002)). The settings `showNotesIn`,
`expandInEditor`, `collapseInEditor`, `keepNotesCollapsed`,
`showCalloutOnHover`, `showInPreview`, `showIconsInPreview` and
`showFunnels` of earlier versions have no effect.

### R-GEN-010

**Where a link of a note opens.** A click on a link to a file in the text of
a note opens the file in a new window of VS Code, so that the Markdown file
and its preview stay as they are. The text of the notes shows only in the
side view ([R-SIDE-005](#r-side-005)). The setting
`nimblescape.markdownNotes.openLinksIn` chooses the place:

- `newWindow` (the default): a new window of VS Code. A file that a tab of
  VS Code shows already opens in that tab, also in another window.
- `editor`: the editor of VS Code.
- `system`: the program of the system for the file, for example the PDF
  viewer. A file that is no document or image, which could be a program,
  opens only after the user agrees.

A web link or a mail link opens with the system in each case, and a link to a
place of the Markdown file itself in its editor.

### R-GEN-011

**Show and hide the highlights.** The highlight of a note is the text from
its start marker to its reference ([R-NOTE-006](#r-note-006)), as the
highlight of a marker pen on paper. The highlights can show or be hidden,
and while they show, they have a good contrast:

- The setting `nimblescape.markdownNotes.showHighlights` (on by default)
  shows the highlights in the text editor and in the Markdown preview.
- The highlights do not depend on the side view "Notes": they show also
  while it is closed, and opening or closing it does not change them. This
  replaces the earlier rule that closing the side view also hides the
  highlights ([decision 28](#decisions)).
- The title of the text editor and of the preview of a Markdown file has the
  button "Hide Highlights" (a highlighter pen with a stroke) while the
  highlights show, which turns the setting off, and else the button "Show
  Highlights" (a highlighter pen over its line), which turns the setting on
  and does not open the side view. The icon shows what a click does, and the
  tooltip names it. The pen is an icon font of the extension, so that VS
  Code draws it in the icon color of the theme, as its own codicons
  ([decision 26](#decisions)). The button changes the setting in the
  settings of the workspace when they hold a value, else in the settings of
  the user. The Command Palette has the same commands.
- A hidden highlight shows while the pointer rests on its text, in the text
  editor and in the preview, and a click on it selects its note
  ([R-SIDE-007](#r-side-007)). In the preview it goes away when the pointer
  leaves the text. VS Code tells an extension the place of the pointer in
  the text editor only when it asks the hover providers, and tells no event
  when the pointer leaves the text; so in the text editor the highlight
  stays until the pointer rests on other text, the cursor moves or the side
  view opens.
- The highlight of the selected note of the side view always shows, strong
  and with a frame in the color of the note ([R-NOTE-006](#r-note-006)).
- A change of the setting deselects the selected note of every document, in
  the text editor, in the preview and in the side view. The open editors of
  the side view stay.

A change of the setting renders the open previews again.

### R-GEN-012

**API for other extensions.** The extension gives other extensions a
versioned API, so that nimblescape Markdown Paper adds its parts to a
Markdown file with notes without this extension knowing anything of papers:

- The export of the extension has `getAPI(version)`, as the Git extension of
  VS Code: `getAPI(1)` returns version 1 of the API, and a version that the
  extension does not know returns `undefined`.
- Version 1 has `fileOf(uri)`: the URI of the file behind a document of the
  clean editing view ([R-TEXT-009](#r-text-009)), or `undefined` for another
  document, because the page preview and the PDF of Markdown Paper read the
  file with its notes and footnotes.
- Each further part has a call that registers it and returns a disposable
  that removes it again ([decision 32](#decisions)):
  - `registerFormatStep({ applies(lines, file), format(lines, file) })`: a
    step of the formatter after the steps of the notes, in "Format Document"
    of a file and in the format on save ([R-FMT-001](#r-fmt-001)). `file` is
    the URI of the file. A Markdown file that a step formats gets the format
    on save also without notes. A step that fails, or returns no lines,
    changes nothing. When the steps change the text, the steps of the notes
    run again, and the other steps after them while the text still changes,
    at most three times: so a step that writes the markers of a list gets
    the anchors of its captions in the same format
    ([R-GEN-016](#r-gen-016)). A step must keep a text that it formatted as
    it is. In the clean editing view, the steps format the text of the file
    in "Format Document" of the view and before its save
    ([decision 81](#decisions)).
  - `registerHiddenBlocks({ find(lines) })`: blocks of whole lines at the
    end of a file that the clean editing view leaves out
    ([R-TEXT-009](#r-text-009)), such as the database of the sources of
    Markdown Paper. Text typed in the view goes before them, and a file that
    the view writes anew keeps them at the end. A file with such a block
    opens in the view too.
  - `registerHiddenMarkers({ find(lines) })`: markers in the lines of a
    file, each by its line and its start and end in the line, that the
    clean editing view leaves out ([R-TEXT-009](#r-text-009)), such as the
    start marker `<wbr><!--[research-->` of a passage that Markdown Paper
    marks for research. An edit of the view keeps each marker as the start
    marker of a note: text typed at its place goes before it, and a file
    that the view writes anew keeps it at its text. A marker that a command
    writes into the view goes into the file and out of the view. A file
    with such a marker opens in the view too.
  - `registerGeneratedParts({ find(lines) })`: the parts of a file that a
    format step of the other extension writes, which the clean editing view
    keeps read-only ([R-TEXT-009](#r-text-009)): parts of a line, each by
    its line and its start and end in the line, such as the text of a
    citation between its square brackets, and blocks of whole lines, each by
    its first and its last line, such as an entry of the reference list or a
    generated list with its markers. Text typed into a part or at the edge of
    a part of a line, and a change of a piece of a part, go back; a change
    that takes a whole block, or a whole part of a line with text around it,
    stays. A part with `locked: true`, such as an entry of the reference list
    or a generated list, goes back also with a change that takes the whole
    part ([decision 88](#decisions)).
  - `registerFrontMatterSchema({ schemaOf(file, text), onDidChange })`: the
    rules of the front matter of a file in the clean editing view
    ([R-TEXT-009](#r-text-009), [decision 75](#decisions)): `schemaOf`
    returns `{ schema, readOnly }`, the JSON schema (draft 2020-12) of the
    front matter and the keys whose lines stay as they are besides the keys
    that the schema marks `readOnly`, or `undefined` when the extension has
    no rules for the file. `onDidChange` tells that the rules can have
    changed, for example after a change of a layout. The first extension that
    gives rules for a file wins.
  - `registerSlashCommand({ label, description, detail, selection, run(editor, range) })`:
    a slash command after the commands of the notes
    ([R-EDIT-008](#r-edit-008)), with the same rules. The label is a slash
    and small letters that no other command has, or the call throws. `run`
    gets the text editor at the place of the removed command; an edit of the
    clean editing view goes into the file, as every edit of the view. A
    command with `selection: true`, such as `/research` of Markdown Paper,
    works on selected text: the list offers it only when the typed slash
    replaced selected text, VS Code puts the text back as for `/note`, and
    `run` gets the range of that text. A command without it shows only when
    the slash replaced no text. A command that fails shows a message.
  - `registerEditorPlugin(name, connect)`: the part in the
    other extension of a plugin of the editor of a whole file
    ([R-TEXT-010](#r-text-010)). The package.json of the other extension
    names the scripts of its plugins in
    `contributes["nimblescape.markdown.extensions"].editorScripts`, and the
    page of the editor loads them before the editor starts (the plugins of
    other extensions of the specification of nimblescape Markdown,
    [R-PLUGIN-002](https://github.com/nimblescape/markdown/blob/main/docs/plugins.md#r-plugin-002),
    and [R-VSC-008](#r-vsc-008)).
    `connect` gets the channel of the plugin in the panel of each editor,
    also of the editors that are open already, and may return what to
    dispose when the panel closes; the messages of the page that came before
    wait for it. The name is the name of the plugin on the page; the plugins
    `notes` and `figures` of this extension keep their names, or the call
    throws.
- Checks of other extensions need no call: an extension sets its diagnostics
  on the file that `fileOf` names, as the notes do. Markdown Paper writes no
  lines into the comment of the format: a paper names its layout in its
  front matter. A part that changes the meaning of an earlier one raises the
  version.
- The command `markdownpaper format` of Markdown Paper calls the library of
  the npm package of the notes ([R-FMT-004](#r-fmt-004)) and then its own
  steps, so that one command formats a file of a paper project
  ([decision 34](#decisions)).

### R-GEN-013

**Close to Markdown.** Each new form that the extension writes into a
Markdown file stays as close to plain Markdown as it can: a form of plain
Markdown comes before a hidden comment of HTML or an anchor, and a hidden
part comes only where plain Markdown has no form for it. GitHub, the
Markdown preview and other Markdown tools then show the text without the
extension. A link to a section, for example, names the ID that GitHub gives
its heading and adds no anchor ([R-XREF-003](#r-xref-003),
[decision 36](#decisions)).

### R-GEN-014

**Everything in the requirements.** Everything that is decided or built for
the extension gets a requirement in this document, in the same change that
builds it: each decision of Hannes also gets an entry in
[Decisions](#decisions) with the choice that it replaced, and each open
question a decision in the [one plan of all products](https://claude.ai/artifact/SatbygA2FkJiW3ob623NEy), which it
leaves when Hannes decides it ([decision 66](#decisions)). A
decision that changes an earlier requirement changes its text, so that this
document describes the extension as it is.

### R-GEN-015

**A clean specification.** This document states each requirement and each
decision as a clean summary, without the words of the requests and without
the history of the discussion ([R-GEN-014](#r-gen-014)). The same holds for
every file of the repository: the other documents and the comments of the
code.

### R-GEN-016

**Document driven.** The Markdown file holds everything that a reader needs
on GitHub, in another viewer of Markdown or as an AI agent. The formatter
writes it into the file and keeps it current, in VS Code and on the command
line: the code of each listing, the link of its caption and the cite of its
source ([R-CODE-002](#r-code-002)), the numbers of the captions and of the links
([R-XREF-001](#r-xref-001), [R-XREF-002](#r-xref-002)), the values of the
front matter in the text ([R-XREF-004](#r-xref-004)), and the generated lists
and the reference list of Markdown Paper ([R-GEN-012](#r-gen-012)). Two
limits apply ([decision 42](#decisions)):

- **Reliable:** the formatter writes only what it computes from the file and
  its source files alone, the same in VS Code and on the command line. A file
  that an edit outside VS Code left with old numbers or old code fails
  `markdownnotes format --check` in the check of a pull request.
- **No broken references:** the formatter changes nothing that other files
  link to. Headings get no numbers, because a number would change the ID that
  GitHub gives the heading ([R-XREF-003](#r-xref-003)); a link shows the
  number of its chapter instead, for example `[Chapter 2.1](#methods)`.

The renderer of Markdown Paper adds only the look: the layout, line numbers
in front of code, the numbers of the headings, page numbers and the dotted
lines of the lists. It does not number the captions
again.

Markdown Paper writes the table of contents, the list of figures, the list of
tables and the list of listings into the file with its steps of the
formatter, each as a list of links between two hidden markers under a
heading that the author writes: `toc`, `lof`, `lot` and `lol`. The link texts
hold the numbers. The formatter of Markdown Notes gives each caption of a
kind whose list the file holds an anchor, with the name that `/ref` gives it,
so that each entry of the list links to it:

```markdown
## List of listings

<!-- lol -->
- [Listing 1: Reading the fields](#lst-reading-fields)
<!-- /lol -->
```

### R-GEN-017

**Nothing published before the release.** Neither the extension nor the npm
package `@nimblescape/markdownnotes` is published before the release: no
version goes to the Visual Studio Marketplace or to npmjs.com outside the
release workflow, which Hannes starts ([R-GEN-005](#r-gen-005),
[decision 47](#decisions)). For now there is no release
([decision 48](#decisions)), so the install from GitHub is the only way to
get the package. Until the first release, a person, a test, an AI agent or
another repository, for example nimblescape Markdown Paper or a paper
project, installs the package from this GitHub repository: it builds the
package from a clone at a fixed commit with
`npm ci --ignore-scripts && node esbuild.mjs --production && npm pack ./cli`
and installs the file `nimblescape-markdownnotes-<version>.tgz` that
`npm pack` writes ([CONTRIBUTING.md](../CONTRIBUTING.md#npm-package)).
`npm install github:nimblescape/markdownnotes-vscode` does not give the
package, because it installs the extension at the root of the repository,
and the bundles of `cli/dist/` are not in Git.

The extension uses the npm packages of nimblescape Markdown, which are not
published before their release either. Until then, the script
`scripts/install-markdown.mjs` (also the script `postinstall`) builds them
from a clone of the repository of nimblescape Markdown at a fixed commit and
installs them with the libraries that they use, in the versions of the lock
file of that commit, without a change of
`package.json` and `package-lock.json` ([decision 63](#decisions)). The
repository of nimblescape Markdown is public, so git reads it without a
token, also in CI, which runs the script after `npm ci --ignore-scripts`
([decision 64](#decisions)).

### R-GEN-018

**Fixes of the code review.** The code review of 2026-10-28 left three
fixes of the code that change no feature. They came after step 35
([decision 54](#decisions)) and are built (step 78):

- A queue of writes for each file: two changes of the notes of one file,
  for example a save of an answer and a new note, run one after the other.
  A change that VS Code does not write into the file gives a problem of its
  own. A new note or a new footnote whose place an earlier change of the
  extension changed while it waited is not written, and its message asks
  the user to choose the place again. A write to a file also waits until
  the clean editing view of the file closed the tab of the file behind it,
  because VS Code asks to save a file with changes whose tab closes.
- Tests of the scripts of the side view and of the Markdown preview
  (`media/notesView.js`, `media/markdownPreview.js`) in a page of
  happy-dom, and a type check of the scripts with the types of the browser
  (`media/tsconfig.json`).
- ESLint for the sources with the recommended rules of ESLint and of
  typescript-eslint, run by CI. TypeScript stays at version 6.0, the newest
  version that typescript-eslint supports; TypeScript 7 has no compiler API
  for it.

## Notes

### R-NOTE-001

**Syntax.** A note is a footnote of a Markdown file
([decision 8](#decisions)): a reference in the text, and a definition after
the block of the reference, whose first line is the header of the note
([R-NOTE-002](#r-note-002)). The body of the note follows in normal Markdown
syntax, with each line indented by four spaces:

```markdown
The agents <wbr><!--[note-7k2q-->change the work of teams[^note-7k2q] in three ways.

[^note-7k2q]: **hannes** · 2026-10-28 10:15+01:00

    Which three ways?
```

The start marker `<wbr><!--[note-7k2q-->` before the text and the reference
`[^note-7k2q]` after it mark the highlight of the note
([R-NOTE-006](#r-note-006)). A footnote is a note only when its label has the form of the label of a note
([R-NOTE-003](#r-note-003)) and its first line is a header. Every other
footnote is no note but a standard footnote, which the side view shows and
edits as a footnote ([R-FOOT-001](#r-foot-001)).

The extension finds the notes as the Markdown preview does, with markdown-it
and the options of the preview. So a footnote or a reference in a code block,
in a code span, in the front matter of the document and in a block of HTML is
no note. A note holds no note: a reference in the text of a note names no
note.

### R-NOTE-002

**Header.** Each answer of a note starts with a header line: the GitHub
login of the author in bold ([R-GEN-006](#r-gen-006)), a middle dot, and the
date and time of the answer in minutes, in the local time of the author with
the offset of the zone, or `Z` for UTC:

```markdown
**hannes** · 2026-10-28 10:15+01:00
```

The extension shows the date in the local time of the reader, for example
`2026-10-28 09:15` for a reader in UTC, and the local time of the author as
the tooltip of the date, for example "2026-10-28 10:15 at the author
(UTC+01:00)". GitHub shows the header line as it is. The extension writes the
header itself and keeps it as it is when it saves an answer.

### R-NOTE-003

**Label.** The label of a note is `note-` and four random small letters or
digits, for example `note-7k2q`. The extension draws the label of a new note
anew until no footnote of the file uses it, so that two notes of different
branches of a repository hardly ever get the same label. A label never
changes, also when a note is added before it, and the user does not see it:
the side view names a thread by the line of its note.

### R-NOTE-004

**Threads.** Different authors can answer a note and each other, as in a
discussion on Reddit. A note is therefore a thread: its first answer, the
text of the note, and a tree of replies ([decision 9](#decisions)). Each
reply is a block quote with its own header and body, after the answer that
it replies to. A reply to a reply stands in the block quote of that answer,
so its depth is the number of its quote markers:

```markdown
[^note-7k2q]: **hannes** · 2026-10-28 10:15+01:00

    Which teams?

    > **anna** · 2026-10-28 11:02+01:00
    >
    > The teams of the plan.
    >
    > > **hannes** · 2026-10-28 11:30+01:00
    > >
    > > Thanks, then I change the text.

    > **bob** · 2026-10-28 12:00+01:00
    >
    > Another answer to the note.
```

A block quote whose first line is a header starts a reply; every other block
quote belongs to the body of its answer. The replies to an answer stand in
the order of the file, after the body of the answer. The side view shows the
tree: the replies to a reply indented below it. GitHub shows the tree as
nested block quotes.

### R-NOTE-005

**Place of a note.** The definition of a note stands after the outermost
block that holds its reference: after the whole list, the whole table or the
whole block quote, at the start of the line, with a blank line before and
after it. The notes of one block stand in the order of their references. The
lines of a note after its header are indented by four spaces, also the blank
lines of a block quote of a reply. In this form, GitHub and the other
Markdown viewers read the note as a footnote, and the text after it stays
outside the note.

The reference never stands in the text of a link, where it breaks the link on
GitHub, nor in a code span: the extension writes it after the link or the code
span. A reference in a heading changes the anchor of the heading on GitHub,
so the extension warns at it ([R-TEXT-008](#r-text-008)).

### R-NOTE-006

**Highlight of a note.** A note belongs to an exact text, its highlight, as
the highlight of a marker pen on paper: from its start marker
`<wbr><!--[note-7k2q-->` to its reference `[^note-7k2q]`, the end marker of
the highlight. The user selects the text in the text editor and adds the
note ([R-EDIT-003](#r-edit-003)).

- Every note has one start marker. The start marker is `<wbr>` and a comment
  with `[` and the label of the note, inside the line, so it ends no
  paragraph, and GitHub and other renderers show the text without it.
- The start marker holds the color of the note after the label, for example
  `<wbr><!--[note-7k2q green-->` ([R-TEXT-006](#r-text-006)). A marker
  without a color name has the default color.
- The start marker always starts with `<wbr>`. GitHub (cmark-gfm) reads a
  comment at the start of a line as an HTML block, which ends the paragraph
  and shows the rest of the line without Markdown; the empty element `<wbr>`
  before the comment keeps the line a line of the paragraph, also at the
  start of a paragraph, a list item or a block quote. A reader also accepts
  a start marker without `<wbr>` inside a line. The text editor warns at a
  start marker without `<wbr>` at the start of a line, and at a note without
  a start marker ([R-TEXT-008](#r-text-008)); "Format Document" adds both
  ([R-FMT-002](#r-fmt-002)).
- A highlight holds text: a start marker directly before the reference
  highlights no text, which the text editor warns at, and the text editor
  and the preview show no highlight for it. The extension adds no note
  without a highlight.
- A highlight stays in one block of text: its paragraph, its heading, its
  list item or its table cell. The highlights of several notes can overlap.
- While the setting `showHighlights` is on ([R-GEN-011](#r-gen-011)), the
  text editor and the preview show each highlight in the color of its note,
  with a background and a line below the text, so that it stands out of the
  text. In the preview a highlight is strong under the pointer. The
  highlight of the note that the side view selects is strong, with a frame
  in the color of the note, in the text editor and in the preview
  ([decision 10](#decisions)), also while the other highlights are hidden.
  While a note is selected, the highlights of the other notes are dimmed.
  The overview ruler of the text editor has a mark in the color of each
  highlight that shows.
- In the text editor the start marker and the reference never show, also not
  on the line of the cursor, because the extension writes them and the user
  does not edit them:
  - The cursor steps over a hidden marker as over one place: a move into a
    marker goes to its edge in the direction of the move, and past the
    markers that follow it directly; a click goes to the nearer edge.
  - Backspace and Delete next to a hidden marker delete the character on the
    other side of the marker, and the keys that delete a word
    (Ctrl+Backspace and Ctrl+Delete, on macOS Alt) the word there. No key
    deletes a part of a marker. Other edits of the file, for example "Find
    and Replace", still change the text as it is.
- A click with the mouse on a highlight in the text editor, in the preview
  or in the editor of a whole file ([R-TEXT-010](#r-text-010)), also on a
  hidden highlight, selects its note, opens the side view and scrolls it to
  the note ([R-SIDE-007](#r-side-007), [decision 86](#decisions)). The
  cursor stays in the text.

This is [decision 6](#decisions), with [decision 16](#decisions) and
[decision 17](#decisions).

### R-NOTE-007

**Comment of the format.** Each file with notes holds a comment that names
the format of the notes, like a DOCTYPE, so that a program knows that the
file is a document with notes and how to read it. The
[specification of the format](format.md) is a file of the repository.

- The first line names the format, its version and the address of the
  specification:
  `<!-- nimblescape-markdownnotes v1.0.0 spec=https://github.com/nimblescape/markdownnotes-vscode/blob/main/docs/format.md`.
  The name of the format has no hyphen in "markdownnotes" since 2026-10-30
  ([decision 33](#decisions)); a comment of the earlier name
  `nimblescape-markdown-notes` counts as older and is written anew. A
  comment with the address of the repository before its rename on
  2026-10-30 stays as it is, because GitHub forwards that address. Short
  lines of words follow, which tell an AI agent to read the specification
  before it reads, changes or adds a note, and the last line is `-->`.
  GitHub and the Markdown preview do not show the comment.
- In a file whose notes are hidden from other viewers
  ([R-HIDE-001](#r-hide-001)), the first line holds the word `hidden` after
  the version: `<!-- nimblescape-markdownnotes v1.0.0 hidden spec=…`. A
  first line without the word means the visible form. The words of the
  comment say that in a file with `hidden`, each note is an HTML comment.
- The comment stands at the top of the file, with a blank line after it. It
  does not interfere with a front matter: a YAML (`---`) or TOML (`+++`)
  front matter stays the first block of the file, and the comment follows
  it. The comment stays an HTML comment and does not move into the front
  matter ([decision 50](#decisions)).
- The extension writes the comment with a change of a note and with the save
  of a file with notes, never because an editor only shows a file
  ([decision 20](#decisions)): a file that an editor, a diff view or the
  Markdown preview only shows keeps its text. Each change of a note that the
  extension writes brings the comment too: the first note brings it, and the
  last note takes it away with the blank line after it. Undo removes the
  comment with the note. The save of a file with notes adds a missing
  comment; the auto save after a delay and "Save without Formatting" do not.
  The setting `nimblescape.markdownNotes.addFormatComment` (on by default)
  turns this off for the save; a change of a note still brings the comment.
- The version is a semantic version ([decision 21](#decisions)): a higher
  major version is a form of the notes that an older version reads wrongly,
  and has its own specification; a higher minor version adds optional
  elements that an older version reads and keeps; a higher patch version
  changes only the words of the comment or of the specification. After the
  first release, each change of the form of the notes raises the version.
- The extension writes a comment anew only when its own version is higher
  than the version of the comment in the file. A comment of an equal or
  higher version stays as it is, also when its words differ, so that two
  versions of the extension do not change it back and forth. A comment
  without a version counts as older.
- A file without the comment has notes too, for example a file from before
  this version: the extension reads its notes as always
  ([decision 11](#decisions)).
- When the comment names a higher major version of the format than the
  extension knows, the extension changes no note of the file and says why,
  and its formatter keeps the file as it is. A higher minor or patch version
  does not stop it.
- The text editor folds the comment into its first line, as it folds a note
  ([R-TEXT-005](#r-text-005)).

### R-NOTE-008

**Todo notes.** A note can be a todo, a task that the user marks completed
([decision 30](#decisions)). The header of the first answer of a todo note
ends with a middle dot and its state: `todo` while it is open, `done` when
it is completed:

```markdown
[^note-7k2q]: **hannes** · 2026-10-29 18:30+01:00 · todo
```

- GitHub shows the header as it is, so a reader there sees the state too.
- `/todo` in the text editor adds a todo note ([R-EDIT-008](#r-edit-008)).
- The side view shows a check box at the start of the header of a todo
  thread: empty while the todo is open, checked when it is completed. A click
  on it changes the state, and the extension writes `done` or `todo` into the
  header. The date of the answer stays.
- Only the first answer holds the state. The extension writes no state into
  the header of a reply, and keeps the header of a reply as the file holds
  it. When the first answer goes, its state goes to the answer that takes its
  place ([R-EDIT-004](#r-edit-004)).
- The todo filter of the side view shows the open or the completed todos
  ([R-SIDE-008](#r-side-008)).

## Text editor

### R-TEXT-001

**Notes in the text editor.** Dropped ([decision 15](#decisions)). The text
editor showed each note in a box of the comments API of VS Code below the
note, as the extension GitHub Pull Requests shows the comments of a pull
request. The side view is the only place of the text of the notes
([R-GEN-009](#r-gen-009)).

### R-TEXT-002

**Collapsible boxes.** Dropped with the boxes of
[R-TEXT-001](#r-text-001), and with them the setting `expandInEditor`.

### R-TEXT-003

**Dimming after the cursor.** Dropped: the text editor never shows the text
of a note ([R-TEXT-005](#r-text-005)), so there is no note to dim or to
stand out.

### R-TEXT-004

**Markdown inside a note.** Dropped: the text editor never shows the text of
a note. The side view shows it rendered, and as the file holds it in the
text view of a thread ([R-SIDE-002](#r-side-002)).

### R-TEXT-005

**Collapsed notes.** A Markdown file with notes opens in the clean editing
view, which shows no markup ([R-TEXT-009](#r-text-009)). The text editor of
the file itself, after "Open File with Markup", never shows the text of a
note either: every note is collapsed, and nothing expands it. The editor
folds the lines of the definition of the note together with the blank lines
before it into the last line of text before the note, so that this line
stays and the note does not. VS Code shows the end of this line with "⋯"
and, after the setting `editor.foldingHighlight`, with the background of a
folded line.

- The fold keeps the blank lines after the note, so that the paragraph break
  after the block of the note stays.
- Notes with only blank lines between them share one fold.
- After a list item of one line, the fold starts on the line of the item.
- After a heading, a list item of more lines, a block quote, a table, a code
  block or HTML, the Markdown extension of VS Code has a fold of its own that
  starts or ends on that line, so the fold of the note starts on the last
  blank line before the note and also takes the blank lines after it. The
  blank lines before the note stay where the text had them.
- Before a heading, the fold leaves the last blank line before the heading,
  where the fold of the section of a heading before the note ends. Else
  VS Code drops the fold of the note and folds the section.
- A note in the first line of the file has no line before it; its first line
  stays, and the extension hides the text of that line and shows its header
  rendered ([R-TEXT-007](#r-text-007)).

The notes collapse when a file shows in the text editor the first time. VS Code
itself opens a fold for a click on its arrow, for a search or for a cursor in
it; the extension then moves the cursor out of the note and collapses it
again, after VS Code read the folds of the current version of the file, so
that the fold command acts on the fold of the note and not on a fold around
it. The cursor does not stay in the lines of a collapsed note: a move down
goes to the next line after the note, a move up to the end of the line
before it. The text of the notes shows in the side view
([R-GEN-009](#r-gen-009)). The settings `collapseInEditor` and
`keepNotesCollapsed`, the buttons "Hide Note Text" and "Show Note Text" and
the commands "Collapse All Notes" and "Expand All Notes" of earlier versions
are dropped.

VS Code reads the folds of all extensions again when an extension adds its
folding provider, and a fold during the reading before has no effect. At the
start of VS Code with a Markdown file open, the Markdown extension of VS
Code adds its provider after this extension collapsed the notes, so the
notes stayed open. The extension therefore collapses the notes again each
time VS Code reads the folds of the unchanged file, for 10 seconds after the
first collapse.

### R-TEXT-006

**Color of a note.** Every note has the same color by default, and the user
gives a note another color in the side view: the button with the color of a
thread opens the colors, and the editor of a new note offers them for the
new note ([R-SIDE-003](#r-side-003)). The six colors are blue (the default),
green, orange, purple, red and teal, which show on light and on dark themes.
The file keeps the color in the start marker of the note, after its label,
for example `<wbr><!--[note-7k2q green-->`; the default color has no name in
the marker ([R-NOTE-006](#r-note-006), [decision 16](#decisions)). The color
shows in the highlight of the note in the text editor and in the preview, in
its mark in the overview ruler, and at the thread in the side view
([R-SIDE-007](#r-side-007)). The text editor shows no marker of a note in
its left margin, and a note has no number.

### R-TEXT-007

**Rendered header lines.** The extension writes the header of each answer
itself, and the user does not edit it. Where the text editor shows a header
line, on the line that stays of a note in the first line of the file
([R-TEXT-005](#r-text-005)) or while VS Code opens a note for a moment, it
shows the line rendered, with the author and the date in the local time of
the reader, for example "hannes · 2026-10-28 10:15", and the local time of
the author as its hover ([R-NOTE-002](#r-note-002)). The label of the first
answer and the markup of the header vanish with it; the quote markers of a
reply stay. The header line shows rendered also on the line of the cursor:
the cursor does not stay on a header line and goes to the next free line in
the direction of its move, and Backspace or Delete that would join a line
with a header line changes nothing. A changed answer gets the date of its
save ([R-EDIT-002](#r-edit-002)).

### R-TEXT-008

**Warnings.** The text editor and the Problems view warn at each form of a
note that GitHub or another Markdown viewer shows differently from the
extension ([R-NOTE-005](#r-note-005)), or that breaks a rule of the notes
([R-NOTE-006](#r-note-006)):

- a definition without a blank line before or after it;
- a line of a note without the indentation of four spaces (a hint);
- a second definition of a label;
- a reference without a note, and a note without a reference, which GitHub
  does not show;
- a note in a block quote, which GitHub does not show;
- a reference in the text of a link, which breaks the link on GitHub;
- a reference in the text of a note, which names no note;
- a reference in a heading, which changes the anchor of the heading on GitHub
  (a hint);
- a note without a start marker;
- a note whose highlight holds no text, a start marker directly before the
  reference;
- a start marker without `<wbr>` at the start of a line, which ends the
  paragraph;
- an end marker of the hidden form at the start of a line, which ends the
  paragraph ([R-HIDE-003](#r-hide-003));
- a note, or the end of a highlight, in the other form than its file (a
  hint, [R-HIDE-003](#r-hide-003)).

In the hidden form, the warning of a note in a block quote does not apply,
because GitHub shows no note of that form.

"Format Document" adds a missing start marker and a missing `<wbr>`, joins an
end marker at the start of a line to its paragraph, and writes each note in
the form of its file ([R-FMT-002](#r-fmt-002)).

### R-TEXT-009

**Clean editing view.** The text editor of a Markdown file with notes, and
of a paper document ([decision 61](#decisions)), that does not open in the
editor of a whole file ([R-TEXT-010](#r-text-010)), edits the text of the
file without the notes markup ([decision 27](#decisions)). It is the
text-only editor of Markdown Notes: it shows the Markdown text without
rendering, and it keeps the format of the file, so that the notes and the
other hidden parts stay as they are. It is the view to learn Markdown
([decision 67](#decisions)). It has the
same functions for the notes and for the plugins of other extensions as the
editor of a whole file ([R-TEXT-010](#r-text-010)), which shows the text
rendered: each new feature of one of the two gets its solution in the other
in the same step ([decision 68](#decisions)). The view
edits the text without the start markers, the references, the definitions
of the notes and the comment of the format. The line breaks, the cursor, the word moves, the
search, the copy and Undo count only the characters of the text, as in a
file without notes. The extension writes each change of the view into the
file at once, and keeps each note at its text:

- While the side view shows the standard footnotes
  ([R-FOOT-001](#r-foot-001)), the view also leaves out the definition of
  each standard footnote that has a reference, as the definitions of the
  notes; the side view shows and edits it. The references stay in the text,
  and a definition without a reference stays too, so that the user sees it.
  A definition that the user types in the view, or that gets its first
  reference there, stays in the view until the view reads the file anew:
  when it opens, after a change of the file from elsewhere, for example in
  the side view, and after a change of the setting `showFootnotes`. A file
  with standard footnotes and no notes opens in its own text editor, with
  its definitions.

- The view also leaves out the comments of the format of the other tools of
  nimblescape, for example
  `<!-- nimblescape-course v1.0.0 tutorial spec=… -->` of the course module,
  as the comment of the format of Notes, with the blank line after each
  ([R-SRC-004](https://github.com/nimblescape/markdown/blob/main/docs/source.md#r-src-004)
  of nimblescape Markdown, [decision 89](#decisions)). The tool that owns
  such a comment writes it: an edit never deletes it, text typed at the
  start of the view goes after it, and a text for publishing
  ([R-HIDE-004](#r-hide-004)) keeps it. The Markdown Editor hides the same
  comments and keeps them at their place.
- The view also leaves out the blocks at the end of a file and the markers
  in its lines that other extensions hide through the API
  ([R-GEN-012](#r-gen-012)), such as the database of the sources and the
  start marker of a passage to research of nimblescape Markdown Paper, and
  the anchors of
  the figures and tables ([R-XREF-001](#r-xref-001)): each anchor outside
  code and the definitions, also one that an edit moved away from the end of
  its line. Text typed at the end of the line of an anchor goes before it.
- The view leaves out the comment of each listing with the blank line after
  it, and the `[` and the `](…)` of the link of its caption with the cite
  after it ([R-CODE-001](#r-code-001)). Text typed at the start or the end of the
  caption goes into the link. An edit that deletes the text on both sides of
  the comment or of the link takes them away, and so does an edit after
  which the text is no caption of the listing, such as a paragraph break in
  it.
- Text typed at the start or the end of a highlight stays outside of it;
  text typed inside a highlight stays in it, also when it replaces the first
  or the last word of the highlight, letter by letter.
- A deleted text never deletes a note: a highlight whose whole text goes
  becomes a point, which the checks report ([R-TEXT-008](#r-text-008)).
- A paragraph break inside a highlight ends the highlight before the break,
  and the definition of the note moves after the block of its reference; two
  joined paragraphs take the definitions of the first one after the joined
  block.
- Undo and Redo bring back the file as it was, with each note at its place.
- The front matter is text in the view, in the format of the file
  ([decision 58](#decisions)): without rules, an edit of it goes into the
  file like an edit of the other text. Another extension, such as
  nimblescape Markdown Paper, gives the rules of the front matter of a file
  through the API ([R-GEN-012](#r-gen-012), [decision 75](#decisions)): its
  JSON schema and its read-only keys. With rules, an edit of a YAML front
  matter changes only the text after a key:
  - each key of the schema stays at the start of its line, in its order; an
    empty value keeps its key, and a missing key of the schema can be added
    once;
  - each read-only key, such as `layout` and `repos` of a paper, keeps its
    lines with its value, and no read-only key is added;
  - the two fences stay;
  - the other keys, such as the keys of other extensions, change, come and
    go as text.

  An edit that breaks a rule goes back as a whole, the file stays as it is,
  the view of a file without changes keeps no changes either, and the status
  bar says that the keys of the schema and the read-only keys stay. Undo
  never brings such an edit back: one Undo goes over it to the edit before
  it. A front matter in TOML or JSON keeps all its lines while it has rules,
  and every front matter stays as it is until the rules of its file are
  known. The formatter may change the front matter. A change of the front
  matter from elsewhere, for example by `mp get` of nimblescape Markdown
  Paper, shows in the view. The view has no form and no link above the
  front matter: the editor of a whole file edits the front matter with its
  form ([R-FM-003](https://github.com/nimblescape/markdown/blob/main/docs/editor.md#r-fm-003)
  of nimblescape Markdown, [decision 59](#decisions)).
- The schema shows each problem of the front matter as a warning in the
  view ([decision 75](#decisions)): a front matter that does not parse, at
  the line of the problem; a value that the schema does not allow, at the
  value; a required key without a value, at its name; and a missing required
  key, at the first fence. An empty value counts as no value. The light bulb
  of a problem of a key has its quick fixes: a missing key gets one fix for
  each value that its schema allows, or one with its default value, or one
  that adds the key without a value, and the key goes in the order of the
  schema; a value that the schema does not allow gets one fix for each
  allowed value; an empty value gets the default value; and a number or yes
  or no where the schema needs a text gets quotes. The fix with the default
  value is the preferred one.
- The schema gives the suggestions of the front matter
  ([decision 75](#decisions)): a colon or a space after a key of the schema
  opens the list of its values (the values of `enum`, yes and no, or the
  default value), and Tab or Enter takes the selected one. On an empty line
  of the front matter, the list of suggestions (Ctrl+Space) has the keys of
  the schema that the front matter does not have yet, with their
  descriptions; a chosen key comes with its values as a choice. A read-only
  key gets no suggestion.
- The parts that the formatter writes are read-only, as in the editor of a
  whole file ([R-TEXT-010](#r-text-010), [decision 74](#decisions)): the
  number of each caption, the text of each reference to a figure, a table, a
  listing or a section between its square brackets, the code block of each
  listing, each value of the front matter that the formatter copies into
  the text after the front matter, between its hidden markers, whose key
  the front matter has ([R-XREF-004](#r-xref-004)), and the parts that other
  extensions name through the API ([R-GEN-012](#r-gen-012)), such as the
  citations, the entries of the reference list and the generated lists of
  nimblescape Markdown Paper. Text typed into such a part, also at the edge
  of a part in a line, such as a digit after the number of a caption, and a
  change of a piece of a part go back as an edit that breaks a rule of the
  front matter does, and the status bar says that the formatter writes the
  part. A change that
  takes a whole part with text around it, such as the deletion of a
  reference or of a caption, stays, and so do whole lines typed before or
  after a block, such as the code block of a listing. The hidden tags of a
  part that such a change takes go with it, so that no tag stays without
  its text ([decision 88](#decisions)): the markers of a value of the front
  matter with the whole value, the anchor of a caption with its whole line,
  and the comment and the link of a listing with its code block and its
  caption. A locked part, which another extension names through the API,
  such as an entry of the reference list or a generated list of
  nimblescape Markdown Paper, stays also with a change that takes the whole
  part: such a change goes back as a whole, also a selection over several
  entries and the empty lines between them. The user changes a
  part through what it comes from, and the save writes it again
  ([R-GEN-016](#r-gen-016)). "Format Document" of the view writes the
  parts too. No such part lies in the front matter, whose own rules stand
  above.
- The tags that the view hides come only from the slash commands and the
  formatter ([decision 78](#decisions)): the markup of the notes, the
  anchors of the figures, tables and sections, the markers of the values of
  the front matter, the comments of the listings, the comments of the
  format, also of the other tools, and the markers and blocks of other
  extensions, such as the start marker
  of `/research` and the database of the sources of nimblescape Markdown
  Paper. Each tag in a comment that a tool writes is hidden; a comment that
  the user writes stays in the text. Text typed or pasted that the view
  would hide as such a tag, such as an anchor typed after a caption, goes
  back as an edit of a generated part does, and the status bar names the
  slash commands. A slash command of another extension may write hidden
  tags through the text editor of the view ([R-GEN-012](#r-gen-012)). Text
  that only shows hidden parts, such as a fence that opens a code block,
  goes into the file. "Open File with Markup" edits the tags by hand.
- The read-only parts look read-only ([decision 80](#decisions)): each
  generated part, and with rules each fence of the front matter, each key
  of the schema up to its colon and the lines of each read-only key, has
  the gray background of the theme color
  `nimblescapeMarkdownNotes.readOnlyBackground`, a part of a line with
  round corners and a block, such as the code block of a listing or the
  table of contents of a paper, on its whole lines. The hover of a part
  says why it is read-only. The themes of high contrast also show the
  dotted frame of the theme color `nimblescapeMarkdownNotes.readOnlyBorder`.
  A theme or the setting `workbench.colorCustomizations` can change both
  colors.
- A save of the view saves the file, with the format on save
  ([R-FMT-001](#r-fmt-001)) and the comment of the format
  ([R-NOTE-007](#r-note-007)); a change of the file from elsewhere, for
  example a note of the side view, shows in the view. A view that closes
  without a save ("Don't Save") brings the file back to its text on disk.
- The formatter formats the text of the file, with its hidden parts and the
  steps of other extensions, never the text of the view
  ([decision 81](#decisions)): "Format Document" of the view, and the format
  on save before the save of the view, give the view the formatted file as
  it is. When the save of the file still changes it, the view shows the
  change and saves it as it is, so the tab of the view has no unsaved
  changes after the save. An automatic save of the view after a delay and
  "Save without Formatting" save the file without the format. When VS Code
  opens the view with a text that it read before another extension
  registered the parts that it hides, the view shows the text of now and
  the file stays as it is.
- The view shows the highlights of the notes as the text editor of the file
  does ([R-GEN-011](#r-gen-011)), the selected note strong
  ([R-SIDE-007](#r-side-007)), and the light bulb action "Add Note" at the
  selected text ([R-EDIT-006](#r-edit-006)). The side view follows the
  cursor of the view and names the lines of the view.
- The Markdown preview of the view renders the file with its notes, and
  scrolls with the view. It shows the images of the file and the style
  sheets of the setting `markdown.styles` as the preview of the file itself
  does. The preview loads files only from the folder of the document, so the
  file system of the view gives the files there as they are: an image by its
  path in the folder of the workspace of the file, and a style sheet with a
  relative path from the folder of the workspace.
- A relative link of the view, for example to another Markdown file, opens
  the file of the link: in its view when it has notes, else in its own text
  editor.

A Markdown file with notes, or with the comment of the format of Notes or of
another tool of nimblescape ([decision 89](#decisions)), that does not
open in the editor of a whole file always opens in the view, and so does
such a paper document of nimblescape Markdown Paper, a
Markdown file whose YAML front matter has the key `layout`, also without
notes, so that the rules of the front matter of every paper apply
([decision 61](#decisions)). The view opens from the Explorer, a search, a link, the tabs of the last
session, and when a file gets its first note. The text editor of such a file
is always the view, also when the file opens in the editor of a whole file
([R-TEXT-010](#r-text-010)): the button "Open Text Editor to the Side" and
"Reopen Editor With" of VS Code open the view, so that each text editor keeps
the rules of the front matter and the markup hidden
([decision 72](#decisions)). While the editor of a whole file shows the
file too, both change the same file: a save of the file in the editor saves
the view too, so that the view has no changes that are not saved, and a
close of the view without a save keeps the changes of the file in the
editor. The view takes the place of
the text editor of the file in its group, with the same selection and the
same first visible line, and the tab of the file closes. VS Code keeps a tab
of each file with changes that are not saved, also when only its view
changed it: that tab stays behind the view, a click on it shows the view,
and it closes after the save, or after a close of the view without a save.
The view of the changes of git shows the file itself, because git compares
the file.

The command "Open File with Markup" of the Command Palette opens the file
itself beside the view, for rare cases such as a conflict of git in a note;
that file stays in its own text editor until its tab closes. It is the only
text editor that shows the markup of a file with notes or of a paper
document. The text editor
of the file collapses the notes and hides the markers
([R-TEXT-005](#r-text-005), [R-NOTE-006](#r-note-006)).

Limits of the view, which the text editor of the file does not have: Undo
of the view takes back the changes of the view only, not a change of the side
view, which leaves the clean text as it is (Undo in the text editor of the
file itself takes it back); the warnings of the notes
([R-TEXT-008](#r-text-008)) show in the Problems view only; the view shows no changes of git at the left edge; a hidden highlight
does not show under the pointer ([R-GEN-011](#r-gen-011)); an edit
that opens a comment or a code block over a note changes how the file reads,
and the view then shows the markup that is no longer a note, until Undo; the
preview of the view does not show an image of HTML (`<img>`) from outside the
folder of the file, nor a style sheet of `markdown.styles` with an absolute
path.

### R-TEXT-010

**Editor of a whole file.** The editor of rendered Markdown of nimblescape
Markdown ([R-GEN-017](#r-gen-017), [decision 63](#decisions)) edits a whole
Markdown file in the editor area, in place of the clean editing view
([R-TEXT-009](#r-text-009); the specification of nimblescape Markdown,
[R-GEN-004](https://github.com/nimblescape/markdown/blob/main/docs/platforms.md#r-gen-004)).
The extension registers it as the custom text editor of the Markdown files
with its adapter of VS Code ([R-VSC-001](#r-vsc-001)), so that the file
stays a text document of VS Code: the save with the format on save
([R-FMT-001](#r-fmt-001)), the dirty mark, the Git diffs and the other
extensions work as for the text editor.

- The setting `renderedEditor` chooses the files that open in the editor:
  `all`, every Markdown file; `notesAndPapers`, a file with notes or with the
  comment of the format, and a paper document of nimblescape Markdown Paper;
  `none`, no file. The default is `all`. Every other file opens
  in the text editor, a file with notes or a paper document in the clean
  editing view, which stays beside the editor ([decision 67](#decisions)).
  "Reopen Editor With" of VS Code always offers the text editor, which is
  the clean editing view for a file with notes, with the comment of the
  format, or a paper document ([decision 72](#decisions)).
- The editor is the view "Markdown Editor" of the three views of a Markdown
  file ([R-PREV-006](#r-prev-006)): the list of the editors of VS Code
  names it so, and its title has the buttons of the three views, with its
  own button marked as the selected view; the buttons "Reopen in Text
  Editor" and "Reopen in Markdown Preview" switch to the other two views.
- The button "Open Text Editor to the Side" in the title of the editor opens
  the text editor of the file to the side, with the selection of the editor:
  for a file with notes, with the comment of the format, or a paper
  document, the clean editing view ([R-TEXT-009](#r-text-009),
  [decision 72](#decisions)), with the rules of the front matter and the
  markup of the notes and the other hidden parts hidden.
  The buttons of the side view and of the highlights
  ([R-GEN-011](#r-gen-011)) are in the title of the editor too.
- The plugin of the notes of the editor keeps each note of the file byte for
  byte and hides its markup: the start markers, the references, the
  definitions of the notes and the comment of the format. The edits at a
  note follow the rules of the clean editing view: text typed at the start
  or the end of a highlight stays outside of it, text typed inside it stays
  in it, a deleted text never deletes a note, a paragraph break inside a
  highlight ends the highlight before the break and the definition of the
  note moves after the block of its reference, and Undo and Redo bring back
  the file with each note at its place.
- The editor shows the highlights of the notes in their colors, as the text
  editor does ([R-GEN-011](#r-gen-011)), and the selected note strong
  ([R-SIDE-007](#r-side-007)).
- The side view follows the selection of the editor as of a text editor
  ([R-SIDE-002](#r-side-002)): the cursor in a highlight selects its thread,
  a click on a highlight opens the side view and scrolls it to the thread,
  also a click on the place of the cursor, which the page reports though
  the selection stays the same ([R-SIDE-007](#r-side-007)),
  and "Add Note" adds a note to the selected text
  ([R-EDIT-006](#r-edit-006)). The button "Comment" of the format bar over
  the selected text adds a note too. A click on a thread in the side view
  selects its note in the editor, which scrolls to it, and keeps its place
  in the editor area ([R-SIDE-007](#r-side-007)).
- The editor shows no icons of threads beside the text, because the side
  view shows the threads.
- A diff of a Markdown file that opens in the editor, for example of its
  changes in the view "Source Control", in the timeline or with "Compare
  with Saved", shows the editor on both sides (the rendered changes of the
  [R-VSC-009](#r-vsc-009)): the older version on the left, read-only, the newer
  version on the right, the removed and the new blocks and words marked in
  red and green, the notes hidden and their highlights in their colors on
  both sides, and the blocks of both sides in line, also next to the
  hidden definitions of the notes. Both sides scroll together, and the
  buttons "Previous Change" and "Next Change" in the title of the editor go
  to the changes on both sides. A file that does not open in the editor
  gets the text diff of VS Code.
- The editor shows the syntax that other extensions add to the Markdown
  preview of VS Code, for example diagrams and math, as blocks that switch
  between their rendering and their source; the setting `previewExtensions`
  turns it off ([R-VSC-010](#r-vsc-010)).
- The editor has the slash commands of the text editor, with the same names
  and the same results, and the text editor has the commands of the blocks
  of the editor ([R-EDIT-008](#r-edit-008), [decision 79](#decisions)).
- The editor also has the plugins of other extensions, for
  example of Markdown Paper, after the plugins of this extension
  ([R-GEN-012](#r-gen-012)). A plugin with the name of another plugin of the
  editor is left out, and when the plugins of other extensions stop the
  start of the editor, the editor starts with the plugins of this extension
  only.
- The plugin of the figures of the editor hides the markup that the
  formatter needs, as the clean editing view does: the anchors at the end of
  captions and headings ([R-XREF-001](#r-xref-001)) and the comments of the
  listings ([R-CODE-001](#r-code-001)). The parts that the formatter writes
  are read-only (the generated parts of the specification of nimblescape
  Markdown,
  [R-EDIT-011](https://github.com/nimblescape/markdown/blob/main/docs/editor.md#r-edit-011)):
  the number of a caption, the text of a reference to a figure, a table, a
  listing or a section, and the code block of a listing and the cite of its
  source after its caption. Ctrl+click (Cmd+click on macOS) on a reference
  goes to its target, and Go Back returns ([R-TEXT-011](#r-text-011)). The editor of nimblescape Markdown itself hides the
  markers of the values of the front matter ([R-XREF-004](#r-xref-004)) and
  keeps a value with its markers read-only when the front matter has its
  key, with Ctrl+click to the input of the key in the form of the front
  matter
  ([R-FM-007](https://github.com/nimblescape/markdown/blob/main/docs/editor.md#r-fm-007)).
  The user changes a part through what it comes from, and the formatter
  writes it again on save. The clean editing view keeps the same parts
  read-only ([R-TEXT-009](#r-text-009)). The read-only parts and the
  read-only values of the form of the front matter have the same gray
  background as in the clean editing view, the theme color
  `nimblescapeMarkdownNotes.readOnlyBackground` as the token
  `--nsmd-readonly`
  ([R-EDIT-011](https://github.com/nimblescape/markdown/blob/main/docs/editor.md#r-edit-011),
  [decision 80](#decisions)). Text typed
  after the anchor at the end of a caption or a heading goes before the
  anchor, an anchor stays at the end of its caption or heading when an edit
  replaces the text before it, and the comment of a listing goes with its
  code block.

The page of the editor and the extension exchange the
selection, the selected note, the highlights, the button "Comment" and the
slash commands through the channel of the plugin of the notes; each side checks each
message before it uses it. Limits: a click on the thread of a standard
footnote does not scroll the editor to its reference. A changed paragraph
is written as one line, as the formatter writes it (the specification of
nimblescape Markdown,
[R-EDIT-005](https://github.com/nimblescape/markdown/blob/main/docs/editor.md#r-edit-005)).
Ctrl+click on text that is no reference selects its block, as in other
editors of rendered text; the next typed text replaces the block, and Undo
brings it back.

### R-TEXT-011

**Jumps in the file and the way back.** In each of the three views of a
Markdown file ([R-PREV-006](#r-prev-006)), a link to a place of the file
itself goes to that place, and Go Back returns to the place of the link
([decision 85](#decisions)):

- The links are a link `[text](#id)` to the anchor of HTML with that ID or
  name, for example the anchor of a caption of a figure, a table or a
  listing or of a section ([R-XREF-001](#r-xref-001)), or of an entry of
  the reference list of nimblescape Markdown Paper, else to the
  heading with that GitHub ID, also the second heading with the same text
  with the suffix `-1`; a footnote reference, which goes to its definition;
  and the label of a footnote definition, which goes to its first
  reference. A footnote goes there where the view shows its definition:
  while the side view shows the standard footnotes
  ([R-FOOT-001](#r-foot-001)), the clean editing view hides their
  definitions, as those of the notes, and the cursor on a reference selects
  the footnote in the side view. The entries of a table of contents and of the lists of
  figures, tables and listings, the cross references and the citations are
  such links. A link in code is text.
- **Text Editor:** Ctrl+click (Cmd+click on macOS) on a link goes to its
  target, in the clean editing view ([R-TEXT-009](#r-text-009)) and in the
  text editor of a file. The extension gives the link of the whole link
  text, with the target in the file itself, so that VS Code opens it as a
  navigation, as a link to a heading of its Markdown extension: Go Back and
  Go Forward of VS Code return through the places, with their keys, the
  buttons in the title bar of VS Code and the back and forward buttons of
  the mouse. In the clean editing view, a link to an anchor that the view
  hides goes to the start of the line of the anchor, for example of its
  caption.
- **Markdown Editor:** Ctrl+click on a link goes to its target, and
  Ctrl+click on a reference of the plugin of the figures goes to what it
  names ([R-TEXT-010](#r-text-010)); the editor keeps the place of the
  link (the jumps of the editor of nimblescape Markdown,
  [R-EDIT-014](https://github.com/nimblescape/markdown/blob/main/docs/editor.md#r-edit-014)).
  Go Back and Go Forward return through the places, with the keys of Go
  Back and Go Forward of VS Code (below), with the back and forward buttons of the
  mouse, and with the buttons "Go Back" and "Go Forward" in the toolbar of
  the editor, which show after the first jump.
- **Markdown Preview:** a click on a link that moves the preview keeps the
  place before the click (the way back in a rendered page of nimblescape
  Markdown,
  [R-REN-004](https://github.com/nimblescape/markdown/blob/main/docs/rendering.md#r-ren-004)),
  also in the pages of a paper document of Markdown Paper. Go Back and Go
  Forward return through the places, with the keys of Go Back and Go
  Forward of VS Code (below), with the back and forward buttons of the
  mouse, and with the buttons "Back" and
  "Forward" at the bottom right of the preview, which show while there is
  a place in their direction. The places belong to the file of the preview
  and stay when VS Code loads the preview again, for example for a change
  of the selected note.

The keys of Go Back and Go Forward in the Markdown Editor and in the preview
are the keys that the user binds to the commands Go Back and Go Forward of
VS Code (`workbench.action.navigateBack` and
`workbench.action.navigateForward`, also those "in Navigation Locations"),
for example Option+Cmd+Left and Option+Cmd+Right, in the keyboard shortcuts
of the user or of an extension, for example a keymap extension
([decision 87](#decisions)). Without other keys, these are the default keys
of VS Code: Ctrl+Alt+- and Ctrl+Shift+- on Linux, Alt+Left and Alt+Right on
Windows, and Ctrl+- and Ctrl+Shift+- on macOS, and the keys Browser Back and
Browser Forward on each platform. A change of the keyboard shortcuts applies
in the open views; the tooltips of the buttons name the keys. A key binding
with a condition (`when`) counts without its condition, and a chord of two
keys does not count. In the Markdown Editor and in the preview, a key
without a place in its direction goes on to VS Code, which goes back to the
editor of before. Limits: the buttons Go Back and Go Forward in the title
bar of VS Code use the history of VS Code, which holds no place inside the
Markdown Editor or the preview; on Windows VS Code takes the back and
forward buttons of the mouse for its history in every view; and in a remote
window, for example over SSH or in a Dev Container, the keyboard shortcuts
of the user stay on the computer of the user, so only the default keys and
those of the extensions apply there.

### R-VIEW-001

**Comments view.** Dropped with the boxes of [R-TEXT-001](#r-text-001)
([decision 15](#decisions)). The Comments view of VS Code listed the notes
of the open Markdown files. The side view lists the notes of the active
Markdown file ([R-SIDE-001](#r-side-001)).

## Adapter of VS Code

The adapter of VS Code connects the editor of rendered Markdown of
nimblescape Markdown to VS Code. It is a part of this extension
([decision 65](#decisions)): nimblescape Markdown gives the editor, and each
VS Code extension that uses it has its own adapter (the specification of
nimblescape Markdown,
[R-GEN-004](https://github.com/nimblescape/markdown/blob/main/docs/platforms.md#r-gen-004)).
The side of the extension is in `src/adapter/`, the side of the page in
`src/webview/connection.ts`. The ID R-VSC-004 is the history extension of
VS Code, in the specification of nimblescape Markdown
([R-VSC-004](https://github.com/nimblescape/markdown/blob/main/docs/history.md#r-vsc-004)).

### R-VSC-001

**A custom text editor.** The extension registers the editor as a custom
text editor of VS Code, so that the file stays a normal text document:
save, the dirty mark, hot exit, Git diffs, the timeline and other
extensions work as for the text editor ([R-TEXT-010](#r-text-010)).

The function `registerMarkdownEditor` of the adapter registers
the editor for the view type of the extension, with the script of the page
that the extension bundles, the style sheets and a function that decides
which documents open in it (the setting `renderedEditor` of
[R-TEXT-010](#r-text-010)); a document that does not open in it opens in
the text editor in the same place. The adapter gets the API of VS Code as a
parameter and uses no API of Node.js, so that it runs in the extension host
of the desktop and of the web. The page of the webview allows only the
script of the extension with a random nonce, the style sheets and fonts of
the extension, and images from the folder of the file, from https and as
data; the base of the page is the folder of the file, so that an image with
a relative path shows. The page keeps its state while its tab is in the
background. On a file system that cannot write, for example an older
version of a file from Git, the editor is read-only. On the page, the
function `connectVsCode` gives the source of the document, and the page
creates the editor with it (the source of nimblescape Markdown,
[R-EDIT-002](https://github.com/nimblescape/markdown/blob/main/docs/editor.md#r-edit-002)).
The connection also gives the API of the platform for the plugins of the
editor (the plugin API of nimblescape Markdown,
[R-PLUGIN-001](https://github.com/nimblescape/markdown/blob/main/docs/plugins.md#r-plugin-001)):
the adapter carries the messages of each plugin between its part on the
page and its part in the extension.

### R-VSC-002

**Text editor, the three views and save.** A button must open the text
editor of the same file to the side. Ctrl+S saves the file; the format on
save ([R-FMT-001](#r-fmt-001)) runs, and the editor takes over the changed
blocks.

The button is in the title of the editor; the extension
contributes it with a command, which the adapter registers. The text editor
opens with the selection of the editor. The page may also open it, for
example from a button of its own.

The buttons of the three views of a Markdown file
([R-PREV-006](#r-prev-006)) are commands of the adapter too: "Reopen in
Text Editor", "Reopen in Markdown Preview" and "Reopen in Markdown Editor",
each in the title of the two other views. Each one opens the file of the
active editor in its view, in the place of the active editor, with the
command `reopenActiveEditorWith` of VS Code, which the list of the editors
of VS Code also uses; the text editor gets the selection of the editor when
the editor is the active editor. The button of the selected view is a
command of the extension that does nothing. The editor opens a file that the user
chose for it, with such a button or with the list of the editors, also when
the extension does not open the file in it by itself: VS Code gives the tab
of the other editor of the file the editor before the editor opens, and the
adapter takes such a change of a tab in the last 5 seconds as the choice of
the user. A document that only shows a file, for example a document of the
clean editing view, opens the editor of the file itself (the option
`fileOf` of the registration). A view that takes the place of the text
editor, for example the clean editing view of a file with notes or of a
paper ([R-TEXT-009](#r-text-009)), gets the selection of the editor at the
same text from the extension after the text editor opened (the option
`select` of the registration), for the button to the side and for "Reopen
in Text Editor".

### R-VSC-003

**Rules of the adapter.** The adapter uses no proposed API, supports
Restricted Mode and virtual workspaces, sends no telemetry and has no
network address of its own. It may require a newer VS Code version than
1.125 when that makes the work simpler.

### R-VSC-005

**The page and the document.** The document of VS Code holds
the text of the file; the page of the webview holds a source with the same
text. Each message that changes the text gives only the patches against a
version that the other side knows. The page sends one change of the user at
a time; a change that the user makes before the answer waits for it. A
change of the document since the version of a change of the page merges
with it (the changes of nimblescape Markdown,
[R-SRC-002](https://github.com/nimblescape/markdown/blob/main/docs/source.md#r-src-002)).
Each change of the document that the page did not make reaches the editor
with the origin `program` and the name `vscode`, because VS Code does not
say who made a change. When the page misses a message, for example while VS
Code cannot give it, the page starts again from the whole text of the
document.

### R-VSC-006

**Undo and the keys of the editor.** Undo and Redo with the
keys in the editor undo and redo the steps of the editor, as the user made
them. Undo from the menu of VS Code undoes the changes of the document. A
key that the editor handles, for example Ctrl+K for a link or Ctrl+F for
find, starts no key binding of VS Code; every other key, for example Ctrl+S,
reaches VS Code.

### R-VSC-007

**The views "Edit" and "Pages".** The adapter can show the
pages of the file in its layout in place of the editor (the pages of
nimblescape Markdown,
[R-LAYOUT-003](https://github.com/nimblescape/markdown/blob/main/docs/rendering.md#r-layout-003)).
A button in the title of the editor switches between "Edit" and "Pages":
the extension contributes two commands, one for each view, and the adapter
registers them; the context key `<view type>.pages` is true while the
active editor shows the pages, so that the title shows the button of the
other view. The page of the webview holds the editor and a frame for the
pages, and shows one of them. The page reads the files of the layout through
the extension, which reads only files in the folders from which the page
may load files, that is the workspace folder of the file and the folders of
the extension, and sends their bytes as Base64. The extension names the
scripts of the pages, for example Paged.js, which it bundles. So that the
page in the frame gets these files as `blob:` URLs, the page of the webview
may also load its own files with `fetch` (`connect-src`), and images and
fonts may be `blob:` URLs. The page in the frame loads nothing from the
internet and lets no form send data, because a layout can come from a third
party (the page of a layout of nimblescape Markdown). The extension contributes no commands of the
views yet, so the title of the editor shows no button of them.

### R-VSC-008

**The plugins of other extensions.** Another extension contributes plugins
of the editor (the plugin API of nimblescape Markdown,
[R-PLUGIN-002](https://github.com/nimblescape/markdown/blob/main/docs/plugins.md#r-plugin-002))
in its package.json, through the contribution point
`nimblescape.markdown.extensions`, for example Paper:
`"contributes": { "nimblescape.markdown.extensions": { "editorScripts":
["dist/editorPlugins.js"] } }` ([R-GEN-012](#r-gen-012)).

The extension registers the editor with the option
`contributedPlugins`, so that the adapter gives the page these scripts of
all enabled extensions, in the order of the IDs of the extensions; a script
must be a file `.js` in the folder of its extension. The page may load
these scripts, with the nonce of its policy, and reads no other file of
these folders through the extension. The scripts of an extension run with
the rights that the extension already has in VS Code. The other part of
such a plugin runs in its own extension: the handle of the registration
connects it with `addPlugin(name, connect)` in each open panel and in each
panel that opens later, through `registerEditorPlugin` of the API of this
extension. Until then, the panel keeps at most 100 messages of the page for
the plugins without a listener, and gives them to the first listener of the
plugin.

### R-VSC-009

**Rendered changes.** The changes of a file that opens in the editor, for
example its changes in Git, must show rendered in the editor, in a split
window: the older version on the left, the newer version on the right
([R-TEXT-010](#r-text-010)).

The diff of VS Code shows the editor on both sides, for example for a
changed file in the view "Source Control", in the timeline and with
"Compare with Saved", because the editor is a custom text editor
([R-VSC-001](#r-vsc-001)). VS Code opens a custom text editor in a diff only
when the priority of the editor in the package.json of the extension also
names the diff editor, `"priority": { "textEditor": "option",
"diffEditor": "option" }`, which VS Code 1.125 and later know, and an
association names the editor for the file: the default of the setting
`workbench.editorAssociations` of the extension
([R-PREV-006](#r-prev-006)) counts for the diffs too.
Each side is a panel of its own. The left side is read-only; the right side
is editable when its file system can write. The adapter connects the two
panels that VS Code opens together for one tab of a diff, and the editor of
each side gets the text of the other side.

- Each side marks its changes, and the blocks of both sides line up and
  scroll together (the rendered changes of nimblescape Markdown,
  [R-EDIT-012](https://github.com/nimblescape/markdown/blob/main/docs/editor.md#r-edit-012)).
  Each change of the right side updates the marks of both sides.
- Buttons in the title of the editor go to the previous and to the next
  change on both sides. The extension contributes their commands and names
  them in the options of the adapter.

VS Code has an API for the diffs of custom editors that gives both
documents and both panels at once (`customEditorDiffs`). It is a proposed
API, so the adapter does not use it ([R-VSC-003](#r-vsc-003)); when it is
stable, the adapter uses it in place of the connection of the two panels.

### R-VSC-010

**The extensions of the Markdown preview.** The editor shows the syntax
that other extensions add to the Markdown preview of VS Code, without a
change of these extensions. Such an extension declares its parts in its
package.json: `markdown.markdownItPlugins`, with a function
`extendMarkdownIt(md)` that its `activate` returns,
`markdown.previewStyles` and `markdown.previewScripts`.

- The adapter finds them in the same way as the Markdown preview of VS
  Code: it reads these declarations of all enabled extensions, activates
  each extension with `markdown.markdownItPlugins`, and calls its
  `extendMarkdownIt` on a markdown-it with the options of the renderer of
  nimblescape Markdown
  ([R-REN-001](https://github.com/nimblescape/markdown/blob/main/docs/rendering.md#r-ren-001)).
  It leaves out the extensions that contribute plugins of the editor
  ([R-VSC-008](#r-vsc-008)), for example Paper, and this extension, because
  their plugins of the editor show their syntax.
- These functions run in the extension host, not in the page. So the
  adapter renders the top-level blocks of the file with them in the
  extension host, and compares the HTML of each block with the HTML of the
  renderer without these plugins. A block whose HTML differs becomes a block
  of the level "render" (the plugin levels of nimblescape Markdown,
  [R-GEN-012](https://github.com/nimblescape/markdown/blob/main/docs/plugins.md#r-gen-012)),
  for example a code block `mermaid`, math between `$$` or a container
  `:::`. Its rendering is the HTML of markdown-it with these plugins, and
  the user switches between this rendering and its source, which never show
  at the same time. The policy of the page stays the same, so a script
  inside this HTML does not run.
- Only blocks: a paragraph, a heading, a list and a table always stay
  blocks of the editor. A code block stays a code block of the editor, with
  the syntax colors of the editor, when its HTML with these plugins is still
  code (`pre`), for example with other colors; only a code block whose
  language a plugin shows as something else, for example a diagram, becomes
  a block of the level "render". A listing and the other generated parts
  ([R-TEXT-010](#r-text-010)) stay read-only parts of their plugin, and
  these plugins never render them.
- The page loads the style sheets of `markdown.previewStyles` and the
  scripts of `markdown.previewScripts` from the folders of their
  extensions, in the same way as the plugins of other extensions; the
  scripts run with the rights that their extension already has in VS Code.
  After each change of the rendering, the page sends the event
  `vscode.markdown.updateContent` on `window`, as the Markdown preview
  does, because the scripts of these extensions, for example of diagrams,
  wait for it.
- A plugin that changes the text inside a paragraph, for example the codes
  of emoji or math between `$`, shows nothing in the editor: the paragraph
  shows the text as it is written. A script that needs other parts of the
  Markdown preview may not work.
- A plugin adds no syntax a second time
  ([R-REN-002](https://github.com/nimblescape/markdown/blob/main/docs/rendering.md#r-ren-002)):
  a rule that it adds with the name of a rule of the renderer does not work.
  So the footnotes of "Markdown Footnotes" ([R-GEN-008](#r-gen-008)) change
  nothing in the editor: each definition of a footnote stays a block of the
  editor in its place, and an inline footnote `^[text]` stays text.
- The setting `previewExtensions` turns these extensions off in the editor.
  The default is `true`.

### R-VSC-011

**The theme of VS Code.** In VS Code, every color of the editor must come
from the active color theme: the style sheet `src/webview/vscode.css` maps
each variable `--nsmd-*` of the theme of nimblescape Markdown
([R-THEME-001](https://github.com/nimblescape/markdown/blob/main/docs/platforms.md#r-theme-001))
to a variable `--vscode-*` of the webview, for the editor and for a
rendering of the renderer (the class `nsmd-document`). The palette of seven
colors (gray, red, orange, yellow, green, blue, purple) comes from the
chart colors of the theme; Notes adds teal. The selected text takes the
color of the selected text of the theme, which the themes of high contrast
have. The page loads the style sheet after the style sheet of the editor.

### R-VSC-012

**Fonts in VS Code.** In VS Code, the text uses the font, the size and the
line height of the settings of the Markdown preview, and code uses the font
of the editor. A change of these settings shows at once.

## Side view

### R-SIDE-001

**The view "Notes".** The extension has a view "Notes" in the secondary side
bar, the side bar of VS Code that also holds the chat. The view is not in
the primary side bar, so that the Explorer stays usable while the view is
open. The container "Markdown Notes" of the view is in the secondary side
bar only; the user can still move the view as any view of VS Code. The view
is the only place of the text of the notes ([R-GEN-009](#r-gen-009)). It
shows the threads of the active Markdown file, each with the answers
rendered as Markdown, with author and date. The active Markdown file is the
file of the active text editor, or of the active tab in the view "Markdown
Preview" or "Markdown Editor" ([R-PREV-006](#r-prev-006)) or in the visual
editor of VS Code ([R-GEN-001](#r-gen-001)), also of a clean editing view ([R-TEXT-009](#r-text-009)); another editor keeps
the file of the view. The selected thread is the note at the cursor of the
text editor, or the note that the user clicked in the preview
([R-PREV-003](#r-prev-003)).

The view is a list of the threads in the order of the file, below a header
with the name of the file and the filters ([R-SIDE-008](#r-side-008)), with
the GitHub account at its top, which the user scrolls on its own
([R-SIDE-007](#r-side-007), [decision 25](#decisions)). It shows the
selected thread at its top; an empty part after the last thread lets also
the last thread scroll to the top.

In Zen Mode, VS Code centers the text editor with a share of the width of
the editor area, so the text editor gets narrower when the view opens, and
the lines wrap again. The setting
`"workbench.editor.centeredLayoutFixedWidth": true` of VS Code keeps its
width. The user guide and the README name this issue and tell the user to
turn on the setting; the extension does not set it, because it changes the
centered layout of all files ([decision 49](#decisions)).

### R-SIDE-002

**Note editor.** The side view is the editor of the notes. Its buttons are
small icons with a tooltip, the codicons of VS Code, as the buttons in the
title of an editor of VS Code. The view draws the tooltips itself, in the
colors of the hovers of VS Code, because the tooltips of the browser did not
show in the view: a tooltip shows below its button after half a second under
the pointer, at once when the pointer comes from another tooltip, and when a
key moves the focus to the button. The colors, the line of a thread and the
dates have tooltips too. The buttons:

- Each answer has "Reply", "Edit" and "Delete".
- Each thread has the button with its color, which opens the colors of the
  notes ([R-TEXT-006](#r-text-006)), the line of its note, which shows the
  note in the text editor, and "Show as Text", "Answer" (a reply to the
  note, [R-EDIT-005](#r-edit-005)), "Make Footnote"
  ([R-FOOT-006](#r-foot-006)) and "Delete Thread".
- "Show as Text" switches the thread to its text view: the whole text of the
  note, the lines of its definition as the file holds them, in the font of
  the text editor. The user changes the text there. "Save" writes it into
  the file when it stays the definition of the same note: it starts with the
  label and the header, ends where the note ends, and adds or removes no
  other note. "Cancel" drops the change, and "Show the Rendered Note"
  switches back.

The view shows the answers as a tree, with the date of each answer in the
local time of the reader and the local time of the author as its tooltip
([R-NOTE-002](#r-note-002), [R-NOTE-004](#r-note-004)). The editor of an
answer, of a new note and of a footnote has the tabs "Visual"
([R-SIDE-004](#r-side-004)) and "Markdown". The tab "Markdown" switches
between "Write" (the Markdown text) and "Preview" (the text rendered as the
preview renders it), with the icon of the mode "Markdown Preview" of VS Code.
"Save" (or Ctrl+Enter) writes the text into the note
([R-EDIT-002](#r-edit-002)); "Cancel" (or Escape) keeps the note as it is.

### R-SIDE-003

**New note from the side view.** The title of the side view has the button
"Add Note" (`+`), and the context menu of the text editor has the command
"Add Note" while text is selected. Both open the editor of a new note in the
side view for the selected text of the text editor
([R-EDIT-003](#r-edit-003)): its title shows the text that the note will
highlight, and the colors let the user choose the color of the note. Without
selected text, "Add Note" opens no editor and shows a message that asks the
user to select the text that the note is about; when the user removes the
selection while the editor is open, its title asks for it, and "Add Note" of
the editor adds no note. The light bulb action and the shortcut of the
selected text open the same editor ([R-EDIT-006](#r-edit-006)).

### R-SIDE-004

**Visual editing.** In the tab "Visual", the user edits the rendered text of
an answer, a new note or a footnote with the editor of rendered Markdown of
nimblescape Markdown, the npm package `@nimblescape/markdowneditor`
([decision 63](#decisions)):

- The text shows rendered: headings, paragraphs, emphasis, links, lists,
  block quotes, code, tables, task lists and GitHub alerts.
- The editor changes only the text of the blocks that the user changes: the
  rest of the text stays as it was, also a form that the editor cannot show
  rendered, such as HTML.
- The toolbar above the text has Undo, Redo, the text style and the list of
  the block of the cursor, the insert menu and find and replace. The format
  bar over the selected text, the slash commands and the keys of the editor,
  for example Ctrl+B, Ctrl+I and Ctrl+K (Cmd on macOS), are those of the
  editor. A key that the editor handles does not reach VS Code, where Ctrl+B
  would show or hide the side bar.
- Ctrl+Click (Cmd+Click on macOS) on a link opens the link as a link of a
  rendered text of the side view does ([R-SIDE-005](#r-side-005)); a click
  puts the cursor into the link.
- "Save" (or Ctrl+Enter) writes the text, and "Cancel" (or Escape) closes
  the editor, as in the tab "Markdown"; Escape in an open menu or field of
  the editor closes only the menu or the field. A change of the tab keeps the
  text, and a new editor opens in the tab that the user chose last, "Visual"
  at first.
- The page of the side view loads the editor as the bundle
  `dist/visualEditor.js` with its styles `dist/visualEditor.css`, under the
  same policy as its own script: no other script, and no style attribute.
  The style elements that the editor adds, the base styles of its engine,
  carry the nonce of the page.

### R-SIDE-005

**Links in the side view.** A click on a link of a rendered text in the side
view opens the link, as a click in the Markdown preview does, and a file at
the place of the setting `openLinksIn` ([R-GEN-010](#r-gen-010)):

- a web link or a mail link with the system, through VS Code;
- a link to a file in VS Code: a relative path from the folder of the Markdown
  file, a path that starts with `/` from the folder of the workspace; a
  fragment `#L12` or `#L12,5` goes to the line, and a fragment of a Markdown
  file to its heading; a file that is no text, for example a PDF, opens in the
  editor that VS Code has for it;
- a link of another scheme, for example `zotero:`, with the system after the
  user agrees;
- never a link that runs a command or holds its own content (`command:`,
  `data:`, `javascript:`).

### R-SIDE-006

**Show and hide the side view.** The view opens and closes with one click,
also in Zen Mode:

- The title of the text editor and of the preview of a Markdown file has the
  button "Show or Hide Notes", which opens the secondary side bar at the view,
  or closes it while the view shows. The Command Palette has the same
  command.
- The title of the secondary side bar has the button "Hide Secondary Side
  Bar" of VS Code while the activity bar has its default place. For the other
  places of the activity bar, the title of the view has the button "Hide
  Notes" of the extension, which closes the secondary side bar.

### R-SIDE-007

**The view next to the text.** When the side view is open, the user sees
which thread of the view belongs to which highlight of the text, through the
selection that the view and the text share ([decision 25](#decisions)):

- **A list that scrolls freely:** the view lists the threads in the order of
  the file, in the text editor and in the Markdown preview alike, and the
  user scrolls it on its own, smoothly, to find a note. The view scrolls
  itself only when the selected thread changes and for a click on a
  highlight: the selected thread scrolls to the top of the view
  ([R-SIDE-001](#r-side-001)). A hidden view cannot
  scroll: when the selected thread changed while the view was hidden, the
  view scrolls to it when it shows again. It does not follow the scrolling
  of the text editor or of the preview. The editor of a new note stands at
  the top of the list, and an editor that opens scrolls into the view.
- **Common selection:** the selected thread of the view and its note in the
  text are highlighted together: the highlight of the note is strong, with a
  frame in its color, in the text editor and in the preview
  ([decision 10](#decisions)), also while the other highlights are hidden
  ([R-GEN-011](#r-gen-011)). A click on a thread selects it in the view and
  its note in the text, and shows the note where the file is open, and the
  focus stays in the view; the file keeps its mode, also in the clean
  editing view ([R-TEXT-009](#r-text-009)):
  - in the text editor, the editor scrolls to the note, with the cursor at
    the start of its highlight;
  - when no text editor shows the file but the Markdown preview does, the
    preview scrolls to the highlight;
  - the text editor and the preview scroll smoothly, as the view. The text
    editor scrolls over the whole way in about half a second, slowly at the
    start and at the end, as the preview does: VS Code scrolls a text editor
    in 125 milliseconds and jumps over most of a long way, so the extension
    scrolls it itself, in small steps. It does so while the setting
    `editor.smoothScrolling` is on, which the extension turns on for
    Markdown files; with the setting off, the text editor goes to the note
    at once. A click or a key in the text editor stops the scroll. The
    preview scrolls smoothly unless the system asks for less motion;
  - in the visual editor of VS Code ([R-GEN-001](#r-gen-001)), that editor
    selects the text of the highlight.

  A move of the cursor into a highlight selects its thread, also with the
  keys, and the view scrolls to it. A click with the mouse on a highlight, in
  the text editor, in the preview and in the editor of a whole file
  ([R-TEXT-010](#r-text-010)), also opens the view and scrolls it to the
  thread, also to a thread that was selected before, after the user
  scrolled the view; the focus stays in the text
  ([R-NOTE-006](#r-note-006), [decision 86](#decisions)). The view opens
  300 milliseconds after the click, the time of a double click, and only
  while a thread is still selected: the view makes the editors narrower,
  which moves their text, and the second click of a double click must find
  the text where the first click found it. A double click on a highlight
  opens the view too. VS Code tells an extension no double click: the
  extension reads one from the second click, which selects the word at the
  cursor of the first one. A first click on the place of the cursor changes
  nothing, so VS Code reports only the word, also long after the click that
  put the cursor there. The editor of a whole file waits 50 milliseconds
  for the last selection of the keys in a quick series, but a click of the
  mouse counts at once when the next selection comes, so that the first
  click of a double click is not lost. A drag of the mouse that selects
  text and the keys open no view. In the clean editing view, the cursor at
  the start of a highlight is in the highlight. The position of the cursor,
  not only its line, names the note, because the highlights of several notes
  can share a line; of several highlights at the position, the one that
  starts last is the note.
- **Deselect:** a click with the mouse into the text outside the highlights,
  in the text editor or in the preview ([R-PREV-003](#r-prev-003)),
  deselects the selected note; the cursor that leaves the highlight of the
  selected note, also with the keys, deselects it. A move of the cursor with
  the keys outside the notes keeps a note that the user selected in the
  view. In the view, a click on its empty part, outside the threads, or
  Escape outside an editor deselects it too.
- **Dimming:** the view dims each thread that is not selected a little, to
  70 %, also while no thread is selected and under the pointer.

VS Code lets no view draw into the text editor, tells an extension only the
whole rows that a text editor shows, after it scrolled, and tells no place
of the text of the preview. The threads beside the text editor of
[decision 14](#decisions) therefore moved in steps of a row and after the
text, and the view could not scroll on its own. The view aligned to the text
editor, its marks of the highlights and the line of the selected thread are
dropped, as the badges with the number of a note, the strip of the whole
file and the funnels of earlier versions ([decision 12](#decisions)), with
the setting `showFunnels`.

### R-SIDE-008

**Header with filters.** The top of the side view is a header that stays at
the top while the list scrolls. Its first row holds the name of the file,
the two buttons of the todo filter, the colors of the notes as dots and the
button "Clear Filter" at its right end; its second row is the search field
over the full width:

- **Todo filter:** the button with an empty box shows the open todos, the
  button with a checked box the completed todos ([R-NOTE-008](#r-note-008)).
  The two buttons exclude each other: a click on one turns the other one
  off.
- **Color filter:** a click on a dot shows the notes of its color; several
  dots show the notes of each of their colors.
- **Search:** the search field shows the notes whose answers hold the typed
  words in their text or their author, without regard to case; each word
  must be in the note.
- The filters combine: the view shows the threads that match each filter
  that is on. A filter that is off lets all notes through.
- "Clear Filter" turns all filters off; it is disabled while no filter is
  on. Escape in the search field clears its text.
- The selected thread shows also when the filters hide it, so that the note
  that the user selects in the text always shows. A hint shows when no
  thread matches. The editor of a new note shows above the list, always.
- The filters stay when the view shows another file, and when VS Code hides
  and shows the view.
- The GitHub account of the user stands below the header, at the top of the
  list ([R-SIDE-001](#r-side-001)).

## Editing

### R-EDIT-001

**Edit.** The user can edit each answer of a note in the side view, with
the button "Edit" of the answer, and the whole note in the text view of its
thread ([R-SIDE-002](#r-side-002)). This includes the answers of other
authors ([decision 2](#decisions)).

### R-EDIT-002

**Save.** "Save" writes the text of the editor back into the answer in the
note, with the line breaks of the file and the indentation and the quote
markers of the answer ([R-NOTE-005](#r-note-005)). The header of the answer
keeps its author, and gets the local date and time of the save with the
offset of the zone when the text changed; an unchanged text keeps its date.
A note in a block quote or in a list item keeps the markers of its lines.
The extension writes the text only when the Markdown preview reads the
changed text as the same note with the same answers: a text that would
change the note, for example a block quote whose first line is a header,
which would start a reply, is refused, and so is an empty text. The
extension then shows why and keeps the text in the editor. The editor of the
file can undo the change.

### R-EDIT-003

**Add a note.** The user selects the text that the note is about in the text
editor and adds the note: with the light bulb action or the shortcut of the
selected text ([R-EDIT-006](#r-edit-006)), or with "Add Note" in the title
of the side view or in the context menu of the text editor
([R-SIDE-003](#r-side-003)). In the Markdown preview, the button "Add Note"
above the selected text adds it ([R-PREV-008](#r-prev-008)). The user
chooses its color in the editor of the new note. The note belongs to exactly
this text, its highlight ([R-NOTE-006](#r-note-006)): the extension writes
the start marker with `<wbr>` and the color before it, the reference after
it, and the definition after the outermost block of the highlight
([R-NOTE-005](#r-note-005)). A selection that spans several blocks belongs
to the block of its end, and its highlight starts at the start of the text
of that block. The reference never stands in a code span or a link, and
moves after it. There is no way to add a note without selected text: without
selected text, or on a line without text of a paragraph, a heading, a list
item or a table cell, for example in a code block, the extension adds no
note and says why. The new note has a new label ([R-NOTE-003](#r-note-003))
and a header with the GitHub login of the author ([R-GEN-006](#r-gen-006))
and the local date and time with the offset of the zone
([R-NOTE-002](#r-note-002)). An empty text adds no note, and "Cancel" in the
editor of a new note leaves the file as it is.

### R-EDIT-004

**Delete.** The user deletes an answer with "Delete", also an answer of
another author ([decision 2](#decisions)). The extension removes the answer
from the note. Its replies stay: they move up one level and reply to the
answer that the removed answer replied to. After the first answer, its first
reply becomes the first answer, with the state of a todo note
([R-NOTE-008](#r-note-008)). Deleting the only answer, or the whole thread
with "Delete Thread", removes the note: its definition with one blank line,
its reference and its start marker, and the last note also the comment of the
format ([R-NOTE-007](#r-note-007)). The editor of the file can undo the
change.

### R-EDIT-005

**Answer.** The user answers a thread with "Answer" of the side view, which
adds a reply to the note. The button "Reply" of an answer in the side view
adds a reply to this answer. The extension writes the reply after the replies to
the same answer, one level deeper ([R-NOTE-004](#r-note-004)), with its own
header: the GitHub login of the author and the date and time
([R-NOTE-002](#r-note-002)).

### R-EDIT-006

**Light bulb and shortcut of the selected text.** The selected text offers
"Add Note" in the standard ways of VS Code, which show only when the user
asks for them, and nothing shows by itself over the selected text
([decision 22](#decisions)):

- **Light bulb:** "Add Note" is a Code Action of the selected text, so VS
  Code shows its light bulb at the selection. A click on the light bulb, or
  Ctrl+. (Cmd+. on a Mac), lists "Add Note" as the first entry, under "Quick
  Fix": its kind is `quickfix.markdownNotes.addNote`, and VS Code lists the
  quick fixes before its own actions for selected text, such as "Rewrite" and
  "Surround With".
- **Shortcut:** Shift+Alt+N on Windows and Linux, Cmd+K N on a Mac, while
  the text editor of a Markdown file has the focus, text is selected and the
  file can be changed. VS Code uses these keys for nothing else, also in VS
  Code for the Web. The shortcut has no Ctrl+Alt on Windows and Linux,
  because Ctrl+Alt is AltGr there, which types characters such as @ or µ on
  a German keyboard, and no Option without Cmd on a Mac, which types
  characters too.
- Both open the editor of a new note in the side view, as "Add Note" of the
  side view does, and open the side view when it is closed
  ([R-SIDE-003](#r-side-003)); the user chooses the color there, and the
  note is added when the user saves its text.
- The light bulb offers "Add Note" only for one selection that starts and
  ends in one block of text that a note can highlight, in a Markdown file
  that the extension can change. Without selected text, the shortcut does
  nothing; "Add Note" of a menu shows the message of
  [R-SIDE-003](#r-side-003).

### R-EDIT-007

**No change from an outdated view.** A change from the side view writes only
into the answer or the note that the user saw. "Save", "Reply" and "Delete"
of an answer name the answer by its place in the note, its author, its date
and its text; "Save" of the text view names the whole text of the note that
the view showed. When the file holds another answer at that place, or another text,
for example after a second click on "Delete" before the view showed the new
state, or after a change of the file by a collaborator, the extension writes
nothing and shows a message that asks the user to look at the note again.
An open editor stays at its answer when an earlier answer goes, and closes
when its own answer goes. A change of a setting keeps the open editors and
the selected note.

### R-EDIT-008

**Slash commands.** A slash (`/`) at the start of a line or after a space
offers commands in the text editor of a Markdown file, also in the clean
editing view ([R-TEXT-009](#r-text-009)), and in the editor of a whole file,
the view "Markdown Editor" ([R-TEXT-010](#r-text-010)). Both editors have
the same commands, with the same names and the same results
([decision 79](#decisions)). In the text editor, the list of suggestions of
VS Code shows the commands that start with the typed letters; Tab or Enter
takes the chosen one, and Escape closes the list. VS Code shows the list after a slash
also in a Markdown file, where it shows no suggestions while the user types
words.

- `/note` adds a note to the selected text. VS Code replaces selected text
  with the slash that the user types, so the list offers `/note` only right
  after a slash that replaced selected text: `/note` puts that text back,
  selects it and opens the editor of the new note in the side view, as "Add
  Note" does ([R-SIDE-003](#r-side-003)).
- `/todo` adds a todo note ([R-NOTE-008](#r-note-008)): to the text that the
  slash replaced, as `/note`, or else to the sentence before the command,
  from the end of the sentence before it (`.`, `!` or `?`) in the same
  block, or from the start of the block. It removes the typed command with
  the space before it, selects the text and opens the editor of the new todo
  note ([decision 30](#decisions)). The list offers `/todo` only where a
  note can highlight that text.
- `/footnote` adds a standard footnote at the cursor. It removes the typed
  command with the spaces before it and opens the editor of the new footnote
  in the side view, as `/note` does and as "Add Footnote" does
  ([R-FOOT-003](#r-foot-003)). The list names the label of the new footnote,
  the next free number, for example `[^3]`. "Add Footnote" in the editor
  writes the reference after the word before the command, and the definition
  after the last definition of a standard footnote, or at the end of the
  file. The list offers `/footnote` only after a word, where a reference can
  stand: not in a code span, a code block, the text of a link or a marker of
  a note.
- `/date` inserts the current date, for example `2026-10-29`.
- `/time` inserts the current date and time in the local time, in minutes,
  for example `2026-10-29 19:29`.
- `/user` inserts the GitHub login of the user, for example `hannes`, the
  name that the notes give their author ([R-GEN-006](#r-gen-006)). The list
  shows the login. Without a GitHub session, the list shows "Sign in with
  GitHub": `/user` then asks for the sign-in of VS Code and inserts the
  login after it, and inserts nothing when the user cancels the sign-in.

- `/figure` and `/table` add a figure and a table, and `/ref` adds a link to
  a figure, a table or a section of the file, or a value of its front matter
  ([R-XREF-001](#r-xref-001), [R-XREF-003](#r-xref-003),
  [R-XREF-004](#r-xref-004), [decision 35](#decisions)). `/figure` and
  `/table` show on a line of their own, outside code blocks; `/ref` shows in
  text where a reference of a footnote can stand, in a file with figures or
  tables.
- `/listing` adds the code of a file of the workspace, or of a snippet of
  the file, as a listing ([R-CODE-001](#r-code-001)). It shows on a line of
  its own, outside code blocks, as `/figure` and `/table`.
- The commands of the blocks have the names of the editor of nimblescape
  Markdown (the specification of nimblescape Markdown,
  [R-GEN-003](https://github.com/nimblescape/markdown/blob/main/docs/editor.md#r-gen-003)).
  The text editor shows them after the other commands, outside code blocks,
  tables and the front matter. `/text`, `/h1` to `/h6`, `/bullets`,
  `/numbers`, `/tasks` and `/quote` make the line of the command a
  paragraph, a heading, an item of a bulleted or a numbered list, a task or
  a quote: they remove the typed command with the spaces before it and write
  the marker of the block (`#`, `-`, `1.`, `- [ ]`, `>`) in place of the
  marker of the line, after its indentation. `/code` inserts a code block on
  a line of its own, or puts the text of the line between the lines of a code
  block. `/divider` inserts `---`, and `/alert` an alert of the kind that the
  user chooses (`NOTE`, `TIP`, `IMPORTANT`, `WARNING` or `CAUTION`), each with
  a blank line to the text before and after it. `/image` inserts an image
  with its address, `![](address)`.

In the editor of a whole file, the list of the editor of nimblescape
Markdown shows the commands, and the plugin of the notes adds the commands
of the notes (the specification of nimblescape Markdown,
[R-NOTES-001](https://github.com/nimblescape/markdown/blob/main/docs/plugins.md#r-notes-001)):
`/note` and `/todo` after a slash typed on selected text, which stays marked
while the list is open; `/todo` and `/footnote` after a word; `/figure`,
`/table` and `/listing` in a paragraph of their own; `/ref` after text; and
`/date`, `/time` and `/user`. `/table` of the notes, a table with its
caption, takes the place of the table of the editor, and `/footnote` of the
notes, which opens the editor of the new footnote in the side view, takes
the place of its footnote; neither shows where the text editor does not
offer it. For `/todo` after text, `/figure`, `/table`, `/listing`, `/ref`
and `/user`, the extension runs the command of the text editor on the text
of the file at the cursor, with the lists of VS Code, for example the images
of the workspace. The editor makes the change as one change of the user, in
one step of Undo, and selects the text to write, for example the caption.
When the text of the file changed in the meantime, it makes no change.

The editors of the side view have no slash commands, so `/todo` at the start
of a new note, which [decision 30](#decisions) named, is dropped.
`/cite` and `/research` for the sources of a document are commands of
nimblescape Markdown Paper, which adds them to the text editor through the
API ([R-GEN-012](#r-gen-012), [decision 32](#decisions)) and to the editor
of a whole file through its plugin, with the citations, the metadata of the
sources and the citation style of the PHT (APA 7). `/research` works on
selected text, as `/note`: the list offers it only after a slash typed on
selected text.

## Markdown preview

### R-PREV-001

**Highlights in the preview.** The built-in Markdown preview shows the
highlight of each note ([R-NOTE-006](#r-note-006)) in the color of the note,
with a background and a line below the text, while the setting
`showHighlights` is on ([R-GEN-011](#r-gen-011)). The highlight is strong
under the pointer; a hidden highlight shows while the pointer is on its
text. The preview shows no icon and no callout of a note
([decision 15](#decisions)); the side view shows the text of the notes. The
script of the preview paints the highlights with the CSS Custom Highlight
API, which changes no element of the page. Outside the highlights, the
preview shows the file as without the extension.

### R-PREV-002

**Callout on hover.** Dropped ([decision 15](#decisions)), with the setting
`showCalloutOnHover`. The preview showed the note as a callout next to its
icon.

### R-PREV-003

**Click selects the note.** A click on a highlight, also on a hidden one
under the pointer, selects its note ([R-SIDE-001](#r-side-001)), opens the
side view and scrolls it to the note, and the focus stays in the preview
([R-SIDE-007](#r-side-007), [decision 86](#decisions)). A double click on it
also gives the focus to the side view, where the user can edit and answer
the note. The second click of the double click selects no word, and the
double click does not open the text editor. A click
on the text outside the highlights while a note is selected deselects it
([R-SIDE-007](#r-side-007)). The page of the preview stays as it is. A click
on a link in the highlight, for example a citation, selects the note as well,
as a click on a link in the views "Text Editor" and "Markdown Editor" puts
the cursor into the note; Ctrl+click (Cmd+click on macOS) opens the link
([decision 76](#decisions)). A click on a link outside the highlights, a click
on a button in the highlight, a click that ends a selection of text, and a
double click on other text, which opens the text editor, do what they always
do.

The Markdown preview lets a page open only some kinds of links, and VS Code
passes a click to the extension only when the user clicks a link. The script
of the preview therefore gives the content of the page, for the time of the
click, a link of the scheme `vscode://` to the extension, without a change of
the page; VS Code may ask once whether the extension may open such a link.
VS Code opens the address of the first link of the path of a click, so for a
click on a link in a highlight the script gives that link the address for the
time of the click, without the attribute `data-href` of the preview, and gives
it its own address back after the click.
The script gives only a link to the extension itself, also when the HTML of
the document holds an element with the same classes and another address.

### R-PREV-004

**The text without the notes.** The preview shows the text without the
notes: the definition of a note leaves the page, and its reference and its
start marker leave the text. A note never shows as a footnote, also with the
extension Markdown Footnotes ([R-GEN-008](#r-gen-008)), and every other
footnote shows as that extension shows it. A footnote that a note names in
its text stays in the list of the footnotes of the page. The scrolling of
the preview still follows the lines of the text editor.

### R-PREV-005

**Show and hide the highlights of the preview.** The title of the Markdown
preview has the buttons "Hide Highlights" and "Show Highlights" of
[R-GEN-011](#r-gen-011), as the title of the text editor has. A change of
the setting `showHighlights` and the opening and closing of the side view
render the open previews again. Without the highlights, the preview shows the
text without the notes ([R-PREV-004](#r-prev-004)), the highlight of the
selected note, and the highlight under the pointer. The setting
`showInPreview` and the buttons "Hide Notes in Preview" and "Show Notes in
Preview" of earlier versions are dropped.

### R-PREV-006

**The three views of a Markdown file.** A Markdown file has three views in
the place of its editor ([decision 73](#decisions)). The list of the
editors at the right end of the breadcrumbs of VS Code, "Reopen Editor
With…" and the buttons in the title of the editor change the view:

- **Text Editor:** the text editor, with every requirement of this document.
  A file with notes, with the comment of the format, or a paper document of
  nimblescape Markdown Paper shows the clean editing view
  ([R-TEXT-009](#r-text-009)).
- **Markdown Preview** (the custom editor `vscode.markdown.preview.editor`
  of VS Code): the preview of the file in the place of its text editor; for
  a paper document, Markdown Paper shows the pages of its layout. It
  renders with the markdown-it plugin, the styles and the script of the
  extension, as the preview to the side does ([R-PREV-001](#r-prev-001) to
  [R-PREV-005](#r-prev-005)). It shows no front matter, with the default
  `hide` of the setting `markdown.previewFrontMatter` of VS Code: the Text
  Editor and the Markdown Editor edit the front matter
  ([decision 59](#decisions)).
- **Markdown Editor** (the editor of a whole file of the extension,
  [R-TEXT-010](#r-text-010)): the editor of rendered Markdown with the
  plugins of the notes and of other extensions, for example the plugins of
  Markdown Paper for a paper document. Its title also has the button "Open
  Text Editor to the Side" ([R-VSC-002](#r-vsc-002)).

The title of each view has the buttons of all three views, in the order
Text Editor, Markdown Preview, Markdown Editor, at the same place in each
view ([decision 84](#decisions)):

- The buttons of the two other views are "Reopen in Text Editor" (the
  codicon `file-code`), "Reopen in Markdown Preview" (the codicon
  `preview`) and "Reopen in Markdown Editor" (the codicon `edit`, a
  pencil).
- The button of the selected view stays at its place and shows the same
  icon cut out of a filled square with round corners, in the icon color of
  the theme: "Text Editor (Selected View)", "Markdown Preview (Selected
  View)" or "Markdown Editor (Selected View)". A click on it keeps the
  view. VS Code gives an extension no checked state for a button of the
  title, so an icon of the icon font of the extension marks the view. The list
  of the commands does not offer these three commands.
- The Markdown Editor of VS Code, which "Reopen Editor With…" still
  offers, has the three buttons "Reopen in …" without a selected view.
- VS Code adds its own buttons after them: "Open Preview to the Side" in
  the text editor, and "Reopen as source file" in the Markdown preview,
  which opens the Text Editor too. An extension cannot hide them.

The title of each view also has the buttons "Show or Hide Notes"
([R-SIDE-006](#r-side-006)) and "Hide Highlights" or "Show Highlights"
([R-GEN-011](#r-gen-011)).

- The list of the editors at the right end of the breadcrumbs shows only
  these three views, in the order Text Editor, Markdown Preview, Markdown
  Editor ([decision 82](#decisions)). The extension hides the visual editor
  of VS Code ([R-GEN-001](#r-gen-001)) there with its default of the setting
  `workbench.editor.hiddenEditorTypes` of VS Code, and names its own editor
  "Markdown Editor". VS Code adds the name of the extension to each editor
  of an extension that is not part of VS Code, in the list and in its menu
  "Set Default": "Markdown Editor - nimblescape Markdown Notes". The label of
  the list names the active editor without it: "Markdown Editor". "Reopen
  Editor With…" still offers the visual editor of VS Code.
- VS Code orders the list by the priority of each editor, and an editor
  with the priority `default` comes before the text editor. So the editor
  of the extension has the priority `option`, as the Markdown preview, and
  comes after it. The default of the setting `workbench.editorAssociations`
  of VS Code that the extension contributes, `*.md` and `*.markdown` to
  the editor, keeps it the editor that opens a Markdown file
  ([R-TEXT-010](#r-text-010)) and its changes ([R-VSC-009](#r-vsc-009)). A
  user setting `workbench.editorAssociations` or "Set Default for '*.md'"
  of the list chooses another default editor.
- The buttons of the views come first in the title of each view, in the
  order of the list. VS Code orders the buttons of one place by their
  titles after their order, and both titles of the last place come before
  "Run or Debug…" of VS Code. VS Code shows at most eight buttons in the title
  besides "Split Editor" and moves the others into the menu "…" of the
  title, so the buttons of other extensions never push the buttons of the
  views there.
- A button or an entry of the list opens the view in the place of the
  active editor, also for a file that the setting `renderedEditor` does not
  open in the Markdown Editor by itself. The Markdown Editor of a clean
  editing view is the editor of its file.
- In each view, the side view follows the file, and a click on a thread
  keeps the view ([R-SIDE-007](#r-side-007)).
- In each view, a link to a place of the file goes there, and Go Back
  returns to the link ([R-TEXT-011](#r-text-011)).

### R-PREV-007

**Show and hide the icons of the preview.** Dropped with the icons
([decision 15](#decisions)), and with them the setting `showIconsInPreview`.

### R-PREV-008

**Add a note in the preview.** The user adds a note to selected text also in
the Markdown preview, in the preview to the side and in the mode "Markdown
Preview" of VS Code, also of the clean editing view
([R-TEXT-009](#r-text-009)):

- When the user releases the mouse button after selecting text of one
  paragraph, heading, list item or table cell, a button "Add Note" shows above
  the selected text. Selected text over two blocks, or in a code block, shows
  no button. The press on the button keeps the selection.
- A click on the button opens the editor of the new note in the side view,
  as "Add Note" of the text editor does ([R-EDIT-003](#r-edit-003),
  [R-EDIT-006](#r-edit-006)), with the selected text in its title. The tab of
  the preview keeps its mode. The button stays hidden until the user selects
  other text.
- The context menu of the preview (right click) has "Add Note" for the same
  selected text, with the same result as the button, as the context menu of
  the text editor has. When the menu opens, the script of the preview puts
  the link of "Add Note" for the selected text into the context of the menu
  of VS Code (the key `nimblescapeNotesAdd` of `data-vscode-context` of the
  body), and the command of the menu opens only a link of "Add Note" of the
  extension. Without selected text that a note can highlight, the menu has
  no "Add Note".
- The preview shows the text without the markup of Markdown and HTML, so the
  extension finds the selected text in the file by its letters and digits,
  after the text of its block before it (`src/notes/rendered.ts`). The line
  of the block is its first line, or the line where the text that the page
  shows starts, when the page leaves out the first line of the block, such as
  the marker of a GitHub alert (`> [!NOTE]`) in the pages of a paper
  ([R-PREV-009](#r-prev-009)). Text that
  the extension does not find in the file, such as a formula, adds no note,
  and a message tells the user to select the text in the text editor.

Built in step 40.

### R-PREV-009

**The notes in the pages of a paper.** nimblescape Markdown Paper shows the
pages of a paper document in the Markdown preview of VS Code, and the
functions of the notes work in the pages as in the preview of any other
file: the highlights, the click that selects a note and opens the side
view, the double click, and "Add Note" above selected text and in the context
menu ([R-PREV-001](#r-prev-001) to [R-PREV-008](#r-prev-008)).

- The script of Markdown Paper copies the content of the preview into its
  pages in the element `.nimblescape-paper-pages` and hides the content
  itself. The script of the notes then looks for the highlights and the
  address of "Add Note" in the pages, which the user sees, and finds them
  again after the event `nimblescape-paper-rendered` of each new set of
  pages.
- A click on a thread of the side view scrolls the pages to the highlight of
  its note and shows it selected ([R-SIDE-007](#r-side-007)). VS Code loads
  the page of the preview again for each change of the selected note, and
  Markdown Paper hides the content until the new pages show; the request to
  scroll waits for the pages, which Markdown Paper shows at the place of the
  pages of before, and for the load of the page, because a smooth scroll that
  starts before does not move the page.
- When only the selected note changed, Markdown Paper shows the pages of
  before again at once, without a new layout. These pages keep the
  attributes of the state of the notes of before (`data-selected`,
  `data-reveal`, `data-deselect`, `data-hidden`); the script copies these
  attributes from the ends in the content of VS Code to the ends on the
  pages, by their `data-selection`.
- The frame of a selected highlight covers only the text area of each page,
  `.pagedjs_page_content`: a highlight over two pages leaves out the
  margins, the footer and the header between them.
- The frame of a selected highlight and the button "Add Note" stand at their
  text at every zoom of the pages, smaller or larger than the paper: Markdown
  Paper zooms the pages with the CSS transform `scale`, so the rectangles of
  the text in the pages are in the coordinates of the window, and the script
  places the frame and the button again after the event
  `nimblescape-paper-zoomed` of each change of the zoom. When an element
  around the text has the CSS property `zoom`, the browser of VS Code, which
  has no standardized zoom, gives the rectangles without this zoom, so the
  script multiplies them by it.
- "Add Note" leaves out the soft hyphens (U+00AD) of the hyphenation of the
  pages, which the Markdown text does not have.
- The PDF has no notes: the renderer of Markdown Paper makes it without the
  plugin, the script and the style of the notes.

Built in step 55; the text area and the soft hyphens in step 59.

## Formatter

### R-FMT-001

**Format on save.** The extension brings its own Markdown formatter. The
manifest makes it the default formatter of Markdown files, so VS Code runs
it on "Format Document" for every Markdown file. A save formats only a
Markdown file with notes or with the comment of the format
([R-NOTE-007](#r-note-007)), so that the Markdown files of other projects
keep their text ([decision 19](#decisions)). A file with parts whose text
the formatter keeps current counts as a file with notes: a listing
([R-CODE-002](#r-code-002)), a value of the front matter
([R-XREF-004](#r-xref-004)), or a figure, a table, a listing or a section
with an anchor ([R-XREF-002](#r-xref-002)). The save of such a file formats
it while the setting `nimblescape.markdownNotes.formatOnSave` is on (the
default), unless:

- the save is an automatic save after a delay, which VS Code also saves
  without its format on save, or "Save without Formatting";
- the user turned on `editor.formatOnSave` for Markdown, so that VS Code
  runs the formatter on each save itself, of every Markdown file;
- the user chose another `editor.defaultFormatter` for Markdown.

The formatter changes only the lines that it formats, in one edit, with the
line breaks of the file, so that Undo takes the whole change back. Other
extensions add steps after the steps of the notes through the API
([R-GEN-012](#r-gen-012)); a file that such a step formats gets the format
on save too.

### R-FMT-002

**What the formatter changes.**

- Each paragraph stands on one line, also in a list item and a block quote,
  and keeps its hard line breaks: two spaces or a backslash at the end of a
  line.
- The columns of a table are aligned, with the alignment of its delimiter
  row, by the width that the text editor shows: without the hidden start
  markers, references and end markers of the notes, and with two columns for each wide
  character, such as Chinese characters and emoji. A table in a block quote
  or a list keeps its form.
- No line ends with white space, apart from a hard line break.
- One blank line stands between two blocks and around each ATX heading, no
  blank line at the start of the file, and the file ends with one line
  break.
- Each start marker of a note starts with `<wbr>`, so that a start marker at
  the start of a line ends no paragraph on GitHub, and a note without a
  start marker gets one at the start of the text of the block of its
  reference ([R-NOTE-006](#r-note-006)). The color of a marker stays.
- Each note is in the form of its file, visible or hidden
  ([R-HIDE-003](#r-hide-003)), and an end marker of the hidden form at the
  start of a line joins the paragraph before it.
- The number in the text of each link to a figure, a table, a listing or a
  section follows their order in the file ([R-XREF-002](#r-xref-002)).
- Each value of the front matter in the text gets the current value of its
  key ([R-XREF-004](#r-xref-004)).
- Each listing gets the current code of its source, in VS Code and on the
  command line ([R-CODE-002](#r-code-002)).

### R-FMT-003

**What the formatter keeps.** The formatter keeps as they are: code blocks,
blocks of HTML (also comments and the comment of the format of the notes,
[R-NOTE-007](#r-note-007)), a front matter, blocks of math (`$$`),
containers (`:::`), setext headings and the answers of the notes; of a
note, it changes only the start marker and its form, whose lines it keeps
([R-FMT-002](#r-fmt-002)). The
definition of a footnote stays on a line of its own, and so does the marker
of an alert of GitHub at the start of a block quote, such as `> [!NOTE]`,
because GitHub shows the alert only then. It reads the text as the
Markdown preview reads it, and keeps the text as it was when the formatted
text would show other blocks or another text in the preview.

### R-FMT-004

**The formatter on the command line.** Programs and AI agents that change a
Markdown file outside VS Code run the same formatter on the command line.
The command `markdownnotes` is a script of Node.js 22 or later without
dependencies, built from the code of the formatter of
[R-FMT-001](#r-fmt-001) to [R-FMT-003](#r-fmt-003), so that it formats a
file as the extension does on save.

- `markdownnotes format <file>...` formats each file and
  writes only the files that change, with the line breaks and the byte order
  mark of the file.
- `--check` changes no file, writes `<file>: not formatted` to the standard
  error for each file that the formatter would change, and exits with 1.
- `-` in place of a file formats the standard input to the standard output.
- A file whose comment of the format names a higher major version than the
  tool knows stays as it is ([R-NOTE-007](#r-note-007)); the tool writes why
  to the standard error, and `-` writes such a text unchanged.
- The exit code is 0 when all files are formatted, 1 when `--check` found a
  file to format, and 2 for an unknown command or option, no file, a file
  that cannot be read or written, or a file of a higher major version; the
  tool then still formats the other files.
- `--help` shows the help, and `--version` the version of the tool and of the
  format of the notes ([R-NOTE-007](#r-note-007)).

The command `markdownnotes strip` writes the text of a file without its
notes, for a website or a document that is published
([R-HIDE-004](#r-hide-004)), and the library has `stripNotes(lines)` for it.

The npm package also is a library for programs ([decision 34](#decisions)):
`formatMarkdown(lines)` returns the formatted lines, with `require` and
`import`, and loading it runs nothing. Its types name no other package,
because the package has no dependencies. The command `markdownpaper format`
of nimblescape Markdown Paper calls it before its own steps, so that a paper
project has one formatter command.

The command is the npm package `@nimblescape/markdownnotes` in the folder
`cli/` of this repository, as the npm package `@nimblescape/typescript` of
the extension nimblescape TypeScript. It has the version of the extension,
and the release publishes it to npmjs.com, so that
`npx -y @nimblescape/markdownnotes format <file>` runs it without an
installation after a release. For now there is no release
([decision 48](#decisions)), so a person, a test, an AI agent or another
repository builds the package from a clone of this repository
([R-GEN-017](#r-gen-017)). The
specification of the format of the notes for AI agents
([docs/format.md](format.md)) tells agents to run the tool after a change of
a file with notes.

## Footnotes

### R-FOOT-001

**Footnotes in the side view.** The side view also shows the standard
footnotes of the active Markdown file, the footnotes that are no note
([R-NOTE-001](#r-note-001)), so that the extension is a rich editor of
footnotes too ([decision 24](#decisions)):

- Each footnote stands in the list at the place of its first reference, in
  the order of the file, as a thread ([R-SIDE-007](#r-side-007)). A footnote
  without a reference stands at the place of its definition.
- It shows its label as the file holds it, for example `1`, and the rendered
  text of its definition. It has no author, no date, no replies, no color
  and no highlight. GitHub numbers all footnotes of a file in the order of
  their first reference, also the notes of the visible form, and the
  Markdown preview numbers only the standard footnotes, so the tooltip of
  the label gives both numbers when they differ. In
  [docs/example.md](example.md), GitHub shows `[^1]` as footnote 4 and the
  preview as footnote 1. A footnote without a reference has no number.
- The cursor on a reference or in a definition selects the footnote, as it
  selects a note. A reference of a standard footnote may stand inside the
  highlight of a note, for example a citation `[^hong2024]` in the
  highlighted text: the reference belongs to the highlight, the cursor on
  the reference selects the footnote, and the cursor on the rest of the
  highlight selects the note.
- "Show Footnotes" or "Hide Footnotes" in the menu "…" of the title of the
  side view ([decision 53](#decisions)), and the setting `nimblescape.markdownNotes.showFootnotes` (on by
  default), show or hide the footnotes in the side view. The notes stay.
- The side view shows footnotes also in a Markdown file without notes. Such
  a file stays a file without notes: it gets no comment of the format
  ([R-NOTE-007](#r-note-007)) and no format on save
  ([R-FMT-001](#r-fmt-001)). The formatter changes a standard footnote only
  as any Markdown text, and never adds a start marker to it
  ([R-FMT-002](#r-fmt-002)).
- A footnote stays visible in a file whose notes are hidden
  ([R-HIDE-001](#r-hide-001)): it is a part of the text.
- The clean editing view of a file with notes hides the definitions of the
  footnotes that have a reference while the side view shows the footnotes
  ([R-TEXT-009](#r-text-009)).

### R-FOOT-002

**Edit a footnote.** Each footnote in the side view has the buttons "Edit"
and "Delete", as a note:

- "Edit" opens the editor of the side view with "Write" and "Preview"
  ([R-SIDE-002](#r-side-002)) with the text of the definition. "Save" writes
  the text into the definition: the first line after `[^1]: `, and each
  further line indented by four spaces, as Markdown needs it for a footnote
  of more than one paragraph.
- "Save" writes only while the definition still holds the text that the
  editor started from, as for a note ([R-EDIT-007](#r-edit-007)).
- "Delete" asks first, because it changes the text of the document, and then
  removes the definition and every reference to it, in one edit that Undo
  takes back.
- A click on the footnote shows its first reference in the text editor, or
  its definition when it has no reference. The view has no button "Go to
  Definition", because it shows and edits the whole text of the footnote, as
  the text of a note.

### R-FOOT-003

**Add a footnote.** The command "Add Footnote" adds a standard footnote at
the cursor of the text editor. It is in the title of the side view, in the
menu of the right mouse button of the text editor, and in the Command
Palette, and it has a keyboard shortcut with the rules of the shortcut of
"Add Note" ([R-EDIT-006](#r-edit-006)): Shift+Alt+B on Windows and Linux,
Cmd+K B on a Mac, while the text editor of a Markdown file has the focus and
the file can be changed. VS Code uses these keys for nothing else.

- It needs no selected text: a footnote names a place, not a passage. The
  reference goes after the word when the cursor stands in a word, or else
  after the text before the cursor without the spaces before the cursor,
  and with selected text at the end of the selected text. The title of the
  editor shows the text before that place, for example "New footnote after
  “a second”".
- It opens the editor of the new footnote in the side view. "Save" writes
  the reference and the definition in one edit; "Cancel" writes nothing.
- The label is the next free number: one more than the highest label of the
  file that is a number, and never a label that the file already uses.
- The definition stands after the last definition of a standard footnote of
  the file, or at the end of the file when it has none, with a blank line
  before it.
- No reference goes into a code span, a code block, the text of a link or a
  marker of a note: the command then says why and writes nothing.

### R-FOOT-004

**Checks of the footnotes.** The text editor of a Markdown file and the
Problems view show a warning for each form of a standard footnote that
GitHub and the Markdown preview show differently from what the author
meant:

- a reference without a definition, which shows as text;
- a definition that no reference outside of it names, which no viewer shows;
- a second definition of a label, whose references name the first one.

The quick fix "Add Definition" at a reference without a definition opens the
editor of a new definition for its label in the side view; "Save" writes the
definition at the place of the definition of a new footnote
([R-FOOT-003](#r-foot-003)), and selects the footnote. The quick fix "Delete
Definition" at a definition without a reference removes it with the blank
lines after it, as "Delete" of the side view does. A second definition has
no quick fix: only the author knows whether it needs a label of its own. The
checks cover the standard footnotes; the notes have their own warnings
([R-TEXT-008](#r-text-008)). For a file in the clean editing view, the
warnings show in the Problems view only ([R-TEXT-009](#r-text-009)).

### R-FOOT-005

**Renumber the footnotes.** The command "Renumber Footnotes" gives the
standard footnotes whose labels are numbers the labels 1, 2, 3 … in the
order of their first reference, in the references and the definitions, in
one edit that Undo takes back. The footnotes of such labels without a
reference follow, in the order of their definitions. A label that is a word,
for example `[^smith-2020]`, stays, and so do the labels of the notes
([R-NOTE-003](#r-note-003)). The numbers that a reader sees do not depend on
the labels; the command makes the labels of the file match them.

- The command is in the Command Palette for a Markdown file and in the menu
  "…" of the side view, and works on the active Markdown file, also on the
  file of a clean editing view.
- It changes nothing and names the line when a reference of a number has no
  definition or a number has a second definition, because a new label could
  then name another footnote. It says so when the labels are in order
  already.

### R-FOOT-006

**A note becomes a footnote.** The button "Make Footnote" of a thread in the
side view turns a note into a standard footnote, for a note whose text the
authors accept into the document: the text of the first answer becomes the
text of the footnote, the reference at the end of the highlight gets the
next free number as its label ([R-FOOT-003](#r-foot-003)), and the start
marker and the replies go. It asks first when the note has replies. Undo
brings the note back.

- The definition goes at the place of the definition of a new footnote:
  after the last definition of a standard footnote, or at the end of the
  text ([R-FOOT-003](#r-foot-003)). The definition of the note goes with one
  blank line, as with "Delete Thread" ([R-EDIT-004](#r-edit-004)).
- The extension writes the change only when Markdown reads the changed text
  as this footnote with one reference and without the note. A note without
  a reference in the text, or whose first answer has no text, stays, and a
  message says why.
- A note of the hidden form ([R-HIDE-001](#r-hide-001)) becomes a footnote
  that every viewer shows; its text loses the escape of the hidden form.
- After the change, the side view selects the new footnote.

## Figures, tables and sections

### R-XREF-001

**Figures, tables and links to them.** The slash commands named by a noun
add an entry, and `/ref` adds a reference to it ([R-EDIT-008](#r-edit-008),
[decision 35](#decisions)). Markdown Notes writes the numbers into the
captions and the links ([R-GEN-016](#r-gen-016)); Markdown Paper writes the
lists of the figures, the tables and the listings. The form:

```markdown
Table 1: Participants by grade<a id="tab-grades"></a>

| Grade | Participants |
| --- | --- |
| 5 | 12 |

Figure 1: Plan of the study<a id="fig-plan-study"></a>

![Plan of the study](images/plan.png)

As [Table 1](#tab-grades) and [Figure 1](#fig-plan-study) show, …
```

- A figure, a table and a listing of code ([R-CODE-001](#r-code-001)) have a
  caption: a paragraph that starts with a word, a number and a colon,
  directly before the paragraph of the image, before the table, or before
  the comment and the code block of the listing. The words are "Figure" or
  "Abbildung", "Table" or "Tabelle", and "Listing". The anchors are `fig-…`,
  `tab-…` and `lst-…`.
- A figure is an image that stands alone in its paragraph, after its caption
  and a blank line, as APA 7 puts the number and the title above the figure.
  An image without a caption is no figure and has no number.
- The formatter writes the number of each caption from the order of the
  items of its kind in the file, for example `Table 2:` for `Table:` or
  `Table 5:` ([decision 42](#decisions)). The word and the text of the
  caption stay as they are written. The numbers count from 1 through the
  whole file; the headings get no numbers ([R-GEN-016](#r-gen-016)).
- An image of the older form, with the anchor of a figure at its end and
  without a caption, `![Plan](plan.png)<a id="fig-plan"></a>`, still counts
  as a figure. Outside a list and a quote, the formatter gives it a caption
  line before it, with the text of the image as the caption and the anchor at
  its end. The word is "Abbildung" when the links to the figures use it, else
  "Figure".
- `/figure` lists the images of the workspace (PNG, JPEG, GIF, SVG, WebP and
  AVIF) by their paths from the folder of the file, and inserts the chosen
  one as a figure: the caption line with the next number, for example
  `Figure 2: Caption`, a blank line and the image, whose text repeats the
  caption, `![Caption](images/plan.png)`. The caption is selected for
  typing; a path with spaces or parentheses is encoded. Without images, it
  inserts the same form with a path to fill in.
- `/table` inserts a table of two columns with its caption line, for example
  `Table 1: Caption`, and a blank line before the table, with the caption
  selected for typing.
- The word of a new caption is the word of the last link to an item of its
  kind when a caption can have it, else the word of the language of VS Code.
  The number of a new caption follows the captions of its kind before it;
  the formatter writes the numbers after it anew.
- `/ref` lists the figures and tables of the file by their numbers and
  captions, and inserts a link to the chosen one, for example
  `[Table 1](#tab-grades)`. A figure or a table without an anchor first gets
  one at the end of its caption:
  `<a id="fig-…"></a>` or `<a id="tab-…"></a>`, with up to three words of
  its caption as its name, in small letters and without small words such as
  "by", "the" and "der", for example `tab-participants-grade`. In the clean editing view, which hides the
  anchors, the extension writes the anchor into the file after the view
  wrote the link there.
- The word of the link stays as it is written, for example "Table" or
  "Tabelle"; `/ref` takes the word of the last link of the same kind in the
  file, else the word of the language of VS Code (German or English).
- GitHub shows the link with its number, and a click on it goes to the
  anchor. The clean editing view hides the anchors
  ([R-TEXT-009](#r-text-009)); a file with an anchor opens in it, as a file
  with notes. `/cite`, which cites a source, is a command of nimblescape
  Markdown Paper.

### R-XREF-002

**The numbers of the captions and the links.** The formatter writes the
number of each caption of a figure, a table and a listing
([R-XREF-001](#r-xref-001)), and the number in the text of each link to a
figure, a table, a listing ([R-CODE-001](#r-code-001)) or a section, anew from
the order of the figures, the tables, the listings and the headings in the
file: a link to an anchor, and a link to the ID of a heading with the word of
a section ([R-XREF-003](#r-xref-003)), so that a moved table keeps the right
number in its caption and in every link ([R-FMT-002](#r-fmt-002)). A file
with a caption gets the format on save, as a file with notes
([R-FMT-001](#r-fmt-001)). Markdown Paper can
number them by the rules of its layout with its own step of the formatter,
for example A1 for the first table of an appendix, no number for the table
of contents, or the chapters of several files ([R-GEN-012](#r-gen-012)).

### R-XREF-003

**Links to sections.** `/ref` also lists the sections of the file, the parts
of the text under the headings, with the numbers of their chapters, and
inserts a link to the chosen one, for example `[Chapter 2.1](#methods)`.

- The sections start at the top level: the highest level of a heading that
  more than one heading has, or else the highest level of a heading. A
  heading above it, such as the one title `#` of a document whose chapters
  have `##`, has no number and no link. Headings in code blocks, HTML, the
  front matter and the notes do not count.
- The number of a section is the numbers of the sections around it and its
  own, for example 2.1 for the first section of the second chapter; a level
  that the text skips counts 0, for example 2.0.1.
- The link names the ID that GitHub gives the heading, and the heading gets
  no anchor ([R-GEN-013](#r-gen-013), [decision 36](#decisions)). The ID is
  the text of the heading as the page shows it, in small letters, without
  the characters that are no letter, digit, `_`, `-` or space, with a `-`
  for each space; a second heading of the same ID gets `-1`, a third one
  `-2`. For example, `## Ergebnisse & Diskussion` has the ID
  `ergebnisse--diskussion`. The link works on GitHub and in the Markdown
  preview of VS Code without a hidden part. A heading whose text changes
  gets a new ID, and its links break as on GitHub.
- The formatter writes the number only in a link whose word is "Chapter",
  "Kapitel", "Section" or "Abschnitt", so that a link such as
  `[Step 2](#install)` keeps its text ([R-XREF-002](#r-xref-002)).
- A heading with an anchor of the earlier form,
  `## Methods<a id="sec-methods"></a>`, keeps it, and `/ref` links it by its
  anchor.
- The word of the link is the word of the last link to a section in the
  file, else "Chapter", or "Kapitel" in a VS Code in German.
- Markdown Paper numbers the sections of a paper by its layout, for example
  without numbers for the table of contents and the reference list, and with
  letters for the appendices.

### R-XREF-004

**Values of the front matter in the text.** `/ref` also lists the keys of
the front matter of the file with their values, and inserts the chosen value
between two hidden markers:

```markdown
---
title: A paper
author:
  name: Hannes Stauss
---

This is <wbr><!--{title}-->A paper<!--{/title}--> of <wbr><!--{author.name}-->Hannes Stauss<!--{/author.name}-->.
```

- The key of a value under another key is the path of the keys with `.`,
  for example `author.name`. A list is its items joined by commas, and a
  block scalar (`|` or `>`) its lines joined by spaces. The front matter is
  YAML (`---`) or TOML (`+++`).
- The start marker has `<wbr>` before it, as the start marker of a note
  ([R-NOTE-006](#r-note-006)): a line that starts with a comment of HTML is
  a block of HTML, which GitHub shows without the Markdown of its paragraph.
- GitHub and the Markdown preview show only the value. The clean editing view
  hides the markers ([R-TEXT-009](#r-text-009)); text typed at the start or
  the end of a value stays outside of it.
- The formatter writes the current value of the key between the markers on
  each format, also on the command line, and adds a missing `<wbr>`
  ([R-FMT-002](#r-fmt-002)). A value of a key that the front matter does not
  have stays as it is. A field in a code block, a code span, the front
  matter or the text of a note does not count.

## Listings of code

### R-CODE-001

**Code of a source file in the text.** A Markdown file can live in a
repository with other source code, and `/listing` adds code of a file of the
repository to it. The form:

````markdown
Listing 1: [Reading the fields](../src/notes/fields.ts#L12-L30) (fields.ts, L12-L30)<a id="lst-reading-fields"></a>

<!-- listing: ../src/notes/fields.ts#read-fields -->

```typescript
export function readFields(lines: readonly string[]): Map<string, string> {
  …
}
```
````

- A listing is a fenced code block with a comment of HTML on the line
  before it, with a blank line or none between them, that names its
  source: a whole file, `<!-- listing: ../src/fields.ts -->`, or a snippet
  of the file, `<!-- listing: ../src/fields.ts#read-fields -->`
  ([R-CODE-003](#r-code-003)), and no symbol of the language
  ([R-CODE-005](#r-code-005)). A listing shows all lines of its snippet or
  its file and leaves out no lines in the middle; two parts of a function
  are two snippets and two listings ([decision 44](#decisions)). The path
  is relative to the Markdown file, with `/`, and encodes spaces and other
  characters as in a link. A listing in the text of a note does
  not count.
- The caption is the free text after `Listing` and its number, on the line
  before the comment, with only blank lines between them. Its text is a link
  to the source: the path, and for a snippet its lines, for example
  `#L12-L30`, so that a click on the caption on GitHub and in any viewer of
  Markdown opens the source file at these lines. The formatter writes the
  link and keeps its target current ([R-CODE-002](#r-code-002)), and writes
  the number of the caption ([R-XREF-002](#r-xref-002)); the text of the
  caption stays as the person wrote it ([decision 41](#decisions),
  [decision 42](#decisions)).
- After the link, the formatter writes the cite of the source: the name of
  the file and the lines, for example `(fields.ts, L12-L30)`, or only the
  name for a whole file, `(fields.ts)`. So a reader of a printed page or of
  a viewer without links knows the source, and Markdown Paper renders no
  cite of its own ([decision 45](#decisions)).
- GitHub and the Markdown preview show the caption and the code block; the
  comment is hidden there. The text editor of the file with markup shows
  everything. The clean editing view hides the comment, the `[` and the
  `](…)` of the link of the caption with the cite after it, and its anchor,
  so that only the text of the caption is edited ([R-TEXT-009](#r-text-009)); there Ctrl+Click on the
  caption opens the source file at the first line of the snippet, as
  Ctrl+Click on the comment does in the text editor of the file with markup.
- `/listing` lists the source files of the workspace by their paths from the
  folder of the Markdown file, then "Whole file" and the snippets of the
  chosen file. It inserts the caption line with the next number,
  `Listing 2: [Caption](…) (…)`, with the link to the source and its cite,
  the comment and the code block with the language of the file, with the
  caption selected for typing. A file without snippets
  gives its whole text. In the clean editing view, the view gets the caption
  and the code block, and the link and the comment go into the file.
- `/ref` links a listing as a figure or a table, for example
  `[Listing 1](#lst-reading-fields)` ([R-XREF-001](#r-xref-001)).

### R-CODE-002

**The formatter keeps the code current.** On each format, the formatter
reads the source of each listing again and writes its current code into the
code block.

- A snippet is found by its marks the same way in VS Code and on the
  command line, so that both write the same code
  ([R-CODE-003](#r-code-003)). The formatter finds no symbol of a language,
  such as a function or a class ([R-CODE-005](#r-code-005)).
- The code of a snippet loses the indentation that all its lines have; a
  whole file and a snippet lose their blank lines at the start and the end.
  The code block keeps its fence, its indentation and its info string; the
  fence gets longer when the code holds a fence of its length.
- The formatter writes the caption of a listing as a link to its source
  and keeps the target of the link current with the code: the path of the
  comment, and for a snippet its lines from 1, from the line after the
  start mark to the line before the end mark, for example
  `../src/fields.ts#L12-L30`, or `#L12` for one line; a whole file has no
  lines. A caption that is no link becomes the text of the link; a link to
  the source inside it, for example after text typed outside of the old
  link, goes into the new link. A caption without text stays as it is.
- The formatter writes the cite after the link and keeps it current with
  the link: the name of the file, decoded, and the lines of the link, for
  example `(read me.ts, L2-L4)`. A cite after the link that differs, such
  as an old one or one typed by hand, gets the current cite
  ([decision 45](#decisions)).
- In VS Code, the formatter reads a source from its open document, so that
  a change that is not saved yet counts, or else from the disk. On the
  command line, it reads the source relative to the Markdown file, or to
  the current folder for the standard input.
- A listing whose file or snippet is not found keeps its code and its
  caption. The text
  editor and the Problems view show a warning at its comment
  ([R-CODE-005](#r-code-005)). The command line names it on the standard
  error, for example
  `paper.md:12: the source ../src/gone.ts of the listing was not found`, and
  with `--check` the file counts as not formatted, so that a check of a pull
  request finds it.
- The library of the npm package takes the reader of the sources as the
  option `source` of `formatMarkdown` ([R-FMT-004](#r-fmt-004)).

### R-CODE-003

**Snippets in the source code.** Code of a source file, such as a function,
a class or a part of a function, is a snippet between two marks in comments
of the source file, which a listing names. The form
([decision 39](#decisions)):

```ts
// markdownnotes: snippet parse-notes
export function parse(lines: readonly string[]): Token[] {
  …
}
// markdownnotes: /snippet parse-notes
```

- The marks name the extension as the command and the format do, without a
  hyphen ([decision 33](#decisions)), and the end mark has the `/` of the
  end marker of a value of the front matter ([R-XREF-004](#r-xref-004)). The
  name has small letters and digits, with `-` between them. The other form
  was `@snippet` and `@endsnippet`.
- The end mark names the snippet again: when an edit loses one mark, the
  listing finds no snippet of that name and warns
  ([R-CODE-005](#r-code-005)), and does not show other code; two snippets
  can cross, not only nest; and the end mark shows which snippet ends in the
  file on GitHub or in a diff. `/snippet` writes the name in both marks, and
  "Rename Snippet" changes both ([R-CODE-004](#r-code-004)).
- The marks stand in the comment form of the type of the file: `//`
  (TypeScript, JavaScript, JSX, TSX, Java, C#, C, C++, Go, Rust, Kotlin,
  Swift, Scala, PHP, Dart, Groovy, Zig, Protocol Buffers, JSONC, JSON5,
  SCSS, Less), `#` (Python, R, Ruby, Perl, Elixir, Julia, shell, PowerShell,
  YAML, TOML, `.env`, `.cfg`, `.conf`, `.properties`, Dockerfile, Makefile,
  CMake, Terraform, GraphQL), `--` (SQL, Lua, Haskell, Elm), `%` (LaTeX,
  MATLAB, Erlang), `;` (INI, Clojure, Lisp, Scheme), `<!-- -->` (HTML, XML,
  SVG, XSLT), `/* */` (CSS), `REM` (batch files) and `'` (Visual Basic). A
  file is of its type by its extension, or by its name: `.env` and `.env.*`,
  `Dockerfile` and `Makefile`. A file of another type gets the marks in the
  comment form that VS Code knows for its language, through its command "Add
  Line Comment", so that the marks work in any source. JSON has no comments,
  and a language for which VS Code knows no comment leaves the file as it
  was, with a message: such a file gets no marks, and a listing shows it
  whole. The formatter finds the marks by their text in any comment, also on
  the command line.
- A listing names a snippet after `#`,
  `<!-- listing: ../src/notes/notes.ts#parse-notes -->`. The code of every
  listing, also of a whole file, leaves out the marks of all snippets. A
  start mark without its end mark is no snippet; of two snippets of one
  name, the first one counts.
- In a source file, the user selects lines and types `/`: VS Code replaces
  them with the slash, and `/snippet` puts them back, asks for the name (the
  first declared name of the lines, in small letters, is the default), and
  writes the marks around the lines with the indentation of the first one.
  "Add Snippet" in the Command Palette and in the light bulb of selected
  lines (a refactoring) does the same.
- `/listing` lists the snippets of the chosen file after "Whole file".
- The comment of a listing in a Markdown file is a link, as a Markdown link
  to a file: Ctrl+Click opens the source file at the first line of the
  snippet, or at the start of the file for a name that is no snippet.
  Ctrl+Click stays the only gesture, as for every link in VS Code; a double
  click, which opens the side view at a highlight of a note, does not open
  the source.
- `/snippet` shows from the start of VS Code in a workspace that holds a
  Markdown file, because the extension starts with such a workspace, and
  else once a Markdown file opens ([decision 43](#decisions)). "Add Snippet"
  in the Command Palette starts the extension in any window.
- "Add Snippet" takes the name as an optional third argument, after the URI
  of the file and the range of the lines, for a keyboard shortcut or another
  extension; without it, the command asks for the name.

### R-CODE-004

**The snippets in the text editor of a source file.** The text editor shows
each mark of a snippet as a small tag in place of the mark line, and a
button highlights the snippets that a listing shows
([decision 37](#decisions)):

- Each mark line shows a tag in the small gray letters of a code lens, the
  line that VS Code shows as "3 references" above a function, in place of
  the comment. The tag of the start mark has the name of the snippet and the
  listings of the Markdown files of the workspace that show it, for example
  `snippet keep-lines · Listing 2 in paper/paper.md`, or `in no listing`; the
  tag of the end mark is `/snippet keep-lines`. The indentation of the line
  stays, and the line keeps the height of a line of code, because the API of
  VS Code for extensions cannot remove a line or make it lower.
- The extension changes no character of the source file: it only hides the
  comment, because the source must stay exact for the compiler and for git.
- The cursor jumps over a mark line in the direction of its move, with the
  arrow keys, Page Up, Page Down and a click, as over the header line of a
  note ([R-TEXT-009](#r-text-009)). Backspace and Delete next to a mark line,
  which would join the two lines, do nothing. A selection of text that
  covers a mark line stays as it is. The hidden characters fill a whole line
  and never stand between visible characters, which caused the bugs of the
  cursor at the hidden markers of the notes.
- A click on the tag of a start mark opens the Markdown file at the comment
  of the listing; with several listings, the user chooses one first. A click
  on the tag of an end mark puts the cursor on the first line of the code of
  the snippet and scrolls the start tag into view, when it is not visible.
- The light bulb of the code of a snippet has "Rename Snippet", which renames
  the snippet in both marks and in the listings of the Markdown files of the
  workspace that show it, in one change of the workspace, and "Remove
  Snippet", which deletes both mark lines and asks first when a listing
  shows the snippet. The Command Palette has both commands.
- The title of the text editor of a source file with snippets has the button
  "Show Used Snippets" or "Hide Used Snippets", with the highlighter pen of
  "Show Highlights" ([R-GEN-011](#r-gen-011)). While they show, the lines of
  each snippet that a listing names get a yellow background and a mark in
  the overview ruler. The Command Palette has both commands.
- A listing counts with the caption line directly before its comment, or one
  blank line before it; it then has its word and number, for example
  "Listing 2". The uses come from the Markdown files of the workspace,
  without `node_modules` and `.git`, an open file as it stands, and are read
  again half a second after a change of a Markdown file.

### R-CODE-005

**Whole files and snippets, no symbols.** A listing shows a whole file or a
snippet, and never a symbol of a language by its name, such as a function, a
class or a method ([decision 38](#decisions)):

- A function, a class or a method is a listing through a snippet around it
  ([R-CODE-003](#r-code-003)). A snippet works in every language with
  comments, and the command line finds it as VS Code does.
- A listing whose name after `#` is no snippet of its file, for example
  `#readFields` or `#NotesView.addFromText`, is not found: it keeps its
  code, and the command line names it ([R-CODE-002](#r-code-002)). The text
  editor and the Problems view show a warning at its comment, with the hint
  to mark the code in the source file with `/snippet`, and also at a listing
  whose file is not found. The warnings are read again with each change of
  the Markdown file.
- The extension has no parser of a language, such as tree-sitter, for
  symbols ([decision 51](#decisions)).

### R-CODE-006

**Sources in other repositories.** A paper about a project of more than one
repository shows code of each repository. The front matter of the paper
names each other repository as a GitHub reference with a rev, and the
command `mp` of nimblescape Markdown Paper clones it
([decision 55](#decisions)). Markdown Notes builds the listings
([step 68](#plan)), and Markdown Paper builds the command `mp`
([decision 56](#decisions)).

```yaml
---
title: The server of the project
layout: majikmate/markdownpaper-layout-pht/thesis@main
repos:
  server: org/server@v2.1.0
---
```

- The rev alone says how the paper follows the repository: a tag or a
  commit pins the version, and a branch takes its head. The front matter
  holds no other commit, and the paper needs no lock file.
- The commands belong to Markdown Paper: `mp get owner/repo@rev` writes or
  changes a reference and clones the repository; `mp get` alone clones the
  missing repositories and pulls the branches, into a folder that Git
  ignores, for example `.markdownpaper/repos/server/`; `mp get -u` also
  moves each tag to the newest tag. The key `layout` is a reference of the
  same form.
- The comment of a listing names a reference and a path, for example
  `<!-- listing: server:src/api.ts#read -->`. The path has no `..`.
  Markdown Notes reads the file from the clone of that reference in the
  folder `.markdownpaper/repos/<name>/` of the folder of the Markdown file
  or of the first folder above it that has the clone, in VS Code and on the
  command line; the files of the clones are the contract between the two
  extensions, so the formatter needs no API of Markdown Paper.
- The code block of the listing holds the code, so GitHub shows it without
  the other repositories. The formatter writes the code anew from the clone
  at every format, so the check of a pull request and the PDF in CI run
  `npx -y @nimblescape/markdownpaper get` first, for all repositories that
  the paper names, with a token with read access for each private one.
- A listing whose reference is not under `repos`, whose repository is not
  cloned, or whose path has `..` keeps its code. VS Code shows a warning at
  its comment and the command reports it, and both name the command that
  fixes it: `npx -y @nimblescape/markdownpaper get owner/repo@rev --name
  <name>` for a missing reference, with the path of the Markdown file in a
  project with more than one paper, and `npx -y @nimblescape/markdownpaper
  get` for a missing clone. A reference may have the older prefix
  `github:`, which `mp get` reads too.
- `/listing` lists the files of the clones of the references of the front
  matter by their references, such as `server:src/api.ts`, and not the
  files of other clones, such as the clone of a layout. The comment of a
  listing of another repository opens the file in its clone.
- The clones stay full Git clones ([decision 57](#decisions)). Inside the
  repository of the paper, VS Code treats a clone in the ignored folder as
  ignored files: Source Control shows only the repository of the paper. To
  work in another repository, the author opens its clone in a new window of
  VS Code: Ctrl+Click on the name of the reference in the comment of a
  listing, `server` in `server:src/api.ts`, opens it, and Ctrl+Click on the
  path opens the file in the clone. Markdown Paper has the command "Open
  Repository in New Window" for the references of a paper, in the Command
  Palette, and Ctrl+Click on a reference in the front matter opens its clone
  too. The files of a clone stay editable in the window of the paper, and a
  clone opens in a new window, not as a second folder of the workspace
  ([decision 62](#decisions)).
- In a Codespace, `mp get` clones with the token of the Codespace, which can
  read only the repository of the Codespace by default. The user guide tells
  how `.devcontainer/devcontainer.json` gives the Codespace access to a
  private repository of a reference ([decision 62](#decisions)).
- The rev says what the author does with the other repository
  ([decision 60](#decisions)). A reference to a branch, such as `@main`, is
  for changes: `mp get` checks out the branch itself, and the author adds
  snippets in the window of the clone and commits and pushes them there. A
  reference to a tag or a commit uses the repository as it is: its clone
  stays detached at that version, and "Add Snippet" and `/snippet` write
  nothing in a file of it, with a message. Markdown Notes knows the kind
  from the file `.git/HEAD` of the clone: a branch, or a commit.
- The link of the caption goes to the other repository at the commit of
  the clone when the formatter wrote the code, for example
  `https://github.com/org/server/blob/<commit>/src/api.ts#L12-L30`, so the
  link shows the code of the code block, also for a reference to a branch.
  The cite after the link stays `(api.ts, L12-L30)`
  ([R-CODE-001](#r-code-001)).
- The extensions connect to no address of their own: only `mp get`, which
  the author or CI runs, fetches, with the Git access of the author
  ([R-GEN-003](#r-gen-003)).

## Hidden notes

### R-HIDE-001

**The hidden form.** The notes of a file are in the visible form, which
GitHub and other viewers show as footnotes ([decision 8](#decisions)), or in
the hidden form, which every Markdown viewer hides, also GitHub
([decision 23](#decisions)). The extension shows the notes of both forms in
the same way.

- The first line of the comment of the format holds the word `hidden`
  ([R-NOTE-007](#r-note-007)). A file in the hidden form always has the
  comment.
- The start marker stays as it is, because it is already a comment. The end
  marker is the comment `<!--note-7k2q]-->` in place of the reference
  `[^note-7k2q]`.
- The definition of each note is an HTML comment of its own: a line `<!--`,
  the definition as in the visible form, and a line `-->`, with a blank line
  before and after the comment. In a block quote or a list item, each line of
  the comment has the prefix of the block quote or the list item:

  ````markdown
  The agents <wbr><!--[note-7k2q-->change the work of teams<!--note-7k2q]--> in three ways.

  <!--
  [^note-7k2q]: **hannes** · 2026-10-28 10:15+01:00

      Which three ways?
  -->
  ````

- **Escape**: an HTML comment has no escape of its own, and `-->` ends it,
  as `--!>` does in a browser. Inside the comment of a hidden note, each
  place where `--` or `--!` is followed by any number of backslashes and
  then `>` gets one more backslash before the `>`: `-->` becomes `--\>`, and
  `--\>` becomes `--\\>`. When the extension reads the note, it removes one
  backslash from each such place. So a note can hold any text, also HTML
  code with `-->`, and the side view, the text view and every editor show
  the text as the user wrote it.
- The text view of a thread ([R-SIDE-002](#r-side-002)) shows the definition
  without the lines `<!--` and `-->` and without the escape, as in the
  visible form.
- The words of the comment of the format say that in a file with `hidden`,
  each definition is in an HTML comment of its own, that the end marker is a
  comment, and that the text of a note escapes the end of a comment.

### R-HIDE-002

**Hide the notes from other viewers.** An icon at the top of the side view
decides whether other viewers show the notes of the active file:

- The icon shows the form of the file: an eye for the visible form, an eye
  with a stroke for the hidden form. Its tooltip says the state and what a
  click does, for example "Other viewers show the notes, also GitHub. Click
  to hide them." Both icons come from the icon font of the extension, made
  from the codicon "eye", as the icons of the highlights
  ([decision 26](#decisions)).
- A click writes all notes of the file in the other form in one edit, which
  Undo takes back: it puts each definition into its comment or takes it
  out, exchanges the end markers, applies or removes the escape, and sets or
  removes the word `hidden`. The commands "Hide Notes from Other Viewers" and
  "Show Notes in Other Viewers" of the Command Palette do the same. Each
  thread of the side view keeps its note, and the selected note stays
  selected. The definitions keep their lines as the file holds them; a
  missing blank line before or after a definition is added.
- The icon shows only for a file with notes. The setting
  `nimblescape.markdownNotes.hideNotesInNewFiles` (off by default) chooses
  the form of a file that gets its first note. A workspace or a folder can
  set it, so that a repository keeps the notes of its new files hidden.
- After the change, the extension writes each new note and answer in the
  form of the file.

### R-HIDE-003

**Both forms everywhere.** The extension reads the notes of both forms in
the side view, the highlights of the text editor and of the preview, the
checks, the formatter and the command line tool. The formatter writes each
note in the form of its file, for example a visible note that a merge or an
AI agent added to a file in the hidden form ([R-FMT-002](#r-fmt-002)). The
specification for programs ([docs/format.md](format.md)) describes the
hidden form and its escape. The step that builds the form checks with the
renderer of GitHub that a file in the hidden form shows no part of a note,
and that its paragraphs, lists, block quotes and tables stay whole: GitHub
shows [example-hidden.md](example-hidden.md) without any part of its five
notes, with its list, its table, its block quote and its standard footnote
whole.

- Without the comment of the format, a file is in the hidden form when all
  of its notes are.
- The checks of the text editor ([R-TEXT-008](#r-text-008)) give a hint at a
  note, or at the end of a highlight, in the other form than its file, which
  the formatter then changes. An end marker at the start of a line gets a
  warning, because it starts a block of HTML, which ends the paragraph; the
  formatter joins the line to the paragraph before it.
- The text editor hides the end markers as it hides the references
  ([R-NOTE-006](#r-note-006)), and the clean editing view leaves out the
  comments of the notes and the end markers ([R-TEXT-009](#r-text-009)).

### R-HIDE-004

**The text without notes.** For a website, a PDF or another place where a
text is published, the extension writes the text of a file without its
notes:

- `markdownnotes strip <file>` ([R-FMT-004](#r-fmt-004)) writes the text to
  the standard output; `-` reads the standard input, and `--out <folder>`
  writes a copy of each file into the folder, under the name of the file.
  Several files need `--out`. The command never changes a file itself: it
  refuses a copy that would replace one of its files, or the copy of another
  file of the same name, and exits with 2. The library of the npm package
  has `stripNotes(lines)`.
- The commands "Copy without Notes" (to the clipboard) and "Save Copy without
  Notes" (with a dialog for the file) of VS Code do the same for the active
  Markdown file, also for the file of a clean editing view and with changes
  that are not saved. The dialog proposes the name of the file with
  `-without-notes` before the extension, and refuses the file itself. The
  commands are in the Command Palette and in the menu "…" of the title of
  the side view.
- The text has no notes, in both forms: no definitions of notes with the
  blank line after each, also of notes without a reference, no start and end
  markers and no comment of the format. The standard footnotes, all other
  comments, anchors, values of the front matter, listings and the rest of
  the text stay as they are, with the line breaks and the byte order mark of
  the file. A test compares the rendering of the text without notes with the
  rendering of the Markdown preview, which leaves the notes out.
- A file whose comment names a higher major version stays unread: the
  command writes nothing for it, says why, and exits with 2, as `format`
  does; the commands of VS Code show a warning.

## Decisions

Hannes decided these questions from 2026-10-28 to 2026-12-10. The
requirements above follow them.

1. **Storage of answers** ([R-NOTE-004](#r-note-004)): one note holds the
   whole thread. The other choice was one note for each answer, directly
   after the note.
2. **Rights** ([R-EDIT-001](#r-edit-001), [R-EDIT-004](#r-edit-004)): every
   user who can change the file can edit and delete every answer, also the
   answers of other authors, as in the file itself. The other choice was
   that the buttons "Edit" and "Delete" show only at the answers of the
   signed-in author.
3. **Work without sign-in** ([R-GEN-006](#r-gen-006)): the text editor, the
   side view and the preview show the notes also without a GitHub sign-in,
   and the user can edit and delete answers without it. Only adding a note
   or an answer needs the sign-in, because only these write an author.
   Editing and deleting an answer keep or remove its header. The other
   choice was that editing and deleting need the sign-in too.
4. **Markdown in the notes** ([R-NOTE-001](#r-note-001)): a note holds
   headings, paragraphs, lists, code blocks and every other Markdown, so it
   stands on lines of its own, and collapses so that it vanishes
   ([R-TEXT-005](#r-text-005)). The other choice was a note on one line
   inside the line of the text, which holds no headings and no paragraphs;
   the notes of Hannes hold both.
5. **What is hidden by default** ([R-PREV-005](#r-prev-005),
   [R-TEXT-005](#r-text-005)): the text editor collapses the notes by
   default; the Markdown preview shows them by default and has a button that
   hides them. Since [decision 15](#decisions), the notes are always
   collapsed in the text editor, and the preview shows the highlights by
   default ([R-GEN-011](#r-gen-011)).
6. **Form of a highlight** ([R-NOTE-006](#r-note-006)): a hidden start
   marker with the label of the note before the highlighted text, and the
   reference of the note as its end. The other choices were a quote of the
   highlighted text in the note, which no longer finds the text after a
   change of it or when the text occurs twice, and a second hidden marker at
   the end.
7. **Where the text of a note shows** ([R-TEXT-001](#r-text-001),
   [R-SIDE-001](#r-side-001), [R-GEN-009](#r-gen-009)): in one place only,
   the side view by default, and the setting `showNotesIn` chooses the boxes
   of the comments API in the text editor instead. Before, both showed by
   default, and the setting also chose both. The other choices were the side
   view with a setting for the boxes that is off by default, and the boxes
   with the Comments panel of VS Code without the side view.
   [Decision 15](#decisions) replaces this decision: only the side view
   shows the text of the notes.
8. **Notes as footnotes** ([R-NOTE-001](#r-note-001)): a note is a Markdown
   footnote with a header, not an HTML comment, because GitHub is the main
   target and shows a footnote, while it hides a comment. The notes of the
   older form `<!-- note` are not converted. The other choices were the HTML
   comments, which only the extension shows, and links to a separate file of
   notes.
9. **Tree of answers** ([R-NOTE-004](#r-note-004)): a reply to an answer
   stands in the block quote of that answer, so that GitHub shows the tree
   too. The other choices were a flat list of answers, each reply with a
   line that names the answer that it replies to, and a flat list first with
   the tree later.
10. **The highlight of the selected note** ([R-SIDE-007](#r-side-007),
    [R-NOTE-006](#r-note-006)): VS Code lets no view draw into the text
    editor, so the funnel stays between the thread and the strip of the
    view, and the highlight of the selected note gets a strong color and a
    frame in its color in the text editor and in the preview. VS Code tells
    an extension which lines the editor shows, not where they stand on the
    screen, so a funnel cannot end exactly at the highlight. The other
    choices were a funnel without the strip that ends at the edge of the
    view at an estimated height, which is wrong where lines wrap, and the
    strong highlight without the strip and the funnel. The strong highlight
    with the frame stays; [decision 14](#decisions) replaces the strip and
    the funnel.
11. **Place of the comment of the format** ([R-NOTE-007](#r-note-007)): the
    comment stands at the top of the file, after a front matter, and the
    notes of a file without it work as before. The other choices were the
    top with notes only in files that hold the comment, which hides the
    notes of older files, and the end of the file, where a program finds it
    only after it read the whole file.
12. **The funnel reaches the highlight** ([R-SIDE-007](#r-side-007)): the
    preview draws its part of the funnel, a band from the highlight to its
    right edge that follows the scrolling, and the side view continues it to
    the thread; the two parts meet at the top, where the selected thread
    stands. In the text editor, the funnel starts at the rows of the
    highlight, which the extension computes from the visible lines, an
    estimate where lines wrap. This replaces the part of decision 10 that
    keeps the funnel at the strip. The other choices were the start at the
    computed rows in the text editor only, with the strip in the preview,
    and the strip in both. [Decision 14](#decisions) replaces this decision.
13. **The formatter for agents** ([R-FMT-004](#r-fmt-004)): an npm package
    in the folder `cli/` of this repository, which the release publishes to
    npmjs.com with the version of the extension, as the extension
    nimblescape TypeScript does. The other choices were a run with npx from
    the GitHub repository, without npmjs.com, and a tool for the agents in
    VS Code only.
14. **The view next to the text** ([R-SIDE-007](#r-side-007)): the side view
    stands aligned to the text editor, as the compare view of VS Code shows
    two texts side by side: each thread at the height of its highlight, with
    the scrolling of the text. Only the selected thread has a line to its
    highlight. [Decision 25](#decisions) replaces this decision. The places
    are estimates where lines wrap, and the view lists the threads next to
    the preview, which tells an extension no place of its text. The other
    choices were a compare layout in the preview, with the text on the left
    and the notes at the exact height of their text on the right; an editor
    of the extension in a tab with the text and the notes side by side; and
    the compare editor of VS Code with the text without the notes against
    the file. This replaces [decision 12](#decisions) and the strip of
    [decision 10](#decisions).
15. **Only the side view** ([R-GEN-009](#r-gen-009)): the inline view, the
    callouts on hover, the callout icons in the preview and the colored
    icons in the left margin are dropped, and the text editor never shows
    the notes and their markers. The side view is the only place of the text
    of the notes: no boxes of the comments API and no Comments view, no
    icons and callouts in the preview, no markers in the left margin of the
    text editor, and the notes always collapsed in the text editor. A button
    on each thread switches it to the text view of its note; the other
    choices were one button for the view that switches all threads, and the
    text view next to the text editor and the rendered answers next to the
    preview, without a button. The buttons of the side view are icons. This
    replaces [decision 7](#decisions).
16. **The color of a note** ([R-TEXT-006](#r-text-006)): all notes have the
    default color blue, and the start marker keeps another color after the
    label: `<wbr><!--[note-7k2q green-->`. The other choices were a comment
    at the end of the header line, `<!-- color: green -->`, and the name of
    the color as a word at the end of the header, which GitHub shows.
17. **Start and end of a highlight** ([R-NOTE-006](#r-note-006)): every note
    has one start marker, which always starts with `<wbr>`, so that it ends
    no paragraph on GitHub also at the start of a line; the end marker is
    always the reference of the footnote; and no note can be added without
    highlighted text. The text of a note is its highlight, not a passage or
    a selection. Before, a note without a start marker began at the start of
    its block, and the extension wrote no start marker there, or wrote it at
    the end of the line before.
18. **Highlights with the side view** ([R-GEN-011](#r-gen-011),
    [R-EDIT-006](#r-edit-006)): the setting `showHighlights` and the buttons
    "Show Highlights" and "Hide Highlights" show and hide the highlights,
    with a good contrast; the highlights show only while the side view is
    open; a hidden highlight shows under the pointer, and a click on it
    opens the side view; the hover over the selected text offered the colors
    for a new note (replaced by [decision 22](#decisions)). Closing the side
    view keeps the setting, and "Show Highlights" also opens the side view,
    so that one click shows the highlights. [Decision 28](#decisions)
    replaced the rule that the highlights show only with the side view.
19. **Format on save only for files with notes** ([R-FMT-001](#r-fmt-001)):
    a save formats only a Markdown file with notes or with the comment of
    the format; "Format Document" still formats every Markdown file. The
    code review found that the format on save of every Markdown file changed
    74 % of 436 README and CHANGELOG files on their first save, also in
    projects without notes. The other choices were format on save for every
    Markdown file, as before, and no format on save by default.
20. **The comment of the format without a change of the file on open**
    ([R-NOTE-007](#r-note-007)): the extension writes the comment with a
    change of a note or the save of a file with notes, not when an editor
    only shows the file. Before, each file with notes got an unsaved change
    when an editor, a diff view or the Markdown preview showed it, and auto
    save then saved it.
21. **A semantic version in the comment of the format**
    ([R-NOTE-007](#r-note-007),
    [format.md](format.md#11-the-version-of-the-format)): the first line
    names `v1.0.0` in place of `format=1`; a new major version points to its
    own specification; only a higher version writes a comment anew, and only
    a higher major version stops the changes of the notes. Before, each
    change of the words of the comment wrote the comment anew in every file,
    also back to the words of an older version.
22. **The light bulb and a shortcut in place of the hover over the selected
    text** ([R-EDIT-006](#r-edit-006)): "Add Note" is a Code Action of the
    selected text, which the light bulb and Ctrl+. list, and has the
    shortcut Shift+Alt+N (Cmd+K N on a Mac); the color is chosen in the
    editor of the new note. VS Code has no toolbar that floats over selected
    text. Before, a hover with the colors showed by itself over each
    selection in each Markdown file, also when the user selected text only
    to copy or change it. The other choice was the hover only while the side
    view is open.
23. **Hidden notes** ([R-HIDE-001](#r-hide-001) to
    [R-HIDE-004](#r-hide-004)): an icon of the side view switches a file to
    a hidden form, in which each note is an HTML comment that every viewer
    hides, also GitHub; and the command line and VS Code write a text
    without notes for publishing. The visible form of
    [decision 8](#decisions) stays the default. The other choice was plugins
    for other renderers (remark, Pandoc, MkDocs), which help only in those
    tools. The hidden form is part of format v1.0.0, so it comes before the
    first release.
24. **Footnotes in the side view** ([R-FOOT-001](#r-foot-001) to
    [R-FOOT-006](#r-foot-006)): the side view also shows, edits, adds,
    checks and renumbers the standard footnotes of a file, and turns an
    accepted note into a footnote. Before, the extension showed no footnote
    that is no note and never changed one.
25. **A list that scrolls freely** ([R-SIDE-007](#r-side-007)): the side
    view is a list of the threads in the order of the file, which the user
    scrolls on its own, and which moves only when the selected thread
    changes, for a click or a move of the cursor into a highlight. It has no
    line to the text. This replaces [decision 14](#decisions), whose threads
    followed the text editor in steps and late, and which the user could not
    scroll. The other choices were the list with the notes in a margin of
    the Markdown preview, the aligned view with a scroll of its own, and an
    editor of the extension with the text and the notes side by side.
26. **The icon of the highlights** ([R-GEN-011](#r-gen-011)): the buttons
    "Show Highlights" and "Hide Highlights" show a highlighter pen over its
    line and the same pen with a stroke, from an icon font of the extension.
    No codicon of VS Code shows such a pen, and the eye stays free for the
    icon of the hidden notes ([R-HIDE-002](#r-hide-002)). Before, the
    buttons showed an open and a closed eye. The other choices were the
    codicons "layers-active" and "layers", and "circle-large-filled" and
    "circle-large-outline".
27. **The clean editing view** ([R-TEXT-005](#r-text-005),
    [R-NOTE-006](#r-note-006)): the text editor edits a copy of the file
    without the start markers, the references, the definitions of the notes
    and the comment of the format, and the extension writes each change into
    the file and keeps each note at its text. The line breaks, the cursor,
    the word moves, the search and the copy then count only the characters
    of the text. The format of the file and the notes on GitHub stay as they
    are; the text editor of the copy shows no marks of git. Before, the text
    editor showed the file with hidden markers, and VS Code counted the
    hidden characters for the line breaks and the cursor, so that a row
    could end early and the cursor could stand in a gap. No decoration and
    no API of VS Code for extensions changes that count. A prototype came
    first. A file with notes always opens in the view, without a separate
    command ([R-TEXT-009](#r-text-009)). The choice comes before steps 29
    and 30, because the hidden form changes the markup that the copy leaves
    out. The other choices were the notes outside the text, which name their
    text by a quote, at the end of the file or in a file beside it (a new
    format, GitHub shows no notes, and a change outside VS Code can lose a
    note), and the markers kept with a cursor that never stands in a hidden
    marker or a gap (the line breaks still count the hidden characters).
28. **Highlights without the side view** ([R-GEN-011](#r-gen-011),
    [R-PREV-001](#r-prev-001)): the setting `showHighlights` and the buttons
    "Show Highlights" and "Hide Highlights" alone show and hide the
    highlights; the side view does not change them, and "Show Highlights"
    does not open it. A click on a highlight still selects its note and
    opens the side view (replaced by [decision 29](#decisions): a double
    click opens it). This replaces the rule of [decision 18](#decisions)
    that the highlights show only while the side view is open.
29. **A double click opens the side view** ([R-SIDE-007](#r-side-007),
    [R-PREV-003](#r-prev-003), [R-NOTE-006](#r-note-006)): a click on a
    highlight, in the text editor or in the preview, only selects its note
    (replaced by [decision 86](#decisions): a click opens the side view);
    a double click on it opens the side view, and in the preview does not
    open the text editor. The cursor that leaves the highlight of the
    selected note deselects it, and each thread that is not selected is
    dimmed. This replaces the last rule of [decision 28](#decisions).

30. **Todo notes** ([R-NOTE-008](#r-note-008), [R-EDIT-008](#r-edit-008)):
    `/todo` works in the Markdown text, where it highlights the sentence
    before it and opens the editor of a new todo note, and at the start of
    the text of a new note in the side view. A todo note has its state in
    the header of its first answer: `todo` while it is open, `done` when it
    is completed; a check box in the side view changes it. The other choices
    were `/todo` only in the text and only in the side view. The part in the
    side view is dropped, because all slash commands are for the text
    editor.

31. **Citations as footnotes with CSL** ([R-EDIT-008](#r-edit-008),
    [R-NOTE-007](#r-note-007)): a citation is a reference to a standard
    footnote, such as `[^hong2024]`, and the definition of the footnote
    holds the metadata of the source as CSL JSON in a hidden comment; the
    side view edits it. The text editor and the preview show each citation
    and the list of the sources in the citation style that the comment of
    the format names. For now the only style is APA 7 in the form of the
    PHT. The comment of the format links to an instruction file of the style
    for AI agents, as it links to the format. GitHub shows the citations as
    numbered footnotes, which APA 7 does not use. The other choices were
    hidden CSL tags with the visible APA 7 text, Pandoc citations with CSL
    in the front matter, and Pandoc citations with a CSL JSON file. Later,
    citations became links to their entries in a written reference list,
    with the data in the title of the link, in place of the footnotes.
    [Decision 32](#decisions) moves the citations to nimblescape Markdown
    Paper, whose specification holds their form.

32. **Citations in nimblescape Markdown Paper** ([R-GEN-012](#r-gen-012),
    [R-EDIT-008](#r-edit-008)): the citations, the database of the sources,
    the citation style, `/source` and `/research` go to nimblescape Markdown
    Paper, which adds them through the API of this extension: a step of the
    formatter, the database as a hidden block at the end of the file, and
    its slash commands. The format of the notes stays `v1.0.0`. The other
    choice was the citations in Markdown Notes, as format `v1.1.0`.
33. **Names without a hyphen** ([R-GEN-005](#r-gen-005),
    [R-FMT-004](#r-fmt-004), [R-NOTE-007](#r-note-007)): the npm package
    `@nimblescape/markdownnotes`, the command `markdownnotes`, the name
    `nimblescape-markdownnotes` of the format and the scheme `markdownnotes`
    of the clean editing view. The addresses of the repository kept the old
    name until its rename to `markdownnotes-vscode` on 2026-10-30.
34. **One formatter command for a paper project** ([R-FMT-004](#r-fmt-004),
    [R-GEN-012](#r-gen-012)): `@nimblescape/markdownpaper` depends on
    `@nimblescape/markdownnotes`, after the first release (before it, see
    [decision 47](#decisions)), and calls its library `formatMarkdown`
    before its own steps, so that
    `npx -y @nimblescape/markdownpaper format <file>` formats every file of
    a paper project, and `markdownnotes format` stays the command for notes
    only. In VS Code, Markdown Notes stays the one default formatter of
    Markdown, and Markdown Paper adds its steps through the API.
35. **Entries by noun, references by /ref and /cite**
    ([R-XREF-001](#r-xref-001), [R-XREF-002](#r-xref-002),
    [R-EDIT-008](#r-edit-008)): the slash commands named by a noun add an
    entry: `/figure` an image of the folder as a figure, `/table` a table
    with its caption, and `/source` of Markdown Paper a file of the folder
    `bib/` as a source of the reference list. `/ref` adds a link to a figure
    or a table, technically a Markdown link, and `/cite` of Markdown Paper a
    citation. The anchor at the end of the caption line, the link text with
    the word and the number, and the numbers from the formatter are part of
    the decision. The other choice was the links by noun (`/figure`,
    `/table`, `/source`) and the entries by `/addfigure`, `/addtable` and
    `/addsource`. Markdown Paper later dropped `/source`: its slash
    commands are `/cite` and `/research`.
36. **Links to headings by their GitHub IDs** ([R-XREF-003](#r-xref-003),
    [R-GEN-013](#r-gen-013)): a link to a section names the ID that GitHub
    gives its heading, such as `[Chapter 2.1](#methods)`, and the heading
    gets no anchor; nimblescape Markdown Paper uses the same IDs (its
    decision 16). The other choice, built first in step 51, was an anchor at
    the end of the heading, `## Methods<a id="sec-methods"></a>`, which
    keeps its links when the text of the heading changes.
37. **The tag of a snippet and the used snippets**
    ([R-CODE-004](#r-code-004)): the text editor of a source file shows each
    mark line of a snippet as an unobtrusive tag in the small gray letters
    of a code lens in place of the comment, the cursor jumps over the mark
    lines, and a toggle button highlights the snippets that a listing shows.
    No character of the source changes. The other forms were the dimmed
    marks without a tag, and a code lens above the dimmed start mark, built
    first in step 58, which needed one more line and let the cursor stand in
    the marks.
38. **Symbols of a listing** ([R-CODE-005](#r-code-005)): a listing
    shows a whole file or a snippet, and the extension finds no symbols of a
    language. The other proposals were the rules of the declarations, built
    in step 57 and removed in step 60, because only a parser knows the code,
    and tree-sitter parsers ([decision 51](#decisions)).
39. **The form of the marks of a snippet** ([R-CODE-003](#r-code-003)):
    `// markdownnotes: snippet <name>` and
    `// markdownnotes: /snippet <name>`, with the `/` of the end marker of a
    value of the front matter and of an HTML end tag, and the name in both
    marks. The other forms were `@snippet` and `@endsnippet`, and an end
    mark without the name.
40. **A warning at a listing that is not found** ([R-CODE-005](#r-code-005),
    [R-CODE-002](#r-code-002)): the text editor and the Problems view warn
    at the comment of a listing whose source file or snippet is not found,
    as the command line names it; the listing keeps its code. The other
    choice was the message of the command line only.
41. **The caption of a listing links its source** ([R-CODE-001](#r-code-001),
    [R-CODE-002](#r-code-002), [R-TEXT-009](#r-text-009)): the caption is
    free text and a link to the lines of the source, which the formatter
    keeps current; the clean editing view shows only the text of the caption
    and hides the comment of the listing. The other choices were the file
    and the lines as text in the caption, and a visible comment of the
    listing in the clean editing view.
42. **Document driven** ([R-GEN-016](#r-gen-016), [R-XREF-001](#r-xref-001),
    [R-XREF-002](#r-xref-002)): the formatter writes everything that a reader
    of the file needs into the file and keeps it current, when it computes it
    reliably from the file and its sources, and changes nothing that other
    files link to. So the captions of the figures, the tables and the
    listings carry their numbers, `Figure 1:`, `Table 2:`, `Listing 3:`, and
    the headings carry none. A figure has a caption line before its image. The
    table of contents, the list of figures, the list of tables and the list
    of listings stand in the file as lists of links between hidden markers,
    written by Markdown Paper. The renderer adds only the look. The other
    choices were "data driven", where the file holds only references and the
    renderer writes the numbers and the lists, numbered headings, and a
    switch for the numbering in each file.
43. **The start of the extension** ([R-CODE-003](#r-code-003)): the
    extension starts when the workspace holds a Markdown file, also before a
    Markdown file opens, so that `/snippet` shows in a source file from the
    start. A workspace without Markdown files has no use for snippets. The
    other choice was the start with the first Markdown file that opens.
44. **No left out lines in a listing** ([R-CODE-001](#r-code-001)): a
    listing shows all lines of its snippet or its file. The other choice was
    a mark that leaves out lines in the middle of a listing, shown as `…`.
45. **The cite of a listing in the file** ([R-CODE-001](#r-code-001),
    [R-CODE-002](#r-code-002), [R-GEN-016](#r-gen-016)): following the
    principle "document driven", the formatter writes the cite of the source
    after the link of the caption, `(fields.ts, L12-L30)`, and keeps it
    current; the clean editing view hides it with the link. Markdown Paper
    renders no cite of its own. Line numbers in front of the code stay an
    option of the layout of Markdown Paper, off by default. The other choice
    was the cite as an option of the layout of Markdown Paper.
46. **Sources in other repositories as Git submodules**
    ([R-CODE-006](#r-code-006)): the other repositories of a project are Git
    submodules of the repository of the paper, at a fixed commit; the
    listings name their files by path, and the formatter reads them from the
    disk. The link of a caption to a file of a submodule goes to the other
    repository at that commit. Planned; not built yet. The other choice was
    a list of repositories with versions in the front matter, whose files
    the tools fetch over the network, which needs a new form, network access
    and tokens for private repositories. [Decision 55](#decisions)
    replaces this decision.
47. **Nothing published before the release** ([R-GEN-017](#r-gen-017),
    [R-GEN-005](#r-gen-005)): no version of the extension or of the npm
    package goes to the Marketplace or to npmjs.com before the release.
    Until then, the tests of other projects and the AI agents build the npm
    package from a clone of this repository at a fixed commit and install
    the file of `npm pack`. The other choice was to publish the npm package
    before the release, so that nimblescape Markdown Paper could depend on
    it from npmjs.com.
48. **No release for now** ([R-GEN-005](#r-gen-005),
    [R-GEN-017](#r-gen-017), [R-FMT-004](#r-fmt-004)): the extension and
    the npm package are not released and not published for now, and no date
    is set. The npm package is installed from GitHub only: a clone of this
    repository at a fixed commit, built and installed as
    [CONTRIBUTING.md](../CONTRIBUTING.md#npm-package) shows. The documents
    for people and AI agents name this install first, and `npx` from
    npmjs.com only for after a release.
49. **The width of the text editor in Zen Mode is a setting of the user**
    ([R-SIDE-001](#r-side-001)): the user guide and the README say that the
    text editor gets narrower in Zen Mode when the side view opens, and
    tell the user to turn on `"workbench.editor.centeredLayoutFixedWidth":
    true` of VS Code. The other choice was a default of the extension for
    this setting, which would change the centered layout of all files.
50. **The comment of the format stays a comment** ([R-NOTE-007](#r-note-007)):
    the format, its version and the address of its specification stay in
    the HTML comment at the top of a file with notes. The other choice was
    keys in the front matter, but GitHub shows the front matter of a
    Markdown file as a table at the top of the page, and the front matter
    holds the data of a paper.
51. **No symbols of a listing** ([R-CODE-005](#r-code-005)): the extension
    has no symbols of a language, also not with tree-sitter parsers. A
    listing shows a whole file or a snippet, as [decision 38](#decisions)
    says.
52. **The visual editor is the editor of the VS Code Markdown Editor**
    (replaced by decision 63) ([R-SIDE-004](#r-side-004)): the tab "Visual" of the side view uses the
    npm package `@vscode/markdown-editor` of Microsoft (MIT), which VS Code
    uses for its mode "Markdown Editor", at a fixed version. It shows the
    block with the cursor with its Markdown marks and keeps the Markdown
    text as it was, apart from the changes of the user. The extension adds
    the toolbar and the keys for the marks. The other choice was ProseMirror,
    an editor that never shows the marks but writes the whole Markdown text
    anew on a save, which can change the form of text that the user did not
    change.
53. **"Show Footnotes" and "Hide Footnotes" in the menu "…"**
    ([R-FOOT-001](#r-foot-001), [R-HIDE-002](#r-hide-002)): at its default
    width of about 290 pixels, the secondary side bar of VS Code shows three
    buttons in the title of a view and puts further buttons into the menu
    "…". The title of the side view shows "Add Note", "Add Footnote" and the
    eye, and its menu "…" has "Show Footnotes" or "Hide Footnotes". The other
    choices were the eye in the menu, or four buttons, of which VS Code put
    "Add Note" into the menu at the default width.
54. **The fixes of the code review after step 35**
    ([R-GEN-018](#r-gen-018)): the queue of writes for each file, the tests
    of the scripts of the side view and of the preview, and ESLint come
    after the planned features of steps 31, 34 and 35. The other choices
    were to build them next, after the hidden form, or not to build them.
55. **Sources in other repositories as references in the front matter**
    ([R-CODE-006](#r-code-006)): the front matter of a paper names each
    other repository as a GitHub reference with a rev, for example
    `server: org/server@v2.1.0` under `repos`. A tag or a commit pins the
    version, and a branch takes its head; the front matter holds no other
    commit, and the paper needs no lock file. The command `mp` of
    nimblescape Markdown Paper clones and pulls the repositories with
    `mp get`, as it does the repository of the layout. A listing names a
    reference and a path, and its code block keeps the code. This replaces
    [decision 46](#decisions). The other choices were the Git submodules of
    decision 46, a list of sources with the clones of the author, npm
    packages from GitHub, a fetch of the files over the network, the GitHub
    address in each listing, clones side by side, and copies of the shown
    files.
56. **The listings of other repositories now, and npx for agents and CI**
    ([R-CODE-006](#r-code-006)): step 68 is built now, in the order of the
    plan, after step 78, while nimblescape Markdown Paper builds the command
    `mp` with `create`, `get` and `build`; the files of the clones in
    `.markdownpaper/repos/<name>/` are the contract between the two
    extensions. The decisions about the listings go into the instructions
    for AI agents, and these instructions and CI call the commands with npx,
    `npx -y @nimblescape/markdownpaper get`, not with an installed `mp`; `mp`
    is the name for authors. The other choices were to wait until a paper
    needs the listings, and `mp` in the instructions and in CI.
57. **Full clones, opened in a new window** ([R-CODE-006](#r-code-006)):
    the clones of `mp get` stay full Git clones in
    `.markdownpaper/repos/<name>/`, inside the repository of the paper. VS
    Code treats a clone in this ignored folder as ignored files, also after
    a file of the clone is opened or changed (tested in VS Code 1.144.0 and
    1.125.0), so a Git repository inside the repository of the paper causes
    no problem. The author works in another repository in a new window of
    VS Code: Ctrl+Click on the name of the reference of a listing opens the
    clone there, as the command "Open Repository in New Window" of
    nimblescape Markdown Paper does. The other choices were bare clones in
    a cache folder of the user with only the files in the project, and the
    files read from that cache outside the workspace.
58. **The front matter is text in the clean editing view, with the rules of
    its schema** ([R-TEXT-009](#r-text-009)): the clean editing view is a
    text editor and keeps the format of the file, so the front matter is text
    there. Its rules decide how the text changes: the keys of the schema stay
    at the start of their lines and only the text after a key changes, the
    read-only keys such as `layout` and `repos` of a paper keep their lines,
    an empty value keeps its key, and a missing key of the schema can be
    added. A front matter without rules changes like the other text. The
    other choices were the whole front matter read-only, and a form in the
    view.
59. **The front matter stays in the page of each editor**
    ([R-TEXT-009](#r-text-009)): the editor of a whole file edits the front
    matter with its form at the top of the page, and the clean editing view
    edits it as text with the rules of its schema. There is no form in the
    side bar and no link above the front matter. The Markdown preview of a
    file with notes or of a paper does not show the front matter
    ([R-PREV-006](#r-prev-006)). The other
    choice was the view "Front Matter" of nimblescape Markdown Paper in the
    side bar, which the link "Edit Front Matter" above the front matter
    opened.
60. **The rev decides whether a clone takes new snippets**
    ([R-CODE-006](#r-code-006)): with a reference to a branch, the author
    adds snippets to the other repository while writing the paper, so `mp
    get` checks out the branch itself, pulls it only forward, and leaves a
    clone with work that is not pushed as it is. With a reference to a tag or
    a commit, the paper uses the snippets that this version has, so its
    clone stays detached, and "Add Snippet" and `/snippet` write nothing
    there. The other choice was a detached clone for every reference, which
    needs a switch to the branch before each commit.
61. **Every paper document opens in the clean editing view**
    ([R-TEXT-009](#r-text-009)): a Markdown file whose YAML front matter has
    the key `layout`, the mark of a paper document of nimblescape Markdown
    Paper, opens in the clean editing view also without notes, so that the
    rules of the front matter of every paper apply. The other choice was the
    view only for files with notes, where a paper without notes kept a front
    matter without rules in its own text editor.
62. **The files of a clone stay editable, and a clone opens in a new
    window** ([R-CODE-006](#r-code-006)): the author changes another
    repository in the window of its clone, and a default of the VS Code
    setting `files.readonlyInclude` would be lost as soon as the author sets
    that setting. A second folder of the workspace would change the
    workspace of the paper. The command "Open Repository in New Window" of
    nimblescape Markdown Paper stays in the Command Palette only, because
    Ctrl+Click on a reference in the front matter opens the clone. The user
    guide tells how a Codespace gets access to the private repositories of
    the references. The other choices were read-only files of a clone, a
    clone as a second folder of the workspace, and the command also in the
    context menu and the title bar of the editor.
63. **The visual editor is the editor of nimblescape Markdown**
    ([R-SIDE-004](#r-side-004), [R-GEN-017](#r-gen-017)): the libraries of
    nimblescape Markdown replace the visual editor of Notes, and Notes uses
    their editor for each answer of a note in its side view (the
    specification of nimblescape Markdown,
    [R-GEN-002](https://github.com/nimblescape/markdown/blob/main/docs/editor.md#r-gen-002)
    and
    [R-GEN-004](https://github.com/nimblescape/markdown/blob/main/docs/platforms.md#r-gen-004)).
    So the
    tab "Visual" uses the editor of rendered Markdown of the npm package
    `@nimblescape/markdowneditor`, which changes only the text of the blocks
    that the user changes. Before the release of nimblescape Markdown, the
    extension builds its packages from a clone at a fixed commit, as
    nimblescape Markdown Paper does for the package of nimblescape PlantUML.
    This decision replaces decision 52.
64. **nimblescape Markdown is public** ([R-GEN-017](#r-gen-017)): the
    repository of nimblescape Markdown is public before its release, so that
    CI reads it without a token. CI installs the packages of nimblescape
    Markdown with `node scripts/install-markdown.mjs` after
    `npm ci --ignore-scripts`. The other choices were a token of CI as a
    secret of the repository, and no CI of the editor before the release.
65. **The adapter of VS Code is a part of the extension**
    ([R-VSC-001](#r-vsc-001)): nimblescape Markdown has no npm package for
    VS Code. The adapter, its tests and the theme of VS Code are in the
    code of the extension, and its requirements are in this document.
    nimblescape Markdown keeps the packages of the parts that are useful
    without VS Code: the source, the renderer, the layout, the editor and
    the AI.
66. **One plan for all products** ([R-GEN-014](#r-gen-014)): the decisions
    on Markdown Notes that wait for Hannes are in the Claude document
    [One plan of all products](https://claude.ai/artifact/SatbygA2FkJiW3ob623NEy), the one plan of the libraries and of
    all products that build on them, and the section [Plan](#plan) of this
    document links to it. No repository holds a plan. The plan lists only
    the decisions that wait for Hannes, each with a short description, a
    recommendation and links to the requirements, and names in short the
    open work that needs no decision; the requirements stay the normative
    text. A decision goes into the requirements and leaves the plan. The
    other choices were a plan in each repository, one plan as a file in the
    repository of nimblescape Markdown, a plan that also lists the built
    steps, and a plan that shows the text of the requirements.
67. **The clean editing view stays** ([R-TEXT-009](#r-text-009),
    [R-TEXT-010](#r-text-010)): the clean editing view stays beside the
    editor of a whole file. Its objective is a text-only editor that keeps
    the format of the file: it shows the Markdown text without rendering,
    and the notes and the other hidden parts stay as they are. A file with
    notes that the setting `renderedEditor` does not open in the editor
    opens in the clean editing view, and the text editor of a file that
    opens in the editor is the clean editing view too
    ([decision 72](#decisions)). It is the view to learn Markdown,
    because it shows the Markdown text as the file writes it. The other
    choice was to remove the clean editing view.
68. **The same functions in both editors** ([R-TEXT-009](#r-text-009),
    [R-TEXT-010](#r-text-010)): the editor of a whole file and the clean
    editing view have the same functions for the notes and for the plugins
    of other extensions, such as Markdown Paper. The editor shows the text
    rendered, and the clean editing view shows the Markdown text. Each new
    feature of one of the two gets its solution in the other in the same
    step.
69. **No short specification and no list of the requests**
    ([R-GEN-014](#r-gen-014), [R-GEN-015](#r-gen-015)): the repository
    keeps no short form of the requirements and no list of the requested
    features with their state. This document is the one description of what
    the extension does, and the one plan of all products holds what waits
    for a decision. The other choice was to keep `docs/specification.md` and
    `docs/features.md` beside this document.
70. **The side view in four modules, and the store of the notes**
    ([R-SIDE-001](#r-side-001)): `src/notesView.ts` keeps the view, the
    editors that it follows and the handling of the messages of its script;
    its protocol, its page and its state are modules of their own. The class
    that keeps the notes of the open documents is `NoteStore` in
    `src/noteStore.ts`. The behavior does not change. The other choice was
    one module of 1,285 lines and the name `NoteThreads` of an earlier design.
71. **The keys of the schema stay in the form of the front matter**
    ([R-TEXT-009](#r-text-009)): in the form of the front matter of the
    editor of a whole file, also in the mode "Edit keys", a key that the
    schema names, for example a field of the layout of a paper, has no
    input for its name and no button that removes it; the author changes
    its value. Only the other keys get a new name or go. The clean editing
    view keeps the keys of the schema in the same way
    ([decision 58](#decisions)). The other choice was to rename and remove
    every key in the mode "Edit keys".
72. **The text editor is always the clean editing view**
    ([R-TEXT-009](#r-text-009), [R-TEXT-010](#r-text-010)): the text
    editor of a Markdown file with notes, with the comment of the format, or
    of a paper document is the clean editing view, also when the file opens
    in the editor of a whole file, for example after "Open Text Editor to
    the Side" or "Reopen Editor With". So each text editor keeps the rules
    of the front matter and the markup of the notes and the other hidden
    parts hidden, as the editor does. Only "Open File with Markup" shows the file
    with its markup. The other choice was the text of the file with its
    markup beside the editor.
73. **The three views of a Markdown file** ([R-PREV-006](#r-prev-006),
    [R-TEXT-010](#r-text-010), [R-VSC-002](#r-vsc-002)): a Markdown file has
    three views: "Text Editor", the clean editing view for a file with notes
    or a paper document; "Markdown Preview", the preview of the file, for a
    paper document the pages of its layout; and "Markdown Editor", the
    editor of rendered Markdown of Notes, with the plugins of Paper for a
    paper document. The list of the editors of VS Code shows only these
    three, and the title of each view has a button for each of the two other
    views. The extension hides the visual editor of VS Code from the list
    and names its own editor "Markdown Editor". The other choice was the
    list with the visual editor of VS Code as "Markdown Editor" and the
    editor of the extension as a fourth entry "nimblescape Markdown Notes".
74. **The generated parts are read-only in the clean editing view**
    ([R-TEXT-009](#r-text-009), [R-GEN-012](#r-gen-012)): the number of
    each caption, the text of each reference, the code block of each
    listing, each value of the front matter in the text, and the parts that
    other extensions name with `registerGeneratedParts`, such as the
    citations, the reference list and the generated lists of nimblescape
    Markdown Paper, are read-only in the clean editing view, as in the
    editor of a whole file ([decision 68](#decisions)). An edit of such a
    part goes back as an edit that breaks a rule of the front matter does.
    The other choice was
    to keep these parts editable in the view and let the format on save
    write them again.
75. **The schema of the front matter comes from another extension, and
    checks, fixes and completes the front matter in the clean editing view**
    ([R-TEXT-009](#r-text-009), [R-GEN-012](#r-gen-012)): nimblescape
    Markdown Paper knows the layout of a paper, so it gives the JSON schema
    of its front matter and its read-only keys through
    `registerFrontMatterSchema` of the API. The view shows each problem
    against the schema as a warning with its quick fixes, such as a missing
    key with each allowed value or a value of a choice, and the schema gives
    the suggestions of the keys and of the values of a choice, which Tab
    takes. The other choices were the warnings of Markdown Paper on the file
    only, and a schema that Markdown Notes reads from the layout itself.
76. **A click on a link in a highlight of the preview selects the note**
    ([R-PREV-003](#r-prev-003)): a click on a link in the highlight of a
    note in the Markdown preview, for example on a citation, selects the
    note, as in the views "Text Editor" and "Markdown Editor"; Ctrl+click
    (Cmd+click on macOS) opens the link. Notes of a paper often lie on
    citations, so they can be selected in the pages. The other choice was
    that a click on such a link opens the link, and the note is selected only
    through the side view.
77. **The context menu of the preview has "Add Note"**
    ([R-PREV-008](#r-prev-008)): a right click on selected text in the
    Markdown preview, also on the pages of a paper, shows "Add Note" in the
    context menu, as in the context menu of the text editor, and opens the
    editor of the new note in the side view, as the button above the selected
    text does. The other choice was the button above the selected text only.
78. **The tags that the clean editing view hides come only from slash
    commands** ([R-TEXT-009](#r-text-009)): in the clean editing view each
    generated part is read-only ([decision 74](#decisions)), each tag in a
    comment that a tool writes is hidden, and the user adds the tags only
    with the slash commands, for example `/note`, `/figure`, `/listing`,
    `/ref` and `/cite` of nimblescape Markdown Paper, or the formatter writes
    them. An edit that types or pastes such a tag goes back. In the editor of
    a whole file, typed text is always text, so it has the same rule
    ([decision 68](#decisions)). The other choice was to take a typed tag
    into the file and hide it after the edit.
79. **All slash commands work in both editors** ([R-EDIT-008](#r-edit-008),
    [R-TEXT-010](#r-text-010)): the text editor, also the clean editing
    view, and the editor of a whole file have the same slash commands, with
    the same names and the same results: the commands of the notes, of
    nimblescape Markdown Paper and of the blocks of the editor of
    nimblescape Markdown. A command on selected text, as `/note`, follows a
    slash typed on the text in both editors. The other choice was `/note` and
    the other commands of the notes only in the text editor, and the
    commands of the blocks only in the editor of a whole file.
80. **The read-only parts have a gray background in both editors**
    ([R-TEXT-009](#r-text-009), [R-TEXT-010](#r-text-010)): in the clean
    editing view the generated parts and the parts of the front matter that
    its rules keep have a gray background, with the reason in their hover;
    the editor of a whole file shows its generated parts and the read-only
    values of the form of the front matter with the same gray. The color
    is a theme color of the extension, by default a transparent gray, 10 %
    black in light themes and 10 % white in dark themes, as VS Code shows
    preformatted text, so that it fits each theme; the themes of high
    contrast add a dotted frame. The other choice was no mark,
    so that a read-only part showed only when an edit went back.
81. **The formatter formats the file of the clean editing view, never its
    text** ([R-TEXT-009](#r-text-009), [R-FMT-001](#r-fmt-001)): the text
    of the view lacks the hidden parts of the file, such as the anchors of
    the captions, the markers of the generated lists and the database of
    the sources of nimblescape Markdown Paper, and a formatter that sees
    this text writes them a second time. "Format Document" of the view and
    the format on save before the save of the view format the text of the
    file, with the steps of other extensions, and the view takes the
    formatted file as it is; a save of the file that still changes it saves
    the view again as it is, so that its tab shows no dot. The other choice
    was to format the text of the view and let the save of the file format
    the file again, which damaged papers and left the tab with unsaved
    changes.
82. **The order of the three views and their buttons** ([R-PREV-006](#r-prev-006),
    [R-VSC-009](#r-vsc-009)): the list of the editors of VS Code shows the
    three views in the order Text Editor, Markdown Preview, Markdown Editor,
    the place of the visual editor of VS Code before. The editor of the
    extension has the priority `option` and is the default editor of the
    Markdown files and of their diffs through the default of the setting
    `workbench.editorAssociations`. Its entry keeps the name of the
    extension, which VS Code adds to the editor of every extension. The
    buttons of the views come first in the title of each view. The other
    choice was the priority `default`, which puts the editor before the text
    editor in the list.
83. **GitHub alerts stay rendered in the editor of a whole file**
    ([R-EDIT-008](#r-edit-008);
    [R-EDIT-013](https://github.com/nimblescape/markdown/blob/main/docs/editor.md#r-edit-013)
    of nimblescape Markdown): a GitHub alert, such as `> [!NOTE]`, shows as
    its box with the name of its kind as its title, for example "Note", also
    while the user edits its text. The title is fixed: it comes from the
    marker of the alert, which stays in the file, and the user cannot change
    a piece of it in the editor of a whole file; Backspace at the start of
    the text removes the whole marker, so that the alert becomes a quote.
    `/alert` inserts an alert in both editors, and in the text editor the
    marker stays text. The other choice was the marker as text while the
    cursor is in the first line of the alert.
84. **All three view buttons in each view, the selected one marked**
    ([R-PREV-006](#r-prev-006), [R-VSC-002](#r-vsc-002)): the title of each
    of the three views of a Markdown file has the buttons of the Text
    Editor, the Markdown Preview and the Markdown Editor, always in this
    order and at the same place. The button of the selected view stays and
    shows its icon cut out of a filled square; a click on it keeps the
    view. The other choice was only the buttons of the two other views,
    which moved the buttons from view to view.
85. **The way back after a jump in all three views**
    ([R-TEXT-011](#r-text-011)): a link to a place of the file itself, such
    as an entry of a table of contents, a cross reference, a citation or a
    footnote, goes there in the Text Editor, the Markdown Preview and the
    Markdown Editor, and Go Back returns to the link. The Text Editor uses
    the history of VS Code itself. The Markdown Editor and the preview are
    pages of their own, whose places the history of VS Code does not hold,
    so they keep their places themselves, go back and forward with the keys
    of Go Back and Go Forward of VS Code and the buttons of the mouse, and
    show buttons for it. A key without a place goes on to VS Code.
86. **A click on a highlight opens the side view** ([R-SIDE-007](#r-side-007),
    [R-NOTE-006](#r-note-006), [R-PREV-003](#r-prev-003),
    [R-TEXT-010](#r-text-010)): a click with the mouse on a highlight, in the
    views "Text Editor", "Markdown Preview" and "Markdown Editor", also in
    the pages of a paper, selects its note, opens the side view and scrolls
    it to the thread of the note, also when the note was selected before;
    the focus stays in the text. The side view opens after the time of a
    double click, so that the second click of a double click finds its
    text. A drag of the mouse and the keys only select the note. This
    replaces the first rule of [decision 29](#decisions). The other choice
    was to keep the double click as the only way to open the side view.
87. **The way back follows the keys of the user** ([R-TEXT-011](#r-text-011)):
    the Markdown Editor and the preview go back and forward with the keys
    that the user binds to Go Back and Go Forward of VS Code, as the Text
    Editor does, and not only with the default keys of VS Code. VS Code
    gives an extension no API for its keyboard shortcuts, so the extension
    reads the default keyboard shortcuts with those of the extensions, as
    VS Code shows them, and the file `keybindings.json` of the user, and
    gives the keys to the pages. The other choice was to keep the default
    keys and to ask the user to bind the same keys a second time.
88. **No deletion takes a piece of a locked part or of its hidden tags**
    ([R-TEXT-009](#r-text-009), [R-GEN-012](#r-gen-012)): the entries of
    the reference list and the generated lists of a paper are locked. In
    the Text Editor and in the Markdown Editor, no edit deletes them, also
    not a selection over several entries and the empty lines between them;
    the edit goes back as a whole, and the save writes them from the
    citations and the headings. A deletion that takes another generated
    part whole takes its hidden tags with it: the markers of a value of the
    front matter and the anchor of a caption whose whole line goes, as the
    Markdown Editor deletes them with their text. The other choice was to
    delete locked parts as a whole, with their hidden tags.
89. **The comments of the format of the other tools are hidden**
    ([R-TEXT-009](#r-text-009)): the library nimblescape Markdown finds the
    comment of the format of each tool of nimblescape, for example of the
    course module
    ([R-SRC-004](https://github.com/nimblescape/markdown/blob/main/docs/source.md#r-src-004)
    of nimblescape Markdown), so that Notes has no code of another tool.
    The Text Editor and the Markdown Editor hide these comments and keep
    them as they are, as they hide the comment of the format of Notes, and
    a Markdown file with such a comment opens in the Text Editor of Notes.
    The other choices were to show these comments gray and read-only, and
    to let each tool give its comment to Notes through the API.

---

© 2026 Hannes Stauss (scalarion@nimblescape.com) ·
[MIT License](https://github.com/nimblescape/markdownnotes-vscode/blob/main/LICENSE).
