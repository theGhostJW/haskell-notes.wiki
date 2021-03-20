### Source (Test Options): [how to run specific tests through stack with tasty](https://blog.ssanj.net/posts/2018-02-01-how-to-run-specific-tests-through-stack-with-tasy-in-haskell.html)

## Get GHC Version in Use
```bash
>> stack ghc -- --version
>> The Glorious Glasgow Haskell Compilation System, version 8.6.2
```
## Test Option Examples (Tasty)
Note: Tasty replaces "_" with " " BEFORE filtering tests e.g. unit_write_the_read_results -> "unit write the read results"
```bash
>> # every test witch file watch loop
>> stack test --fast --ta --file-watch

>> # every failed test
>> stack test --fast --ta --hide-successes

>> # every test with read in test name
>> stack test --fast --ta "-p ""read"" "

>> # every failed test with read in test name
>> stack test --fast --file-watch --ta "--hide-successes -p ""read"" "

>> # every test in the test-Parser test suite of the Parser library containing the word "Partial in the test"
>> stack test Parser:test-Parser --fast --file-watch --ta "-p ""partial"" "


>> # every test in integration suite
>> stack test pyrethrum:pyrethrum-test-Integration --fast
```
### Spaces (i.e. underscores) are Tricky
**Bash**
```bash
>> stack test --fast --ta "-p \"fail log\""
```
**Powershell**  ([source](https://stackoverflow.com/a/54585452/5589037))
```powershell
>> stack test --fast --ta '-p \"fail log\"'
```

## Final Build Options
```bash
>> # Maximum pedanticalness - ignore warnings i don't care about
>> stack build --pedantic --ghc-options "-fno-warn-type-defaults"

>> # Slower build with maximum optimisations and pedanticalness - ignore warnings i don't care about
>> stack build --pedantic --ghc-options "-O2 -fno-warn-type-defaults"

>> # for test suites (after main library built above)
>> stack test --pedantic --ghc-options "-fno-warn-type-defaults -fno-warn-missing-signatures"
```

## Powershell Pipe to File
```bash
>> stack test --fast *> c:\temp\Outputfile.txt
```

## Build All Including Tests Without Running
```bash
stack test  --no-run-test
```