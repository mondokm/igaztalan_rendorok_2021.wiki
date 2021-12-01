A dokumentációban bemutatjuk a Parser típusait, azok feladatait, valamint az általunk definiált metódusokat.


## Típusok

### `GifWriter`
Egy nyílt forráskódú GIF-készítő könyvtár, amit átírtuk C++20-ra, hogy kiküszöböljük a nyers pointerkezelést.
Az eredeti könyvtár elérhető a következő linken: https://github.com/charlietangora/gif-h

### `CaffParser`
Az osztály, amelyen keresztül (példányosítás nélkül) elérjük a CAFF fájlból GIF-et készítő metódust.

### `CaffParser::Block`
Egy CAFF-blokkot reprezentáló osztály.

### `CaffParser::Block::Type`
Egy enum, ami a CAFF-blokk típusát határozza meg. Lehetséges értékei header esetén 0x1, credits esetén 0x2, animation esetén pedig 0x3.

### `CaffParser::Frame`
Egy képkockát reprezentáló struktúra.


## Metódusok

### `CaffParser::generateGifFrom`
A paraméterként kapott útvonalon elérhető CAFF fájlból GIF-et készít, és a paraméterként kapott kimeneti útvonalra kimenti azt. Visszatérési értéke hiba esetén -1 (bemeneti fájl nem létezik, nem CAFF, CAFF üres vagy ha a generálás kivételt dob), sikeres generálás esetén 0.

### `CaffParser::loadCaff`
Segédfüggvény, ami a megadott útvonalon található CAFF fájlt beolvassa, és visszaadja bájtlistaként.

### `CaffParser::caffToBlocks`
A bájtlistaként kapott CAFF-ot felbontja blokkokra, majd ezen `Block` objektumok listájával tér vissza.

### `CaffParser::bytesToLong`
Segédfüggvény, ami a paraméterként kapott bájtlistát `unsigned long long` típusként értelmezi, majd ennek értékével visszatér.

### `CaffParser::saveGif`
A paraméterként kapott CIFF blokkokon végigiterál, mindegyikből kiveszi a frame-et (eközben integritást is vizsgál - ellenőrzi a CIFF magic meglétét, ha nincs, kivételt dob). A frame-ekből aztán GIF-et generál és kimenti azt a paraméterként kapott útvonalra a `GifWriter` segítségével.

### `CaffParser::caffMagic`
Segédfüggvény, ami visszaadja a CAFF magic-et tartalmazó statikus listaobjektumot. Az integritásvizsgálatot segíti.

### `CaffParser::getNumAnimations`
Segédfüggvény. Megkapja egy CAFF első blokkját. Megnézi, hogy az valóban header típusú-e, különben kivételt dob. Végül visszaadja a headerben meghatározott számát a frame-eknek, amit aztán integritásvizsgálatra használunk fel.

### `CaffParser::Block::Block`
Blokk konstruktora. Hibát dob, ha:
 - a type bájt értéke érvénytelen
 - a blokk hossza nem egyezik a jelzett hosszal
 - ha a blokk header típusú, de hiányzik a CAFF magic

### `CaffParser::Frame::Frame`
Képkocka konstruktora. Hibát dob, ha a pixellista hossza nem egyezik a jelzett mérettel (képszélesség * képmagasság * színcsatornák száma)

### `CaffParser::Frame::ciffMagic`
Segédfüggvény, ami visszaadja a CIFF magic-et tartalmazó statikus listaobjektumot. Az integritásvizsgálatot segíti.
