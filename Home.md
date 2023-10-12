## Velkommen til altinn-authentication-frontend prosjektet

Vi ønsker her i første omgang å bygge en frontend for autentisering backend,
på samme lest som [altinn-access-management-frontend](https://github.com/Altinn/altinn-access-management-frontend),
og gjenbruke en del funksjonalitet derifra. 

Et mål med denne wikien er å prøve følge prosjektutviklingen og linke sammen ulik type informasjon, gammel og ny. Foreløpig er endel uklart, inkludert hovedplanene (issue 221 per 11.09.23): 

> "Behov for en løsning som gjør det mulig å opprette en "bruker" som gjør det mulig å delegere rettigheter fra en virksomhet til en annen. Brukeren skal rendyrkes for bruk mot API (Maskin-maskin) og skal ikke være mulig å logge på med via portal. Denne er noe uklar foreløpig da det ikke er 100% avklart hvor ting skal løses."
<br>

### Oppdateringer om arbeidet: 

12.10.23: For å få kjørt våre apper lokalt, trenger man nå to ekstra <br>
prosesser, en Docker NginX container, og en LocalTest dotnet app, kjørende fra <br> 
nedlastet Altinn repo /app-localtest/

For å sette opp LocalTest Docker må repo app-localtest lastes ned med git.<br>

Man henter branch <b>AuthFrontLokalTest</b> og kjører derfra<br>
> docker-compose up -d --build

Dette forutsetter at man har Docker Desktop installert.

I Docker kan man nå se 4 containere kjøre, inkludert en kalt "localtest". <br>
Denne skal stoppes i Docker, men startes opp i et shell vindu.<br>
Så gå til repo katalog /app-localtest/src/ (skal ha LocalTest.csproj) og kjør med 
> dotnet run

Det er Docker container "localtest-loadbalancer" som er sentral, og<br>
som er en NginX server som skal kommunisere mellom vår BFF dotnet app <br> 
og LocalTest dotnet app. 

Dersom man nå har disse 4 prosessene kjørende, Vite server, BFF dotnet app, LocalTest dotnet app, og NginX "loadbalancer" Docker container, så vil man ennå få feilmeldinger fordi man må opprette en katalog AltinnPlatformLocal på den datamaskinen man arbeider på.

PC Eksempel: For en bruker, torhol, som ligger på en Digdir PC på:
> /c/Users/torhol

Så kan man gå til /c/ og opprette katalogen med:
> mkdir AltinnPlatformLocal

Eventuelt (se Mac eksempel under) kan man <br>
sette en annen path til AltinnPlatformLocal i <br> 
> /app-localtest/src/appsettings.json  

I appsettings.json, i "LocalPlatformSettings" objektet,<br>
må man også sette følgende 2 paths:<br>

> "AppRepositoryBasePath": "C:/Users/torhol/repos/digdir" <br>
> "LocalTestingStaticTestDataPath": "C:/Users/torhol/repos/digdir/app-localtest/testdata"

Et annet fungerende eksempel, fra Mac er:

```json
 "LocalPlatformSettings": {
    "LocalAppMode": "file",
    "LocalAppUrl": "http://localhost:5006",
    "LocalTestingStorageBasePath": "/Users/torgeirholen/Projects/AltinnPlatformLocal/",
    "AppRepositoryBasePath": "/Users/torgeirholen/repos/digdir",
    "LocalTestingStaticTestDataPath": "/Users/torgeirholen/repos/digdir/app-localtest/testdata"
  }
```

Om man nå i en browser går til http://local.altinn.cloud/ <br>
så skulle man nå få tilgang til en webside der man kan <br>
klikke på "Proceed to app"

Man vil da bli møtt med en blank, blå side, under URL
http://local.altinn.cloud/authfront/ui/

Om man så utvider URL til <br>
> http://local.altinn.cloud/authfront/ui/auth/overview <br>
skulle vår frontend apps hovedside dukke opp.


<br><br>

10.10.23: BFF Dotnet app, nå støttet av LokalTest Docker container, og Lokaltest dotnet app,
skal nå snart være tilgjengelig for ny integrasjon opp mot Frontend React App. Dette krever da at 
man har 4 systemer kjørende samtidig: BFF dotnet app, LokalHost dotnet app, LokalHost Docker, og 
Frontend Vite server React app.

React app har blitt oppdatert med ny Redux global State funksjonalitet. Informasjon gitt i CreationPage
vil nå bli brukt til å lage en ny systemUser i listen i OverviewPage. Linkene direkte til React app 
er de samme (se oppdatering av 09.10.23 under her).

<br>

09.10:23: Dotnet app er nå under oppgradering (Cookie etc), så kjøringer p.t. <br>
bør gå via React app på port 5173, altså de 5 sidene er:<br>

1) En Oversiktsside: http://localhost:5173/authfront/ui/auth/overview <br>
2) Opprettelse av systembruker fra Liste over Leverandører: http://localhost:5173/authfront/ui/auth/creation <br>
3) Opprett integrasjon selv i Maskinporten: http://localhost:5173/authfront/ui/auth/maskinportenadm <br>

I tillegg har vi: <br>
4) DirekteGodkjennelse (fra epost o.l.): http://localhost:5173/authfront/ui/auth/directconsent <br>
5) Den femte siden er ikke lenger i brukerflyt: http://localhost:5173/authfront/ui/auth/customcreation <br>
<br><br>

06.10.23: Det er nå snakk om 3 ulike bruker-flyter.<br>
Her er et forsøk på oppsummering med dummy-sider:<br>
1) DirekteGodkjennelse (fra epost o.l.): http://localhost:5191/authfront/ui/auth/directconsent <br>
2) Opprettelse av systembruker fra FORHÅNDSGODKJENT leverandør: http://localhost:5191/authfront/ui/auth/creation <br>
3) Opprettelse av systembruker fra SELV-VALGT leverandør: http://localhost:5191/authfront/ui/auth/customcreation <br>


I tillegg har vi: <br>
4) En Oversiktsside: http://localhost:5191/authfront/ui/auth/overview <br>
5) En Maskinporten Int og Adm side: http://localhost:5191/authfront/ui/auth/maskinportenadm

05.10.23: Det er nå mulig å kjøre API kall fra React app <br>
til Dotnet app, og resultatene går inn i Redux Store, og fra der<br>
til skjerm. UserInfoBar øverst har nå Testur Testursson, for TestParty<br>
http://localhost:5191/authfront/ui/auth/overview

29.09:23: Det er nå kontakt mellom frontend og bff. Om en kjører opp frontend 
med Vite server (se README i /frontend/ sub-repo), og kjører opp bff med Kestrel server 
(se README i /bff/ sub-repo, men kort sagt, kjør dotnet run der .csproj filen er), 
så er SWAGGER oversikt over API tilgjengelig på http://localhost:5191/swagger/index.html 
og vår frontend Overview side tilgjengelig på http://localhost:5191/authfront/ui/auth/overview 
Dette fungerer nå både på Mac og på PC.

22.09.23: En DirectConsentPage (issue #17) er satt opp, og kan nås på <br>
http://localhost:5191/authfront/ui/auth/directconsent <br>
SinglePageApp --> ThreePageApp.

22.09.23: Simens BFF kjører nå på PC, og får kontakt React Vite server.<br>
BFF kan også kjøre på Mac, men får foreløpig ikke kontakt med Vite server.<br>
OverviewPage er nå linket til den nye CreationPage. SinglePageApp --> TwoPageApp.

21.09.23: Skissen til OverviewPage i Issue #2, er nå ferdig (visuelt sett), og <br>
tilgjengelig (om app kjører) på : http://localhost:5173/authfront/ui/auth/overview

20.09.23: Simen har nå satt opp vår BFF som /backend/ i repo root.

20.09.23: Frontend Overview page er tilgjengelig på <br> 
http://localhost:5173/authfront/ui/offered-api-delegations/overview,<br>
gitt at man har frontend app kjørende: se README her: <br>
https://github.com/Altinn/altinn-authentication-frontend/blob/main/frontend/README.md


18.09.23: Backend issue 200 : https://github.com/Altinn/altinn-authentication/issues/200

18.09.23: Vi har nå beskrivelse av brukerproblemer, i et Word-dokument fra <br>
Post Nord Straalfors (kommer her). Tilsvarende problemer er beskrevet fra Visma og Fiken.
Oppdatering: Rune opplyser om at det skal finnes en YouTube video om Altinn fra Visma (se link under her nå). 

15.09.23: En skjell-app ligger nå i repo under /frontend/.<br>
App kan kjøres, men viser så langt bare en feilmeldings-side.

<br>

### Skisse til plan
[Første skisse til plan (issue 1)](https://github.com/Altinn/altinn-authentication-frontend/issues/1): å bygge en React skjellapp.<br>

Her er en skisse av arkitektur fra Altinn Docs: <br>
https://[docs.altinn.studio/technology/architecture/components/infrastructure/altinn.infrastructure.drawio.svg](https://docs.altinn.studio/technology/architecture/components/infrastructure/altinn.infrastructure.drawio.svg)

<br>

### Brukerbehov
En hovedutfordring er å gjøre tilgang så enkel og innbydende at kunder (av e.g. Visma) ikke faller av.<br>
Dette har vært et problem i Altinn2.

For å forstå problemet bør vi studere hvordan prosedyren gjøres idag i Altinn2. 

Vi kunne også trenge intervjuer av brukere. Og gjerne eldre dokumentasjon på problemet (mangler).

Et offentlig tilgjengelig eksempel på hvordan Visma, <br>
og andre leverandører, prøver guide sine prospektive kunder<br>
gjennom Altinn for å finne frem til rette innstillinger, kan man se på YouTube:<br>
["Visma eAccounting - Sette opp Altinn innstillinger"](https://www.youtube.com/watch?v=C9j7ogCXYfk)


<br><br>

### Her er noen relevante linker:

[Ny maskin-maskin autentisering: nye avklaringer per 9. oktober: (issue 331)](https://github.com/Altinn/altinn-authentication/issues/331):<br>
Nye skjema, nye sider, nye diagram, nye ideer>. Etter møter med Maskinporten m.m.<br>
Dette json-objektet under er essensen av systemBruker:
```json
{
"id": "12ffc244-e86e-4d7e-9016-cfd0c1ab8b6d",
"Title": "Regnskapssystem Visma",
"Description": "Dette er regnskapssystemet vi bruker. Det er knyttet til abonnementet for Visma. Tore har detaljer om lisens",
"Client_id": "1d1e8d75-5dc4-4d42-b5a3-111741c8d1ea"
"SystemTypeid": "null",
"Created": "2023-12-24 : 18:30"
}
```
For en bredere beskrivelse se også Altinn-authentication repo 
[issue 200](https://github.com/Altinn/altinn-authentication/issues/200)


[Flytte Virksomhetsbruker (issue 221)](https://github.com/Altinn/altinn-authentication/issues/221):<br>
"Virksomhetsbruker er en løsning vi fremover ønsker å videreutvikle og rendyrke for maskin-til-maskin kommunikasjon."

[Hva er Virksomhetsbruker (i Altinn2 Docs)](https://altinn.github.io/docs/api/rest/kom-i-gang/virksomhetsbrukere/):<br>
"Virksomhetsbrukere kan benyttes av organisasjoner som ønsker å integrere et fagsystem e.l. mot Altinn <br> 
uten å måtte bruke en personinnlogging."

[Hva er Virksomhetsbruker i Altinn3 (nevnt, ikke definert Altinn3 Docs)](https://docs.altinn.studio/authorization/modules/accessgroups/type-accessgroups/versjon-2/integrasjon/):<br>
Men issue2 beskriver noe kalt "system user" som muligens er Altinn3 ekvivalenten av virksomhetsbruker:<br>
[Managing System Users (issue 2)](https://github.com/Altinn/altinn-authentication-frontend/issues/2)<br>


