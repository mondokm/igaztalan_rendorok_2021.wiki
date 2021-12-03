# Technológiák

A frontendet Swift nyelven a SwiftUI és Combine keretrendszert használva készítettük el. Biztonsági megfontolásokból a Keychaint használtuk adatok eltárolására.

Az app buildeléséhez érvényes Bundle Identifier, megfelelő Team, Provisioning Profile, Signing Certificate szükséges. Az app iOS 15.0-s vagy újabb OS-re telepíthető Xcode Version 13.1 (13A1030d) segítségével (Swift 5.5.1), macOS Big Sur 11.4 rendszeren. Az app buildelhető Intel és ARM CPU-val szerelt eszközökön is.

# Tesztek

Az Apple ajánlásainak megfelelően a UI-t a legkorszerűbb kerertrendszerben (SwiftUI) elérhető Preview funkcióval teszteltük. Ez manuális vizsgálatot tesz lehetővé.

A model, viewmodel rétegekben nincsen komplex, tesztelhető üzleti logika, mivel gyakorlatilag csak a backendtől megkapott válaszobjektumokat tesszük ki a UI-ra.

Emelletta a funkcionális tesztelést is elvégeztük, mely során end-to-end teszteltük a rendszer funkcionalitásait. Ezt [Tesztelési dokumentáció / Funkcionális tesztelés wiki oldal](https://github.com/mondokm/igaztalan_rendorok_2021/wiki/Funkcion%C3%A1lis-tesztel%C3%A9s-dokument%C3%A1ci%C3%B3) alatt dokumentáltuk.

![](https://i.imgur.com/4mayiem.png)

# Funkcionalitás (képernyőképek)

## Bejelentkezés és regisztráció (OpeningView)

<img src="https://i.imgur.com/8WzUpcw.png" width="333">

## Tabok (MainView)

### Főképernyő (galéria) (GalleryView)

### Caff részletes nézete (DetailsView)

### Caff keresése (SearchView)

### Caff feltöltése (UploadView)

### Felhasználó módosítása, törlése (csak admin szerepként bejelentkezve jelenik meg) (AdministratorView)

<img src="https://i.imgur.com/FTdtWwt.png" width="333">
