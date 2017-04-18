## A feladat elvégzéséhez a VS Code Analyzer-t használtuk.
### Beállítása a projektben:
* Projekt tulajdonságaiban kiválasztottuk `Code Analyzis` fület.
* Ezek után bekapcsoltuk minden buildhez és kiválasztottuk a Microsoft All Rules-t szabály gyűjteményt.
* Ekkor build után 8 warningot kaptunk
### Warning-ok javítása:
Az `EmailAttribute` osztály konstruktorának overloadok készítése, hogy a default paraméterezés eltűnjön.
Ugyanezt megtettük a Validate függvénnyel is a `EmailValidator` osztályban.
Ezek után az `EmailAttribute` osztályban két tulajdonságnak a setter-jét kiszedtük, hogy ne lehessen beállítani ezeket csak 
konstruktorból. Erre azért volt szükség, mert amúgy sem történt a projektben rá hivatkozás, és így biztonságosabbá tettük.
A `validationContext` paraméter ellenőrzése az isValid metódusban, megvalósítva ezzel az értékátadás előtti ellenőrzést.
`ToUpperVariant` használata `ToLowerVariant` helyett a Validate függvényben.
* Miután ezek megtörténtek egy új branch-be push-oltuk a változtatásokat.
* A commitot egy pull requesten keresztül ellenőriztük, amit a manuális átvizsgálás feladaton belül részleteztünk.