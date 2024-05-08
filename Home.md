Welcome to the VCommandParser wiki!

## Adding VCommandParser as a maven dependency

Paste this into your `pom.xml` at the appropriate location:
```xml
<repositories>
    <repository>
        <id>vihncraft</id>
        <url>https://repo.vihncraft.com/repository/maven-releases/</url>
    </repository>
</repositories>
```
```xml
<dependencies>
    <dependency>
        <groupId>com.vihncraft.libs</groupId>
        <artifactId>VCommandParser</artifactId>
        <version>1.0.1</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```
Your `pom.xml` likely already has the `repositories` and `dependencies` tags, so make sure not to duplicate them!