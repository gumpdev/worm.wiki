### Installation with maven

First, add Worm's repository into `pom.xml`:

```xml
<repositories>
    ...
    <repository>
        <id>worm</id>
        <url>https://repo.gump.dev/releases</url>
    </repository>
</repositories>
```

Then, add Worm's dependency too:

```xml
<dependencies>
    ...
    <dependency>
        <groupId>dev.gump</groupId>
        <artifactId>worm</artifactId>
        <version>1.0</version>
        <scope>compile</scope>
    </dependency>
</dependencies>
```

<br>

### Installation with Gradle

First, add Worm's repository into `build.gradle`:

```
repositories {
    ...
    mavenCentral()
    maven {
        name = 'worm'
        url = 'https://repo.gump.dev/releases/'
    }
}
```

Then, add Worm's dependency too:

```
    dependencies {
        ...
        compile 'dev.gump:worm:1.0'
    }
```

(i don't know if this is right, i don't use Gradle :P)
