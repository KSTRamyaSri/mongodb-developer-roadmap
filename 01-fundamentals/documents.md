# Documents

A document is MongoDB's basic unit of data. It is a set of field-and-value pairs represented in BSON, MongoDB's binary serialization format.

```javascript
{
  _id: ObjectId("65a000000000000000000001"),
  name: "Ada Lovelace",
  address: {
    city: "London",
    country: "UK"
  },
  skills: ["mathematics", "computing"]
}
```

Documents can contain nested documents and arrays. The `_id` field uniquely identifies a document within its collection; MongoDB adds one if it is omitted on insertion.
