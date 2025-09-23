# Data Types

## Navigation

- [🏠️ Home](../../README.md)
- [⤴️ Up](../README.md)

Data types are `types` of `data`, when you fill out a form irl, you might fill out `First Name`, `Last Name`, `Date of Birth`, `Address`, `Phone Number`, etc... these are all data types as-in they are all types of data, in programming we might need to specify what data type to expect from another part of our code and having that information and knowing what to expect means that even when things go wrong, we can plan for it and provide a work around.

For example, if I wrote a simple `function` that expects *1 input*, when supplied with a number from `1` to `10` it will divide the number by `2`, multiply by `3` then return the `answer`

```mermaid
---
title: Divide Function State
---
stateDiagram
    [*] --> 5: Input number 5
    5 --> 2.5: Divide Input by 2
    2.5 --> 7.5: Multiply result by 3
    7.5 --> [*]: Return answer
```

Now I gave it the username `dave42`, the function wouldn't work properly and the computer program might freeze... depending on the language and the 