Like the [Serde](https://serde.rs/enum-representations.html) crate, this derive macro can also handle enums.

Only enums with named fields are supported. The `newtype enum`, `tuple enum` and `unit enum` are not supported.

# Externally tagged

The default behavior, called `externally tagged` looks like this.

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

# Internally tagged

By using the container attribute `#[dynamodel(tag = "...")]`, you can include the variant in the inner HashMap.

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