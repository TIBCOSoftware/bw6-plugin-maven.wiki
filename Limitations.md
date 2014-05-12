# Current Limitations of BW Maven Plugin

1. Only Manifest First dependencies are resolved. POM first dependencies doesn't get resolved. This is due to the Tycho Plugin limitation.
2. One Shared Module referring to another Shared Module doesn't work well.
3. The Application and AppModule should exist under the same parent directory.