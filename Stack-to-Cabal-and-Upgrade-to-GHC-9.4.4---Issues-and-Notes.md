- cabal does not handle ``hpack`` automatically like stack
   - ``hpack`` does not include a binary in release downloaded and could not build
   - bumped resolver and built successfully eventually PR submitted - [author bumped and fixed](https://github.com/sol/hpack/pull/547)
   - built exe and added to path
   - create VSCode task

- issue getting ``ghcd`` ``allow-eval`` to work - cabal does not load all modules like stack
   - needed a custom ``.ghci`` file [SO Question](https://stackoverflow.com/questions/75600985/how-can-i-use-ghcid-allow-eval-with-cabal)

- converting from stack to cabal 
  - use https://github.com/hasufell/stack2cabal

- finding out how to use lock files was a hassle, thus far the workflow is:
  1. get cabal.config from stackage: eg. https://www.stackage.org/lts-19.2/cabal.config 
  2. paste constraints in cabal project
  3. build 
  4. ``cabal lock`` - to create lock file 
  looks like lock files should only be used on the edge i.e. exes as otherwise they will break the build.

  - stackage / freeze files
  - [How can I have a reproducible set of versions for my dependencies?](https://cabal.readthedocs.io/en/stable/nix-local-build.html#how-can-i-have-a-reproducible-set-of-versions-for-my-dependencies)
  - https://github.com/haskell/cabal/issues/7556#issuecomment-1120433903
  - https://github.com/haskell/cabal/issues/8047
  - https://github.com/haskell/cabal/issues/8059#issuecomment-1076892558


issues building updated ghc 9.4.4
- Polysemy warning - Pattern match has inaccessible right hand side
  - compiling with warnings as errors so failing - forked the repo and added pragma to top of file
  - need to find a way to ignore warnings in a package

- bounds issues with encode-string - forked bumped submitted pull request - reference repo

- bounds issues pyrelude - bumped and rebuilt 

- [Unknown COFF 4 type in getHeaderInfo](https://gitlab.haskell.org/ghc/ghc/-/issues/21990)
had to: 
   - update cabal to latest version
   - delete ``dist-newstyle``
   - clear ``C:\cabal\store\``
   - rebuild

- new error 
```
   src\RunElementClasses.hs:53:52-56: error:
    Ambiguous occurrence `title'
    It could refer to
       either the field `title' of record `TestLogInfo',
              defined at src\RunElementClasses.hs:60:5
           or the field `title' of record `AddressElem',
              defined at src\RunElementClasses.hs:33:5
```

 in
```haskell
render' :: Text -> Address -> Text
render' delim add = intercalate delim $ reverse $ (title :: AddressElem -> Text) <$> unAddress add
```

the old version of ghc use to work this out from the types
