Like the [Serde](https://serde.rs/enum-representations.html) crate, this derive macro can also handle enums.

Only enums with named fields and new-type enum are supported. The `tuple enum` and `unit enum` are not supported.

# Externally tagged

The default behavior, called `externally tagged` looks like this.

## enum with named fields

```rust
#[derive(Dynamodel)]
enum Message {
    Request { id: String, method: String },
    Response { id: String, result: String },
}

// {
//   "Request": AttributeValue::M({
//     "id": AttributeValue::S("..."),
//     "method": AttributeValue::S("..."),
//   }),
// }
```

## new-type enum

Any new-type variants are allowed.

```rust
#[derive(Dynamodel)]
enum NewType {
    Str(String),
    Object(Value),
}

#[derive(Dynamodel)]
struct Value {
    id: u32,
    name: String,
}

// {
//   "Str": AttributeValue::S("..."),
// }
//
// or
//
// {
//   "Object": AttributeValue::M({
//     "id": AttributeValue::N("..."),
//     "name": AttributeValue::S("..."),
//   }),
// }
```

# Internally tagged

By using the container attribute `#[dynamodel(tag = "...")]`, you can include the variant in the inner HashMap.

## enum with named fields

```rust
#[derive(Dynamodel)]
#[dynamodel(tag = "type")]
enum Message {
    Request { id: String, method: String },
    Response { id: String, result: String },
}

// {
//   "type": AttributeValue::S("Request"), <-- the variant is converted into the `AttributeValue::S` value.
//   "id": AttributeValue::S("..."),
//   "method": AttributeValue::S("..."),
// }
```

## new-type enum

Only new-type variants with a value which can be converted into a HashMap are allowed.

```rust
#[derive(Dynamodel)]
#[dynamodel(tag = "type")]
enum NewType {
    Str(String), // <-- This is not allowed because string can't be converted into a HashMap.
    Object(Value), // <-- This is allowed.
}

#[derive(Dynamodel)]
struct Value {
    id: u32,
    name: String,
}

// {
//   "type": AttributeValue::S("Object"),
//   "id": AttributeValue::N("..."),
//   "name": AttributeValue::S("..."),
// }
```