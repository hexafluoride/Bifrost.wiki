## Bifrost versioning
The versioning scheme used in Bifrost follows the `major.minor.build` order (SemVer 2).

* The major number gets incremented after a significant overhaul or a large rewrite.
* The minor number gets incremented after a protocol breaking change. That means two `x.y.*.*` releases will be able to connect and communicate without any issues.
* The build number gets incremented after each CI build.

The AssemblyVersion("File version" in Windows Explorer) field in AssemblyInfo.cs is automatically patched by AppVeyor to follow these guidelines.

The AssemblyInformationalVersion("Product version" in Windows Explorer) field in AssemblyInfo.cs is automatically patched by AppVeyor to also include the branch and commit hash in the form of `version+[branch]-[complete commit hash]`.