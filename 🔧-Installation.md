### Installation with maven

First, add Worm's repository into `pom.xml`:

```xml
<repositories>
    ...
    <repository>
        <id>worm</id>
        <url>https://repo.gump.dev/snapshots/</url>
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
        <version>1.0-SNAPSHOT</version>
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
        url = 'https://repo.gump.dev/snapshots/'
    }
}
```

Then, add Worm's dependency too:

```
    dependencies {
        ...
        compile 'dev.gump:worm:1.0-SNAPSHOT'
    }
```

(i don't know if this is right, i don't use Gradle :P)
