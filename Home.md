## Velkommen til Authentication Frontend prosjektet

Et mål med denne wikien er å prøve følge prosjektutviklingen<br> 
og linke sammen ulik type informasjon, gammel og ny. 

Foreløpig er endel uklart, inkludert hovedplanene (issue 221 per 11.09.23).<br>
Se også egen side for Planskisser, Brukerbehov og Relevante lenker til sentrale issues.

> "Behov for en løsning som gjør det mulig å opprette en "bruker" som gjør det mulig å delegere rettigheter fra en virksomhet til en annen. Brukeren skal rendyrkes for bruk mot API (Maskin-maskin) og skal ikke være mulig å logge på med via portal. Denne er noe uklar foreløpig da det ikke er 100% avklart hvor ting skal løses."
<br>


Vi ønsker, i første omgang, å bygge en Frontend, med tilhørende BFF (backend-for-frontend), for Autentisering sin "ekte" backend (se eget repo altinn-authentication : https://github.com/Altinn/altinn-authentication).

Vårt oppsett skal reflektere [altinn-access-management-frontend](https://github.com/Altinn/altinn-access-management-frontend).

Vi legger ut regelmessige oppdateringer om arbeidet her.<br>

Vår app kan nås her: http://local.altinn.cloud/ <br>
(gitt du har det rette "lokale" oppsettet, se under her, <br>
men da er også Swagger API oversikt fra BFF tilgjengelig her: <br>
http://localhost:5006/swagger/index.html).

<br>

### Oppdateringer om arbeidet: 

<b>16.01.24:</b> Rettigheter i OverviewPage kan nå åpnes,<br>
og konkrete handlinger ("actions", som Lese, Skrive, Signere etc) er listet<br>
med Designsystemets Tags (blå for autorisert, rødt for ikke-autorisert).<br>
https://authenticationfrontend.mangoflower-96d0829d.norwayeast.azurecontainerapps.io/authfront/ui/auth/overview

<b>12.01.24:</b> Det nye rights-API muliggjorde å fylle rettigheters-array inn i SystemBruker-array (se OverviewPage).<br>
CreationPage har nå også HelpText på korrekt sted i mobil-view. <br>
For det tredje, DirectConsentPage oppretter nå en SystemBruker i OverviewPage etter at godkjenn knapp trykket. <br>
Disse tre nye tingene kan sees i vår Azure app: <br>
https://authenticationfrontend.mangoflower-96d0829d.norwayeast.azurecontainerapps.io/authfront/ui/auth/overview

<b>11.01.24:</b> Vårt nye API returnerer nå en liste med inkluderte rettigheter, <br>
som muliggjorde en ny RightsIncludedPage, som kan sees vår Azure app: <br>
https://authenticationfrontend.mangoflower-96d0829d.norwayeast.azurecontainerapps.io/authfront/ui/auth/overview

<b>10.01.24:</b> Et nytt og forenklet API for CreationPage som fungerer med det nye designet av 24.11.23, er
 nå bygget både i frontend og backend, og kan sees i vår Azure app: <br>
https://authenticationfrontend.mangoflower-96d0829d.norwayeast.azurecontainerapps.io/authfront/ui/auth/overview

<b>03.01.24:</b> En ny iterasjon av DirectConsent siden ("Flyt-2") er nå ute i vår Azure app: <br>
https://authenticationfrontend.mangoflower-96d0829d.norwayeast.azurecontainerapps.io/authfront/ui/auth/directconsent

<b>07.12.23:</b> En ny ConfirmationPage side er nå satt opp, og nå <br>
inkorporert i brukerflyten funksjonelt. Siden kan nås i vår live Azure app: <br>
https://authenticationfrontend.mangoflower-96d0829d.norwayeast.azurecontainerapps.io/authfront/ui/auth/confirmation

<b>06.12.23:</b> Vår SystemBruker app har også fått oppdatert CreationPage <br>
etter det Nye Designet av 24.11.23. De to nye sidene er tilgjengelig <br>
i vår Azure app i vår første Nynorsk-versjon.

<b>05.12.23:</b> Vår SystemBruker app har fått oppdatert OverviewPage <br>
etter det Nye Designet av 24.11.23. Ny side er tilgjengelig i Azure app, <br>
se lenke under, men merk at nettleser Edge (men ikke Safari og Chrome) måtte erstatte <br>
språkfiler liggende i Cookie manuelt ("clear cookies" etc).

<b>23.11.23:</b> Vår SystemBruker app er nå tilgjengelig på internett, <br>
etter hardt arbeid fra Simen og Dhana.

Intensjonen er at denne web-appen skal være et møtested. <br>
Alle i teamet kan her se hva som skjer, hva vi bygger sammen, <br>
iterasjon på iterasjon.

Spesielt for designere, og produkteier, så er nok slik praktisk tilgang <br>
til produktet vi bygger, verdifullt. Vi bygger en app, men også eierskap, sammen.

Her er lenkene til de (foreløpig, men alt er foreløpig) tre brukerflytene:

Brukerflyt #1: https://authenticationfrontend.mangoflower-96d0829d.norwayeast.azurecontainerapps.io/authfront/ui/auth/overview

Brukerflyt #2: https://authenticationfrontend.mangoflower-96d0829d.norwayeast.azurecontainerapps.io/authfront/ui/auth/directconsent

Brukerflyt #3: https://authenticationfrontend.mangoflower-96d0829d.norwayeast.azurecontainerapps.io/authfront/ui/auth/maskinportenadm


Merk at vi (foreløpig) bruker en billigløsning på Azure, så sideinnlasting er litt treg.<br>
Men dette er jo dine og mine skattekroner, så det er for en god sak.

Her er en forenklet (og annotert) skisse av vår Azure Container App,
og relasjoner med Digdir Kubernetes cluster m.m.m.

<img width="709" alt="AuthFront_AzureContainerApp_i_DigdirClusterContext_screenshot_edit1_110124" src="https://github.com/Altinn/altinn-authentication-frontend/assets/94476391/45315bf7-d0a8-4345-9f35-0bd319ed71d6">



<b>17.11.23:</b> Designskisser, og en egen wiki-side for sentral informasjon <br>
angående design, brukerflyt etc ligger nå her: <br>
https://github.com/Altinn/altinn-authentication-frontend/wiki/Figma-og-skisser-og-design-og-sånt


<b>16.11.23:</b> Når man nå lager en ny SystemBruker så blir det vist en bekreftelse
på opprettelse, som stammer fra ny POST API (se issue #8). Når man så trykker OK
så blir man fraktet tilbake til Oversiktssiden der SystemBruker-listen er oppdatert.

<b>10.11.23:</b> Vårt første utkast til CI pipeline viser at Github Runner<br>
som bruker Ubuntu-22.04, kan bygge vår Frontend bundle. Dette er et nødvendig steg for <br>
en fullstendig CI/CD pipeline til testmiljø. I tillegg var kjøring av Cypress komponent-tester vellykket.<br>
Se Issue #1 for screenshots av byggeprosess og Cypress kjøring.<br>
https://github.com/Altinn/altinn-authentication-frontend/issues/1#issuecomment-1805778370 <br>
<br>
Kjørelogg kan også sees under Actions tab: <br>
https://github.com/Altinn/altinn-authentication-frontend/actions/workflows/frontend_build_and_cypress.yaml <br>
Workflow er foreløpig begrenset til å bli startet av push til branch cypress8 for å begrense støy.

<b>02.11.23:</b> Andre iterasjon av Cypress E2E tester innførte config og yarn scripts,<br>
slik at slipper å bruke npx, og kan kjøre i interaktiv eller headless modus.

> cd cypress <br>
> yarn <br>
> yarn cy_open

<b>30.10.23:</b> Den første Cypress Ende-til-ende (E2E) testen er satt opp i rot /cypress/.
Kjøring av Cypress tester forutsetter at man har Docker og de 3 appene kjørende.
Så må man ha Cypress versjon v13.3.3 installert. En How-to beskrivelse skal
lages i README i /cypress/ katalogen, men kort fortalt: 

> cd cypress <br>
> npx cypress open

Et Cypress vindu vil åpnes, og der skal man velge E2E Testing.<br>
Så velger man Electron browser, og kjører første test ved å klikke på<br>
test1.cy.js

Da skal Cypress kunne logge inn via http://local.altinn.cloud/, <br>
og gå til http://local.altinn.cloud/authfront/ui/auth/overview

Dersom dette ikke virker, skal kontroll test-filen <br>
spec.cy.js <br>
kunne kjøres som kontroll for Cypress runner (går til https://exampl.cypres.io )



<b>26.10.23:</b> CreationPage sender nå Integrasjonsnavn, beskrivelse og selectedSystemType<br>
til BFF, slik at man kan se den nye SystemBrukeren i oversikten på hovedsiden.<br>

<b>25.10.23:</b> Simen har oppdatert BFF mock data DTO igjen, i tråd med diskusjoner på Refinement møte.<br>
Se Swagger for form på nytt objekt. Issue-8 er også under oppdatering av detaljer, men det er ennå diskrepans 
mellom de ulike objektene: se issue-8 DTO vs. [issue 23](https://github.com/Altinn/altinn-authentication-frontend/issues/23).<br>

Frontend app har fått oppdatert Redux State og OverviewPage liste av SystemBrukere<br>
for å reflektere endring i BFFs informasjonsflyt.

<b>24.10.23:</b> Simen har oppdatert BFF mock data DTO, så SystemBrukerObjekter <br>
reflekterer ny standard. Disse objektene blir nå lastet ned fra BFF til Redux State <br>
og blir presentert i OverviewPage listen av SystemBrukere. Men det begynner å bli trangt der. 

<b>23.10.23:</b> Sjefsarkitekt Rune har oppdatert ekstern dokumentasjon om SystemBruker-prosjektet.
https://docs.altinn.studio/authentication/systemauthentication/

Det er også oppdateringer i SystemUserObject i 
[issue 232](https://github.com/Altinn/altinn-authentication/issues/232):<br>
```json
{
"id" : "37ce1792-3b35-4d50-a07d-636017aa7dbd",
"title": "Nytt regnskapsystem",
"description": "Systemet som vi har kjøpt hos Visma. Kai og Guri vet alt om dette systemet.",
"systemType": "Visma Skatt",
"ownedBy": "orgno:91235123"
"controlledBy": "orgno:92432454"
"created": "2023-01-01"
}
```

<b>20.10.23:</b> Sertifikatet, med Navn og Beskrivelse, pakket i et Form-objekt,<br>
kan nå lastes opp til endepunktet /uploadjwk <br>
Filen blir så tilgjengelig i BFF sub-repo under /wwwroot katalogen.

<b>18.10.23:</b> Siden fredag 13.10.23 har vi hatt et fungerende POST API kall som laster opp et JWK sertifikat.<br>
Sertifikatfilen blir etter mottak i BFF, så langt, lagret i /wwwroot/ i BFF sub-repo.

I dag har vi planlagt en utviding av POST kall til å legge ved ekstra informasjon, <br>
dvs. feltene Navn og Beskrivelse fra MaskinportenPage siden: <br>
http://local.altinn.cloud/authfront/ui/auth/maskinportenadm

<br>
<b>12.10.23:</b> For å få kjørt våre apper lokalt (<b> http://local.altinn.cloud/ </b>), trenger man nå to ekstra <br>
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

<b>10.10.23:</b> BFF Dotnet app, nå støttet av LokalTest Docker container, og Lokaltest dotnet app,
skal nå snart være tilgjengelig for ny integrasjon opp mot Frontend React App. Dette krever da at 
man har 4 systemer kjørende samtidig: BFF dotnet app, LokalHost dotnet app, LokalHost Docker, og 
Frontend Vite server React app.

React app har blitt oppdatert med ny Redux global State funksjonalitet. Informasjon gitt i CreationPage
vil nå bli brukt til å lage en ny systemUser i listen i OverviewPage. Linkene direkte til React app 
er de samme (se oppdatering av 09.10.23 under her).

<br>

<b>09.10:23:</b> Dotnet app er nå under oppgradering (Cookie etc), så kjøringer p.t. <br>
bør gå via React app på port 5173, altså de 5 sidene er:<br>

1) En Oversiktsside: http://localhost:5173/authfront/ui/auth/overview <br>
2) Opprettelse av systembruker fra Liste over Leverandører: http://localhost:5173/authfront/ui/auth/creation <br>
3) Opprett integrasjon selv i Maskinporten: http://localhost:5173/authfront/ui/auth/maskinportenadm <br>

I tillegg har vi: <br>
4) DirekteGodkjennelse (fra epost o.l.): http://localhost:5173/authfront/ui/auth/directconsent <br>
5) Den femte siden er ikke lenger i brukerflyt: http://localhost:5173/authfront/ui/auth/customcreation <br>
<br><br>

<b>06.10.23:</b> Det er nå snakk om 3 ulike bruker-flyter.<br>
Her er et forsøk på oppsummering med dummy-sider:<br>
1) DirekteGodkjennelse (fra epost o.l.): http://localhost:5191/authfront/ui/auth/directconsent <br>
2) Opprettelse av systembruker fra FORHÅNDSGODKJENT leverandør: http://localhost:5191/authfront/ui/auth/creation <br>
3) Opprettelse av systembruker fra SELV-VALGT leverandør: http://localhost:5191/authfront/ui/auth/customcreation <br>


I tillegg har vi: <br>
4) En Oversiktsside: http://localhost:5191/authfront/ui/auth/overview <br>
5) En Maskinporten Int og Adm side: http://localhost:5191/authfront/ui/auth/maskinportenadm

<b>05.10.23:</b> Det er nå mulig å kjøre API kall fra React app <br>
til Dotnet app, og resultatene går inn i Redux Store, og fra der<br>
til skjerm. UserInfoBar øverst har nå Testur Testursson, for TestParty<br>
http://localhost:5191/authfront/ui/auth/overview

<b>29.09:23:</b> Det er nå kontakt mellom frontend og bff. Om en kjører opp frontend 
med Vite server (se README i /frontend/ sub-repo), og kjører opp bff med Kestrel server 
(se README i /bff/ sub-repo, men kort sagt, kjør dotnet run der .csproj filen er), 
så er SWAGGER oversikt over API tilgjengelig på http://localhost:5191/swagger/index.html 
og vår frontend Overview side tilgjengelig på http://localhost:5191/authfront/ui/auth/overview 
Dette fungerer nå både på Mac og på PC.

<b>22.09.23:</b> En DirectConsentPage (issue #17) er satt opp, og kan nås på <br>
http://localhost:5191/authfront/ui/auth/directconsent <br>
SinglePageApp --> ThreePageApp.

<b>22.09.23:</b> Simens BFF kjører nå på PC, og får kontakt React Vite server.<br>
BFF kan også kjøre på Mac, men får foreløpig ikke kontakt med Vite server.<br>
OverviewPage er nå linket til den nye CreationPage. SinglePageApp --> TwoPageApp.

<b>21.09.23:</b> Skissen til OverviewPage i Issue #2, er nå ferdig (visuelt sett), og <br>
tilgjengelig (om app kjører) på : http://localhost:5173/authfront/ui/auth/overview

<b>20.09.23:</b> Simen har nå satt opp vår BFF som /backend/ i repo root.

<b>20.09.23:</b> Frontend Overview page er tilgjengelig på <br> 
http://localhost:5173/authfront/ui/offered-api-delegations/overview,<br>
gitt at man har frontend app kjørende: se README her: <br>
https://github.com/Altinn/altinn-authentication-frontend/blob/main/frontend/README.md


<b>18.09.23:</b> Backend issue 200 : https://github.com/Altinn/altinn-authentication/issues/200 <br>
Dette er et sentralt dokument som beskriver SystemBruker-konseptet fra bunnen av, med definisjoner av <br>
endel andre begrep, og (tildels) diskusjon med store, ytre aktører som Skatt og NAV.

<b>18.09.23:</b> Vi har nå beskrivelse av brukerproblemer, i et Word-dokument fra <br>
Post Nord Straalfors (kommer her). Tilsvarende problemer er beskrevet fra Visma og Fiken.
Oppdatering: Rune opplyser om at det skal finnes en YouTube video om Altinn fra Visma (se link under her nå). 

<b>15.09.23:</b> En skjell-app ligger nå i repo under /frontend/.<br>
App kan kjøres, men viser så langt bare en feilmeldings-side.


<br>
<b>Pre 15.09.23:</b> Endel diskusjoner med Rune & Torgeir angående repo oppsett, og Wiki tilgang.
<br>

### Skisse til plan
Ligger nå i egen Wiki side (se høyre meny).<br>


### Brukerbehov
Ligger nå i egen Wiki side (se høyre meny).<br>


### Noen relevante linker til sentrale issues

Ligger nå i egen Wiki side (se høyre meny).<br>


