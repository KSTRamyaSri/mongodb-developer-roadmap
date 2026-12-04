# JSON vs. BSON

JSON is a text-based data interchange format with objects, arrays, strings, numbers, booleans, and `null`. BSON is a binary format based on a similar document structure, with additional data types used by MongoDB.

| JSON | BSON |
|---|---|
| Text representation | Binary representation |
| Common interchange format | MongoDB storage and wire representation |
| Basic JSON value types | Additional types such as dates and `ObjectId` |

For example, JSON commonly represents a date as a string, while BSON has a distinct date type. MongoDB drivers convert between application values and BSON.
