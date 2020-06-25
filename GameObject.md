## Was sind GameObjects?
Alle Objekte, also z.B. der Spieler, Gegner, Items, Lichter, Wände etc. sind GameObjects. GameObjects sind also einer der grundlegenden Bausteine des Spiels. Es sollte dabei keine Klassen geben die von `GameObject` erben (noch gibt es welche, aber daran wird gearbeitet). Die Klasse `GameObject` implementiert auch keine konkrete Logik. Dafür hat jedes GameObject eine Liste an sogenannten Components, die ihm entweder per Blueprint (Link später hier) oder in Außnahmefällen auch im Code hinzugefügt werden.
Es gibt also nicht die Klasse `Player` die von `GameObject` erbt, sondern es wird zur Laufzeit ein GameObject auf Grundlage des Blueprints (z.B. eben `player.bpt`) definiert.

## Ein GameObject erstellen
Um ein GameObject zu erstellen, muss zunächst ein [Blueprint](https://github.com/Henning16/DungeonGame/wiki/Blueprint)-Objekt angegeben werden, von dem das GameObject erstellt werden soll. Diese sind alle in `Assets.blueprints.[...]` gespeichert, also z.B. `Assets.blueprints.PLAYER`. Der zweite Parameter ist die GameStage. Soll also ein GameObject in der Klasse `GameStage` selbst initialisiert werden, so wäre folgendes möglich:
```java
new GameObject(Assets.blueprints.PLAYER, this);
```

*more to come*