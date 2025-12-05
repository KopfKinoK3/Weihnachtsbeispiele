# Interaktiver AR-Weihnachtsgruss 2021

![So sah es damals in AR aus](./K3_Xmas.png)

Diese USDZ wurde produziert mit folgenden Tools:

+ Blender zum Export der Assets
+ Reality Composer 1.x (wird nicht mehr unterstützt) für die Interaktionen
+ VSCode zum Editieren von USD
+ `usdtool`s (die aktuell auf macOS vorinstalliert sind) 

## Try it

Hier kann man es ausprobieren (auf einem iOS Gerät mit Safari öffnen):

<a rel="ar" href="./K3_Xmas_german.usdz">
    <img src="./K3_Xmas_german_preview.png">
</a>

**HINWEIS:** Leider hat bereits im Jahre 2021 AR Quick Look nicht zuverlässig auf Tap-Events reagiert.
Die Situation ist offenbar mit dem aktuellen AR Quick Look in iOS 18.7 und 26.x noch schlimmer geworden.
Das damalige Konzept sah vor, dass potentiell jedes Mesh einen Tap-Trigger auslösen konnte.
Leider hat das dazu geführt, dass die Bounding-Box benachbarter und grösserer Oberflächen getriggert wurde, obwohl diese nicht wussten wie sie reagieren sollten.

Dieses Verhalten wurde mit dem **Reality Composer *Pro*** (2.x) geändert und ein Prim muss seitdem explizit mit der `InputTarget` Component anmelden, dass es auf Tap reagiert und mit einer `Behavior` `OnTap` angeben, welche `Timeline` getriggert werden soll.

Wir empfehlen daher das neue Konzept mit dem **Reality Composer Pro** (2.x) zu verwenden.

*Weitere Beispiel-Projekte werden in Kürze in diesem Repository veröffentlicht.*


## Selbst Einblick nehmen

Um Einblick zu erhalten in die Arbeitsweise kann man entweder 

* eine alte Version von Xcode (aus dem Jahre 2022) installieren, um den *"alten"* **Reality Composer** auf einem Mac zu installieren, und damit den Folder `K3_Xmas_Config.rcproject` öffnen,

* oder die CLI tools `unzip` und `usdcat` verwenden.

    - das USDZ Archiv zu entpacken und 

    - die binäre .usdc Datei in eine lesbare .usda Textdatei zu konvertieren

```bash
unzip K3_Xmas_english.usdz -d K3_Xmas_english   # entpacken
cd K3_Xmas_english
usdcat -o 264FCAB7-2450-44E0-B8A3-A99FB18D0C5F.usda 264FCAB7-2450-44E0-B8A3-A99FB18D0C5F.usdc   # konvertieren
```

## Besonderheiten

Das damalige Konzept sah vor, dass grundsätzlich jedes Element das irgendeinmal sichtbar werden kann, in der Szene platziert wird.
Aber alles was zu Beginn nicht sichtbar ist, wird mit einer `Preliminary_Action` versteckt und erst später wieder angezeigt.

Hier ein Beispiel:

```usda
def Preliminary_Action "Action_1"
{
    rel affectedObjects = </Root/Scenes/OptionUIOFF/Children/KugelnMitUI/Children/KugelFarbUI/Children/PickerMaterialNameA2>
    double duration = 0
    token easeType = "inout"
    token info:id = "Visibility"
    token motionType = "none"
    double moveDistance = 1
    token style = "basic"
    token type = "hide"
}
```

Alle USD Prim Typen mit dem Suffix `Preliminary_` wurden von Apple speziell für den alten Reality Composer für den Einsatz auf iOS mit **AR Quick Look** implementiert.
Sie waren und sind auch heute keine offiziellen USD Prim Typen und werden von anderen USD Viewern nicht unterstützt.

Mittlerweile gibt es den **Reality Composer Pro** (2.x), der einige wenige dieser Schemas übernommen hat.
Andere und viele Neue wurden mit dem Suffix `RealityKit` explizit für den Einsatz in Apple's AR Realtime GameEngine/Framework RealityKit eingeführt.

Ein Schema möchte ich hier besonders hervorheben, da es zwar in RealityKit und AR Quick Look angezeigt wird, aber nicht über das UI des Reality Composer Pro (RCP) erzeugt werden kann:

Mit dem Schema `Preliminary_Text` kann man beim Laden der Szene 3D-Texte erzeugen lassen.
Der Vorteil - statt in einem 3D-Programm wie Blender Texte zu erzeugen und als speicher-hungrige Meshes zu exportieren, kann man solch ein kompaktes USD Prim mit einem Text-Editor anlegen:

```usda
def Preliminary_Text "Text" (
    prepend apiSchemas = ["MaterialBindingAPI"]
)
{
    string content = """Get closer to
beautify / configure
your tree

Made by visales.de"""
    float depth = 0.000484
    string[] font = ["Helvetica"]
    float height = 0.08172266
    token horizontalAlignment = "center"
    rel material:binding = <...path to your Material here ...>
    float pointSize = 28.346457
    token verticalAlignment = "middle"
    float width = 0.11856488
    token wrapMode = "flowing"
}
```
## Credits

- Idee und Umsetzung: Thomas Kumlehn (viSales GmbH, ehemals K3)