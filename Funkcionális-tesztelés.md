A funkcionális teszteléshez a következő teszteseteket fogjuk használni (minden szekvenciadiagram minden helyes és hibás lefutásához legalább 1 eset):

* Bejelentkezés
    * Autentikáció sikeres
    * Autentikáció sikertelen
* Regisztráció
    * Felhasználó nem létezik, jelszó elég erős
    * Felhasználó létezik
    * Jelszó nem elég erős
* Felhasználó módosítása
    * Felhasználó létezik, kérő admin
    * Felhasználó nem létezik
    * Kérő nem admin
* Felhasználó törlése
    * Felhasználó létezik, kérő admin
    * Felhasználó nem létezik
    * Kérő nem admin
* CAFF fájl törlése
    * Kérő admin, CAFF fájl létezik
    * Kérő admin, CAFF fájl nem létezik
    * Kérő nem admin
* CAFF fájl keresése
* CAFF fájl feltöltése
    * Feltöltő létezik
    * Feltöltő nem létezik
* CAFF fájl letöltése
    * CAFF fájl létezik
    * CAFF fájl nem létezik
* CAFF fájlhoz kommentelés
    * Felhasználó létezik, CAFF fájl létezik
    * Felhasználó létezik, CAFF fájl nem létezik
    * Felhasználó nem létezik
