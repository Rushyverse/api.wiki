## Setup

You can find the artifact on [Jitpack](https://jitpack.io/#UniverseProject/data-service).
Use the version you prefer by following the tutorial on jitpack and replacing `{version}` bellow.

The newest version can be found [here: ![](https://jitpack.io/v/Rushyverse/api.svg)](https://jitpack.io/#Rushyverse/api)

### Gradle (groovy)

```groovy
repositories {
    maven {
        url "https://jitpack.io"
    }
}

dependencies {
    api("com.github.Rushyverse:api:{version}")
}
```

### Gradle (kotlin)

```kotlin
repositories {
    maven("https://jitpack.io")
}

dependencies {
    api("com.github.Rushyverse:api:{version}")
}
```

### Maven

```xml
<project>
    <repositories>
        <repository>
            <id>jitpack</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>com.github.Rushyverse</groupId>
            <artifactId>api</artifactId>
            <version>{version}</version>
        </dependency>
    </dependencies>
</project>
```
