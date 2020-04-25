## ghcid - It Rules - Use It

### Warning
_Funky .ghci file settings (such as below) can break ghcid - I deleted my .ghci file_

### Installation
```
stack build --copy-compiler-tool ghcid
```
### Use
#### 1. VsCode - dock terminal to right
#### 2. Profit:
_2.1 to reload / check for compile errors on file change:_
```
>> stack exec ghcid
```
_2.2 to reload / check for compile errors / run a function  on file change:_ 
```
>> stack exec ghcid -- -T"[target function name]"
```
eg:
```
>> stack exec ghcid -- -T"_demo_pretty_print_log"

```
_2.3 to quit:_ 
```
>> <Ctrl>C
```
**Sources:**
1. [YouTube Demo](https://www.youtube.com/watch?v=c_BfMElBqcQ)
1. [Repo](https://github.com/ndmitchell/ghcid)
1. [Good Blog](https://www.parsonsmatt.org/2018/05/19/ghcid_for_the_win.html)

***
## Note: Use stack repl for interactive experimentation. Use ghcid for quick compiler feedback and repeated reexecution of a function under test

## stack repl
### Configuration - I Don't Use this Config Any More - It Breaks ghcid
#### Set Prompt
Project .ghci file
```
:set prompt "\ESC[1;34m\STX%s\n\ESC[0;34m\STXλ> \ESC[m\STX"
```
or manually using something simpler
```
:set prompt >>
```
[Source (see comments)](https://coderwall.com/p/13h9bw/colored-ghci-prompt-with-and-modules-on-separate-lines)

### Invocation
```
>> # command line loading all modules including test modules 
>> stack repl --test
```

### Reload
```
>> # Once in the repl don't forget to reload after changing files !!!!!!!
>> :r
```
[You can also use other ghci commands from the repl](https://downloads.haskell.org/~ghc/7.4.1/docs/html/users_guide/ghci-commands.html)
***

### Clear Screen
```
>> # clear screen (or any shell command) from within repl (not from atom terminal only powershell)
>> :! run the shell command
>> :! cls under windows
>> :! clear under linux and OS X

```
[Source](https://stackoverflow.com/questions/2472391/how-do-i-clear-the-terminal-screen-in-haskell)