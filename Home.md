SPARD is a programming language created with purpose of describing data transformations.

This wiki contains brief explanation of SPARD syntax and examples of its usage.

# SPARD objects

SPARD describe transformations of SPARD objects. Each SPARD object can be represented by literal. Contrariwise SPARD literals have semantic in form of some SPARD object. To use SPARD you must represent your data in terms of SPARD objects, make necessary transformations and then transform resulting SPARD objects back to your domain.

SPARD literals can be declared recursively:

1. Arbitrary Unicode symbol is a SPARD literal and represents SPARD object which is equal to that symbol. For example: a, 0, $, -. 
2. Concatenation (sequence) of SPARD literals is a SPARD literal. Concatenation of literals is represented as sequence of literals written one after another without separators: _<Literal1><Literal2>...<LiteralN>_. Concatenation of symbols is string and has special meaning in SPARD. For example: _abcde_.
3. Tuple of SPARD literals is a SPARD literal. Tuple is denoted by several SPARD literals separated by one or more space characters. For example: _abc cde f_.
4. Literal of type _<Name>:<Value>_ where _<Name>_ is a string and _<Value>_ is a SPARD literal is considered a named SPARD literal. For example: _Surname:Smith_.
5. Curly braces allow to group literals when they are part of literal of other type. For example, these braces can denote sequence of tuples: _{abc def}{ghi jkl}{x y z}_.
6. Single and double quotes are used to escape symbols having special meanings - space, line breaks, _:_, _{_, _}_ and also themselves. Single quote escapes single symbol and is place before it. Double quotes escape a string and are place at the beginning and at the end of it. For example there is a tuple of three items: _"tuple item 1" "tuple item 2" ':_.

According to these rules, you can describe really complex object. Any data object can be represented as a tuple of some named object each of them is a property of data object. The value of each property can be a complex object also. For example we can describe a person with such an object:

`{Person Name:Jonh Surname:Smith Age:28 Address:{City:"New York" Street:"Clark Street"}}`

Remember that SPARD represent numbers as strings.

SPARD object syntax resembles JSON syntax a little but it is more optimized for pattern matching and string transformations.

# SPARD expressions

SPARD expressions are used to describe limited or unlimited ordered sets of SPARD objects via template syntax. They resemble regular expressions but have much more power. SPARD expressions use a wide range of special characters as operators so the characters should be escaped with quotes when used as normal characters.

Each expression is constructed with some operator which can be combined to create complex expression. You can use round brackets to change operators priority.

| Expression          | Meaning                                  | Example                         |
| ------------------- | ---------------------------------------- | ------------------------------- |
| SPARD literal       | A set containing only this SPARD literal | abc                             |
| (empty expression)  | An empty set                             |                                 |