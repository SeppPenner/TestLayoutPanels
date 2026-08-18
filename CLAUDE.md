# Project rules for Claude

## What this is

TestLayoutPanels is a small Windows Forms application that exists for one purpose: to look at how
`TableLayoutPanel` behaves when the window is resized. A table layout panel fills the form, holds a
label, a text box, a button and a second, nested table layout panel with four more buttons, each
control docked or anchored differently. There is no application logic, no configuration, no
persistence and no user input handling. Nothing is published from this repository: no NuGet package,
no installer, no release asset. A release is a changelog entry plus a tag.

One solution `src/TestLayoutPanels.sln` with exactly one project,
`src/TestLayoutPanels/TestLayoutPanels.csproj`. There is no test project, no example project and no
second project of any kind.

Layout inside `src/TestLayoutPanels`:

- `Program.cs`: entry point, `[STAThread]`, `Application.Run(new Main())`.
- `Main.cs`: the form. It contains nothing but a constructor calling `this.InitializeComponent()`.
  There is no event handler in this repository.
- `Main.Designer.cs` plus `Main.resx`: the designer output, which is the actual content of the
  project. `tableLayoutPanel1` is docked to fill the form and split 50/50 in both directions. The
  label is docked `Fill`, the text box docked `Top`, `button1` and the nested `tableLayoutPanel2`
  are anchored on all four sides with `Margin` 10. `tableLayoutPanel2` holds `button2` to `button5`
  the same way. Designer code is generated, it does not follow the hand written conventions below,
  do not reformat it by hand.
- `GlobalUsings.cs`: the place where usings would go, see the quirks.
- `License.txt`: copied next to the executable with `CopyToOutputDirectory=Always`.

Repository root: `README.md` (the only user documentation, mostly badges), `Changelog.md`,
`License.txt` (MIT), `.gitattributes` and `.gitignore`. There is no `.github` folder, no `Setup`
folder, no screenshots, no `Updating.md` and no `HowToUse.md`.

## Build

```powershell
dotnet build src/TestLayoutPanels.sln
```

- Single target framework `net10.0-windows`, `WinExe`, `UseWindowsForms`, `RuntimeIdentifiers`
  `win-x64`. No multi-targeting. This is a Windows only application.
- All build properties live directly in `src/TestLayoutPanels/TestLayoutPanels.csproj`. There is
  **no** `Directory.Build.props` in this repository.
- `TreatWarningsAsErrors` is enabled, so every warning breaks the build, NuGet warnings (`NU****`)
  from restore included. A clean build reports zero warnings, keep it that way.
- `NU1803` (HTTP source usage during restore) is the one warning suppressed via `NoWarn`. Fix
  warnings instead of extending that list. `NuGetAudit` and `NuGetAuditMode=all` are on, so a
  vulnerable transitive package fails the build too.
- `GitVersion.MsBuild` is the only package reference. Versions come from the git tags, for example
  `1.0.8-1` for the first commit after tag `1.0.7`. Never edit a version property or an assembly
  version by hand.
- Restore needs nuget.org. If a private feed is configured globally on the machine and answers 404
  for public packages, restore fails with `NU1301`. Then build with an explicit source:
  `dotnet build src/TestLayoutPanels.sln --source https://api.nuget.org/v3/index.json`.
- **There are no tests in this repository.** Never claim a test run happened. Verification means a
  clean build and, for anything that touches the form, starting the executable and resizing the
  window, because the resize behaviour is the whole point of the program.

## Code conventions

Follow the surrounding code. Only three files are hand written, and they are consistent:

- File header comment block with `<copyright file="..." company="Hämmer Electronics">` and a
  `<summary>`, then the file-scoped namespace `TestLayoutPanels`.
- XML doc comments on every type and every member, private members included, no exceptions.
- `Nullable`, `ImplicitUsings` and `LangVersion latest` are enabled.
- New `using` directives go into `src/TestLayoutPanels/GlobalUsings.cs`, inside the existing
  `#pragma warning disable IDE0065` block, never at the top of a file. The editorconfig requires
  usings inside the namespace (`csharp_using_directive_placement=inside_namespace:warning`), which
  global usings cannot satisfy, that is what the pragma is for. Do not add other pragmas. The
  comment text in that block is German because Visual Studio generated it, leave it alone.
- Fields, properties, methods and events are always accessed with `this.` qualification
  (`dotnet_style_qualification_for_*` at severity `warning`).
- `src/.editorconfig` also enforces braces everywhere, no multiple blank lines, four spaces, CRLF,
  UTF-8, file scoped namespaces, `System` usings sorted first and `IDE0005` as warning. Analyzer
  warnings are fixed, not silenced.

## Known quirks

Do not silently "clean up" these, they are existing behaviour:

- **The label text is deliberate garbage.** `Main.resx` sets `label1.Text` to a long
  `ssss...aaaa...vsdvtghbygb` string. It is filler that gives the docked label a size worth looking
  at while resizing. Replacing it with a "proper" text defeats the purpose of the sample.
- **`GlobalUsings.cs` contains no using at all.** The file is nothing but the
  `#pragma warning disable IDE0065` and `restore` pair with an empty body. Everything the code needs
  (`Form`, `Application`, `STAThread`) comes from the implicit usings that `ImplicitUsings` and
  `UseWindowsForms` add. The empty block is not dead code, it is the designated place for the first
  real using.
- **Two buttons are assigned to the same cell.** In `Main.Designer.cs`, `button5` and `button3` are
  both added at column 0, row 1 of `tableLayoutPanel2`, and `tableLayoutPanel2` declares
  `RowCount = 2` but adds three `RowStyles`. The form still looks right because a
  `TableLayoutPanel` moves the second control of an occupied cell on to the next free one, which is
  how `button5` ends up at column 1, row 1. Both are designer leftovers and both are part of what
  the sample shows, so leave them.
- **`Program.cs` initializes Windows Forms the old way.** `Application.EnableVisualStyles()` plus
  `Application.SetCompatibleTextRenderingDefault(false)` instead of the generated
  `ApplicationConfiguration.Initialize()`. As a result `Application.SetHighDpiMode` is never called
  and the program runs in the framework default DPI mode. In a repository about layout behaviour
  that is part of what is being demonstrated, do not modernize it as a side task.
- **The editorconfig is not enforced at build time.** `EnforceCodeStyleInBuild` is not set, so the
  `IDE****` rules from `src/.editorconfig` are reported by Visual Studio but never by
  `dotnet build`, despite `TreatWarningsAsErrors`. That is why `Main.Designer.cs` compiles although
  it uses a block scoped namespace and carries a UTF-8 BOM, unlike every hand written file.
- **`License.txt` exists twice**, at the repository root and in `src/TestLayoutPanels`, byte
  identical. The project copies its own copy to the output directory, the root one is what the
  README badge points at. Keep both in sync.
- **The solution file is ancient.** Its header still says "Visual Studio Express 2012 for Windows
  Desktop" and it was never regenerated. It builds fine, do not "fix" it as a side task.
- **`src/TestLayoutPanels.sln.DotSettings`** is tracked and holds nothing but a ReSharper user
  dictionary with the single entry `H_00E4mmer`. Leave it alone.
- **`.gitignore` is a hand written list from 2017**, not the Visual Studio template: `[Bb]in` and
  `obj/`, plus entries for `*.obj`, `*.tlb` and `*.ncb` that no .NET project has produced in twenty
  years. It also lacks a trailing newline. `.gitattributes` sets `* text=auto` and has every rule of
  the Visual Studio template below it commented out.
- **AppVeyor badge without CI in the repository.** `README.md` links an AppVeyor build that is
  configured outside of this repository. There is no pipeline file here.
- **The readme is `README.md` in capitals**, while the sibling repositories use `Readme.md`. The
  changelog link inside it spells the name out, so renaming the file breaks that link on GitHub,
  which is case sensitive.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.8.0 (2026-08-18)** : Short description.`
3. Commit that together with the change. The existing history puts the changelog entry and the
   change it describes into one commit, and the tag on exactly that commit.
4. Tag the commit with the plain version number, no `v` prefix (`1.0.7`, `1.0.6`, ...). The existing
   tags are lightweight tags, create new ones the same way.
5. Push the commits and the tag.

The version in `Changelog.md` has four parts (`1.0.8.0`), the tag has three (`1.0.8`). GitVersion
turns the tag into the assembly version, so an untagged commit produces something like
`1.0.8-1+Branch.master.Sha...`. There is no installer to build and no package to push, so the
release ends with the push.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release versions come from tags on exact commits, an amended commit leaves its tag pointing at a
  commit that no longer exists in the branch.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project files such as `.csproj` are **always English**, regardless
  of the language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
