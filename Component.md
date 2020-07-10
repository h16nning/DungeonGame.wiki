## Was sind Components?
Components sind kleine Skripte, die jedem GameObject hinzugefügt werden und Aufgaben übernehmen. GameObjects selbst werden also nur von hinzugefügten Components gesteuert. So kann einem Gegner zum Beispiel eine Component hinzugefügt werden, die den Spieler verfolgt oder eine Component, die den Lebenszustand kontrolliert. Components sollten dabei immer nur kleine Aufgabenbereiche abdecken und sich nach möglich mit anderen Components kombinieren lassen.

## Wie nutzt man Components?
Components sind wie gesagt immer einem GameObject hinzugefügt. Diese werden üblicherweise über einen Blueprint einer Instanz dieses Blueprints hinzugefügt. In Außnahmefällen kann aber auch eine Component im Code initialisiert werden und zur einem GameObject zur Laufzeit hinzugefügt werden: `gameObject.addComponent(new SomeUsefulComponent());`. Eine genauere Dokumentation zu den einzelnen Components findet sich  [hier](https://github.com/Henning16/DungeonGame/wiki/Component-Dokumentation).

## Eine eigenen Component schreiben
Alle Components erben von der Klasse `Component`. Um eine neue Component zu erstellen ist es also zunächst nur notwendig eine Klasse zu erstellen, die von `Component` erbt. Zusätzlich muss zur korrekten Funktionsweise die Methode `copy()` implementiert werden:

```java
public class ExampleComponent extends Component {

    @Override
    public Component copy() {
        return null;
    }

}
```
Diese Methode wird, wie der Name schon suggeriert, dazu genutzt, um Kopien der Component anzufertigen. Dies ist essentiell wichtig für die korrekte Funktionsweise der Component, weil bei jedem erstellen eines neuen GameObjects aus einem Blueprint eine Kopie dieser Component erstellt wird. Für das Verständnis von Components ist nicht wichtig, es ist nur wichtig, dass Methode eine neue Kopie dieser Component zurückgeben muss. Damit wäre das einfachste Beispiel einer `copy()`-Methode in diesem Fall:
```java
@Override
public ExampleComponent copy() {
    return new ExampleComponent();
}
```
Es wird also einfache eine neue Component zurückgegeben. Das funktioniert in diesem Fall, weil es keine Attribute gibt, die übergeben werden sollen. Gibt es aber ein Attribut, wie im folgenden Fall, muss dieses entsprechend vor dem Zurückgeben der Kopie auch dieser zugewiesen werden (die Kopie wird hierfür in der Variable `c` zwischengespeichert):
```java
public class ExampleComponent extends Component {

    private int value = 5;

    @Override
    public ExampleComponent copy() {
        ExampleComponent c = new ExampleComponent();
        c.value = value;
        return c;
    }

}
```
Beim Kopieren von Klassen und anderen Referenztypen ist zusätzlich darauf zu achten, dass diese (z.B. mit einem Copy-Konstruktor oder mit einer clone()-Methode etc.) auch wirklich kopiert werden und nicht nur die Referenz auf das Objekt (z.B. bei `Vector2`).

Sollen Variablen nicht mit Übertragen (und damit nicht gespeichert oder aus einem Blueprint ausgelesen) werden, sollten sie in der `copy()`-Methode nicht aufgenommen werden und zudem mit dem Modifier `transient` markiert werden:
```java
public class ExampleComponent extends Component {

    private int value = 5;
    private transient int dontCopyMe = 1;

    @Override
    public ExampleComponent copy() {
        ExampleComponent c = new ExampleComponent();
        c.value = value;
        return c;
    }

}
```

Dieses Verhalten kann z.B. für Konstanten nützlich sein, die bei allen GameObjects gleich sein sollen und nicht gespeichert werden, oder bei Werten, die eben erst nach dem Zuweisen zum GameObject festgelegt werden sollen (etwa eine Texture, die bei jedem GameObject zufällig neu gewählt werden soll).

Nun können mithilfe der Component Änderungen am GameObject vorgenommen werden. Die Attribut `gameObject` verweist dabei auf das GameObject, dem diese Component zugeordnet ist. Um regelmäßige Änderungen / Überprüfungen vorzunehmen muss die Methode `tick(float delta)` überschrieben werden, die jeden Tick aufgerufen wird. Außerdem kann die Methode `render(SpriteBatch batch)` überschrieben werden, die bei jedem Render-Vorgang aufgerufen wird und zum Zeichnen zusätzlicher Details genutzt werden sollte.

*more to come*