### Why VS Code
* I am not a keyboard warrior
* defected from atom - slow an had serious UX issues when used with HIE
* Notably VS Code has:
    * fast reloading
    * can cut paste type signatures from flyover hints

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
* hie doesn't build on windows with latest GHC
* tends to die with file level refactoring
   * run stack build --file - Watch from integrated powershell terminal

### Terminal Notes
* git bash loses history so have to use Powershell
* running specific tests is tricky in Powershell due to escaping - [[Stack Test and Compile Options]]

### Misc
* use hpack
* add ```- -fdefer-type-errors``` to hpack *ghc-options:* - HIE hangs in there and gives you type info when things aren't compiling
