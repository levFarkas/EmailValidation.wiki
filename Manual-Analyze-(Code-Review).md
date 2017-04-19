# Code Review (Github)

* Új branchet hoztunk létre, és abban végeztük el a statikus analízist.
* A feladat végrehajtása után megfogalmaztunk egy pull requestet. 
* Merge előtt ketten átvizsgáltuk kódokat és approve-ltuk a changeket.
A hátrahagyott `kommentek` alapján tudunk vissza tudunk nézni a változásokat és láthatjuk véleményünket.

### Végül a branch-et mergeltük és töröltük a pull request és code review sikeres volt, a master branch production állapotban maradt.

### Megjegyzés: 
A kód két osztályból áll: `EmailValidator` és `EmailAttribute`. Aki használni szeretné ezeket, az egy `EmailAttribute`-ot fog létrehozni, amely konstruktorában beállítja, hogy szeretne-e top-level domain-eket és nemzetközi karaktereket engedélyezni. Ha ez megvan, akkor `isValid` metódus hívással tudja az email címet megvizsgálni, hogy érvényes-e. A függvény meg fogja hívni az `EmailValidator` osztály `Validate` függvényét, ami számos segédfüggvény segítségével megvizsgálja az email-t és `true`-val tér vissza ha érvényes, egyébként `false`-al.