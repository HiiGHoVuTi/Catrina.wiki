
Mind that this cheatsheet isn't necessarily ordered by complexity, if you want to learn from the start, go look at the [tour](https://github.com/HiiGHoVuTi/Catrina/wiki/Tour)

# Syntax

## Literals
soon

## Program

In a `.rina` file, you need a function named `main` with type `{} -> any`, where `any` is anything you want to show to the screen.
> Note: this will be changed soon to `{} -> shell<>`.

```
ar Base main : {} -> String = "Hello, World !"
```

## Arrows

An arrow is like a function in most languages. It takes place in a category, and maps a type to another.
```
ar <cat> <name> : <object> -> <object> = <expr>
ar Base  add3   : Int      -> Int      = + 3
```

## Composition

A whitespace between two arrows is considered to compose them.
```hs
4 (+ 2) (* 3) == ((4 + 2) * 3)
"hello" reverse string_to_upper == "HELLO"
```

## Expression Freezing

The `'` operator freezes an expression. Instead of composing, it freezes it to be called later.
```
x '(+ 3)
```

## Function Calling

The `$` operator can help you actually *call* a function instead of simply composing.


## Binary Expressions
soon

## Objects
soon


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

