# Welcome to the RDSLib wiki!
Here you can view most of the systems in RDSLib, from Rarities to ArmorEffectItem



## Main Systems (for 0.2.2):
### [Rarities](rarities)
### [Armor Effects](armor-effects)
### [Custom Furnace](custom-furnace)

## How to add RDSLib as a dependency:

First, add CurseMaven to your repositories block:
```gradle
repositores {
    maven {
        url "https://cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }
}
```

Then, add the implementation to your dependencies block:
```gradle
implementation fg.deobf("curse.maven:rdslib-880829:${rdslib_version_id}")
```

And make sure you have a rdslib_version_id in your gradle.properties:
```properties
rdslib_version_id = 4609659
# this is for 1.20.X-0.2.2, you can find the file id in the URL of the file you want
```