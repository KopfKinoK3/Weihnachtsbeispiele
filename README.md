# Interaktive AR-Weihnachtsgruesse

... der Firma viSales GmbH (ehemals Kreative Kommunikations-Konzepte)

| Tech Stack | Jahr/Year/Folder | Erläuterungen | Explanations |
|---------|-|-----|--------------|
| *old* Reality Composer | 2021 | <a href="./2021/README_de.md">Deutsch</a> | <a href="./2021/README_en.md">English</a> |
| *old* Reality Composer | 2022 | <a href="./2022/README_de.md">Deutsch</a> | <a href="./2022/README_en.md">English</a> |
| Reality Composer Pro <br/> variantSets | 2024 | <a href="./2024/README_de.md">Deutsch</a> | <a href="./2024/README_en.md">English</a> |
| Reality Composer Pro | 2025 | kommt bald | coming soon |

## Vorschau von USD Dateien auf macOS

macOS bietet verschiedene Preview-Möglichkeiten für USD (usdc, usda) Dateien und USDZ (.usdz) Archiven:

- Im Finder kann man mit [Leerraste] .usdz Archive mit **RealityKit** laden lassen, das Interaktionen sowie Timelines und neue Render-Techniken und Textur-Formate (.avif) unterstützt. 
- Mit einem Doppelklick oder Rechtsklick > Öffnen mit > Vorschau.app wird leider das alte Framework **SceneKit** verwendet, das viele Neuerungen nicht unterstützt!
- Im Finder bewirkt [Leertaste] auf .usdc und .usda Dateien, dass ebenfalls das veraltete **SceneKit** die Datei rendert.

Aktuell können zwar USDZ Archive in Dokumente der Apple Anwendungen **Keynote, Pages und Numbers** eingebettet werden, aber auch diese verwenden dafür derzeit **SceneKit** (also nicht die neuesten Möglichkeiten).
