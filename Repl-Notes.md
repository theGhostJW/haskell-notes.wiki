## Configuration
### Set Prompt
#### Source: https://coderwall.com/p/13h9bw/colored-ghci-prompt-with-and-modules-on-separate-lines
Project .ghci
```
-- bash - list loaded modules set prompt to lambda and colour prompt
:set prompt "\ESC[1;34m%s\n\ESC[0;34mλ> \ESC[m"

-- powershell - just list and change prompt -- ANSI escapes dont't seem to work
:set prompt "\ESC[1;34m%s\nλ>"
```

## Invocation
```
>> # command line loading all modules including test modules 
>> stack repl --test
```

## Use
### Clear Screen
#### Source: https://stackoverflow.com/questions/2472391/how-do-i-clear-the-terminal-screen-in-haskell
```
>> # clear screen (or any shell command) from within repl (not from atom terminal only powershell)
>> :! run the shell command
>> :! cls under windows
>> :! clear under linux and OS X

```