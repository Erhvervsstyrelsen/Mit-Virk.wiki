# Teknisk guide til aflevering af data

## Introduktion

Denne guide beskriver, hvad du som udvikler i en myndighed skal gøre for at kunne aflevere ("pushe") data til Mit Virk. Guiden gennemgår de fire trin, der samlet udgør integrationen:

1. [Registrering hos Virk](#1-registrering-hos-virk) – I skal registreres med jeres CVR-nummer og systemnavn, så I får tilladelse til at aflevere data.
2. [Registrering i Sector9](#2-registrering-i-sector9-og-opsætning-af-klient-certifikat) – I skal have oprettet en klient i ERST's Sector9 med et registreret klient-certifikat (mTLS).
3. [Hent et adgangstoken fra Sector9](#3-hent-et-adgangstoken-fra-sector9) – I kalder Sector9 Token Server for at få et adgangstoken (access token).
4. [Kald service-rest-interface](#4-kald-service-rest-interface-med-adgangstoken) – I bruger adgangstokenet til at kalde vores REST-service, som er beskrevet i Swagger.

## 1. Registrering hos Virk

I er registreret hos Virk med jeres CVR-nummer og systemnavn. Det bruges til at identificere og godkende jeres opdateringer – uden registreringen bliver jeres kald afvist, selvom I har et gyldigt adgangstoken.

Systemnavn skal være unikt og I kan selv foreslå noget der giver mening.

Se [Kontakt](#kontakt) for mere information.


## 2. Registrering i Sector9 og opsætning af klient-certifikat

### Hvad er Sector9?

Sector9 er ERST's Token Server. Jeres klient (fagsystem) integrerer med Sector9 via standard OAuth2. Sector9 fungerer som identity provider og som en broker mod NemLog-in.

Når I skal aflevere data til Mit Virk system-til-system, henter jeres klient et adgangstoken hos Sector9 via et **Client Credentials**-flow. Til selve token-udvekslingen autentificerer jeres klient sig over for Sector9 med et **klient-certifikat** i stedet for en klienthemmelighed. Denne certifikat-baserede autentificering kaldes **mTLS (mutual TLS)** og både jeres klient og Sector9 verificerer hinandens certifikat, når forbindelsen oprettes.

Da mTLS er en bredt anvendt standard, henviser vi til generel dokumentation om mTLS, hvis I ikke har arbejdet med det før, fx:

- [Mutual TLS – Wikipedia](https://en.wikipedia.org/wiki/Mutual_authentication)
- [OAuth 2.0 Mutual-TLS Client Authentication (RFC 8705)](https://datatracker.ietf.org/doc/html/rfc8705)

Bemærk, at mTLS kun bruges mellem jer og Sector9 til at hente adgangstokenet. Det efterfølgende kald til service-rest-interface hos Virk sker udelukkende med adgangstokenet (Bearer-token) – der skal ikke medsendes et klient-certifikat til Virk.

### Hvad er et funktionscertifikat?

Et funktionscertifikat er et certifikat, der er udstedt til en funktion/et system (fx jeres fagsystem), i modsætning til et medarbejdercertifikat, der er udstedt til en person. Det er funktionscertifikatet, der bruges som klient-certifikat, når jeres system autentificerer sig over for Sector9.

### Sådan kommer I i gang

1. Se [Kontakt](#kontakt) for at få oprettet en klient i Sector9 til jeres system.
2. Anskaf et funktionscertifikat og registrér certifikatets Subject Serial Number hos Sector9 i ERST, så I kan få en Sector9-klient.
3. Sørg for, at jeres system har den private nøgle til certifikatet tilgængelig, da den skal bruges til at dekryptere svar fra Sector9. Den private nøgle skal ALDRIG sendes til Sector9.


## 3. Hent et adgangstoken fra Sector9

Når jeres klient er oprettet i Sector9, kan I hente et adgangstoken (access token), som I efterfølgende skal bruge, når I kalder service-rest-interface.
Kaldet foretages mod Sector9's token-endpoint og skal foretages med jeres klient-certifikat (mTLS), som beskrevet ovenfor.

> Miljø- og endpoint-specifikke URL'er (test og produktion) samt client-id
> oplyses af ERST i forbindelse med klient-registreringen i Sector9.

### Flow

Det samlede flow for at kommunikere med REST ser sådan ud:

```plantuml
@startuml
actor Myndighed

box "ERST"
participant Sector9
participant Virk
end box

Myndighed -> Sector9 : hentToken(certifikat)
activate Sector9
Sector9 --> Myndighed : token
deactivate Sector9

Myndighed -> Virk : afleverVirksomhedsinformation(token, information)
activate Virk
Virk --> Myndighed : ok
deactivate Virk
@enduml
```

### Eksempel: Curl

```bash
curl --request POST \
  --url "<Sector9 token-endpoint>" \
  --cert <sti til klient-certifikat> \
  --key <sti til privat nøgle> \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode 'client_id=<jeres client-id>' \
  --data-urlencode 'scope=<tildelt scope>'
```

Svaret fra Sector9 indeholder et `access_token`, som skal sendes med som `Bearer`-token, når I kalder service-rest-interface (se [afsnit 4](#4-kald-service-rest-interface-med-adgangstoken)).
**Husk**, at access-tokenet skal genfornyes regelmæssigt, så I skal holde øje med timestampet i `expires_at`.

## 4. Kald service-rest-interface med adgangstoken

Når I har hentet et adgangstoken fra Sector9, skal det sendes med som `Authorization: Bearer <access_token>`-header, når I kalder service-rest-interface (for at aflevere en sag, frist eller tilladelse/autorisation). `afsenderCvr`, `systemnavn` og `id` SKAL sendes som en del af URL'en og både opret og opdatér foretages med `PUT` til de relevante endpoints.

**Bemærk**, at der er implementeret rate-limiting for kald til service-rest. Dette betyder at man i sin klient skal forvente returkode 429 og reagere på denne, jævnfør dokumentation. Pt. anbefales det at holde kald-raten til under 20 kald i sekundet for alle `PUT`- og `DELETE`-kald, samt 1 kald i sekundet for `/eksport`-endpointet.

Payloads bliver valideret (f.eks. længder, typer og påkrævede felter). Går alt godt, svarer servicen med en `200` og den oprettede/opdaterede sag, frist, tilladelse eller autorisation. Dokumentation af alle endpoints inklusiv eksempler på payloads og svar findes i vores Swagger UI:
[https://api.virk.dk/vo/openapi/](https://api.dev2.virk.dk/vo/openapi/?urls.primaryName=V2).

For at kunne afprøve kaldene i Swagger skal I trykke på **Authorize** og angive jeres adgangstoken (`Bearer <access_token>`), som beskrevet i [afsnit 3](#3-hent-et-adgangstoken-fra-sector9).

> Når I åbner Swagger-linket, kan browseren spørge, om I vil vælge et 
> certifikat (hvis I har installeret et certifikat i browseren). Det kan I roligt
> sige **nej** til – Swagger-siden kræver ikke et certifikat for at blive vist,
> og popup'en forsvinder efter kort tid.

### Miljøer

REST-servicen er tilgængelig i nedenstående miljøer:

| Miljø      | URL                          |
|------------|------------------------------|
| Produktion | `https://api.virk.dk`        |
| Test       | `https://api.pilot.virk.dk`  |

## Kontakt

Kontakt Virk Myndighedsteam på VIRKmyndighedsteam@erst.dk for mere information.

## Se også

- [Informationstyper](Informationstyper)
- [Overblik](Overblik)
