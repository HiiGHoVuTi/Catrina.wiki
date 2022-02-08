
Mind that this cheatsheet isn't necessarily ordered by complexity, if you want to learn from the start, go look at the [tour](https://github.com/HiiGHoVuTi/Catrina/wiki/Tour)

# Syntax

## Literals

Every literal is a function.

### Identifier

An identifier refers to a function defined elsewhere.
```hs
add2 add3 == add5
```

### Numbers

A number literal is an arrow of type `8 : a -> Int` for all a.
```hs
8 12 == 12
```

### Strings
A string literal is an arrow of type `a -> list<Char>` for all a.
```hs
12 "hello world" == "hello world"
"hello world" .head == 'h'
"hello world" .tail == "ello world"
```

## Program

In a `.rina` file, you need a function named `main` with type `{} -> any`, where `any` is anything you want to show to the screen.
> Note: this will be changed soon to `{} -> shell<>`.

```hs
ar Base main : {} -> String = "Hello, World !"
```

## Arrows

An arrow is like a function in most languages. It takes place in a category, and maps a type to another.
```hs
ar <cat> <name> : <object> -> <object> = <expr>
ar Base  add3   : Int      -> Int      = + 3
```

## Composition

A whitespace between two arrows is considered to compose them.
```hs
4 (+ 2) (* 3) == ((4 + 2) * 3)
"hello" reverse string_to_upper == "OLLEH"
```

A whitespace where an expression is expected is considered to be the identity mosphism.
```hs
(+ 3) == (id + 3)
3 { x : } == 3 { x : id } == { x : 3 }
```

## Expression Freezing && Function Calling

The `'` operator freezes an expression. Instead of composing, it freezes it to be called later.
The `$` operator can help you actually *call* a function instead of simply composing.

```hs
'(+ 3) $ 2 == 5
my_nums { xs : , acc : 0, f : '(.acc + .new) } fold == sum $ my_nums

ar Base map_maybe : { x : maybe<a>, f : a -> b } -> maybe<b> =
  @x
    [ nothing : {:} nothing.
    , just    : f $ .x
    ]
nothing. { x : , f : '(* 3) } == nothing.
```
> Note: map\_maybe is auto-implemented by the functor definition

## Binary Expressions

Binary expressions work in a distributive manner:
```hs
3 (double * + 4) == ((3 double) * 3 + (3 4)) == (6 * 3 + 4) == 22
3 { a : + 2, b : - 2 } == { a : 5, b : 1 }
```

## Objects

Objects can be seen as types in this language. Categories have a collections of objects, and mosphisms linking them.
`Int`, `String` are examples of objects in `Base`.
You can declare your own objects, as "type synonyms".

```hs
ob MaybeInt =
  [ empty : {}
  , just  : Int
  ]
```

## Product Objects / Cones

The syntax for products (storing multiple values, like records or tuples) is `{}`. This goes for types and values.
Like binary espressions, the composition is distributive.
You can access a property with the accessor `.label`.
```hs
{ name : "Catrina", paradigm : "functional" }
{ name : "Catrina" } .name == "Catrina"
12 { doubled : * 2, tripled : * 3 } .tripled == 36
```

## Sum Objects / Cocones
The syntax for coproducts/sums (storing a value *or* another) is `[]`. This goes for types and values.
Like binary expressions, the composition is distributive.
You can elevate a value to a sum with the constructor `label.`
```hs
true. [ true : 12, false : 89 ]
```

## `@` Operator

`@` is an operator to deal with sums inside of products. 
You can consider it turns a product of sums to a sum of products.
Let's consider this code:
```hs
-- we want a list of natural numbers
ar Base nats : Int -> list<Int> =
  -- we need to know if the input is 0, and remember it as "n"
  { n : , is_zero : 0 == }
  -- case analysis
  -- before: { is_zero : [ true : {}, false : {} ], n : Int } 
  -- after : [ true : { is_zero : {}, n : Int }, false : { is_zero : {}, n : Int } ]
  @is_zero
    [ true  : empty.
    , false : .n :, (.n - 1) nats
    ]
```

## Functors

A functor is an arrow between categories. You can call them on types and values.

```hs
-- declare maybe to be an endofunctor in base
ar Cat maybe : Base -> Base =
  [ nothing : {} -- nothing is of the unit type
  , just    : id -- just takes any type you feed into maybe
  ]

3 just. + 3 -- fails !
3 just. maybe<+3> == 6 just.
```

# Semantics
soon

# Patterns
soon

# Examples

## Game Score
```hs

ob Base Player = { name: String, score: Int }

ar Base get_message : { player_a : Player, player_b : Player } =
  {
  ; a_won: .player_a .score >= .player_b .score
  ; winner: @a_won
    [ true : .player_a
    , false: .player_b
    ]
  }
  "$(.winner .name) won the game with $(.winner .score) points !"


ar Base main : idc =
  { player_a: { name: "Maxime", score: 10 }
  , player_b: { name: "gltile", score:  0 }
  }
  get_message
  stdout
```


## Fizzbuzz

```hs
ob Base Fizz = [ fizzbuzz: {}, fizz: {}, buzz: {}, none: Int ]

ar Base zero_mod : { n: Int, mod: Int } =
  (.n / .mod * .mod == .n)

ar Base fizzbuzz : Int -> Fizz =
  { n: 
  ; fizz: {; mod: 3 } zero_mod
  , buzz: {; mod: 5 } zero_mod
  }
  @fizz;buzz
  [ true;true: {} fizzbuzz.
  , true;    : {} fizz.
  ,     ;true: {} buzz.
  ,     ;    : .n none.
  ]
```

