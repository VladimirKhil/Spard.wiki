SPARD is a programming language created with the purpose of describing data transformations.

This wiki contains brief explanation of SPARD syntax and examples of its usage.

You can see small SPARD examples in tests: https://github.com/VladimirKhil/Spard/blob/master/test/Spard.Test/TreeTransformerTests.cs

# SPARD objects

SPARD describe transformations of SPARD objects. Each SPARD object can be represented by a literal. Contrariwise SPARD literals have semantic in the form of some SPARD object. If you want to use SPARD, you must represent your data in terms of SPARD objects, make necessary transformations and then transform resulting SPARD objects back to your domain.

SPARD literals can be declared recursively:

1. An arbitrary Unicode symbol is a SPARD literal and it represents a SPARD object which is equal to that symbol. For example: `a, 0, $, -`. 
2. A concatenation (sequence) of SPARD literals is a SPARD literal. Concatenation of literals is represented as a sequence of literals written one after another without separators: `<Literal1><Literal2>...<LiteralN>`. Concatenation of symbols is a string and it has a special meaning in SPARD. For example: `abcde`.
3. A tuple of SPARD literals is a SPARD literal. The tuple is denoted by several SPARD literals separated by one or more space characters. For example: `abc cde f`.
4. A literal of form `<Name>:<Value>` where `<Name>` is a string and `<Value>` is a SPARD literal is considered a named SPARD literal. For example: `Surname:Smith`.
5. Curly braces allow to group literals when they are a part of a literal of other type. For example, curly braces can denote a sequence of tuples: `{abc def}{ghi jkl}{x y z}`.
6. Single and double quotes are used to escape symbols having special meanings - spaces, line breaks, `:`, `{`, `}` and also themselves. Single quote escapes a single symbol and is placed before it. Double quotes escape a string and are placed around it. For example a tuple of three items can be defined in such a way: `"tuple item 1" "tuple item 2" ':`.

According to these rules, you can describe really complex objects. Any data object can be represented as a tuple of some named objects where each of them will be a property of this data object. The value of each property can be a complex object too. For example we can describe a person using such an object:

`{Person Name:Jonh Surname:Smith Age:28 Address:{City:"New York" Street:"Clark Street"}}`

Remember that SPARD represent numbers as strings.

SPARD object syntax resembles JSON syntax a little but SPARD syntax is more optimized for pattern matching and string transformations.

## SPARD sequences comparison

SPARD sequences can be compared to each other thus allowing sorting of them. There are two types of sequence comparison. One of them is a number comparison when two sequences can be treated as numbers (they contain only digits and, optionally, a single dot). Another one is a lexicographical comparison when sequences are treated as strings and are compared in a way used in dictionaries.

# SPARD expressions

SPARD expressions are used to describe limited or unlimited ordered sets of SPARD objects via template syntax. They resemble regular expressions but have much more power. SPARD expressions use a wide range of special characters as operators so these characters should be escaped with quotes when used as usual symbols.

Each expression is constructed with some operator which can be combined with other operators to create complex expressions. You can use round brackets to change operators priority.

## Simple expressions

Simple operators:

| Expression          | Meaning                                  | Example                         | Set member example |
| ------------------- | ---------------------------------------- | ------------------------------- | ------------------ |
| SPARD literal       | A set containing only this SPARD object  | abc                             | abc                |
| (empty expression)  | An empty set                             |                                 |                    |
| .                   | Any symbol                               | .                               | a                  |

There are also special operators that are used to match SPARD objects inside a sequence (for example, string).

| Expression | Meaning                                                    | Example                | Set member example  |
| ---------- | ---------------------------------------------------------- | ---------------------- | ------------------- |
| _          | Any sequence of SPARD objects till the end of the sequence | _                      | abcd                |
| ^          | The beginning of sequence (does not match any objects)     | ^a                     |                     |
| %          | The end of sequence (does not match any objects)           | a%                     |                     |

Logical operators:

| Expression          | Meaning                                                                                         | Example                         |
| ------------------- | ----------------------------------------------------------------------------------------------- | ------------------------------- |
| &                   | Logical AND between two or more sets                                                            | (a.)&(.b)                       |
| &#124;              | Logical OR between two or more sets                                                             | a&#124;b                        |
| !                   | Logical NOT (any sequence of length 0 or more which does not match expression to the right of ! | !(abc)                          |

Range operator (see _SPARD sequences comparison_):

| Expression | Meaning                                                                          | Example                         |
| ---------- | -------------------------------------------------------------------------------- | ------------------------ |
| -          | Objects bigger or equal than the left arg and lesser or equal than the right arg | a-z, abc-abr, 10-20             |

Quantifiers:

| Expression | Meaning                                   | Example          |
| ---------- | ----------------------------------------- | ---------------- |
| ?          | Zero or one occurrence of argument        | a?               |
| +          | One or many occurrences of argument       | (abc)+           |
| *          | Zero or many occurrences of argument      | .*               |
| #          | Special number of occurrences of argument | a#5, (abc)#(1-3) |

## Named sets

SPARD expression and corresponding set of SPARD objects can be named. This allows the re-usage of expressions in several places of other expression or in several expressions. Named sets are defined via angle brackets and a definition operator `:=`. For example:

`<Digit> := 0-9`

Then this set can be used in other expression (for example, in expression which describes phone numbers):

`<Digit>'-<Digit>#3'-<Digit>#3'-<Digit>#4`

Named sets definitions can be placed anywhere in SPARD document in any order. Each definition must be placed on separate line like each regular SPARD rule.

Named set can be parameterized. Parameters are places after set name:

`<Double $x> := $x$x`

Thus set `<Double a>` matches sequence `aa`.

There can be multiple definitions of the same set. These definitions would be all used in the order of their placement in the source code.

## Predefined named sets

SPARD includes some predefined named sets which are useful to describe some common string patterns.

| Set    | Comment               | Definition         |
| ------ | --------------------- | ------------------ |
| `<BR>` | Line break characters | \r\n|\r|\n         |
| `<SP>` | Space characters      | (system dependent) |
| `<s>`  | Text line             | `[line](.*)`       |
| `<t>`  | Multiline text        | `.*`               |
| `<d>`  | A digit               | `0-9`              |
| `<i>`  | An integer            | ('+ &#124; '- &#124; )`<d>+` |

# SPARD functions

A SPARD function is the main concept of SPARD language. The function allows to transform SPARD objects using template matching.

Each function consists of one or many transformation rules, where each transformation rule has the form `SPARD expression =|=>|<= SPARD expression` and is placed on a separate line. Normal SPARD function can be applied in two directions. The arrow in the middle of the rule shows the direction at which this rule can be applied. The rule can be applied to the left (`<=`), to the right (`=>`) or to both directions (`=`). The default function application direction if from left to right. So during such function calls the rules which can only be applied from the right to the left are skipped.

Each function is applied to sequence of SPARD objects (which can be a single SPARD object also). The logic of function application is simple:

1. Start with empty result sequence.
2. Walk through the rules which can be applied.
3. If application direction if left to right, use rule left part as a matcher expression. Otherwise use rule right part. Use another rule part as a result expression.
4. If the matcher expression matches any subsequence of input SPARD sequence of length of 1 or more (so that subsequence is contained in the set described by that matcher expression), append the result expression of that part to the result sequence.
5. Is there is some data left in input sequence that did not match to the rule, apply the same function again to this data (move to step 2). Otherwise stop the transformation and return formed result sequence.
6. If no rule matches the input, the function call fails.

For example, we can transform input sequence "abcd" with rules:

`ab => 0`<br />
`a => 1`<br />
`. => 2`

The resulting sequence will be "022".

Using much more complex expressions, we can achieve very complex transformations.

## Named SPARD function

SPARD functions can be named and called by name. Function name can be placed before each rule which belongs to the function or all function rules can be grouped in a named block.

`f := a => b`

`g := {`<br />
`a => b`<br />
`c => d`<br />
`}`

A function can be called by name with `@` operator:

`a => b(@f)c`

A function can have parameters:

`double := $x => $x$x`

`a => @(double b)` (returns "bb")

## Predefined SPARD functions

Some functions are already defined in SPARD.

| Function | Description | Example |
| -------- | ----------- | ------- |
| length | Input sequence length | @(length aaa) = 3 |
| lower | Lowercase input | @(lower AAA) = aaa |
| upper | Uppercase input | @(upper aaa) = AAA |
| call | Applying an expression as a function | @(call "a => b" aaa) = bbb |

# SPARD context

SPARD transformations can use a context to store some values needed for output generation. Context can contain unlimited number of variables each of them has a name (string literal) and a value (arbitrary SPARD object). Context variables can contain some part of the input or some computed values based on the input.

Each SPARD variable is denoted by _$_ sign followed by variable name. Variable placed in function match part matches some part in the input and allows to use this part later. By default each variable matches single SPARD object (first object in SPARD sequence). To match more complex objects you can use variable types. Variable placed in function result part outputs its stored value.

Once matched, the variable cannot change its value. Subsequent variable matches must match the same input value. Otherwise the match fails.

For example, this expression doubles the input:

`$x => $x$x`

## Variable types

A variable can have a type which can be any SPARD expression. The variable with a type matches the same SPARD sequence as its type and stores matched value in the context. The type is denoted with _::_ operator.

This expression allows fast copy of the input:

`$x :: _ => $x`

# SPARD instructions

SPARD instructions are statements with special syntax which are placed inside square brackets (_[]_). They serve different purposes which are hard to achieve via regular SPARD syntax.

## Unification

The unification allows to assign a value to the variable or to make sure that two variables have the same value. The unification is denoted by _=_ operator. Here are the examples.

`[$x = 0]` (value assignment)

`[$x = $y]` (variable comparison. If both variables are undefined at the moment of unification, they are bound together and the unification of one of them will automatically lead to the unification of another one to the same value)

## Modifiers

Modifiers allows to change the transformation logic. They can can turned on or off. All modifiers are turned off by default. Here is the table of SPARD modifiers.

| Modifier | Description |
| -------- | ----------- |
| ignoresp | Skip extra spaces in input |
| left | Call function from right to left |
| m | Save matched set as a variable with the name of that set |
| match | Same as _m_ but apply also to nested matched sets |
| lazy | Lazy algorithm of quantifiers, range, `<s>`, `<t>` and `<i>` sets |
| line | Match line instead of the whole text for _^_, _%_ and _`_`_ |
| lrec | Catch left recursion while matching set |
| ci | Perform case insensitive match |

Modifiers _ignoresp_, _ci_, _match_ and _lrec_ are inherited when set definitions match. Other modifiers are turned off.

Match can be used to save input value without defining a variable. Values matched with set are saved under _match_ variable as subvariables. For example, these expressions copy the strings of form `aaaa...a`.

`<A> := a`<br />
`[m]<A> => $(match A)`

## Operators

Operators allow special input processing. They can be self-sufficient or they can be applied to the expression on the right of them.

| Operator | Description | Example |
| -------- | ----------- | ------- |
| foreach | Allows to use variable with several values produced by subsequent calls of some function |`[foreach $x @f] => $x` |
| one | Allows only one match of the expression on the right | `[one](abc `&#124;` a) => 1` |
| on | Turns on a modifier | `[on ci]` |
| off | Turns off a modifier | `[off ci]` |
| cont | Context match: matches an input with the expression but does not move along the input | `[cont](abc)def => 1` |
| madd | Allows to add arbitrary match to the context | `a[madd var value] => $(match var)` |
| debug | Stops the attached debugger at this point | `abc[debug]def => 1` |
| time | Measure time spent on current expression match | `[time]<Set> => 1` |
| cache | Memoize match result | `[cache]<t> => 1` |
| any | Allows any character in expression string to match input | `[any]abcd => 1` |

## Predicates

The predicates allow to compare some values. They are constructed with _<_, _>_ and _!=_ operators. For example:

`($x :: _)[@(length $x) > 5] => $x`

## Types definitions

Variable types can be defined separately from variable usages. They are defined with the same _::_ operator. For example:

`[$x :: ..]a($x)b($x)c => $x`

Variable types can be defined on a separate line of SPARD program. Thus their definitions would be valid in all SPARD expressions of that program.