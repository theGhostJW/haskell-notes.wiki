
### Imports Used for Examples 

```haskell 
import           Foundation
import qualified Prelude             as P
import Basement.String as S
import qualified Data.Text as T
```

# Functions Can Be Thought of as Maps

### *Given a single value the application of a function maps this input to a transformed output. A given input will always result in the same output. As values are immutable the returned value is a different value not a changed version of the same value*

#### Example
The `succ` function returns the successor of a given value for ordinal types such as Integers

```bash
╬╗> let a = 5
╬╗> let b = succ a
╬╗> b
6
╬╗> a
5
```


https://www.schoolofhaskell.com/user/EFulmer/currying-and-partial-application

# Infix vs Prefix  (Precedence and Associativity) of Infix Functions

# Fixety (Precedence and Associativity) of Infix Functions
## Precedence
### *Describes the precedence rules for different functions when used together and can be assigned a level **0** - **9** where **9** is the highest precedence*

#### Example

**(+)** fixity is declared as follows -> infixl **6** +

**(*)** fixity is declared as follows -> infixl **7** *

```haskell
myVal = 3 + 7 * 2
-- is the same as
myVal = 3 + (7 * 2)
-- because the higher precedence operator * is applied first
```
```bash
╬╗> 3 + 7 * 2
17
```
[source](https://riptutorial.com/haskell/example/16494/binding-precedence)

#### Note:
 * Function Application (see below) is assigned a higher than all else precedence of **10** 
 * The default precedence level (where there no explicit fixity declaration) is **9**

## Associativity
### *Describes the left vs right precedence rules where the same infix function appears a umber of time consecutively*

### Possible Values
 * **infixl** - left side take precedence (bracket left)
 * **infixr** - right side take precedence (bracket right)
 * **infix**  - no rules - syntax error if expression does not include brackets

#### Example

infixl vs infixr vs infix describe on which sides the parens will be grouped. For example, consider the following fixity declarations (in base)

infixl 6 -
infixr 5 :
infix  4 ==

The infixl tells us that - has left associativity, which means that 1 - 2 - 3 - 4 gets parsed as

((1 - 2) - 3) - 4

The infixr tells us that : has right associativity, which means that 1 : 2 : 3 : [] gets parsed as

1 : (2 : (3 : []))

The infix tells us that == cannot be used without us including parenthesis, which means that True == False == True is a syntax error. On the other hand, True == (False == True) or (True == False) == True are fine.

[source](https://riptutorial.com/haskell/example/16493/associativity)

#### Note:
 * The default associativity value (where there no explicit fixity declaration) is **infixl**

# Most Basic Function Operations Functions

## Application
### *Supply an input value to a function to get another value*
### 

## Composition

[[images/FishEatingFishSmall.jpg]]

[source](https://www.publicdomainpictures.net/en/view-image.php?image=2696&picture=fish-eating-fish-eating)

## Partial Application

-- White Space ( ) :: forall r a (b :: TYPE r). (a -> b) -> a -> b infixl 10
-- http://zvon.org/other/haskell/Outputsyntax/fixityQdeclaration_reference.html 
-- * normal application is assumed to have a precedence level of 10

-- https://stackoverflow.com/a/3125414/5589037

-- Composition https://www.stackage.org/haddock/lts-13.10/base-4.12.0.0/Prelude.html#v:const
-- (.) :: (b -> c) -> (a -> b) -> a -> c infixr 9

-- $low Apply  https://www.stackage.org/haddock/lts-13.10/base-4.12.0.0/Prelude.html#v:-36-
-- ($) :: forall r a (b :: TYPE r). (a -> b) -> a -> b infixr 0
{-
  Application operator. This operator is redundant, since ordinary application (f x) means the same as (f $ x). 
  However, $ has low, right-associative binding precedence, so it sometimes allows parentheses to be omitted; for example:

  f $ g $ h x  =  f (g (h x))

  It is also useful in higher-order situations, such as map ($ 0) xs, or zipWith ($) fs xs.

-}

allCaps :: String -> String
allCaps = upper

_allCaps = allCaps "Kylie"
-- >>> allCaps "Kylie"
-- "KYLIE"

shoutIt :: Bool -> String -> String
shoutIt loud wrds = wrds <> bool " !" " !!!!!!!!" loud <> " <-- i'm shouting"

_shoutItTrue = shoutIt True "Kylie"
-- >>> shoutIt True "Kylie"
-- "Kylie !!!!!!!! <-- i'm shouting"

_shoutItFalse = shoutIt False "Kylie"
-- >>> shoutIt False "Kylie"
-- "Kylie ! <-- i'm shouting"


{-# ANN shoutItOutLoud ("HLint: ignore Eta reduce" :: P.String) #-}
shoutItOutLoud :: String -> String 
shoutItOutLoud str = shoutIt True str

_shoutItOutLoud = shoutItOutLoud "Kylie"
-- >>> shoutItOutLoud "Kylie"
-- "Kylie !!!!!!!! <-- i'm shouting"

schoolRole :: String -> String -> String
schoolRole givenName surname = surname <> ", " <> givenName

_schoolRole = schoolRole "Kylie" "Minogue"
-- >>> schoolRole "Kylie" "Minogue"
-- "Minogue, Kylie"

-- partial application / point free
oilsRole :: String -> String
oilsRole = schoolRole "Peter"

_oilsRole = oilsRole "Minogue"
-- >>> oilsRole "Minogue"
-- "Minogue, Peter"

guitars :: String -> String
guitars schlRoleName = 
                  let 
                    h :: String
                    h = " Hendrix"
                 
                    fullName :: String -> String -> String
                    fullName gvn sur = (toS . T.strip $ toS gvn) <> sur
                  in
                    case S.splitOn (',' ==) schlRoleName of 
                      [_, g] -> fullName g h
                      _ -> "Unexpected Name Format"

_guitars = guitars "Minogue, Kylie"
-- >>> guitars "Minogue, Kylie"
-- "Kylie Hendrix"

-- shout it out at school
-- _shoutItOutAtSchool = shoutItOutLoud schoolRole "Kylie" "Minogue"
-- * Error - The function `shoutItOutLoud' is applied to three arguments, but its type `String -> String' has only one

-- _shoutItOutAtSchool = shoutItOutLoud schoolRole $ "Kylie" "Minogue"
-- * Couldn't match expected type `t0 -> t' with actual type `String'
-- same as 
-- _shoutItOutAtSchool = shoutItOutLoud schoolRole ("Kylie" "Minogue") <--Nuts

_shoutItOutAtSchool = shoutItOutLoud $ schoolRole "Kylie" "Minogue"
-- "Minogue, Kylie !!!!!!!! <-- i'm shouting"

{-

Associativity: 
https://riptutorial.com/haskell/example/16493/associativity

when the same infixes are next to each other
infixl ~ start bracketing from the left
infixr ~ start bracketing from the right
infix  ~ no defualt brackets - must include brackets

Operators without an explicit fixity declaration are infixl 9

-}

{-
http://zvon.org/other/haskell/Outputsyntax/fixityQdeclaration_reference.html 
* normal application is assumed to have a precedence level of 10

( ) :: forall r a (b :: TYPE r).(a -> b) -> a -> b infixl 10

($) :: forall r a (b :: TYPE r). (a -> b) -> a -> b infixr 0
(.) :: (b -> c) -> (a -> b) -> a -> c infixr 9
_shoutItOutAtSchool = shoutItOutLoud . schoolRole "Kylie" "Minogue"
===
_shoutItOutAtSchoolc = shoutItOutLoud . (schoolRole "Kylie" "Minogue") <- Nuts

* Couldn't match expected type `a -> String'
              with actual type `String'
* Possible cause: `schoolRole' is applied to too many arguments
  In the second argument of `(.)', namely
    `schoolRole "Kylie" "Minogue"'
  In the expression: shoutItOutLoud . schoolRole "Kylie" "Minogue"
-}

_shoutItOutAtSchoolc = shoutItOutLoud . schoolRole "Kylie" $ "Minogue"
-- "Minogue, Kylie !!!!!!!! <-- i'm shouting"

_goBeserk2 = upper $ shoutItOutLoud $ guitars $ oilsRole "Minogue"
-- "PETER HENDRIX !!!!!!!! <-- I'M SHOUTING"
-- _goBeserk2 = upper (shoutItOutLoud (guitars (oilsRole "Minogue")))

_goBeserk3 = upper $ shoutItOutLoud . guitars $ oilsRole "Minogue"
-- "PETER HENDRIX !!!!!!!! <-- I'M SHOUTING"
-- _goBeserk3 = upper $ ((shoutItOutLoud . guitars) (oilsRole "Minogue"))
-- _goBeserk3 = upper $ (shoutItOutLoud . guitars (oilsRole "Minogue"))

_goBeserk = upper . shoutItOutLoud . guitars $ oilsRole "Minogue"
-- "PETER HENDRIX !!!!!!!! <-- I'M SHOUTING"
-- _goBeserk = (upper . shoutItOutLoud . guitars) (oilsRole "Minogue")
-- _goBeserk = upper . shoutItOutLoud . guitars (oilsRole "Minogue")

-- _goBeserkerr = upper . shoutItOutLoud . guitars . oilsRole "Minogue"
-- ERR * Couldn't match expected type `a -> String' with actual type `String'

_goBeserk0 = upper . shoutItOutLoud . guitars . oilsRole $ "Minogue"
-- "PETER HENDRIX !!!!!!!! <-- I'M SHOUTING"
-- _goBeserk00 = (upper . shoutItOutLoud . guitars . oilsRole) "Minogue"




