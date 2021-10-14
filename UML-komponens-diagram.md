UML komponens diagram

![Component diagram](https://i.imgur.com/8t0Yym9.png)

A rendszer a következő interfészeket nyújtja a felhasználó számára:
* **Bejelentkezés**: Ezen az interfészen keresztül jelentkezhetnek be a felhasználók
* **Regisztráció**: Ezen az interfészen keresztül jelentkezhetnek be a felhasználók
* **Felhasználó törlése**: Ezen az interfészen keresztül törölhetnek az adminisztrátorok felhasználókat
* **Felhasználói adatok módosítása**: Ezen az interfészen keresztül módosíthatják az adminisztrátorok a felhasználói adatokat
* **CAFF feltöltés**: Ezen az interfészen keresztül tölthetnek fel a felhasználók CAFF fájlokat
* **CAFF letöltés**: Ezen az interfészen keresztül tölthetnek le a felhasználók CAFF fájlokat
* **CAFF keresés**: Ezen az interfészen keresztül kereshetnek a felhasználók a CAFF fájlok között
* **CAFF fájlhoz kommentelés**: Ezen az interfészen keresztül tudnak a felhasználók megjegyzéseket hozzáfűzni a CAFF fájlokhoz az áruházban.
* **CAFF fájl törlése**: Ezen az interfészen keresztül törölhetnek az adminisztrátorok CAFF fájlokat

A felhasználói és személyes adatokat a felhasználói adatbázisban tároljuk. A felhasználók kezelésére egy külön logikai komponenst valósítunk meg. A CAFF fájlokat és kommenteket a CAFF adatbázisban tároljuk. A CAFF fájlok parseolását külön logikai komponens végzi. A CAFF kezelést végző logikai komponens a felhasználók szerepköre alapján dönt egyes műveletek engedélyezéséről. A felhasználók szerepköreit és azonosítóit külön interfészeken keresztül kéri le a felhasználó kezelő komponenstől.
