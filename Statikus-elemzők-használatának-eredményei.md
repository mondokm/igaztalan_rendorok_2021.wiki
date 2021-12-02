## Statikus elemzők

A [Biztonsági tesztelés](https://github.com/mondokm/igaztalan_rendorok_2021/wiki/Biztons%C3%A1gi-tesztel%C3%A9s) oldalon specifikált módon a SonarQube és a Detekt statikus elemzők segítségével vizsgáltuk meg a programot, hogy talál-e olyan hibát, amelyeket érdemes kijavítani, esetleg egyéb veszélyeket rejtenek magukban.

## SonarQube

A SonarQube statikus elemző lefuttatása után az alábbi eredményt kaptuk

![](https://i.imgur.com/bePDJxb.jpg)

Mivel nincsenek automatikusan lefutó tesztjeink, amelyek a program futtatható részét vizsgálnák, ezért 0% coverage-t kapunk. A kódban nem talált duplikációt a SonarQube, ezért arra is 0%-ot ad.

Ami lényegesebb, hogy kaptunk 7 Code Smellt. Ezek a következők voltak.

![](https://i.imgur.com/e4mqDay.jpg)

Láthatóan nem hibákat talált, hanem csak néhány nem használt importot, amelyet az IntelliJ egyébként is figyelmen kívül hagyna futtatásnál, de javítottuk őket és miután újra lefutttattuk a statikus elemzőt, ezt a választ kaptuk:

![](https://i.imgur.com/c6Xj27B.jpg)

## Detekt

A SonarQube után a Detekt nevű statikus elemzőt is futtattuk a backend programunkon, ami egy gyakran használt statikus elemző Kotlin nyelven írt programok elemzésére. A futtatás után a következő hibákat kaptuk

![](https://i.imgur.com/DwvJNdu.jpg)

Ahogy látható ezek nagy része könnyen javítható NewLineAtEndOfFile észrevétel volt, vagyis, hogy a fájljaink végéről hiányzott egy üres sor. Ezt gyorsan orvosolva jobban látszott a többi hiba:

![](https://i.imgur.com/C4urUse.jpg)

A WildcardImport-ok a "package.*" típusú importokra hívták fel a figyelmünket, melyek közül azonban egyedül a Configuration.kt fájlban levőt javítottuk, a többi esetben az ilyen típusú importok vagy az org.springframework, vagy a saját programunk mappáiból lettek importálva. Ezeket a mappákat megbízhatónak tekintjük, tehát nem pontosítottuk az importokat.

A többi hiba False Positive, tehát valójában nem okozatnak gondot pl. a ReturnCount rövid függvények esetén került detektálásra, vagyis a több return metódus nem okoz bonyolultságot, sőt azon függvényekben szükségesek is a hibakezelés szempontjából.

## SwiftLint

A frontend részen a SwiftLint nevű statikus elemzőt használtuk, ami egy gyakran használt statikus elemző Kotlin nyelven írt programok elemzésére, és real time ad visszajelzést. Az általa jelzett hibákat a kód írása során javítottuk, így ezeket nem hagytuk benne a kódban.