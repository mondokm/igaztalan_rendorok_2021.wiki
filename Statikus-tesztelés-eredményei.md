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