# Technológiák

A frontendet Swift nyelven a SwiftUI és Combine keretrendszert használva készítettük el. Biztonsági megfontolásokból a Keychaint használtuk adatok eltárolására.

Az app buildeléséhez érvényes Bundle Identifier, megfelelő Team, Provisioning Profile, Signing Certificate szükséges. Az app iOS 15.0-s vagy újabb OS-re telepíthető Xcode Version 13.1 (13A1030d) segítségével (Swift 5.5.1), macOS Big Sur 11.4 rendszeren. Az app buildelhető Intel és ARM CPU-val szerelt eszközökön is.

# Tesztek

Az Apple ajánlásainak megfelelően a UI-t a legkorszerűbb kerertrendszerben (SwiftUI) elérhető Preview funkcióval teszteltük. Ez manuális vizsgálatot tesz lehetővé.

A model, viewmodel rétegekben nincsen komplex, tesztelhető üzleti logika, mivel gyakorlatilag csak a backendtől megkapott válaszobjektumokat tesszük ki a UI-ra.

Emellett a funkcionális tesztelést is elvégeztük, mely során end-to-end teszteltük a rendszer funkcionalitásait. Ezt [Tesztelési dokumentáció / Funkcionális tesztelés wiki oldal](https://github.com/mondokm/igaztalan_rendorok_2021/wiki/Funkcion%C3%A1lis-tesztel%C3%A9s-dokument%C3%A1ci%C3%B3) alatt dokumentáltuk.

![](https://i.imgur.com/4mayiem.png)

# Funkcionalitás (képernyőképek)

## Bejelentkezés és regisztráció (`OpeningView`)

A bejelentkezés és a regisztráció az alábbi képernyőképeken látható. A felhasználó (sima felhasználó vagy admin) az első képen a felhasználónév (`Username`) és a jelszó (`Password`) megadásával, majd a `Login` gombra való nyomással tud bejelentkezni. Ehhez hasonlóan a második képen a felhasználónév (`Username`) és a jelszó (`Password`) megadásával, majd a `Register` gombra való nyomással tud regisztrálni. A kettő funkció között a fenti tabbal tud váltani (`Login` vagy `Registration` állapot).

> :warning: **A jelszó minimálisan 8 karaker, melyben legalább egy kis- és egy nagybetűnek, egy számnak és egy speciális karakternek is szerepelnie is kell.**

<img src="https://i.imgur.com/8WzUpcw.png" width="333">

<img src="https://i.imgur.com/4jobdWW.png" width="333">

## Tabok (`MainView`)

A tabok jelentik az app központját. A lenti tabokkal tud a felhasználó a funkcionalitások között váltani. Az utolsó tab (`Change`) csak adminoknak jelenik meg. Az első képen egy sima felhasználó által látható képernyőkép látható, a második képen pedig egy admin felhasználó által látható képernyőkép látható.

<img src="https://i.imgur.com/4Vt2aoM.png" width="333">

<img src="https://i.imgur.com/FTdtWwt.png" width="333">

### Főképernyő (galéria) (`GalleryView`)

Ezen a képernyőn az összes feltöltött caff fájlt (mely animálódik) - a nevükkel együtt - látja a felhasználó egy listában. Bármelyikre rányomva a részletes nézete jön be a képnek (`DetailsView`).

A felső navigációs sáv jobb oldalán látható két gombbal lehet törölni magunkat az alkalmazásból (`Delete user`) illetve kijelentkezni (`Log out`).

<img src="https://i.imgur.com/gPJzjME.png" width="333">

#### Caff részletes nézete (`DetailsView`)

Egy caff fájl részleteit láthatja a felhasználó. A fenti kép a caff fájl előnézete (mely animálódik), és alatta megjelennek a kommentek (ha vannak). Új kommentet a + ikonra nyomva lehet hozzáfűzni, melyet a másik a + ikonra nyomva lehet véglegesíteni (feltölteni).

Az adminnak lehetősége van törölni is a képet. Ezt a komment gomb melletti kuka ikonnak teheti meg.

Letölteni a teljes caff fájlt a kuka (vagy +) gomb melletti download gombbal lehet.

<img src="https://i.imgur.com/WludJ1K.png" width="333">

<img src="https://i.imgur.com/s9OrUTh.png" width="333">

### Caff keresése (`SearchView`)

Caff fájlok között tudnak a felhasználók keresni a fent megjelenített keresőmezővel (`Keyword`). Ide egy kulcsszót lehet beírni, majd a keresőikonra nyomva bejönnek a találatok.

<img src="https://i.imgur.com/osyg1RO.png" width="333">

<img src="https://i.imgur.com/lW2XgbW.png" width="333">

### Caff feltöltése (`UploadView`)

Egy caff feltöltéséhez a felhasználó be kell írjon egy címet (a kép nevét, `Title`), néhány kulcsszót (keresőszót, `Keywords`, ezek ", " karaktersorozattal elválasztott karaktersorozatok), és végül ki kell választania egy caff fájlt (a `+` gombra kattintva). Ennek sikerét az jelzi, hogy a képernyő közepén megjelenik a caff fájl néhány első karaktere. Ezután a `Upload photo` gombra nyomva a fájl feltöltődik.

<img src="https://i.imgur.com/4Vt2aoM.png" width="333">

<img src="https://i.imgur.com/3out1vU.png" width="333">

### Felhasználó módosítása, törlése (csak admin szerepként bejelentkezve jelenik meg) (`AdministratorView`)

A felhasználó egyedi azonosítóját (`User ID`) mindenképp szükséges megadnia az adminnak. Ha ezt megadja, majd a kuka ikonra nyom (és létező ID-t adott meg), akkor az adott felhasználó törlésre kerül. Ekkor a többi mező tartalma nem lesz figyelembe véve.

Ha ezenkívül megadja az admin a felhasználó (új) felhasználónevét (`Username`) és jelszavát (`Password`), majd a `Change` gombra nyom, akkor az adott ID-jú felhasználó adatait meg tudja változtatni.

<img src="https://i.imgur.com/FTdtWwt.png" width="333">

## Külső könyvtárak

- [Alamofire](https://github.com/Alamofire/Alamofire): a legelterjedtebb hálózati réteget kezelő könyvtár. Együttműködik a Swaggerrel, melyet használva a hálózati réteget generálni tudtuk. Így a módosítások csak ezt a generálást érintik, és az alkalmazás kódjába kevesebb módosítást igényelnek ezek a változások. Open source könyvtár. Az Apple által megírt URLSession rétegre épít, így biztonsági szempontból a teljesen (Apple) natív megközelítéshez van nagyon közel.

- [Kingfisher](https://github.com/onevcat/Kingfisher): a képek animálásában segített ez a könyvtár. Szintén elterjedt, sokan használják, open source könyvtár.

- [Swinject](https://github.com/Swinject/Swinject): dependency injection könyvtár, az app fejlesztését (modularizációját) könnyítette meg. Biztonsági rést nem hozott az appba. Open source.

- [Valet](https://github.com/square/Valet): a Valet egy modern keychain wrapper, mely elrejti előlünk a keychain régies, nem objektumorientált részeit. Open source, kódja megbízhatóan működik. Elterjedt könytár.

Minden külső könyvtárat a legújabb, Apple által javasolt, általa készített SPM (Swift Package Manager) dependency managerrel hoztuk be a projektbe.