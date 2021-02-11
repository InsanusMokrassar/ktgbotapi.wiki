There are three projects:

* `TelegramBotAPI Core` - project with base for all working with Telegram Bot API
* `TelegramBotAPI API Extensions` - extension of `TelegramBotAPI` with functions for more comfortable work with Telegram Bot API
* `TelegramBotAPI Utils Extensions` - extension of `TelegramBotAPI` with functions for extending of different things like retrieving of updates
* `TelegramBotAPI Behaviour Builder` - subproject which allow you to use syntax like `buildBehaviour` and all related thimgs

| TelegramBotAPI | Examples |
|----------------|----------|
| Also, there is an aggregator-version `tgbotapi`, which will automatically include all projects above. It is most recommended version due to the fact that it is including all necessary tools around `TelegramBotAPI Core`, but it is optionally due to the possible restrictions on the result methods count (for android) or bundle size | You can find full examples info in [this repository](https://github.com/InsanusMokrassar/TelegramBotAPI-examples/). In this repository there full codes which are working in normal situation. Currently, there is only one exception when these examples could work incorrectly: you are living in the location where Telegram Bot API is unavailable. For solving this problem you can read [Proxy setup](proxy-setup) part |

### Notice about repository
  
To use this library, you will need to include `Maven Central` repository in your project

###### build.gradle

```groovy
mavenCentral()
```

###### pom.xml

```xml
<repository>
  <id>central</id>
  <name>mavenCentral</name>
  <url>https://repo1.maven.org/maven2</url>
</repository>
```

### TelegramBotAPI

As `tgbotapi_version` variable in next snippets will be used variable with next last published version:

[![Maven Central](https://maven-badges.herokuapp.com/maven-central/dev.inmo/tgbotapi.core/badge.svg)](https://maven-badges.herokuapp.com/maven-central/dev.inmo/tgbotapi)

###### build.gradle

```groovy
implementation "dev.inmo:tgbotapi:$tgbotapi_version"
```

###### pom.xml

```xml
<dependency>
    <groupId>dev.inmo</groupId>
    <artifactId>tgbotapi</artifactId>
    <version>${tgbotapi_version}</version>
</dependency>
```

### TelegramBotAPI Core

As `tgbotapi_version` variable in next snippets will be used variable with next last published version:

[![Maven Central](https://maven-badges.herokuapp.com/maven-central/dev.inmo/tgbotapi.core/badge.svg)](https://maven-badges.herokuapp.com/maven-central/dev.inmo/tgbotapi.core)

###### build.gradle

```groovy
implementation "dev.inmo:tgbotapi.core:$tgbotapi_version"
```

###### pom.xml

```xml
<dependency>
    <groupId>dev.inmo</groupId>
    <artifactId>tgbotapi.core</artifactId>
    <version>${tgbotapi_version}</version>
</dependency>
```

### TelegramBotAPI API Extensions

As `tgbotapi_version` variable in next snippets will be used variable with next last published version:

[![Maven Central](https://maven-badges.herokuapp.com/maven-central/dev.inmo/tgbotapi.core/badge.svg)](https://maven-badges.herokuapp.com/maven-central/dev.inmo/tgbotapi.extensions.api)

###### build.gradle

```groovy
implementation "dev.inmo:tgbotapi.extensions.api:$tgbotapi_version"
```


###### pom.xml

```xml
<dependency>
    <groupId>dev.inmo</groupId>
    <artifactId>tgbotapi.extensions.api</artifactId>
    <version>${tgbotapi_version}</version>
</dependency>
```

### TelegramBotAPI Utils Extensions

As `tgbotapi_version` variable in next snippets will be used variable with next last published version:

[![Maven Central](https://maven-badges.herokuapp.com/maven-central/dev.inmo/tgbotapi.core/badge.svg)](https://maven-badges.herokuapp.com/maven-central/dev.inmo/tgbotapi.extensions.utils)

###### build.gradle

```groovy
implementation "dev.inmo:tgbotapi.extensions.utils:$tgbotapi_version"
```


###### pom.xml

```xml
<dependency>
    <groupId>dev.inmo</groupId>
    <artifactId>tgbotapi.extensions.utils</artifactId>
    <version>${tgbotapi_version}</version>
</dependency>
```

### TelegramBotAPI Behaviour Builder

As `tgbotapi_version` variable in next snippets will be used variable with next last published version:

[![Maven Central](https://maven-badges.herokuapp.com/maven-central/dev.inmo/tgbotapi.core/badge.svg)](https://maven-badges.herokuapp.com/maven-central/dev.inmo/tgbotapi.extensions.behaviour_builder)

###### build.gradle

```groovy
implementation "dev.inmo:tgbotapi.extensions.behaviour_builder:$tgbotapi_version"
```

###### pom.xml

```xml
<dependency>
    <groupId>dev.inmo</groupId>
    <artifactId>tgbotapi.extensions.behaviour_builder</artifactId>
    <version>${tgbotapi_version}</version>
</dependency>
```

## Next steps

* [Proxy setup](proxy-setup)
* [First bot](first-bot)
