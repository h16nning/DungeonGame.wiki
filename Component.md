## Was sind Components?
Components sind kleine Unterprogramme, die jedem GameObject hinzugefügt werden und Aufgaben übernehmen. GameObjects selbst werden also nur von hinzugefügten Components gesteuert. So kann einem Gegner zum Beispiel eine Component hinzugefügt werden, die den Player verfolgt oder eine Component, die den Lebenszustand kontrolliert. Components sollten dabei immer nur kleine Aufgabenbereiche abdecken und sich nach möglich mit anderen Components kombinieren lassen.

## Wie nutzt man Components?
Components sind wie gesagt immer einem GameObject hinzugefügt. Diese werden üblicherweise über eine Blueprint einer Instanz dieses Blueprints hinzugefügt. In Außnahmefällen kann aber auch ein Component im Code initialisiert werden und zur einem GameObject zur Laufzeit hinzugefügt werden: `gameObject.addComponent(new SomeUsefulComponent());`

*more to come*