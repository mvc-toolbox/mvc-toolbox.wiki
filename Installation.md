# Stable version

Add the following dependencies to your `pom.xml`:

```xml
<dependency>
  <groupId>de.chkal.mvc-toolbox</groupId>
  <artifactId>mvc-toolbox-core</artifactId>
  <version>0.3</version>
</dependency>
<dependency>
  <groupId>de.chkal.mvc-toolbox</groupId>
  <artifactId>mvc-toolbox-jsp</artifactId>
  <version>0.3</version>
</dependency>
```

That's all! :)

# Latest snapshots

```xml
<dependency>
  <groupId>de.chkal.mvc-toolbox</groupId>
  <artifactId>mvc-toolbox-core</artifactId>
  <version>0.4-SNAPSHOT</version>
</dependency>
<dependency>
  <groupId>de.chkal.mvc-toolbox</groupId>
  <artifactId>mvc-toolbox-jsp</artifactId>
  <version>0.4-SNAPSHOT</version>
</dependency>
```

You will also have to add the [Sonatype OSS Repository](https://oss.sonatype.org/)
to your `pom.xml` to get the snapshots:

```xml
<repositories>
  <repository>
    <id>sonatype-oss-snapshots</id>
    <url>https://oss.sonatype.org/content/repositories/snapshots</url>
    <releases>
      <enabled>false</enabled>
    </releases>
    <snapshots>
      <enabled>true</enabled>
    </snapshots>
  </repository>
</repositories>
```
