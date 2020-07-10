## Liste aller Komponenten



### `AttackPlayerComponent`

Diese Komponente sorgt dafür, wenn sie einem Game - Objekt hinzugefügt wird, dass dieses den Spieler angreift, wenn er sich in einer bestimmten Reichweite befindet. Achtung: Diese Komponente enthält noch fest einprogrammierte Werte, wie die Distanz und wird daher in der Zukunft entweder grundlegend verändert oder durch eine andere ersetzt.

**Benötigte Components:** keine

**Parameter:** keine



### `BodyComponent`

**Benötigte Components:** keine

**Parameter:**

| Name            | Typ                                                       | Standard-Wert                                                | Beschreibung                                                 |
| --------------- | --------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `bodyType`      | `BodyType` (`DynamicBody`, `StaticBody`, `KinematicBody`) | `DynamicBody`                                                | Der Typ des Körpers, wie er [hier](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/physics/box2d/BodyDef.BodyType.html) beschrieben wird. |
| `density`       | `number`                                                  | `1`                                                          | Die Dichte des Körpers, also die Masse pro Größe der Körpers. |
| `linearDamping` | `number`                                                  | `10`                                                         | Die Stärke mit der Körper konstant verlangsamt wird, sozusagen die *Reibung*. |
| `fixedRotation` | `boolean`                                                 | `true`                                                       | Ob der Körper durch Kräfte gedreht werden kann. Note: Dieses Feature wurde noch nicht implementiert und wird in der Zukunft evtl. auch wieder entfernt. |
| `collisionBox`  | `CollisionBox`                                            | `{ "position": {"x": 0, "y": 0}, "dimension": "x": 16, "y": 16} } | Die Kollisionsbox, dessen Größe und Verschiebung von der Mitte aus in Pixeln angegeben sind. |



### `FollowPlayerComponent`

Das Game - Objekt, dem diese Komponente hinzugefügt wird, bewegt sich in Richtung des Spielers, wenn es sich in der angegeben Distanz befindet, sonst läuft es zufällig umher. Achtung: Diese Komponente wird u. U. in eine generischere Komponente abgeändert, wo jedes beliebige Game - Objekt als Ziel definiert werden kann und wird sich daher in der Zukunft verändern.

**Benötigte Components:** `MovementComponent`

**Parameter:**

| Name             | Typ      | Standard-Wert | Beschreibung                                                 |
| ---------------- | -------- | ------------- | ------------------------------------------------------------ |
| `followDistance` | `number` | `3`           | Die maximale Distanz in Metern zwischen dem Spieler und der GameObject, bei dem das GameObject dem Spieler folgen kann. Sonst ist das GameObject in einen Modus, in dem es zufällig umherläuft. |



### `HealthComponent`

Diese Komponente gibt dem Game - Objekt eine Lebensverwaltung. Wenn `health` auf 0 sinkt, wird es aus der Stage entfernt. Es wird dafür die Methode `dealDamage(int, float)` bereitgestellt. In Zukunft kommen weitere Methoden zum Regenerieren hinzu.

**Benötigte Components:** `ModifyDimensionComponent`

**Parameter:**

| Name        | Typ      | Standard-Wert | Beschreibung                                                 |
| ----------- | -------- | ------------- | ------------------------------------------------------------ |
| `health`    | `number` | `-1`          | Der momentane Gesundheitszustand des GameObjects, wenn dieser bei `-1` liegt, wird er zu Beginn auf den Wert von `maxHealth` gesetzt. |
| `maxHealth` | `number` | `100`         | Die maximale Anzahl an Gesundheit, die das GameObject erhalten kann. |



### `Indexed2TextureComponent`

Diese Komponente verwaltet die Textur des Game - Objekts, in dem es diese aus einem zwei - dimensionalem Array auswählt und wenn benötigt auch entsprechende Texturen abspielt.

**Benötigte Components:** keine

**Parameter:**

| Name             | Typ       | Standard-Wert | Beschreibung                                                 |
| ---------------- | --------- | ------------- | ------------------------------------------------------------ |
| `textureSetName` | `string`  | `ERROR`       | Der Name des Textur - Array, wie es in `Assets.textures` zu finden ist. `IMAGE` verweist also auf das *zweidimensionale* Textur - Array (um genau zu sein `Animation<TextureRegion` - Array) `Assets.textures.IMAGE`. |
| `index`          | `int[]`   | `{0, 0}`      | Die Position der Textur (eigentlich der `Animation<TextureRegion>`) in dem Array. |
| `paused`         | `boolean` | `false`       | Ob die `Animation<TextureRegion>` wirklich nur ein einfaches Bild ist oder eine Animation ist die abgespielt werden soll. |



### `Indexed2TextureComponent`

Diese Komponente verwaltet die Textur des Game - Objekts, in dem es diese aus einem zwei - dimensionalem Array auswählt und wenn benötigt auch entsprechende Texturen abspielt.

**Benötigte Components:** keine

**Parameter:**

| Name             | Typ       | Standard-Wert | Beschreibung                                                 |
| ---------------- | --------- | ------------- | ------------------------------------------------------------ |
| `textureSetName` | `string`  | `ERROR`       | Der Name des Textur - Array, wie es in `Assets.textures` zu finden ist. `IMAGE` verweist also auf das *zweidimensionale* Textur - Array (um genau zu sein `Animation<TextureRegion` - Array) `Assets.textures.IMAGE`. |
| `index`          | `int[]`   | `{0, 0}`      | Die Position der Textur (eigentlich der `Animation<TextureRegion>`) in dem Array. |
| `paused`         | `boolean` | `false`       | Ob die `Animation<TextureRegion>` wirklich nur ein einfaches Bild ist oder eine Animation ist die abgespielt werden soll. |



### `Indexed2TextureComponent`

Diese Komponente verwaltet die Textur des Game - Objekts, in dem es diese aus einem zweidimensionalem Array auswählt und wenn benötigt auch entsprechende Texturen abspielt.

**Benötigte Components:** keine

**Parameter:**

| Name             | Typ       | Standard-Wert | Beschreibung                                                 |
| ---------------- | --------- | ------------- | ------------------------------------------------------------ |
| `textureSetName` | `string`  | `ERROR`       | Der Name des Textur - Array, wie es in `Assets.textures` zu finden ist. `IMAGE` verweist also auf das *zweidimensionale* Textur - Array (um genau zu sein `Animation<TextureRegion` - Array) `Assets.textures.IMAGE`. |
| `index`          | `int[]`   | `{0, 0}`      | Die Position der Textur (eigentlich der `Animation<TextureRegion>`) in dem Array. |
| `paused`         | `boolean` | `false`       | Ob die `Animation<TextureRegion>` wirklich nur ein einfaches Bild ist oder eine Animation ist die abgespielt werden soll. |



### `IndexedTextureComponent`

Diese Komponente verwaltet die Textur des Game - Objekts, in dem es diese aus einem eindimensionalem Array auswählt und wenn benötigt auch entsprechende Texturen abspielt.

**Benötigte Components:** keine

**Parameter:**

| Name             | Typ       | Standard-Wert | Beschreibung                                                 |
| ---------------- | --------- | ------------- | ------------------------------------------------------------ |
| `textureSetName` | `string`  | `ERROR`       | Der Name des Textur - Array, wie es in `Assets.textures` zu finden ist. `IMAGE` verweist also auf das *eindimensionale* Textur - Array (um genau zu sein `Animation<TextureRegion` - Array) `Assets.textures.IMAGE`. |
| `index`          | `int`     | `0`           | Die Position der Textur (eigentlich der `Animation<TextureRegion>`) in dem Array. |
| `paused`         | `boolean` | `false`       | Ob die `Animation<TextureRegion>` wirklich nur ein einfaches Bild ist oder eine Animation ist die abgespielt werden soll. |