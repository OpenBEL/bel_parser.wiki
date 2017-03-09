## Overview

_bel_parser_ takes a layered approach to syntax and semantic analysis given a BEL specification.

At a glance here are the layers:

- Execute all BEL parsers, parse input into Abstract Syntax Trees ("ASTs").
- Filter for the ASTs that you are interested in.
- Validate syntax and semantics of Term or Statement AST.

## Definitions