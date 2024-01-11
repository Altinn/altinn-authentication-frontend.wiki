


### Skisse til plan
[Første skisse til plan (issue 1)](https://github.com/Altinn/altinn-authentication-frontend/issues/1): som gav et naturlig første steg: å bygge en React skjell-app<br>

Her er en skisse av arkitektur fra Altinn Docs: <br>
https://[docs.altinn.studio/technology/architecture/components/infrastructure/altinn.infrastructure.drawio.svg](https://docs.altinn.studio/technology/architecture/components/infrastructure/altinn.infrastructure.drawio.svg)

<br>
Her er en forenklet (og annotert) skisse som viser vår Azure Container App <br>
og litt av Digdir Kubernetes cluster.

<img width="709" alt="AuthFront_AzureContainerApp_i_DigdirClusterContext_screenshot_edit1_110124" src="https://github.com/Altinn/altinn-authentication-frontend/assets/94476391/e9aed0e8-8a38-4917-ad53-81b11902bafc">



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

[Ny maskin-maskin autentisering: nye avklaringer per 23. oktober: (issue 232)](https://github.com/Altinn/altinn-authentication/issues/232):<br>
Dette json-objektet under er oppdatert essens av SystemBruker (SystemUserObject):
```json
{
"systemIdentity" : "23435-234",
"title": "Nytt regnskapsystem",
"description": "Systemet som vi har kjøpt hos Visma. Kai og Guri vet alt om dette systemet.",
"systemType": "Visma Skatt",
"OwnedBy": "orgno:91235123"
"ControlledBy": "orgno:92432454"
"created": "2023-01-01"
}
```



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



