---
layout: default
title: Roller
parent: FINT Kontroll
nav_order: 3
---

# Roller i Fint Kontroll
Fint Kontroll benytter en del interne roller som begrenser hva du kan utføre av tildeleinger i løsningen. Rollene styrer også hva du kan se
i brukergrensesnittet. 

## Rolleoversikt

| Rollenavn             | Scope                                                                           |
|-----------------------|---------------------------------------------------------------------------------|
| Systemadministrator   | Organisasjon                  |   
| Ressursadministrator  | Organisasjon                  | 
| Tjenesteadministrator | - Organisasjon på brukere og grupper <br> - Spesifikke organisasjonsenheter på ressurs | 
| Tildeler              | spesifikke organisasjonsenheter |
| Tjenestetildeler      | Organisasjon                  |


## Systemadministrator
- Alle tilganger i hele Fint Kontroll

## Ressursadministrator
- Alle tilganger i ressursadministrasjon 
- Kan tildele rollen tjenesteadministrator og underliggende roller

## Tjenesteadministrator
- Administrere tjenesten
- Legge inn ressurser for de med manuell innlegging
- Tildele rollen tildeler og tjenestetildeler
- Tildele ressurser
- Ikke lov å tildele rollene Systemadministrator og Ressursadministrator

## Tildeler
- Tildele ressurser innenfor spesifiserte organisasjonsenheter
- Ikke-begrensa ressurser er tilgjenglig for alle tildelere uanhengig av scope.

## Tjenestetildeler
- Tildele spesifikk ressurs til hele organisasjonen
