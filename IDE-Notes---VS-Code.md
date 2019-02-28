### Why VS Code
* I am not a keyboard warrior
* defected from atom - slow an had serious UX issues when used with HIE
* Notably VS Code has:
    * fast reloading
    * can cut paste type signatures from flyover hints
    * really polished UX - e.g. Ctrl-Phft-P

### Extensions I Use
* Haskell Language Server
* Haskell Syntax Highlighting
* haskell-linter

### All Extensions I Use
* alanz.vscode-hie-server
* alefragnani.Bookmarks
* eamodio.gitlens
* fabiospampinato.vscode-todo-plus
* flowtype.flow-for-vscode
* gcazaciuc.vscode-flow-ide
* hoovercj.haskell-linter
* justusadam.language-haskell
* mrmlnc.vscode-duplicate
* SirTobi.code-clip-ring
* WakaTime.vscode-wakatime

### HIE Notes
* you must build HIE with the same version as your project
* hie doesn't build on windows with latest GHC
* need to watch issues and be prepared to rollback when upgrading GHC [issues](https://github.com/haskell/haskell-ide-engine/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+windows)
* tends to die with file level refactoring
   * run stack build --file - Watch from integrated powershell terminal

### Terminal Notes
* git bash loses history so have to use Powershell
* running specific tests is tricky in Powershell due to escaping - [[Stack Test and Compile Options]]

### Misc
* use hpack
* add ```- -fdefer-type-errors``` to hpack *ghc-options:* - HIE hangs in there and gives you type info when things aren't compiling

### My Custom Key Bindings
```json
// Place your key bindings in this file to override the defaultsauto[]
[
  {
    "key": "alt+t",
    "command": "workbench.action.terminal.focus"
  },
  {
    "key": "ctrl+shift+d",
    "command": "-workbench.view.debug"
  },
  {
    "key": "ctrl+shift+d",
    "command": "editor.action.copyLinesDownAction",
    "when": "editorTextFocus && !editorReadonly"
  },
  {
    "key": "shift+alt+down",
    "command": "-editor.action.copyLinesDownAction",
    "when": "editorTextFocus && !editorReadonly"
  },
  {
    "key": "ctrl+shift+s",
    "command": "-workbench.action.files.saveAs"
  },
  {
    "key": "ctrl+shift+s",
    "command": "workbench.action.files.saveAll"
  },
  {
    "key": "ctrl+k s",
    "command": "-workbench.action.files.saveAll"
  },
  {
    "key": "f12",
    "command": "-editor.action.revealDefinition",
    "when": "editorHasDefinitionProvider && editorTextFocus && !isInEmbeddedEditor"
  },
  {
    "key": "f12",
    "command": "workbench.action.reloadWindow"
  },
  {
    "key": "ctrl+d ctrl+d",
    "command": "editor.action.changeAll",
    "when": "editorTextFocus && !editorReadonly"
  },
  {
    "key": "ctrl+f2",
    "command": "-editor.action.changeAll",
    "when": "editorTextFocus && !editorReadonly"
  },
  {
    "key": "ctrl+shift+r ctrl+shift+r",
    "command": "editor.action.rename",
    "when": "editorHasRenameProvider && editorTextFocus && !editorReadonly"
  },
  {
    "key": "f2",
    "command": "-editor.action.rename",
    "when": "editorHasRenameProvider && editorTextFocus && !editorReadonly"
  },
  {
    "key": "f2",
    "command": "bookmarks.toggle",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+alt+k",
    "command": "-bookmarks.toggle",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+f2",
    "command": "bookmarks.jumpToNext",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+alt+l",
    "command": "-bookmarks.jumpToNext",
    "when": "editorTextFocus"
  },
  {
    "key": "alt+f2",
    "command": "bookmarks.jumpToPrevious",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+alt+j",
    "command": "-bookmarks.jumpToPrevious",
    "when": "editorTextFocus"
  },
  {
    "key": "ctrl+alt+f2",
    "command": "bookmarks.clear"
  },
  {
    "key": "ctrl+shift+f2",
    "command": "bookmarks.list"
  }
]
```
