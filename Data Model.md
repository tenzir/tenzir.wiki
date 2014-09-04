VAST's data model consists of **types**, **values**, and **events**. A value has a datum and a type. An event contains a value with a named type plus additional meta data (an identifier and a timestamp). A **schema** stores custom type definitions.

For example, let value `v` have the datum `-42`. The type of `v` is `int`. Now consider a new type named `foo` which aliases `int`. Since each value carries its type information, we can set the type of `v` to `foo`. This allows us to use `v` as event because `foo` is a *named* type.

The implementation offers both strong and weak typing: it is possible to validate events against a schema, as well as to construct pure data-carrying values without type anchoring.

## Types

A **type** defines the representation of a value. The following types exist:

### Basic

- `invalid`: an uninitialized or invalid value
- `nil`: an optional/null value
- `bool`: a boolean value
- `int64_t`: a 64-bit signed integer
- `uint64_t`: a 64-bit unsigned integer
- `double`: a 64-bit double (IEEE 754)
- `time_duration`: a time duration (nanoseconds granularity)
- `time_point`: a time point (nanoseconds granularity)
- `string`: a fixed-length string optimized for short strings
- `regex`: a regular expression
- `address`: an IPv4 or IPv6 address
- `prefix`: an IPv4 or IPv6 subnet
- `port`: a transport-layer port

### Container

- `vector`: a sequence of values
- `set`: a set of (unique) values
- `table`: an associate array which maps a key to a value

### Compound

- `record`: a heterogenous structure holding arbitrary named values

# Values

A **value** represents the fundamental abstraction for data. A value is either *nil* or has data. Values can optionally carry a type. A value without a type is *plain* and weakly typed, i.e., it contains data only. A value with a type is *full* and strongly typed.

For example, let *r* be a record having data `(T, +42, 4.2)` and *r* be the type `record { a: bool, b: int, c: real }`. It is possible to construct a value purely from *r*, in which case the resulting value is plain. When constructing a value from both *r* and *t*, the value is strongly typed and full.  

# Events

An **event** is a value with a named type, plus additional meta data of a 64-bit identifier and a timestamp with nanosecond granularity.