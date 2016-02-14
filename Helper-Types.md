####UpkString
Size|Type|Name|Notes
----|----|----|-----
4 Bytes|int32|Length|Length > 0 String is NULL terminated ASCII; Length < 0 String is Unicode (no NULL termination)
variable|char|String|String contents

[Code](https://github.com/stricq/UPKManager/blob/master/UpkManager.Entities/UpkString.cs)

####UpkArray
Size|Type|Name|Notes
----|----|----|-----
4 Bytes|int32|Count|Count of items in the array
variable|type|Data|Array items.  The type can be either GenerationTableEntry or CompressedChunk
