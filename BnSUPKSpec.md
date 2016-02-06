##Contents

* [UPK File Header](#File-Header)
* [Name Table](#Name-Table)
* [Export Table](#Export-Table)
* [Import Table](#Import-Table)
* [Generations Table](#Generations-Table)

##File Header
Size|Type|Name|Notes
----|----|----|-----
4 Bytes|uint32|Signature|0x9e2a83c1
2 Bytes|int16|Version|Bns is 573
2 Bytes|int16|LicenseeVersion| BnS is 1
4 Bytes|int32|HeaderSize|Includes all of the Header, Name, Export, Import and Depends tables
variable|[UpkString](#UpkString)|GroupName|BnS is "None"
4 Bytes|uint32|[PackageFlags](#PackageFlags)|

##Name Table

##Export Table

##Import Table

##Generations Table

##Helper Types
#####UpkString
Size|Type|Name|Notes
----|----|----|-----
4 Bytes|int32|Length|Length > 0 String is NULL terminated ASCII; Length < 0 String is Unicode (no NULL termination)
variable|char|String|String contents

##Flags
#####PackageFlags
Flag|Name|Description
----|----|-----------
0x00000001|AllowDownload|Allow downloading package
0x00000002|ClientOptional|Purely optional for clients