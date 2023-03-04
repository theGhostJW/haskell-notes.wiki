cabal does not handle ``hpack`` automatically like stack
 - ``hpack`` does not include a binary in release downloaded and could not build
 - bumped resolver and built successfully eventually PR submitted - [author bumped and fixed](https://github.com/sol/hpack/pull/547)
 - built exe and added to path

issue getting ``ghcd`` ``allow-eval`` to work - cabal does not load all modules like stack
 - [SO Question](https://stackoverflow.com/questions/75600985/how-can-i-use-ghcid-allow-eval-with-cabal)

issues building 
- finding out how to use lock files to repor
- Polysemy warning - Pattern match has inaccessible right hand side
  - compiling with warnings as errors so failing - forked the repo and added pragma to top of file

- bounds issues with encode-string - forked bumped submitted pull request

- [Unknown COFF 4 type in getHeaderInfo](https://gitlab.haskell.org/ghc/ghc/-/issues/21990)
had to: 
   - update cabal to latest version
   - delete ``dist-newstyle``
   - clear ``C:\cabal\store\``
   - rebuild
