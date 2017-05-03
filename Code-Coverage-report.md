# Code Coverage

## Használt eszközök: 
* ### OpenCover 4.6.519
* ### NUnit ConsoleRunner 3.6.1
* ### ReportGenerator 2.5.7

Készítettünk egy batch file-t a project root mappájába
A batch file lefuttatása során megkaptuk az OpenCover által generált xml-t (results.xml) és a ReportGenerátor által generált index.html-et is

### A batch file így néz ki
`packages\OpenCover.4.6.519\tools\OpenCover.Console -target:packages\NUnit.ConsoleRunner.3.6.1\tools\nunit3-console.exe -targetargs:UnitTests\bin\Debug\UnitTests.dll -register:user`

`packages\ReportGenerator.2.5.7\tools\ReportGenerator.exe -reports:results.xml -targetdir:MetricResult`

### OpenCover Console által kapott eredmény:

`Visited Classes 7 of 19 (36.84)`
`Visited Methods 41 of 137 (29.93)`
`Visited Points 295 of 503 (58.65)`
`Visited Branches 151 of 307 (49.19)`

`==== Alternative Results (includes all methods including those without corresponding source) ====`
`Alternative Visited Classes 7 of 21 (33.33)`
`Alternative Visited Methods 47 of 151 (31.13)`

A ReportGenerator által kapott eredményeket a MetricResults/index.html-ben láthatjuk:
https://github.com/Flezy/EmailValidation/blob/master/MetricResults/index.htm
Képeket az issue-kban lévő commentekben ( unit tesztek bővítése és kódlefedettség vizsgálatban) találhatóak.