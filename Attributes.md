Like the [Serde](https://serde.rs/attributes.html) crate, you can modify the behavior of this derive macro through attributes.

There are three categories of attributes:

* [Container attributes](#container-attributes) - apply to a struct or enum declaration.
* [Variant attributes](#variant-attributes) - apply to a variant of an enum.
* [Field attributes](#field-attributes) - apply to one field in a struct or in an enum variant.

```rust
#[derive(Dynamodel)]
#[dynamodel(rename_all = "PascalCase")]  // <-- this is a container attribute
struct Person {
    #[dynamodel(rename = "GivenName")]  // <-- this is a field attribute
    first_name: String,
}

#[derive(Dynamodel)]
#[dynamodel(tag = "type")]  // <-- this is also a container attribute
enum Message {
    #[dynamodel(rename = "req")]  // <-- this is a variant attribute
    Request { id: String, method: String }
}
```

Note that a single struct, enum, variant, or field may have multiple attributes on it.

# Container attributes

## `#[dynamodel(rename_all = "...")]`

The possible values are `"lowercase"`, `"UPPERCASE"`, `"PascalCase"`, `"camelCase"`, `"snake_case"`, `"SCREAMING_SNAKE_CASE"`, `"kebab-case"`, `"SCREAMING-KEBAB-CASE"`.

### On a struct

Rename all the fields according to the given case convention.

```rust
#[derive(Dynamodel)]
#[dynamodel(rename_all = "PascalCase")]
struct Person {
    first_name: String,
    last_name: String,
}

// {
//   "FirstName": AttributeValue::S("..."), // <-- "FirstName" instead of "first_name"
//   "LastName": AttributeValue::S("..."), // <-- "LastName" instead of "last_name"
// }
```

### On an enum

Rename all the variants according to the given case convention.

```rust
#[derive(Dynamodel)]
#[dynamodel(rename_all = "UPPERCASE")]
struct Request {
    Get { url: String },
    Post { url: String, body: String },
}

// {
//   "GET": AttributeValue::M({ // <-- "GET" instead of "Get"
//     url: AttributeValue::S("..."),
//   })
// }
```

## `#[dynamodel(tag = "...")]`

### On a struct

Set the struct's name as a field with the given key to the HashMap.

```rust
#[derive(Dynamodel)]
#[dynamodel(tag = "type")]
struct Person {
    first_name: String,
    last_name: String,
}

// {
//   "type": AttributeValue::S("Person"),
//   "first_name": AttributeValue::S("..."),
//   "last_name": AttributeValue::S("..."),
// }
```

### On an enum

Use the internally tagged enum representation, with the given tag. See [enum representations](https://github.com/kaicoh/dynamodel/wiki/Enum-representation) for details on this representation.

## `#[dynamodel(extra = "...")]`

When converting to `HashMap<String, AttributeValue>`, set additional key-value pairs to the HashMap from the object itself.

### On a struct

The value must be a path to a function that accepts a reference to the object and returns a `HashMap<String, AttributeValue>`.

```rust
#[derive(Dynamodel)]
#[dynamodel(extra = "VideoStats::sort_key")]
struct VideoStats {
    #[dynamodel(rename = "PK")]
    id: String,
    view_count: u64,
}

impl VideoStats {
    fn sort_key(&self) -> HashMap<String, AttributeValue> {
        [
            ("SK".to_string(), AttributeValue::S("VideoStats".into())),
        ].into()
    }
}

// {
//   "PK": AttributeValue::S("..."),
//   "SK": AttributeValue::S("VideoStats"), // <-- `extra` attribute adds this.
//   "view_count": AttributeValue::N("..."),
// }
```

### On an enum

Not supported.

# Variant attributes

## `#[dynamodel(rename_all = "...")]`

Rename all the fields of this struct variant according to the given case convention. The possible values are `"lowercase"`, `"UPPERCASE"`, `"PascalCase"`, `"camelCase"`, `"snake_case"`, `"SCREAMING_SNAKE_CASE"`, `"kebab-case"`, `"SCREAMING-KEBAB-CASE"`.

```rust
#[derive(Dynamodel)]
enum Message {
    #[dynamodel(rename_all = "PascalCase")]
    Request {
        id: String,
        method_name: String,
    },
}

// {
//   "Request": AttributeValue::M({
//     "Id": AttributeValue::S("..."), // <-- "Id" instead of "id"
//     "MethodName": AttributeValue::S("..."), // <-- "MethodName" instead of "method_name"
//   })
// }
```

## `#[dynamodel(rename = "...")]`

Convert this variant with the given name instead of its Rust name.

```rust
#[derive(Dynamodel)]
enum Message {
    #[dynamodel(rename = "HttpRequest")]
    Request {
        id: String,
        method_name: String,
    },
}

// {
//   "HttpRequest": AttributeValue::M({ // <-- "HttpRequest" instead of "Request"
//     "id": AttributeValue::S("..."),
//     "method_name": AttributeValue::S("..."),
//   })
// }
```

# Field attributes

Some field attributes require a path to a function. These functions must meet these conditions.

| Field attribute | Argument | Return |
|---|---|---|
| `#[dynamodel(into = "...")]` | `field type` | `AttributeValue` |
| `#[dynamodel(try_from = "...")]` | `&AttributeValue` | `Result<field type, ConvertError>` |
| `#[dynamodel(try_from_item = "...")]` | `&HashMap<String, AttributeValue>` | `Result<field type, ConvertError>` |

## `#[dynamodel(rename = "...")]`

Convert this field with the given name instead of its Rust name.

```rust
#[derive(Dynamodel)]
struct Person {
    #[dynamodel(rename = "GivenName")]
    first_name: String,
    #[dynamodel(rename = "FamilyName")]
    last_name: String,
}

// {
//   "GivenName": AttributeValue::S("..."), // <-- "GivenName" instead of "first_name"
//   "FamilyName": AttributeValue::S("..."), // <-- "FamilyName" instead of "last_name"
// }
```

## `#[dynamodel(into = "...")]`

Use the provided path when converting the object field value to an `AttributeValue`. This attribute is intended to be used with the `#[dynamodel(try_from = "...")]` attribute, which is its counterpart.

The value must be a path to a function that accepts the field value and returns an `AttributeValue`.

```rust
#[derive(Dynamodel)]
struct BinaryData {
    #[dynamodel(into = "to_blob", try_from = "from_blob")]
    data: Vec<u8>
}

fn to_blob(value: Vec<u8>) -> AttributeValue {
    AttributeValue::B(Blob::new(value))
}

fn from_blob(value: &AttributeValue) -> Result<Vec<u8>, ConvertError> {
    value.as_b()
        .map(|b| b.clone().into_inner())
        .map_err(|err| ConvertError::AttributeValueUnmatched("B".to_string(), err.clone()))
}

// {
//   "data": AttributeValue::B("..."),
// }
```

## `#[dynamodel(try_from = "...")]`

Use the provided path when converting an `AttributeValue` to the field value. This attribute is intended to be used with the `#[dynamodel(into = "...")]` attribute, which is its counterpart.

The value must be a path to a function that accepts an reference of the `AttributeValue` and returns a `Result<its type, ConvertError>`.

## `#[dynamodel(skip_into)]`

Skip converting to an `AttributeValue`. This attribute is intended to be used with the `#[dynamodel(try_from_item = "...")]` attribute, which is its counterpart.

## `#[dynamodel(try_from_item = "...")]`

Use the provided path to set the field value from the HashMap itself, not from the `AttributeValue`. This attribute is intended to be used with the `#[dynamodel(skip_into)]` attribute, which is its counterpart.

The value must be a path to a function that accepts an reference of the `HashMap<String, AttributeValue>` and returns a `Result<its type, ConvertError>`.

```rust
#[derive(Dynamodel)]
#[dynamodel(extra = "VideoComment::sort_key")]
struct VideoComment {
    #[dynamodel(rename = "PK")]
    id: String,
    content: String,
    #[dynamodel(skip_into, try_from_item = "get_timestamp")]
    timestamp: String
}

impl VideoComment {
    fn sort_key(&self) -> HashMap<String, AttributeValue> {
        [
            (
                "SK".to_string(),
                AttributeValue::S(format!("VideoComment#{}", self.timestamp)),
            ),
        ].into()
    }
}

fn get_timestamp(item: &HashMap<String, AttributeValue>) -> Result<String, ConvertError> {
    item.get("SK")
        .ok_or(ConvertError::FieldNotSet("SK".into()))
        .and_then(|v| v.as_s().map_err(|e| ConvertError::AttributeValueUnmatched("S".into(), e.clone())))
        .map(|v| v.split('#').last().unwrap().to_string())
}

// {
//   "PK": AttributeValue::S("..."),
//   "SK": AttributeValue::S("VideoComment#..."),
//   "content": AttributeValue::S("..."),
// }
```