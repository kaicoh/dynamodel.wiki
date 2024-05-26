# Single table design

The following diagram shows that both `Video` and `VideoStats` are stored in the same table.

![videos table](https://github.com/kaicoh/dynamodel/blob/images/videos_table.png?raw=true)

```rust
#[derive(Dynamodel, Debug, Clone, PartialEq)]
#[dynamodel(extra = "VideoStats::sort_key", rename_all = "PascalCase")]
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

let stats = VideoStats {
    id: "7cf27a02".into(),
    view_count: 147,
};

let item: HashMap<String, AttributeValue> = [
    ("PK".to_string(), AttributeValue::S("7cf27a02".into())),
    ("SK".to_string(), AttributeValue::S("VideoStats".into())),
    ("ViewCount".to_string(), AttributeValue::N("147".into())),
].into();

let converted: HashMap<String, AttributeValue> = stats.clone().into();
assert_eq!(converted, item);

let converted: VideoStats = item.try_into().unwrap();
assert_eq!(converted, stats);
```

And suppose you want to add a `VideoComment` object that is sortable by timestamp, like this.

![video comments object](https://github.com/kaicoh/dynamodel/blob/images/videos_table_2.png?raw=true)

```rust
#[derive(Dynamodel, Debug, Clone, PartialEq)]
#[dynamodel(extra = "VideoComment::sort_key")]
struct VideoComment {
    #[dynamodel(rename = "PK")]
    id: String,
    content: String,
    // By using the skip_into attribute, you can skip setting
    // the timestamp value to the HashMap, and the try_from_item attribute 
    // enables retrieving the field value from the HashMap itself.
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

let comment = VideoComment {
    id: "7cf27a02".into(),
    content: "Good video!".into(),
    timestamp: "2023-04-05T12:34:56".into(),
};

let item: HashMap<String, AttributeValue> = [
    ("PK".to_string(), AttributeValue::S("7cf27a02".into())),
    ("SK".to_string(), AttributeValue::S("VideoComment#2023-04-05T12:34:56".into())),
    ("content".to_string(), AttributeValue::S("Good video!".into())),
].into();

let converted: HashMap<String, AttributeValue> = comment.clone().into();
assert_eq!(converted, item);

let converted: VideoComment = item.try_into().unwrap();
assert_eq!(converted, comment);
```