A feladatban a Travis CI-t üzemeltük be, ami egy push után le is fordította a projektet.
Lépesek:
- Először klónoztuk a fork-olt projektet, hogy a lokális gépen tudjunk vele dolgozni.
- Ezután engedélyeztük a travis szolgáltatást a github projekten.
- Létrehoztunk egy .travis.yml fájlt, amibe a következő sorokat írtuk:

`* language: csharp`

`* solution: EmailValidation.sln`

`* install:`

`*   - sudo apt-get install -y gtk-sharp2`

`*   - nuget restore EmailValidation.sln`

- Megjegyzés: Az első verzióból figyelmetlenség miatt kimaradt az install: és az azt követő sorok ezért történt kétszer push-olás.
- Ezután a git add -A parancsal hozzáadtuk a fájlt, majd a git commit -m és a git push origin master segítségével szinkronizáltunk.
- Ekkor a Travis CI automatikusan elindított egy buildet, melynek az eredménye megtekinthető ezen az linken: https://travis-ci.org/Flezy/EmailValidation/builds/222871392
