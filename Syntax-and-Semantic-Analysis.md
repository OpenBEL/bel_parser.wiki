## Overview

_bel_parser_ takes a layered approach to syntax and semantic analysis given a BEL specification.

At a glance here are the layers:

- Execute all BEL parsers, parse input into Abstract Syntax Trees ("ASTs").
- Filter for the ASTs that you are interested in.
- Validate syntax and semantics of Term or Statement AST using [BELParser::Language::ExpressionValidator](https://github.com/OpenBEL/bel_parser/blob/master/lib/bel_parser/language/expression_validator.rb).

## Detail

### Parsers

Each parser turn text input (usually a line ending with `\n`) into an AST.

#### Important
Parsers are concerned with recognizing BEL expression structures. They don't care about the content beyond matching simple character patterns. Content is checked using syntax and semantic functions relative to the BEL specification. 

There are three groups of parsers:

- Common
  - Blank Line
  - Comment Line
  - Function
  - Identifer
  - String
  - List
- Expression
  - Parameter
  - Term
  - Relationship
  - Observed Term (type of Statement)
  - Simple Statement
  - Nested Statement
  - Statement Comment

Note the following:

- Parsers are concerned 
- Parsers use composition to build larger structures (e.g. Parameter uses Identifier and String).
