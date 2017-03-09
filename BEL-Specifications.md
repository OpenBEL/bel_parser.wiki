The following document will refer to _bel_parser_ components taken from the implementation of BEL 2.0.

## Definitions

BEL specifications comprise:

- Functions
  - Indicates the types one ore more biological entities. A Function plus its Arguments comprise a Term.
  - Example: `proteinAbundance`, `biologicalProcess`, ...
  - See [BEL Terms as Functional Expressions](http://openbel.org/language/version_2.0/bel_specification_version_2.0.html#_bel_terms_as_functional_expressions)
  - BEL 2.0 functions: [bel_parser/language/version2_0/functions/](https://github.com/OpenBEL/bel_parser/tree/master/lib/bel_parser/language/version2_0/functions)
- Return Types
  - Functions return a Return Type to allow composition. Return types are hierarchical.
  - Example: `tloc(p(HGNC:CDKN1A), fromLoc(MESHCS:"Cell Nucleus"), toLoc(MESHCS:Cytoplasm))`; `translocation` accepts an Abundance in the first position and `p(HGNC:CDKN1A)` returns a ProteinAbundance which is a sub-type of Abundance.
  - BEL 2.0 return types: [bel_parser/language/version2_0/return_types/](https://github.com/OpenBEL/bel_parser/tree/master/lib/bel_parser/language/version2_0/return_types)
- Value Encodings
  - A biological identifier is given one or more types to specify what it codes for. Value encodings are hierarchical.
  - Example: `AKT1` as defined by [HGNC](http://www.genenames.org/) can code for a Gene, Protein, or RNA, which we specify as value encodings.
  - BEL 2.0 value encodings: [bel_parser/language/version2_0/value_encodings/](https://github.com/OpenBEL/bel_parser/tree/master/lib/bel_parser/language/version2_0/value_encodings)
- Relationships
  - The observed interaction between a subject and object in a BEL expression. The most used relationship classes are either causal or correlative.
  - Example: `directlyIncreases` represents a direct, physical interaction where increase in the amount of a subject causes an increase in the amount of an object
  - BEL 2.0 relationships: [bel_parser/language/version2_0/relationships/](https://github.com/OpenBEL/bel_parser/tree/master/lib/bel_parser/language/version2_0/relationships)
- Upgrades
  - Mechanisms for upgrading BEL expressions from one specification version to another.
  - Example: Converting BEL 1.0 `kin(HGNC:AKT1)` to BEL 2.0 `act(p(HGNC:AKT1), ma(DEFAULT:kin))`
  - BEL 2.0 upgrades: [bel_parser/language/version1_0/upgrades/](https://github.com/OpenBEL/bel_parser/tree/master/lib/bel_parser/language/version2_0/upgrades)