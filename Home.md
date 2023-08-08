# Welcome to the RDSLib wiki!



## Main Systems
### [Rarities](rarities)
### [Armor Effects](armor-effects)
### [Custom Furnace](custom-furnace)

## Upcoming in 0.0.3.0:
### [Armor Trim Datagen (1.20)](armor-trim-datagen)

## How to add RDSLib as a dependency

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