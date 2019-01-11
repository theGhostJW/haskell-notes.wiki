### Source 
  * clear screen: https://stackoverflow.com/questions/2472391/how-do-i-clear-the-terminal-screen-in-haskell

## Invocation
```
#!bash
>> # loading all modules including test modules (command line / atom terminal only. Haven't worked out how to do in atom REPL plug in)
>> stack repl --test
```

## Use
```
>> # clear screen (or any shell command) from within repl (not from atom terminal only powershell)
>> :! run the shell command
>> :! cls under windows
>> :! clear under linux and OS X

```