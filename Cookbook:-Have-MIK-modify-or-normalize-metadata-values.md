MIK can modify metadata values as it converts from the source metadata (such as a CONTENTdm record) to MODS using one or more metadata manipulators. The best example is the [Normalize Date](https://github.com/MarcusBarnes/mik/wiki/Metadata-manipulator:-NormalizeDate) metadata manipulator, which can convert dates like 10-09-1967 into 1967-09-12, which is the preferred format for use within MODS.

It is possible to write a metadata manipulator to do pretty much anything with source metadata values - if you have a use case we'd be interested in hearing about it.

[Cookbook table of contents](The-MIK-Cookbook)