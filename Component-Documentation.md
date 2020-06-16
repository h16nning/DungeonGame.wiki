## Texture-Components

### TextureComponent
Diese Component fügt dem GameObject eine einfache oder animierte Textur hinzu.
**Benötigte Components**
N/A
**Parameter**
| Name      | Typ      | Beschreibung                                                 |
| --------- | -------- | ------------------------------------------------------------ |
| `texture` | `String` | Der Name der Variable unter `Assets.textures` der die gewünschte Textur enthält. Der Typ der Variable muss `Animation<TextureRegion>` sein. |
| `paused`  |`boolean` | Ob die Texture eine statische Textur oder eine Animation ist. |

### RandomTextureComponent
Diese Component fügt dem GameObject eine einfache oder animierte, zufällige Textur aus dem angegebenen Array hinzu.
**Benötigte Components**
N/A
**Parameter**
| Name      | Typ      | Beschreibung                                                 |
| --------- | -------- | ------------------------------------------------------------ |
| `textures` | `String` | Der Name der Variable unter `Assets.textures` der die gewünschten Texturen enthält. Der Typ der Variable muss `Animation<TextureRegion>[]` sein. |
| `paused`  |`boolean` | Ob die Texturen statisch oder eine Animation sind. |