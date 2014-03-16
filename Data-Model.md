The expressiveness of VAST's data model is isomorphic to what the community considers a *semi-structured* data model, for example as offered by [Protocol Buffers](https://developers.google.com/protocol-buffers/).

# Values

A **value** represents the fundamental abstraction for typed data. A value is either *invalid* or has a type. A valid value is either *empty* or contains a datum.

## Types

- `invalid`: an uninitialized or invalid value
- `nil`: an optional/null value
- `bool`: a boolean value
- `int64_t`: a 64-bit signed integer
- `uint64_t`: a 64-bit unsigned integer
- `double`: a 64-bit double (IEEE 754)
- `time_range`: a time duration (nanoseconds granularity)
- `time_point`: a time point (nanoseconds granularity)
- `string`: a fixed-length string optimized for short strings
- `regex`: a regular expression
- `address`: an IPv4 or IPv6 address
- `prefix`: an IPv4 or IPv6 subnet
- `port`: a transport-layer port
- `record`: a heterogenous structure holding arbitrary values
- `vector`: a sequence of values
- `set`: a set of (unique) values
- `table`: an associate array which maps a key to a value

# Events

An **event** is a 4-tuple of the form *(id, timestamp, name, values)*:

- *id*: a (unique) 64-bit event identifier
- *timestamp*: a timestamp (nanoseconds granularity)
- *name*: the name of the event
- *values*: a list of zero or more arguments
