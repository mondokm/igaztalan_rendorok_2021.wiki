A caff parser dinamikus tesztelését a következő esetekkel végeztük el
* Példa caff fájlok (3 fájl)
* Hibás caff fájl
* Nem létező caff fájl

# Valgrind

A valgrinddal tesztelés eredményei a következők:

### 1. példa caff (1.caff)

![](https://i.imgur.com/pgtsYwV.png)

Nem történt szivárgás

### 2. példa caff (2.caff)

![](https://i.imgur.com/PgVVWMf.png)

Nem történt szivárgás

### 3. példa caff (3.caff)

![](https://i.imgur.com/Dz1utPC.png)

Nem történt szivárgás

### Hibás caff

![](https://i.imgur.com/GC7W4KH.png)

Nem történt szivárgás

### Nem létező caff

![](https://i.imgur.com/iODw2W8.png)

Nem történt szivárgás

# Fuzzing

A fuzzolást afl segítségével próbáltuk megvalósítani, viszont nem jártunk sikerrel, mert a ~4MB méretű caff fájlok fuzzolása túl sok memóriát igényelt volna, így nem futott le.