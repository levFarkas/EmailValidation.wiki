## Kódlefedettség mérése Opencover-rel 
GenerateMetricResult.bat futtatásával legenerált MetricResult/index.html fájlból látható (A forrást build-elni szükséges), mely kódrészek nincs lefedve teszttel. Ennek javítása érdekében a következő tesztekkel írtuk.

## Tesztek
* TestWithoutAllowingDecline(): ToplevelDomain tiltás beállítás mellett ellenőrizzük, hogy amennyiben nincs . a @ utáni emailrészletben (pl lorem@ipsum ) az email invalid lesz e.

* TestWithoutAllowingAcceptance(): TopLevelDomain tiltása mellett vizsgáljuk, hogy amennyiben van . a @ utáni emailrészletben  ( lorem@ipsum.com ) a validálás true értékkel tér e vissza.

* TestInValidateInternational(): International email cím tiltása mellett validálunk egy international email címet és várjuk, hogy a validálás false eredménnyel térjen vissza.

* TestEnoughCharacterOfIPV4(): International és a TopLevelDomain engedélyezése mellett vizsgáljuk a 8 karakternél rövidebb ip címek megadásánál a validálás false-al tér e vissza.

* TestNullAddresses(): International és a TopLevelDomain engedélyezése mellett vizsgáljuk a null értékű email megadása esetén a validálás false - val tér e vissza.