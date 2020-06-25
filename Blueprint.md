## Was sind Blueprints?

Blueprints können generell als Vorlagen für [GameObjects](https://github.com/Henning16/DungeonGame/wiki/GameObject) verstanden werden. Statt Klassen die von `GameObject` erben, gibt es Blueprints, also Vorlagen, die genauer spezifizieren, wie ein GameObject sich verhält / welche Eigenschaften es hat. Aus einem solchen Blueprint kann dann ein GameObject erstellt werden. Blueprints spezifizieren die Eigenschaften, neben einigen weiteren Attributen hauptsächlich über eine Sammlung von [Components](https://github.com/Henning16/DungeonGame/wiki/Component), die das Verhalten der GameObjects festlegen, die mit dem Blueprint erzeugt wurden.

Blueprints können zwar auch im Code geschrieben werden, das ist allerdings relativ umständlich und es empfiehlt sich daher die Blueprints in der JSON-Notation zu verfassen und unter `assets/blueprints` abzulegen. Diese können dann mit der Klasse `BlueprintLoader` ausgelesen werden. Es empfiehlt sich, dies in der Klasse `Blueprints` zu tun und diese dort zu speichern, damit sie von überall über `Assets.blueprints` zugänglich sind.

*more to come*