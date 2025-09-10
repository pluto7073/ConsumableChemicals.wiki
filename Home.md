Welcome to the ConsumableChemicals wiki!

# Getting Started

To add this library to your project, add the following to your gradle script:

`build.gradle`
```groovy
repositories {
    maven { url = "https://pluto-mod-maven.web.app/maven" }
}

dependencies {
    include(modImplementation("ml.pluto7073:chemicals:${minecraft_version}+${chemicals_version}"))
}
```

`gradle.properties`
```properties
chemicals_version=1.0.5
```

Up next: [Creating a Chemical Handler](Creating%20a%20Chemical%20Handler)