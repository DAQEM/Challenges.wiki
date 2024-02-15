# Gradle setup
Do add Challenges to your Gradle project, I suggest using [CurseMaven](https://www.cursemaven.com/).

You can find the [available versions here](https://www.curseforge.com/minecraft/mc-mods/challenges/files).  
The file ids can be copied from the url. Example: [Challenges Forge 1.20.1 - 1.0](https://www.curseforge.com/minecraft/mc-mods/challenges/files/5078175)  
The source jars can be found under the [Additional Files](https://www.curseforge.com/minecraft/mc-mods/challenges/files/5078175/additional-files) tab.

## Architectury

`gradle.properties` :
```properties
# WARNING: This may not be the latest release!

challenges_fabric=5078173
challenges_fabric_sources=5078174
challenges_forge=5078175
```

`build.gradle` : 
```gradle
allprojects {
    repositories {
        maven {
            url "https://cursemaven.com"
            content {
                includeGroup "curse.maven"
            }
        }
    }
}
```
`common/build.gradle` :
```gradle
dependencies {
    modImplementation "curse.maven:challenges-931377:${project.challenges_fabric}-sources-${project.challenges_fabric_sources}"
}
```
`fabric/build.gradle` :
```gradle
dependencies {
    modImplementation "curse.maven:challenges-931377:${project.challenges_fabric}"
}
```
`forge/build.gradle` :
```gradle
dependencies {
    modImplementation "curse.maven:challenges-931377:${project.challenges_fabric}"
}
```

## Fabric
`gradle.properties` :
```properties
# WARNING: This may not be the latest release!

challenges_fabric=5078173
challenges_fabric_sources=5078174
```
`build.gradle` :
```gradle
repositories {
    maven {
        url "https://cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }
}

dependencies {
    modImplementation "curse.maven:challenges-931377:${project.challenges_fabric}-sources-${project.challenges_fabric_sources}"
}
```

## Forge
`gradle.properties` :
```properties
# WARNING: This may not be the latest release!

challenges_forge=5078175
challenges_forge_sources=5078176
```
`build.gradle` :
```gradle
repositories {
    maven {
        url "https://cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }
}

dependencies {
    modImplementation "curse.maven:challenges-931377:${project.challenges_forge}-sources-${project.challenges_forge_sources}"
}
```