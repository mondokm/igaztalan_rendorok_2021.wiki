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

# Felhasználókezelés

A felhasználókezelést JWT token alapon a Spring securityt használva valósítottuk meg. 

### Szerepkörök

A felhasználók két szerepkörrel rendelkezhetnek (`ROLE_USER`, `ROLE_ADMIN`). Az admin felhasználók minden endpointot elérnek, míg a normál felhasználók több endpointot nem érnek el, vagy csak korlátozva érik el (pl nem adhatnak meg tetszőleges id-t). A szerepköröket a token alapján ellenőrizzük.

### Regisztráció

Regisztráció a `POST /user/sign-up` endpointon lehetséges. A regisztrált felhasználók `ROLE_USER` szerepkört kapnak. A felhasználónévnek egyedinek kell lennie, a jelszót a [passay](https://www.passay.org) könyvtár segítségével validáljuk (minimum hossz, szükséges karakterek, nem megengedett sorozatok). A jelszavakat hashelve tároljuk, amihez a [BCrypt](https://docs.spring.io/spring-security/site/docs/current/api/org/springframework/security/crypto/bcrypt/BCryptPasswordEncoder.html) algoritmust használjuk.

### Bejelentkezés

Bejelentkezés a `POST /login` endpointon lehetséges. Helyes jelszó és felhasználónév megadásakor a válasz tartalmaz egy tokent, mely a korlátozott endpointok elérésére használható. A token a debugolás megkönnyítése érdekében 5 napig érvényes, de ez átállítható.