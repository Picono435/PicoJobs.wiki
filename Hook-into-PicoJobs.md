[versionImg]: https://jitpack.io/v/Picono435/PicoJobs.svg
[plugin-page]: https://jitpack.io/#Picono435/PicoJobs
[![versionImg]][plugin-page]

This page is about how to hook your plugin with PicoJobs. If you didn't know PicoJobs has it own API that allow you to make a lot of things that may help you creating your server or plugin. So let's start!

Please note, that the examples in this page are always for the lastest versions of PicoJobs API.

## First Steps
Before you can actually make use of PicoJobs API, you first have to import it into your project.

### Import using Maven
To import PicoJobs API using maven, just add the following code to your pom.xml.<br>
Replace `VERSION` with the version in the top of this page.
```xml
    <repositories>
        <repository>
            <id>jitpack.io</id>
            <url>https://jitpack.io</url>
        </repository>
    </repositories>
    <dependencies>
        <dependency>
            <groupId>com.github.picono435</groupId>
            <artifactId>PicoJobs</artifactId>
            <version>VERSION</version>
        </dependency>
    </dependencies>
```

### Import using Gradle
To import PicoJobs API using Gradle, just add the following code to your build.gradle.<br>
Replace `VERSION` with the version in the top of this page.
```gradle
repositories {
    maven {
        url = 'https://jitpack.io'
    }
}

dependencies {
    implementation 'com.github.picono435:PicoJobs:VERSION'
}
```

## Set PicoJobs as (soft)depend
Next step is to go to your plugin.yml and add PicoJobs as a depend or softdepend, depending (no pun intended) on if it is optional or not.

### Example Softdepend:
```yaml
name: ExamplePlugin
version: 1.0
author: author
main: com.example.plugin.exampleplugin

softdepend: [PicoJobs] # This is used, if your plugin works without PicoJobs.
```

### Example Depend:
```yaml
name: ExamplePlugin
version: 1.0
author: author
main: com.example.plugin.exampleplugin

depend: [PicoJobs] # This is used, if your plugin requires PicoJobs.
```

**Next page:** [Using the API](https://github.com/Picono435/PicoJobs/wiki/Using-The-API)

_PS: This page was inspired in PlaceholderAPI Wiki._