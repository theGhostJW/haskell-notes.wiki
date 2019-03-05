## ($) :: (a -> b) -> a -> b | infixr 0 |

```
#!haskell

($) :: (a -> b) -> a -> b
($) fn arg = fn arg

-- ETA reduce
($) :: (a -> b) -> a -> b
($) fn = fn

-- Difference is precedence due to | infixr 0 |
-- i.e. bracket killer

                    a2 f1
                    ------
                    |    |
 f0 a0f0 $ f1 a0f1 $ f2 a20 == f0 a0f0 (f1 a0f1 (f2 a0f2))
           |             |
           ---------------
                a1f0
```
### More Advanced Use in Reflex
```
#!haskell

($) :: (a -> b) -> a -> b | infixr 0 |

-- same as function application <space> with difference
-- I believe it would be this if space was a function

( ) :: (a -> b) -> a -> b | infixl 9 |


foldDyn     :: (Reflex t, MonadFix m, MonadHold t m)
           => (a -> b -> b)
           -> b
           -> Event t a
           -> m (Dynamic t b)

-- create "sort of map Dyn" $
-- typeclass constraints omitted:

sort of map Dyn with event :: a -> Event t (a -> a) -> m (Dynamic t a)

-- achieved by ...

foldDyn ($) :: a -> Event t (a -> a) -> m (Dynamic t a)

```
