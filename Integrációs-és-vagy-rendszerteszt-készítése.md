## Integrációs tesztelés érdekében létrehoztunk egy új WPF alkalmazást a solution-be.
 
### A tesztleírás:
- Bemenetként kapunk egy email címet.
- Engedélyezzük a top level domain-t és a nemzetközi címeket is és validáltatjuk az emailt.
- Engedélyezzük csak a top level domain-t és validáltatjuk az emailt.
- Engedélyezzük csak a nemzetközi címeket és validáltatjuk az emailt.
- Nem engedélyezzük egyiket sem majd validáltatjuk az emailt.
- Az eredményeket kiírjuk egy textblock-ba, ahol a ellenőrizhetjük hogy helyesen működött-e.

Említettük, hogy bemenetként egy string-et vár, melyet kitölthetünk a TestWhitRandom gombbal is mely egy random string-get ad (5 előre megadott string közül választ egyet véletlenszerűen) és meghívja az EmailValidation.dll megfelelő függvényeit majd kijelzi az eredményt. 
Ha a Validate gombot használjuk, akkor az általunk megadott email-re meghívja az EmailValidation.dll megfelelő függvényeit és kijelzi az eredményt.
### Pár példa futás közben:
[[https://github.com/Flezy/EmailValidation/blob/GuiForValidation/TestPictures/testone.PNG]]
[[https://github.com/Flezy/EmailValidation/blob/GuiForValidation/TestPictures/testtwo.PNG]]
[[https://github.com/Flezy/EmailValidation/blob/GuiForValidation/TestPictures/testthree.PNG]]
[[https://github.com/Flezy/EmailValidation/blob/GuiForValidation/TestPictures/testfour.PNG]]