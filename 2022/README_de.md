# Weihnachtsgruss in AR

## Try it

Hier kann man es ausprobieren (auf einem iOS Gerät mit Safari öffnen):

<a rel="ar" href="./K3_Weihnachtskarte.usdz">
    <img src="./K3_Weihnachtskarte.png">
</a>

## Selbst Einblick nehmen

Um Einblick zu erhalten in die Arbeitsweise kann man entweder 

* eine alte Version von Xcode (aus dem Jahre 2022) installieren, um den *"alten"* **Reality Composer** auf einem Mac zu installieren, und damit den Folder `K3_Xmas_Config.rcproject` öffnen,

* oder die CLI tools `unzip` und `usdcat` verwenden.

    - das USDZ Archiv zu entpacken und 

    - die binäre .usdc Datei in eine lesbare .usda Textdatei zu konvertieren

```bash
unzip K3_Weihnachtskarte.usdz -d K3_Weihnachtskarte   # entpacken
cd K3_Weihnachtskarte
usdcat -o 6C8785AC-DA07-44D2-8E8C-FDE5E7DA5948.usda 6C8785AC-DA07-44D2-8E8C-FDE5E7DA5948.usdc   # konvertieren
```

## Besonderheiten

Ausser der Animation die beim Antippen des [START] Buttons beginnt, gibt es hier keine nennenswerten AR-Features hervorzuheben.

## Credits

- Idee: Gerhard Schröder (viSales GmbH, ehemals K3)
- 3D Modelling: Niklas Simoneit (viSales GmbH, ehemals K3)
- Umsetzung: Thomas Kumlehn (viSales GmbH, ehemals K3)