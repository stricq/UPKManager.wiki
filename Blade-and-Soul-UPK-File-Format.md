**_This Page is a Work in Progress_**

##Contents
* [References](#references)
* [UPK File Header](#file-header)
* [Name Table](#name-table)
* [Export Table](#export-table)
* [Import Table](#import-table)
* [Generations Table](#generations-table)
* [Helper Types](#helper-types)
* [Flags](#flags)

##References
I gathered all of this information from these locations on the web:

* [Sippey Fun Labs](https://sites.google.com/site/sippeyfunlabs/blade-and-soul-a-unreal-3-based-game-mod-section/upk-format)
* [Gildor's Forums](http://www.gildor.org/smf/index.php/board,21.0.html)
* [Gildor's UModel Source](https://github.com/gildor2/UModel)
* [EliotVU - Unreal Package File Format](http://eliotvu.com/page/unreal-package-file-format)
* [EliotVU - Data Structures](http://eliotvu.com/news/view/34/deserializing-unreal-packages-data-structures)
* [EliotVU - Tables](http://eliotvu.com/news/view/35/deserializing-unreal-packages-tables)
* [EliotVU - Unreal Library](https://github.com/EliotVU/Unreal-Library)
* [Nexus Wiki](http://wiki.tesnexus.com/index.php/UPK_File_Format_-_XCOM:EU_2012)
* This [PDF](https://github.com/stricq/UPKManager/blob/master/UPK_Format.pdf) which has more links inside it.

##File Header
Size|Type|Name|Notes
----|----|----|-----
4 Bytes|uint32|Signature|0x9e2a83c1
2 Bytes|int16|Version|Bns is 573
2 Bytes|int16|LicenseeVersion| BnS is 1
4 Bytes|int32|HeaderSize|Includes all of the Header, Name, Export, Import and Depends tables
variable|[UpkString](#upkstring)|GroupName|BnS is "None"
4 Bytes|uint32|[PackageFlags](#packageflags)|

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
0x00000004|ServerSideOnly|Only needed on the server side