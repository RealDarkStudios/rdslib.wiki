## Main Systems
- [Rarities](github.com/RealDarkStudios/rdslib/wiki/rarities)
- [Custom Furnaces](github.com/RealDarkStudios/rdslib/wiki/custom_furnaces)

## Adding RDSLib as a dependency

With the release of vX.0.3.0, there is now a [maven](https://maven.digitalunderworlds.com/#/).

To use the maven, add
```java
    maven {
        name = "Digitalunderworlds"
        url = "https://maven.digitalunderworlds.com/releases"
    }
    // For SNAPSHOT releases, such as v4.0.3.0-SNAPSHOT-rc3
    maven {
        name = "Digitalunderworlds Snapshots"
        url = "https://maven.digitalunderworlds.com/snapshots"
    }
```
to your `repositories` block.

Then you can implement `"net.realdarkstudios:rdslib:${rdslib_ver}"` in your `dependencies` block

