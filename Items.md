#UsableItems

UsableItems are items that are not equipped, but can instead be used by the PC to achieve some effect. Each usable has a number of uses defined before the item gets destroyed – the number is considered infinite if it is negative.

UsableItem have a list of [Effects](https://github.com/mganzarcik/fabulae/wiki/Effects) associated which describe what happens when the usable is consumed. The [Effects](https://github.com/mganzarcik/fabulae/wiki/Effects) are executed all at the same time at the time of use. UsableItem also define the [target type](https://github.com/mganzarcik/fabulae/tree/master/core/src/mg/fishchicken/gamelogic/effects/targets) for their effects and a [projectile](https://github.com/mganzarcik/fabulae/wiki/Projectiles) that should be rendered (if any).

When using a UsableItem , the player has to define the user of the usable and the target of the usable. These can be the same GameObject. For example, when a PC drinks a potion, she is both the user and the target. If a PC throws a fire potion on a goblin, he is a user, while the goblin is the target.

UsableItem by default do not require any skill level to be used, however, the individual [Effects](https://github.com/mganzarcik/fabulae/wiki/Effects) might have different results based on skill levels of the user or target.

Examples:

https://github.com/mganzarcik/fabulae-showcase/blob/master/showcase/items/Apple.xml

https://github.com/mganzarcik/fabulae-showcase/blob/master/showcase/items/RodOfStopMotion.xml