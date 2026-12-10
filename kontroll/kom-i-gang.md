---
layout: default
title: Kom i gang
parent: FINT Kontroll
nav_order: 1
---

# Kom i gang med FINT Kontroll

## FINT Kontroll er ressursstyringsportal/forvaltningsmodul for applikasjoner, tjenester og administrasjon av tilganger til disse ##
<br>
FINT Kontroll henter informasjon fra FINT om ansatte, elever, grupper og ressurser samt informasjon fra fylkeskommunens Entra ID.
De fylkene som ikke har ett eget fagsystem for ressurser er det laget ett eget grensesnitt i løsningen for å legge inn dette.

I løsningen kan man koble enkeltbrukere eller grupper til de ressursene brukerene skal ha tilgang til. Resultatet av dette er grupper i fylkets Entra Id som har medlemmer som skal ha tilgang til ressursen. Disse gruppene kan da fylket benytte inn i andre systemer for å tildele applikasjoner.

Statistikk om tildelinger/antall blir gjort tilgjengelig via ett eget api som kan benyttes i feks Qlik eller PowerBI for bearbeiding.

![Oversikt over Fint Kontroll]({{ '/kontroll/images/FINT-Kontroll-oversikt.png' | relative_url }})
