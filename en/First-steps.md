# For Scala
## Creating menu instance

Menu represents unique for every player, therefore   instance of own menu has type ```Player=>Menu```(or MenuFactory, if you use java).
It function will be create new mene or take existing menu from buffer.
```scala
val menu:Player=>Menu = Menu.applyOrCreate(
	new Menu(_,_, name = "First steps", height = 3)
)
```

In next we try open menu.
```scala
menu(player).open()
```

![First menu](https://github.com/EvgexaCraft/DynamicInventoryMenu/wiki/First-steps-1.png)

Now own menu look empty. Just add some items!

Elements that represent item in inventory of menu are called menu-items.
Simplest case of menu-item is a Decoration.
```scala
import hohserg.inventorymenu.menu.menuitems.ImplicitUtils._
val menu:Player=>Menu = Menu.applyOrCreate(
	new Menu(_,_, name = "First steps", height = 3)
		+=Decoration(x=4, y=1, new ItemStack(Material.APPLE))
)
```
In fact, третий  argument of Decoration is a DataSource. It is common trait, which allow to make any item behavior.
But we do import content of ImplicitUtils for have simple way to add static apple item to menu: use ConstSource through implicits.
You'll become familiar with DataSource closer in the next articles.


# For Java
## Creating menu instance

Menu represents unique for every player, therefore   instance of own menu has type ```MenuFactory``` or ```Function<Player,Menu>```
```java
MenuFactory menu = Menu.applyOrCreate(Menu.apply(      "First steps",        3);
                                               // name=              height=   
```

In next we try open menu
```java
menu.apply(player).open();
```