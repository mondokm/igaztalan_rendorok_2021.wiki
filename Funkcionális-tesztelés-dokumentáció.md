A funkcionális teszteléshez a következő teszteseteket fogjuk használni (minden szekvenciadiagram minden helyes és hibás lefutásához legalább 1 eset). Minden tesztesetet manuális teszt alá vetettünk, és így ellenőriztük a helyességét.

|                          |                                            | Sikeres volt?                            |
|--------------------------|--------------------------------------------|------------------------------------------|
| Bejelentkezés            |                                            |                                          |
|                          | Autentikáció sikeres                       | ✓                                        |
|                          | Autentikáció sikertelen                    | ✓                                        |
| Regisztráció             |                                            |                                          |
|                          | Felhasználó nem létezik, jelszó elég erős  | ✓                                        |
|                          | Felhasználó létezik                        | ✓                                        |
|                          | Jelszó nem elég erős                       | ✓                                        |
| Felhasználó módosítása   |                                            |                                          |
|                          | Felhasználó létezik, kérő admin            | ✓                                        |
|                          | Felhasználó nem létezik                    | ✓                                        |
|                          | Kérő nem admin                             | ✓ (UI-ról helyesen nem elérhető funkció) |
| Felhasználó törlése      |                                            |                                          |
|                          | Felhasználó létezik, kérő admin            | ✓                                        |
|                          | Felhasználó nem létezik                    | ✓                                        |
|                          | Kérő nem admin                             | ✓ (UI-ról helyesen nem elérhető funkció) |
| CAFF fájl törlése        |                                            |                                          |
|                          | Kérő admin, CAFF fájl létezik              | ✓                                        |
|                          | Kérő admin, CAFF fájl nem létezik          | ✓                                        |
|                          | Kérő nem admin                             | ✓ (UI-ról helyesen nem elérhető funkció) |
| CAFF fájl keresése       |                                            |                                          |
|                          | CAFF fájl keresése                         | ✓                                        |
| CAFF fájl feltöltése     |                                            |                                          |
|                          | Feltöltő létezik                           | ✓                                        |
|                          | Feltöltő nem létezik                       | ✓ (UI-ról helyesen nem elérhető funkció) |
| CAFF fájl letöltése      |                                            |                                          |
|                          | CAFF fájl létezik                          | ✓                                        |
|                          | CAFF fájl nem létezik                      | ✓ (a letöltés ennek megfelelően sikertelen) |
| CAFF fájlhoz kommentelés |                                            |                                          |
|                          | Felhasználó létezik, CAFF fájl létezik     | ✓                                        |
|                          | Felhasználó létezik, CAFF fájl nem létezik | ✓                                        |
|                          | Felhasználó nem létezik                    | ✓ (UI-ról helyesen nem elérhető funkció) |