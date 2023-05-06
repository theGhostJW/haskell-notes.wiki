### stack to cabal

- cabal does not handle ``hpack`` automatically like stack
   - ``hpack`` does not include a binary in release downloaded and could not build
   - bumped resolver and built successfully eventually PR submitted - [author bumped and fixed](https://github.com/sol/hpack/pull/547)
   - built exe and added to path
   - create VSCode task

- issue getting ``ghcid`` ``allow-eval`` to work - cabal does not load all modules like stack
   - needed a custom ``.ghci`` file [SO Question](https://stackoverflow.com/questions/75600985/how-can-i-use-ghcid-allow-eval-with-cabal)
   - ghcid was failing to reload - cannot load object files 
     - ISSUE :: out of date ghcid
     - FIX :: 
     ```
      cabal update
      cabal install ghcid
     ```


- converting from stack to cabal 
  - use https://github.com/hasufell/stack2cabal

- finding out how to use lock files was a hassle, thus far the workflow is:
  1. get cabal.config from stackage: eg. https://www.stackage.org/lts-19.2/cabal.config 
  2. paste constraints in cabal project
  3. build 
  4. ``cabal freeze`` - to create lock file

 
  I suspect the above workflow is not valid for libraries and will have to be changed. It looks like lock files (and constraints in the project file) should only be used on the edge, i.e. exes, as otherwise they will make very difficult / impossible for cabal to solve .

  - stackage / freeze files
  - [How can I have a reproducible set of versions for my dependencies?](https://cabal.readthedocs.io/en/stable/nix-local-build.html#how-can-i-have-a-reproducible-set-of-versions-for-my-dependencies)
  - https://github.com/haskell/cabal/issues/7556#issuecomment-1120433903
  - https://github.com/haskell/cabal/issues/8047
  - https://github.com/haskell/cabal/issues/8059#issuecomment-1076892558

- tasks 
   - can't get ``cabal`` test to work in ``ghcid``
   - [questions](https://www.reddit.com/r/haskell/comments/11eutc9/comment/jayeui0/?utm_source=share&utm_medium=web2x&context=3)
   - [vs code tasks so far](https://github.com/theGhostJW/pyrethrum/blob/master/.vscode/tasks.json)



## could not get equivalent of ``stack test --watch`` working

```

---- TRY 1
ghcid -c 'cabal repl' -T Main.main --restart=./pyrethrum.cabal 

1. cabal repl 
2. ghci> main
- works 


!!!!!!!!!!!
- gen tasty file comment out build tools and run
- had to edit tasty file to exclude dist-newstyle directory files and remove prefix :: test
!!!!!!!!!!!!


ghcid -c 'cabal repl' -T Main.main --restart=./pyrethrum.cabal 
exit failure 1 after first reload (ie first change)

---- TRY 2
ghcid -c 'cabal test'
- linking takes ages
0.0-pyrethrum-test.log
1 of 1 test suites (1 of 1 test cases) passed.
Command "cabal test" exited unexpectedly

---- TRY 3
ghci main
<no location info>: error:
    Could not find module `Main' ... for all modules
    It is not a module
    
- update .ghci
- :set -isrc:test

-- failed missing extensions 
-- add extensions to ,ghci
:set -XAllowAmbiguousTypes -XBangPatterns -XBlockArguments -XConstrainedClassMethods -XConstraintKinds -XDisambiguateRecordFields -XDuplicateRecordFields -XDataKinds -XDefaultSignatures -XDeriveFoldable -XDeriveFunctor -XDeriveGeneric -XDeriveLift -XDeriveTraversable -XDerivingStrategies -XEmptyCase -XExistentialQuantification -XExtendedDefaultRules -XFlexibleContexts -XFlexibleInstances -XFunctionalDependencies -XGADTs -XGeneralizedNewtypeDeriving -XInstanceSigs -XKindSignatures -XLambdaCase -XLiberalTypeSynonyms -XMultiParamTypeClasses -XMultiWayIf -XNamedFieldPuns -XNoImplicitPrelude -XNumericUnderscores -XOverloadedStrings -XOverloadedRecordDot -XPartialTypeSignatures -XPatternSynonyms -XPolyKinds -XQuasiQuotes -XRankNTypes -XRecordWildCards -XScopedTypeVariables -XStandaloneDeriving -XStrictData -XTemplateHaskell -XTupleSections -XTypeApplications -XTypeFamilies -XTypeFamilyDependencies -XTypeOperators

still not finding files ==>> Abandon

---- TRY 4

ghcid -c 'cabal test'
tried supressing exception in main
 
  catchAll
  (
     do
      args <- E.getArgs
      E.withArgs ([] ++ args) $    tests >>= T.defaultMainWithIngredients ingredients
  )
  (
    \e ->
      do
        putStrLn $ "Exception: " ++ show (e :: SomeException)
        exitSuccess 
  )
  -- still failed => Command "cabal repl" exited unexpectedly with error message: 

Abandon stick with manual

1. cabal repl 
2. ghci> main
3. ghci> :r

```

* update tasty discover to exclude cabal build directories

---
### issues building updated ghc 9.4.4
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

```
toTitleList :: Address -> [Text]
toTitleList a = ( \AddressElem {title} -> title) <$> reverse (unAddress a)

or 

toTitleList :: Address -> [Text]
toTitleList a = getField @"title" <$> reverse (unAddress a)

or 

toTitleList a = (.title) <$> reverse (unAddress a)

add NoRecordSelectors and RecordDotSyntax to default extensions

```

- new warnings with shit error message
```
[{
	"resource": "/C:/Pyrethrum/src/Check.hs",
	"owner": "Haskell (Pyrethrum)",
	"code": "-Wambiguous-fields",
	"severity": 4,
	"message": "The record update c {expectation = ExpectFailure\n                                     isActive msg} with type Check is ambiguous.\nThis will not be supported by -XDuplicateRecordFields in future releases of GHC.",
	"source": "typecheck",
	"startLineNumber": 97,
	"startColumn": 57,
	"endLineNumber": 97,
	"endColumn": 97
}]

```

[change](https://github.com/ghc-proposals/ghc-proposals/blob/master/proposals/0366-no-ambiguous-field-access.rst#enroll-beta)
[Looks Buggy](https://gitlab.haskell.org/ghc/ghc/-/issues/21443)
[Fix](https://gitlab.haskell.org/ghc/ghc/-/merge_requests/8686)

**fixes**
*same file*
```haskell


expectFailurePriv :: forall ds. ExpectationActive -> Text -> Checks ds -> Checks ds 
expectFailurePriv isActive msg = applyToFirst (\c -> c {expectation = ExpectFailure isActive msg})

-- fix 

expectFailurePriv :: forall ds. ExpectationActive -> Text -> Checks ds -> Checks ds 
expectFailurePriv isActive msg = applyToFirst (\(Check h r m _ g) -> Check h r m (ExpectFailure isActive msg) g)

```

*different file*
```haskell


accum :: IterationAccum
accum = oldAccum {stepInfo = nxtStepInfo}

-- fix 

accum :: IterationAccum
accum = oldAccum {LogTransformation.PrintLogDisplayElement.stepInfo = nxtStepInfo}

```

- may have also been able to use setField

----

