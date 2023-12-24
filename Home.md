# The New Menu Library

Welcome to the documentation for The New Menu Library! This library provides a powerful and flexible framework for creating graphical user interfaces (GUIs) in Minecraft plugins. Whether you want to create custom menus for Folia, Spigot, Paper or Sponge, this library is for you!

## Table of Contents

1. [Overview](#overview)
2. [Getting Started](https://github.com/TheNewEconomy/TNML/wiki/Getting-Started)
    - [Installation](https://github.com/TheNewEconomy/TNML/wiki/Getting-Started#installation)
    - [Example Usage](https://github.com/TheNewEconomy/TNML/wiki/Getting-Started#example-usage)
3. [Features](https://github.com/TheNewEconomy/TNML/wiki/Features#overview)
4. [Structure](https://github.com/TheNewEconomy/TNML/wiki/Structure)
    - [Introduction](https://github.com/TheNewEconomy/TNML/wiki/Structure#tnml-structure)
    - [Menu Class](https://github.com/TheNewEconomy/TNML/wiki/Structure#menu-class)
        - [Key Features](https://github.com/TheNewEconomy/TNML/wiki/Structure#key-features)
    - [Page Class](https://github.com/TheNewEconomy/TNML/wiki/Structure#page-class)
        - [Key Features](https://github.com/TheNewEconomy/TNML/wiki/Structure#key-features-1)
    - [Icon Class](https://github.com/TheNewEconomy/TNML/wiki/Structure#icon-class)
        - [Key Features](https://github.com/TheNewEconomy/TNML/wiki/Structure#key-features-2)
    - [StateIcon Class](https://github.com/TheNewEconomy/TNML/wiki/Structure#stateicon-class)
        - [Key Features](https://github.com/TheNewEconomy/TNML/wiki/Structure#key-features-3)
    - [IconBuilder Class](https://github.com/TheNewEconomy/TNML/wiki/Structure#iconbuilder-class)
        - [Key Methods](https://github.com/TheNewEconomy/TNML/wiki/Structure#key-methods)
    - [MenuBuilder Class](https://github.com/TheNewEconomy/TNML/wiki/Structure#menubuilder-class)
        - [Key Methods](https://github.com/TheNewEconomy/TNML/wiki/Structure#key-methods-1)
    - [PageBuilder Class](https://github.com/TheNewEconomy/TNML/wiki/Structure#pagebuilder-class)
        - [Key Methods](https://github.com/TheNewEconomy/TNML/wiki/Structure#key-methods-2)
    - [Useful Classes](https://github.com/TheNewEconomy/TNML/wiki/Structure#useful-classes)
        - [Constraint Interface](https://github.com/TheNewEconomy/TNML/wiki/Structure#constraint-interface)
            - [ICON_PERMISSION](https://github.com/TheNewEconomy/TNML/wiki/Structure#ICON_PERMISSION)
            - [ICON_MESSAGE](https://github.com/TheNewEconomy/TNML/wiki/Structure#ICON_MESSAGE)
        - [IconAction Class](https://github.com/TheNewEconomy/TNML/wiki/Structure#iconaction-class)
            - [ChatAction](https://github.com/TheNewEconomy/TNML/wiki/Structure#ChatAction)
            - [DataAction](https://github.com/TheNewEconomy/TNML/wiki/Structure#DataAction)
            - [RunnableAction](https://github.com/TheNewEconomy/TNML/wiki/Structure#RunnableAction)
            - [SwitchMenuAction](https://github.com/TheNewEconomy/TNML/wiki/Structure#SwitchMenuAction)
            - [SwitchPageAction](https://github.com/TheNewEconomy/TNML/wiki/Structure#SwitchPageAction)
    - [Conclusion](https://github.com/TheNewEconomy/TNML/wiki/Structure#conclusion)
5. [Contributing](https://github.com/TheNewEconomy/TNML/wiki/Contributing)
6. [License](#license)

## Overview

The New Menu Library is designed to simplify the process of creating interactive menus and UIs in Minecraft plugins. It provides a clean and intuitive API for constructing menus, defining icons, and handling player interactions. Whether you're a seasoned developer or new to plugin development, this library aims to enhance the user experience by making menu creation easy and enjoyable.

## Documentation

### Menu

The `Menu` class represents a menu in the library. It provides methods for adding pages, handling player interactions, and more.

### Icon

The `Icon` class represents an icon in a menu. Icons can have actions, constraints, and dynamic item providers.

### MenuBuilder

The `MenuBuilder` class is a builder for creating instances of the `Menu` class. It provides methods for setting menu properties and adding pages.

### IconBuilder

The `IconBuilder` class is a builder for creating instances of the `Icon` class. It provides methods for setting icon properties, adding actions, and applying constraints.

For detailed documentation and usage examples, refer to the specific class documentation.

## License

This library is licensed under the GNU Affero General Public License (AGPL-3.0). See the [LICENSE](https://github.com/TheNewEconomy/TNML/blob/main/license.md) file for details.