### Why This Page

Coming from other languages where functions are called with parentheses to Haskell can be confusing. It can seem that in Haskell some expressions compile while others which *should* have the same meaning don't. As you stampede towards the exciting stuff of functors, applicatives and monads it is easy to gloss over some fundamentals of functions that can leave you perplexed later on in your journey.

### Imports Used for Examples 

```haskell 
import           Foundation
import qualified Prelude             as P
import Basement.String as S
import qualified Data.Text as T
```

## Functions Can Be Thought of as Maps

### *Given a single value the application of a function maps this input to a transformed output. A given input will always result in the same output. As values are immutable the returned value is a different value not a changed version of the same value*

#### Example
The `succ` function returns the successor of a given value for ordinal types such as Integers

```haskell
╬╗> let a = 5
╬╗> let b = succ a
╬╗> b
6
╬╗> a
5
```

## There is No Such Thing as a "Multi-parameter" Function (Even Though it Looks That Way)

### *Functions only take a single input and return a single output. An approximation of multi-parameter functions can be achieved using a function that returns another function*

#### Example 

The following looks like a fairly uninteresting function that takes first, other and surname and returns the full name by intercalating a space between all these names.

```haskell
fullName :: String -> String -> String -> String
fullName fstn othn surn = fstn <> " " <> othn <> " " <> surn
```

and it can be called accordingly:

```haskell
╬╗> fullName "Robert" "Louis" "Stevenson"
"Robert Louis Stevenson"
```

**But all is not as it seems. The above is actually 3 function applications not 1**

 * `fullName` actually only takes one parameter a *first name* and returns a *function* (lets call it `fullName1`) 
 * `fullName1`takes an *other name* and returns a *function* `fullName2` 
 * `fullName2` takes `surname` and returns a String i.e the final result (the full name)

So the function type signature and pattern of application is really like this: 

```haskell
            fstn       othn       surn      full name
fullName :: String -> (String -> (String -> String))
            *------------- fullName ---------------* <-- fstn 
  ->                  *------ fullName1 -----------* <-- othn
  ->                              *-- fullName2 ---* <-- surn
  ->                                                full name
```

```haskell
╬╗> fullName "Robert" "Louis" "Stevenson"
>> fullName "Robert" 
>> ->        fullName1 "Louis" 
>> ->                   fullName2 "Stevenson"
>> -> "Robert Louis Stevenson"
```
This is called currying
([reference](https://www.schoolofhaskell.com/user/EFulmer/currying-and-partial-application))

#### This representation of "muliti-parameter functions" leads to a more powerful version of what are called "default parameters" in other languages via **"partial application"**. New functions can be created by applying the function with only some of the required arguments

```haskell
fullRobert :: String -> String -> String
fullRobert = fullName "Robert"
```
```haskell
╬╗> fullRobert "Roy" "MacGregor"
"Robert Roy MacGregor"
```

```haskell
fullRobertL :: String -> String
fullRobertL = fullName "Robert" "Louis Balfour"
--            fullRobert "Louis Balfour" would also work
```
```haskell
╬╗> fullRobertL "Stevenson"
"Robert Louis Balfour Stevenson"
```

## Prefix Vs Infix Functions

### Functions made of alphanumeric characters are prefix and functions made of symbols are infix

#### Example

Let's reinvent addition 

```haskell
-- prefix
addEm :: Int -> Int -> Int
addEm i1 i2 = i1 + i2

--- infix
(++++) :: Int -> Int -> Int
i1 ++++ i2 = i1 + i2 
```
```haskell
╬╗> addEm 2 3
5
╬╗> 2 ++++ 3
5
```
#### Note:
 * A prefix function can be called in infix position by surrounding in back ticks: `` ` ``...`` ` ``
 * A infix function can be called in prefix position by surrounding in parentheses: *(...)*
```haskell
╬╗> 2 `addEm` 3
5
╬╗> (++++) 2 3
5
```

## Fixity (Precedence and Associativity) of Infix Functions
### Precedence
#### Describes the precedence rules for different functions when used together and can be assigned a level **0** - **9** where **9** is the highest precedence

#### Example

**(+)** fixity is declared as follows -> infixl **6** +

**(*)** fixity is declared as follows -> infixl **7** *

```haskell
myVal = 3 + 7 * 2
-- is the same as
myVal = 3 + (7 * 2)
-- because the higher precedence operator * is applied first
```
```haskell
╬╗> 3 + 7 * 2
17
```
[source - riptutorial.com](https://riptutorial.com/haskell/example/16494/binding-precedence)

#### Note:
 * Function Application (see below) is assigned a higher than all else precedence of **10** 
 * The default precedence level (where there no explicit fixity declaration) is **9**

### Associativity
#### Describes the left vs right precedence rules where functions with the same precedence appear a number of times consecutively

### Possible Values
 * **infixl** - left side take precedence (bracket left)
 * **infixr** - right side take precedence (bracket right)
 * **infix**  - no rules - syntax error if expression does not include brackets

#### Example

```haskell
-- some common operator fixities
infixl 6 -
infixr 8 ^
infix  4 ==
```

*Left Associative ~ infixl*
```haskell
s :: Integer
s = 1 - 2 - 3 - 4
-- parsed as: (((1 - 2) - 3) - 4)
```
```haskell
╬╗> s
-8
```
*Right Associative ~ infixr*
```haskell
p :: Integer
p = 2 ^ (3 :: Word64) ^ (4 :: Word64)
-- parsed as: 2 ^ (3 ^ 4)
```
```haskell
╬╗> p
2417851639229258349412352
```
*Non Associative ~ infix*
```haskell
b :: Bool
b = True == True == False == False
-- COMPILER ERROR
-- Precedence parsing error
--    cannot mix `==' [infix 4] and `==' [infix 4] in the same infix expression(undefined)
```
```haskell
b1 :: Bool
b1 = (True == True) == (False == False)
 ```
```haskell
╬╗> b1
True
```

[source - riptutorial.com](https://riptutorial.com/haskell/example/16493/associativity)

### Fixeties Can Conflict
```haskell
infixl 0 ...
infixr 0 $

unit_take = l "abc" ... take 3 $ l "abcderfdfdfds"

>> 
    Precedence parsing error
        cannot mix `...' [infixl 0] and `$' [infixr 0] in the same infix expression
253 | unit_take = l "abc" ... take 3 $ l "abcderfdfdfds"
                  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
This is like:
   (l "abc" ... take 3) $ l "abcderfdfdfds"
+   l "abc" ... (take 3 $ l "abcderfdfdfds")

Fix with parentheses or change fixities.
```

#### Note:
 * The default associativity value (where there no explicit fixity declaration) is **infixl**

## **Most Basic Function Operators**

## Application
### *Supply an input value to a function to get another value*

Function application is represented by white space
```haskell
( ) :: forall r a (b :: TYPE r). (a -> b) -> a -> b infixl 10
```
#### Examples
```haskell
╬╗> P.length [1, 2, 3, 4, 5]
5
╬╗> P.sum [1, 2, 3, 4, 5]
15
╬╗> pred 1
0
```
#### Note: 
* normal application is assumed to have a precedence level of 10
[source](http://zvon.org/other/haskell/Outputsyntax/fixityQdeclaration_reference.html)

## Application Operator ($)
```haskell  
($) :: forall r a (b :: TYPE r). (a -> b) -> a -> b infixr 0
```
This is the same as application with white space ( ) but it has the "low, right-associative binding precedence" (as opposed to the highest for the space operator). Most commonly used to allow parentheses to be omitted as its application is equivalent to surrounding the rest of the expression in parentheses.

[source - stackage (prelude Haddock docs)](https://www.stackage.org/haddock/lts-13.10/base-4.12.0.0/Prelude.html#v:-36-)

#### Example

```haskell
╬╗> succ P.length [1,2,3,4,5,6,7,8] + 10
{-
fails because succ is being applied to a function (P.length) rather than an Int
<interactive>:81:1-31: error:
    * No instance for (Enum ([Integer] -> Int))
        arising from a use of `succ'
        (maybe you haven't applied a function to enough arguments?)
    * In the first argument of `(+)', namely
        `succ P.length [1, 2, 3, 4, ....]'
      In the expression: succ P.length [1, 2, 3, 4, ....] + 10
      In an equation for `it': it = succ P.length [1, 2, 3, ....] + 10
-}
```
*Fix with Parentheses*
```haskell
╬╗> succ (P.length [1,2,3,4,5,6,7,8] + 10)
19
```
*Simplify with $*
```haskell
╬╗> succ $ P.length [1,2,3,4,5,6,7,8] + 10
19
```
*a shorthand way of thinking about ```$``` is that most the time is equivalent to wrapping the end of an expression in ```()```. There are, however, notable exceptions to this rule of thumb.*

-- TODO: simpler example without the complications of monads IO and fmap
```haskell

-- this compiles 
source :: Handle -> IO (Maybe ByteString) 
source h = hIsEOF h >>= bool (pure Nothing) (Just <$> B.hGetLine h)
--         IO Bool  >>= (Bool -> Maybe ByteString)
```
In this case the bind operator `>>=` expects an ```IO Bool``` and a function ```Bool -> IO (Maybe ByteString)``` 
the `bool` function is like ```if .. then .. else ... ``` with the arguments reversed so its: 

```bool {False return value} {True return value} Bool```

which in this case is:

```bool (IO (Maybe ByteString)) (IO (Maybe ByteString)) Bool```

In the above bool has been partially applied, 2 of the three arguments have been supplied, so we are left with a function
```Bool -> IO (Maybe ByteString)``` which is what the bind operator is expecting

```haskell
-- this doesn't compile
source :: Handle -> IO (Maybe ByteString) 
source h = hIsEOF h >>= bool (pure Nothing) $ Just <$> B.hGetLine h

C:\Pyrethrum\src\LogTransformation.hs:136:35-53: error:
    * Couldn't match type `Bool -> f0 (Maybe a0)' with `IO b0'
      Expected type: Bool -> IO b0
        Actual type: f0 (Maybe a0) -> Bool -> f0 (Maybe a0)
    * Probable cause: `bool' is applied to too few arguments
      In the second argument of `(>>=)', namely `bool (pure Nothing)'
      In the expression: hIsEOF h >>= bool (pure Nothing)
      In the expression:
        hIsEOF h >>= bool (pure Nothing) $ Just <$> B.hGetLine h
    |
136 |           source h = hIsEOF h >>= bool (pure Nothing) $ Just <$> B.hGetLine h
    |                                   ^^^^^^^^^^^^^^^^^^^
```
Due to the bind operator `>>=` having a precedence of 1 the actual way the expression with the `$` is being evaluated would be something like: 
```haskell 
source h = hIsEOF h >>= bool (pure Nothing) $ Just <$> B.hGetLine h 
-- precedence       1      10               0
-- eval order:      2       1               3
     
source h = (hIsEOF h >>= (bool (pure Nothing))) (Just <$> B.hGetLine h)

```
But only one argument is being partially applied to the `bool` function so the result so bind `>>=` is getting ```IO (Maybe ByteString) -> Bool -> IO (Maybe ByteString)``` not the ```Bool -> IO (Maybe ByteString)``` it requires.

If we really wanted to use `$` here we would have to do something like this:
```haskell       
source h = hIsEOF h >>= (bool (pure Nothing) $ Just <$> B.hGetLine h)
```
Which is harder to read (and type) than what we started with:
```haskell  
source h = hIsEOF h >>= bool (pure Nothing) (Just <$> B.hGetLine h)
```


## Composition

### Combine two functions `b -> c` and `a -> b` to create a new function `a -> c`
```haskell
(.) :: (b -> c) -> (a -> b) -> a -> c infixr 9
```
[source - stackage (prelude Haddock docs)](https://www.stackage.org/haddock/lts-13.10/base-4.12.0.0/Prelude.html#v:.)

When applied the new function created takes the result of the application of the right most function and applies the left most function to it. It is common for several compose operators (.) to be used in sequence to compose many functions together

#### Example 
```haskell
threeMoreThanLength = succ . succ . succ . P.length
```
```haskell
╬╗> threeMoreThanLength [1, 2, 3]
6
```
On first encountering the function composition operator it may seem be a bit tricky [wrapping your head around the right to left nature of this operator](https://github.com/typelead/eta/issues/950). It can seem like trying to sing the alphabet backwards.

There is a simple solution.

Just think of fish.

[[images/FishEatingFishSmall.jpg]]

[source](https://www.publicdomainpictures.net/en/view-image.php?image=2696&picture=fish-eating-fish-eating)

## Putting it Together

### Some String Functions
#### Capitalise
```haskell
allCaps :: String -> String
allCaps = upper
```
```haskell
╬╗> allCaps "Kylie"
"KYLIE"
```
#### Exclaim !!!!
```haskell
shoutIt :: Bool -> String -> String
shoutIt loud wrds = wrds <> bool " !" " !!!!!!!!" loud <> " <-- i'm shouting"
```
```haskell
╬╗> shoutIt True "Kylie"
"Kylie !!!!!!!! <-- i'm shouting"
```
```haskell
╬╗> shoutIt False "Kylie"
"Kylie ! <-- i'm shouting"
```
*Exclaim Loudly*
```haskell
{-# ANN shoutItOutLoud ("HLint: ignore Eta reduce" :: P.String) #-}
shoutItOutLoud :: String -> String 
shoutItOutLoud str = shoutIt True str
```
```haskell
-- the same as this with partial application no need for HLint pragma in this case
shoutItOutLoud :: String -> String 
shoutItOutLoud = shoutIt True
```
```haskell
╬╗> shoutItOutLoud "Kylie"
"Kylie !!!!!!!! <-- i'm shouting"
```
#### Take the Role
```haskell
schoolRole :: String -> String -> String
schoolRole givenName surname = surname <> ", " <> givenName
```
```haskell
╬╗> schoolRole "Kylie" "Minogue"
"Minogue, Kylie"
```
#### More Oils
```haskell
-- to be more like "The Oils" create a school role name
-- where the given name is always Peter 
-- using partial application
oilsRole :: String -> String
oilsRole = schoolRole "Peter"
```
```haskell
╬╗>  oilsRole "Minogue"
"Minogue, Peter"
```
#### More Guitars
```haskell
-- given a school role name add guitars by: 
-- 1. changing the last name to Hendrix
-- 2. "un-school-rolling" the name because you are now too cool for school  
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
```
```haskell
╬╗> guitars "Minogue, Kylie"
"Kylie Hendrix"
```
----
### Use Them
*Shout it out at school*
*Fail 1*
```haskell
shoutItOutAtSchool = shoutItOutLoud schoolRole "Kylie" "Minogue"
* Error - The function `shoutItOutLoud' is applied to three arguments, 
but its type `String -> String' has only one
```
<details><summary>remind me</summary>
<p>

```haskell
schoolRole :: String -> String -> String
  * ╬╗> schoolRole "Kylie" "Minogue"
  * >> "Minogue, Kylie"
  
shoutItOutLoud :: String -> String 
 * ╬╗> shoutItOutLoud "Kylie"
 * >> "Kylie !!!!!!!! <-- i'm shouting"
```

</p>
</details>

*Fail 2*
```haskell
shoutItOutAtSchool = shoutItOutLoud schoolRole $ "Kylie" "Minogue"

<interactive>:1:1-45: error:
    * Couldn't match expected type `t0 -> t' with actual type `String'
    * The first argument of ($) takes one argument,
      but its type `String' has none
      In the expression: shoutItOutLoud schoolRole $ "Kylie" "Minogue"
      In an equation for `it':
          it = shoutItOutLoud schoolRole $ "Kylie" "Minogue"
    * Relevant bindings include it :: t (bound at <interactive>:1:1)

<interactive>:1:16-25: error:
    * Couldn't match expected type `String'
                  with actual type `String -> String -> String'
    * Probable cause: `schoolRole' is applied to too few arguments
      In the first argument of `shoutItOutLoud', namely `schoolRole'
      In the expression: shoutItOutLoud schoolRole
      In the expression: shoutItOutLoud schoolRole $ "Kylie" "Minogue"

same as something like:

shoutItOutAtSchool = shoutItOutLoud schoolRole ("Kylie" "Minogue")

Clearly the compiler is not happy with this. Although the error messages are a little 
cryptic, but we can see there are numerous problems:

 1. shoutItOutLoud should be applied to a String but is applied to the function 
schoolRole (second error message)

 2. schoolRole is applied to a single argument ("Kylie" "Minogue") when clearly 
we intend it to be applied to 2 "Kylie" "Minogue"

 3. the value inside the parenthesis ("Kylie" "Minogue") does not make sense. 
It implies you can apply "Kylie" to "Minogue" but you can't apply a 
String to a String, you can only apply a function to a value
```
<details><summary>remind me</summary>
<p>

```haskell
schoolRole :: String -> String -> String
  * ╬╗> schoolRole "Kylie" "Minogue"
  * >> "Minogue, Kylie"
  
shoutItOutLoud :: String -> String 
 * ╬╗> shoutItOutLoud "Kylie"
 * >> "Kylie !!!!!!!! <-- i'm shouting"
```

</p>
</details>

*Success*
```haskell
shoutItOutAtSchool = shoutItOutLoud $ schoolRole "Kylie" "Minogue"
```

<details><summary>remind me</summary>
<p>

```haskell
schoolRole :: String -> String -> String
  * ╬╗> schoolRole "Kylie" "Minogue"
  * >> "Minogue, Kylie"

shoutItOutLoud :: String -> String 
 * ╬╗> shoutItOutLoud "Kylie"
 * >> "Kylie !!!!!!!! <-- i'm shouting"
```

</p>
</details>

```haskell
╬╗> shoutItOutAtSchool
"Minogue, Kylie !!!!!!!! <-- i'm shouting"
```

*Shout it out loud at school with composition & bad precedence*
```haskell
shoutItOutLoudAtSchool = shoutItOutLoud . schoolRole "Kylie" "Minogue"

* Couldn't match expected type `a -> String'
              with actual type `String'
* Possible cause: `schoolRole' is applied to too many arguments
  In the second argument of `(.)', namely
    `schoolRole "Kylie" "Minogue"'
  In the expression: shoutItOutLoud . schoolRole "Kylie" "Minogue"

due to application having  higher precedence than composition 
this is like....
shoutItOutLoudAtSchool = shoutItOutLoud . (schoolRole "Kylie" "Minogue") 
schoolRole is fully applied and becomes a String before composition 
with shoutItOutLoud 
-> Nuts can't compose a function with a String
```

<details><summary>remind me</summary>
<p>

```haskell
schoolRole :: String -> String -> String
  * ╬╗> schoolRole "Kylie" "Minogue"
  * >> "Minogue, Kylie"
  
shoutItOutLoud :: String -> String 
 * ╬╗> shoutItOutLoud "Kylie"
 * >> "Kylie !!!!!!!! <-- i'm shouting"
```

</p>
</details>

*Shout it out loud at school with composition*
```haskell
shoutItOutAtSchoolc = shoutItOutLoud . schoolRole "Kylie" $ "Minogue"
-- schoolRole is partially applied to "Kylie"
-- shoutItOutLoud is composed with school role
-- the composed function is applied to "Minogue"
```

<details><summary>remind me</summary>
<p>

```haskell
schoolRole :: String -> String -> String
  * ╬╗> schoolRole "Kylie" "Minogue"
  * >> "Minogue, Kylie"
  
shoutItOutLoud :: String -> String 
 * ╬╗> shoutItOutLoud "Kylie"
 * >> "Kylie !!!!!!!! <-- i'm shouting"
```

</p>
</details>

```haskell
╬╗> shoutItOutLoudAtSchool
"Minogue, Kylie !!!!!!!! <-- i'm shouting"
```
### Go Berserk
*All the functions used in the following examples are simple ```String -> String``` functions which, when they compile, will produce the same result*

*..with Application*
```haskell
goBeserk = allCaps $ shoutItOutLoud $ guitars $ oilsRole "Minogue"
-- _ =     allCaps (shoutItOutLoud (guitars (oilsRole "Minogue")))
```

<details><summary>remind me</summary>
<p>

```haskell
oilsRole :: String -> String
  * ╬╗>  oilsRole "Minogue"
  * >> "Minogue, Peter"

guitars :: String -> String
  * ╬╗> guitars "Minogue, Kylie"
  * "Kylie Hendrix"

shoutItOutLoud :: String -> String 
 * ╬╗> shoutItOutLoud "Kylie"
 * >> "Kylie !!!!!!!! <-- i'm shouting"

allCaps :: String -> String
 * ╬╗> allCaps "Kylie"
 * >> "KYLIE"
```

</p>
</details>

```haskell
╬╗> goBeserk
"PETER HENDRIX !!!!!!!! <-- I'M SHOUTING"
```
*..with a Mix*
```haskell
goBeserk = allCaps $ shoutItOutLoud . guitars $ oilsRole "Minogue"
-- same as
-- _     = allCaps $ ((shoutItOutLoud . guitars) (oilsRole "Minogue"))
-- _     = allCaps $ (shoutItOutLoud . guitars (oilsRole "Minogue"))
```

<details><summary>remind me</summary>
<p>

```haskell
oilsRole :: String -> String
  * ╬╗>  oilsRole "Minogue"
  * >> "Minogue, Peter"

guitars :: String -> String
  * ╬╗> guitars "Minogue, Kylie"
  * "Kylie Hendrix"

shoutItOutLoud :: String -> String 
 * ╬╗> shoutItOutLoud "Kylie"
 * >> "Kylie !!!!!!!! <-- i'm shouting"

allCaps :: String -> String
 * ╬╗> allCaps "Kylie"
 * >> "KYLIE"
```

</p>
</details>

```haskell
╬╗> goBeserk
"PETER HENDRIX !!!!!!!! <-- I'M SHOUTING"
```
*..with another Mix*
```haskell
goBeserk = allCaps . shoutItOutLoud . guitars $ oilsRole "Minogue"
-- same as
--       = allCaps . shoutItOutLoud . guitars (oilsRole "Minogue")
```

<details><summary>remind me</summary>
<p>

```haskell
oilsRole :: String -> String
  * ╬╗>  oilsRole "Minogue"
  * >> "Minogue, Peter"

guitars :: String -> String
  * ╬╗> guitars "Minogue, Kylie"
  * "Kylie Hendrix"

shoutItOutLoud :: String -> String 
 * ╬╗> shoutItOutLoud "Kylie"
 * >> "Kylie !!!!!!!! <-- i'm shouting"

allCaps :: String -> String
 * ╬╗> allCaps "Kylie"
 * >> "KYLIE"
```

</p>
</details>

```haskell
╬╗> goBeserk
"PETER HENDRIX !!!!!!!! <-- I'M SHOUTING"
```
*One step too far*
```haskell
goBeserkerr = allCaps . shoutItOutLoud . guitars . oilsRole "Minogue"
* Couldn't match expected type `a -> String' with actual type `String'
same as issue as above - application of oilsRole to "Minogue" happens first 
and can't compose a function with a String
```

<details><summary>remind me</summary>
<p>

```haskell
oilsRole :: String -> String
  * ╬╗>  oilsRole "Minogue"
  * >> "Minogue, Peter"

guitars :: String -> String
  * ╬╗> guitars "Minogue, Kylie"
  * "Kylie Hendrix"

shoutItOutLoud :: String -> String 
 * ╬╗> shoutItOutLoud "Kylie"
 * >> "Kylie !!!!!!!! <-- i'm shouting"

allCaps :: String -> String
 * ╬╗> allCaps "Kylie"
 * >> "KYLIE"
```

</p>
</details>

*Back on track*
```haskell
goBeserk = allCaps . shoutItOutLoud . guitars . oilsRole $ "Minogue"
```

<details><summary>remind me</summary>
<p>

```haskell
oilsRole :: String -> String
  * ╬╗>  oilsRole "Minogue"
  * >> "Minogue, Peter"

guitars :: String -> String
  * ╬╗> guitars "Minogue, Kylie"
  * "Kylie Hendrix"

shoutItOutLoud :: String -> String 
 * ╬╗> shoutItOutLoud "Kylie"
 * >> "Kylie !!!!!!!! <-- i'm shouting"

allCaps :: String -> String
 * ╬╗> allCaps "Kylie"
 * >> "KYLIE"
```

</p>
</details>

```haskell
╬╗> goBeserk
"PETER HENDRIX !!!!!!!! <-- I'M SHOUTING"
```
*This also works*
```haskell
goBeserk = allCaps . shoutItOutLoud . guitars . oilsRole
```

<details><summary>remind me</summary>
<p>

```haskell
oilsRole :: String -> String
  * ╬╗>  oilsRole "Minogue"
  * >> "Minogue, Peter"

guitars :: String -> String
  * ╬╗> guitars "Minogue, Kylie"
  * "Kylie Hendrix"

shoutItOutLoud :: String -> String 
 * ╬╗> shoutItOutLoud "Kylie"
 * >> "Kylie !!!!!!!! <-- i'm shouting"

allCaps :: String -> String
 * ╬╗> allCaps "Kylie"
 * >> "KYLIE"
```

</p>
</details>

```haskell
╬╗> goBeserk "Minogue"
"PETER HENDRIX !!!!!!!! <-- I'M SHOUTING"
```

## So we can see that:
 1. applying a function with a space ( ) and applying a function with a $ give us the same value
  ```haskell 
    f $ a == f a
  ```
 2. applying a function to a value to get a result and then applying a second function to this result is the same as composing the two functions and applying this new composite function to the value
  ```haskell
    f2 (f1 i) == (f2 . f1) i
  ```
### But when used in combination, because of the different **precedence** levels **($ = 0, . = 9, ( ) = 10)** of these operators, some expressions that at first glance seem valid will not be.