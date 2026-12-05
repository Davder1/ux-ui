# 9. házi feladat – Komponensek és fejlesztői átadás

## Projekt: FoodLens

A feladat célja a FoodLens alkalmazás újrafelhasználható UI-komponenseinek kialakítása, azok variánsainak meghatározása, valamint egy mini design system létrehozása volt Figma segítségével.

A munka során a korábban elkészített képernyőkön használt elemek komponensekké alakultak, így biztosítható az alkalmazás vizuális egységessége és a későbbi módosítások egyszerűbb kezelése.

## 1. Komponensek létrehozása

A Figma-fájlban külön `Design system` oldal készült, amelyen az alkalmazás legfontosabb, újrafelhasználható komponensei találhatók.

**Létrehozott komponensek:**

- Gomb
- Keresőmező
- Termékkártya
- Összetevőkártya
- Tápértékadat-kártya

A komponensek az alkalmazás különböző képernyőin is felhasználásra kerültek.

## 2. Variánsok kialakítása

A komponensekhez a funkciójuknak megfelelő variánsok és állapotok készültek.

### Gomb

A gomb három típussal rendelkezik:

- Elsődleges
- Másodlagos
- Tiltott

Az elsődleges gombhoz további állapotok is készültek:

- Alap
- Fókusz
- Lenyomott

### Keresőmező

A keresőmező az alábbi állapotokat tartalmazza:

- Alap
- Fókusz
- Kitöltött
- Tiltott

### Összetevőkártya

Az összetevők értékelésének megfelelően három variáns készült:

- Kedvező
- Figyelmeztetés
- Kerülendő

A variánsok elsősorban a háttérszín és a vizuális megjelenés segítségével különböztetik meg az egyes értékelési kategóriákat.

A Termékkártya és a Tápértékadat-kártya önálló komponensként készült el.

## 3. Komponensek használati szabályai

A komponensek egységes használata érdekében meghatározásra kerültek a főbb alkalmazási szabályok.

- **Gomb:** műveletek indítására szolgál. Az elsődleges gomb a legfontosabb műveletet jelöli, a másodlagos kevésbé hangsúlyos, míg a tiltott állapot nem elérhető műveletet jelez.
- **Keresőmező:** termékek név szerinti keresésére használható. A fókusz állapot az aktív mezőt, a kitöltött állapot a megadott szöveget, a tiltott állapot pedig a nem szerkeszthető mezőt jelöli.
- **Termékkártya:** a termék nevét, márkáját, kiszerelését és értékelését jeleníti meg.
- **Összetevőkártya:** az összetevő nevét és rövid leírását mutatja be, miközben a három variáns segítségével különbözteti meg az értékelési kategóriákat.

## 4. Komponensek alkalmazása a képernyőkön

Az elkészített komponensek beillesztésre kerültek a korábban megtervezett alkalmazásképernyőkbe.

A komponensek felhasználásának célja az volt, hogy az azonos funkciójú elemek minden képernyőn egységes megjelenéssel rendelkezzenek.

A komponensek és variánsaik a `Design system` oldalon külön is áttekinthetők.

## 5. Fejlesztői átadás

A fejlesztői átadás előkészítéséhez a `03 – Termékadatlap` képernyő került kiválasztásra.

A képernyőn két annotáció készült:

- **Viselkedési annotáció:** a termékkép helyén megjelenő kép, valamint a termékadatok betöltésének működése került dokumentálásra.
- **Akadálymentességi annotáció:** az értékelés szöveges megjelenítésének fontossága került kiemelésre, hogy az információ ne kizárólag szín alapján legyen értelmezhető.

A képernyő ezt követően a Figma Dev Mode felületén `Ready for development` állapotúként lett megjelölve.

A fejlesztői nézetben ellenőrzésre kerültek a kijelölt elemekhez tartozó változók nevei is.

## 6. Összegzés

A feladat során elkészült a FoodLens alkalmazás mini design systemje, amely tartalmazza a legfontosabb újrafelhasználható komponenseket és azok variánsait.

A komponensek használati szabályainak meghatározásával egységesebbé vált az alkalmazás felülete. A fejlesztői átadás előkészítésével pedig a `03 – Termékadatlap` képernyő annotációkkal és fejlesztésre kész jelöléssel is kiegészült.

## 7. Figma link

https://www.figma.com/design/bAqRqEFKLJiSnopqW9xEyH/FoodLens-%E2%80%93-Mobile-App?node-id=0-1&t=sQF6EgUP7Jdx54Oh-1
