# Getting Started

## Installation

To start using The New Menu Library in your project, follow these installation steps:

1. Add The New Menu Library to your project's dependencies.

The New Menu Library uses maven for dependency management.

Repository:
```XML
<repository>
    <id>codemc-releases</id>
    <url>https://repo.codemc.io/repository/maven-public/</url>
</repository>
```

Core Dependency:
```XML
<dependency>
    <groupId>net.tnemc</groupId>
    <artifactId>TNML-CORE</artifactId>
    <version>1.5.0.0-SNAPSHOT-1</version>
    <scope>compile</scope>
</dependency>
```

Bukkit Dependency:
```XML
<dependency>
    <groupId>net.tnemc</groupId>
    <artifactId>TNML-Bukkit</artifactId>
    <version>1.5.0.0-SNAPSHOT-1</version>
    <scope>compile</scope>
</dependency>
```

Folia Dependency:
```XML
<dependency>
    <groupId>net.tnemc</groupId>
    <artifactId>TNML-Folia</artifactId>
    <version>1.5.0.0-SNAPSHOT-1</version>
    <scope>compile</scope>
</dependency>
```

Sponge API Version 7 Dependency:

```XML
<dependency>
    <groupId>net.tnemc</groupId>
    <artifactId>TNML-Sponge-API-7</artifactId>
    <version>1.5.0.0-SNAPSHOT-1</version>
    <scope>compile</scope>
</dependency>
```

Sponge API Version 8+ Dependency:

*Currently not supported because lack of documentation on Sponge's End*

```XML
<dependency>
    <groupId>net.tnemc</groupId>
    <artifactId>TNML-Sponge-API-8</artifactId>
    <version>1.5.0.0-SNAPSHOT-1</version>
    <scope>compile</scope>
</dependency>
```

2. Make sure to include the library in your plugin's dependencies.

## Example Usage

Here's a simple example using `MenuBuilder` to create a basic menu:

```java
import net.tnemc.menu.core.Menu;
import net.tnemc.menu.core.Page;
import net.tnemc.menu.core.icon.Icon;
import net.tnemc.menu.core.builders.MenuBuilder;
import net.tnemc.menu.core.utils.SlotPos;

public class MyPluginMenu {

    public void createMenu() {
        // Creating a simple menu with MenuBuilder
        Menu menu = new MenuBuilder()
                .withName("exampleMenu")
                .withTitle("Example Menu")
                .withRows(3)
                .withPage(
                        new Page(1)
                                .withIcon(
                                        new IconBuilder()
                                                .withItemStack("Item 1", "DIAMOND", 1)
                                                .withSlot(new SlotPos(1, 1))
                                                .build()
                                )
                                .withIcon(
                                        new IconBuilder()
                                                .withItemStack("Item 2", "GOLD_INGOT", 1)
                                                .withSlot(new SlotPos(2, 2))
                                                .build()
                                )
                                .build()
                )
                .build();

        // Register the menu with MenuManager
        MenuManager.instance().addMenu(menu);
    }
}
```

This example demonstrates creating a simple menu with two pages, each containing icons with different items.