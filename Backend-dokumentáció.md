# Technológiák

A backendet Kotlin nyelven a Spring keretrendszert használva készítettük el. Az adatbázis in-memory H2 adatbázis, melyet JPA repositorykon keresztül érünk el.

# Endpointok

A következő endpointokat valósítottuk meg:

 ### Felhasználókezelés:

* `POST /user/sign-up` : regisztráció
  * Request body: felhasználónév, jelszó
  * Response body: felhasználónév, felhasználó id
* `DELETE /user/{id}` : felhasználó törlése
  * Request path: id
  * Response body: üres
  * Csak admin tokennel érhetó el
* `PUT /user/{id}` : felhasználó törlése
  * Request path: id
  * Request body: felhasználónév, jelszó
  * Response body: felhasználónév, id
  * Csak admin tokennel érhetó el
* `POST /login`: bejelentkezés
  * Request body: felhasználónév, jelszó
  * Response body: token, admin-e

### CAFF kezelés

* `GET /caff/descriptor` : összes caff előnézet + metadata lekérése
  * Request body: üres
  * Response body: caff leírók tömbje (cím, id, szerző id, base64 előnézet, kulcsszavak, kommentek)
* `GET /caff/descriptor/{id}` : adott caff előnézet + metadata lekérése
  * Request body: üres
  * Response body: cím, id, szerző id, base64 előnézet, kulcsszavak, kommentek
* `GET /caff/full/{id}` : adott caff teljes fájl lekérése
  * Request body: üres
  * Response body: base64 caff file
* `POST /caff/upload` : caff feltöltése
  * Request body: cím, szerző id, kulcsszavak, base64 caff fájl 
  * Response body: cím, id, szerző id, base64 előnézet, kulcsszavak, kommentek
  * Csak akkor engedélyezett, ha a felhasználó admin, vagy a szerző id megegyezik a token tulajdonosának idjével
* `POST /caff/comment` : komment feltöltése
  * Request body: caff id, szerző id, üzenet, időbélyeg
  * Response body: id, caff id, szerző id, üzenet, időbélyeg
  * Csak akkor engedélyezett, ha a felhasználó admin, vagy a szerző id megegyezik a token tulajdonosának idjével
* `DELETE /caff/{id}` : caff törlése
  * Request path: id
  * Csak akkor engedélyezett, ha a felhasználó admin
* `GET /caff/find` : caff keresés kulcsszó alapján
  * Request param: kulcsszó
  * Response body: caff leírók tömbje (cím, id, szerző id, base64 előnézet, kulcsszavak, kommentek)

# Adatbázis

Az adatbázisunk a következő táblákból áll:

* CaffEntity: caff fájlok adatainak tárolására
* CommentEntity: kommentek tárolására
* UserEntity: felhasználók tárolására
* RoleEntity: felhasználói szerepek tárolására

ER diagram:

![](https://i.imgur.com/Cv4CokB.png)