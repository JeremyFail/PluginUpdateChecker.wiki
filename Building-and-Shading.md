# Building and shading

## Build this library

From the PluginUpdateChecker repository:

```bash
mvn clean package
```

The JAR is `target/plugin-update-checker-<version>.jar`.

To install into your local Maven repository so other projects resolve it by coordinates:

```bash
mvn clean install
```

You can also use `mvn install:install-file` with the built JAR, or publish to Nexus / GitHub Packages.

## Depend on the library from your plugin

In your plugin’s `pom.xml` (adjust `version` to match this project):

```xml
<dependency>
    <groupId>com.failprooftech</groupId>
    <artifactId>plugin-update-checker</artifactId>
    <version>1.0.0</version>
</dependency>
```

If you only drop the JAR into `libs/`, you still need to **shade** it into your plugin artifact; a normal Maven dependency is easier to manage.

## Shade and relocate (Maven Shade Plugin)

Produce one fat JAR (or otherwise bundle this library) and **relocate** the package so two plugins on the same server do not load duplicate classes under the same name.

Example (plugin versions are examples — use current releases):

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.5.1</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>shade</goal>
            </goals>
            <configuration>
                <createDependencyReducedPom>false</createDependencyReducedPom>
                <relocations>
                    <relocation>
                        <pattern>com.failprooftech.pluginupdatechecker</pattern>
                        <shadedPattern>your.plugin.lib.updatechecker</shadedPattern>
                    </relocation>
                    <relocation>
                        <pattern>com.google.gson</pattern>
                        <shadedPattern>your.plugin.lib.gson</shadedPattern>
                    </relocation>
                    <relocation>
                        <pattern>org.apache.maven.artifact</pattern>
                        <shadedPattern>your.plugin.lib.maven.artifact</shadedPattern>
                    </relocation>
                </relocations>
                <filters>
                    <filter>
                        <artifact>*:*</artifact>
                        <excludes>
                            <exclude>META-INF/MANIFEST.MF</exclude>
                        </excludes>
                    </filter>
                </filters>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Replace `your.plugin.lib.updatechecker` (and the other shaded patterns) with a prefix **unique to your plugin** (for example `com.myname.myplugin.lib.updatechecker`).

After shading, **import the relocated package** in your Java sources. The library logs a one-time warning if classes remain in the default `com.failprooftech.pluginupdatechecker` package (meaning relocation was skipped).

## Spigot API stays `provided`

Do **not** shade `spigot-api` into your plugin JAR. Keep it `provided` on the server. Embed this library and, if needed, its small transitive pieces (`gson`, `maven-artifact`) via shade.
