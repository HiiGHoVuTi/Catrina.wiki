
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
3 { x = } == 3 { x = id } == { x = 3 }
```

## Expression Freezing && Function Calling

The `'` operator freezes an expression. Instead of composing, it freezes it to be called later.
The `$` operator can help you actually *call* a function instead of simply composing.

```hs
'(+ 3) $ 2 == 5
my_nums { xs = , acc = 0, f = '(.acc + .new) } fold == sum $ my_nums

ar Base map_maybe : { x : maybe<a>, f : a -> b } -> maybe<b> =
  @x
    [ nothing = {=} nothing.
    , just    = f $ .x
    ]
nothing. { x = , f = '(* 3) } == nothing.
```
> Note: map\_maybe is auto-implemented by the functor definition

## Binary Expressions

Binary expressions work in a distributive manner:
```hs
3 (double * + 4) == ((3 double) * 3 + (3 4)) == (6 * 3 + 4) == 22
3 { a = + 2, b = - 2 } == { a = 5, b = 1 }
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
soon

## Sum Objects / Cocones
soon

## Functors
soon

# Semantics
soon

# Patterns
soon

