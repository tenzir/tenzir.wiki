VAST's query language currently supports only boolean expressions consisting of *conjunctions* (`&&`), *disjunctions* (`||`), and *negations* (`!`). The operands of these operations are either predicates or further expressions.

## Predicates

A *predicate* has the form `LHS op RHS`. Both left-hand side (`LHS`) and right-hand side (`RHS`) have a type, and the relational operator `op` defines the rules of which types work with each other. The LHS must be an *extractor* and the RHS a *constant*. 

(VAST currently only allows extractors on the LHS and constant on the RHS, but this technical limitation will likely vanish in the future.)

### Extractors

An extractor retrieves a certain aspect of an event:

1. `&time` extracts the event timestamp and requires an RHS of type `time_point`.
1. `&name` extracts the event name and requires an RHS of type `string`.
1. `:T` extracts any event argument having type `T` in any event.
1. `@o` extract a value at offset *o* of all events where the value type at the given position matches the type of RHS. The syntax naturally extends to records, e.g., `@0,4,2` attempts to extract first `@0`, then `@4`, and finally `@2`.

### Operators

1. `<` 
1. `<=`
1. `>=`
1. `==`
1. `!=`
1. `in`
1. `!in`
1. `ni`
1. `!ni`
1. `~`
1. `!~`

### Constants

A constant is a fixed value.

# Examples

- `&name == "bro::conn"`
- `&time > now - 2d && :string == "http" && (:addr in 192.168.0.0/24 || :addr == 127.0.0.1)`
- `@0 < 2014-04-04 && @4 ni "evil"`