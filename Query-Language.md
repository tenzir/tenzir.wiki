The query language of VAST currently supports only boolean expressions, consisting of *conjunctions* (`&&`), *disjunctions* (`||`), and *negations* (`!`).

## Predicates

A *predicate* has the form `LHS op RHS`. The left-hand side (`LHS`) must be an extractor and the right-hand side (`RHS`) a *constant*. A *relational operator* ties LHS and RHS together into a predicate. Both LHS and RHS have a type, and the relational operator defines the rules of which types work with each other.

VAST currently only allows extractors on the LHS and constant on the RHS, but this technical limitation will likely vanish in the future.

### Extractors

An extractor retrieves a certain aspect of an event:

1. `&time` extracts the event timestamp and requires an RHS of type `time_point`.
1. `&name` extracts the event name and requires an RHS of type `string`.
1. `:T` extracts any event argument of all events with type `T`.
1. `@i,j,..` extract a value at offset `i,j,..` of all events where the value type at the given position matches the type of RHS.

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

A constants is a fixed value.