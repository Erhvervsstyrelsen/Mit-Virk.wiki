## Regler
Hvis myndigheden vil overskrive data på en allerede eksisterende information, skal de sende en ny med samme 'id'.
Hvis myndighed har brug for at ikke længere få viste en information, så kan de løse det ved at indsender en ny besked med samme 'id' og sætter Gyldighedsperiode.tilDato til 'nu'.
Hvis Gyldighedsperiode ikke er sat på en information, så er den uendelig.

## Definitioner
Her angives hvad de forskellige typer repræsenteres.

Type | Udseende
--- | ---
Text | Dette er en tekst streng
Timestamp | 2022-04-03T18:42:08.497+05:30
Boolean | true eller false
URL | Absolut: https://www.google.dk eller relativ: /her/
Markdown | Tekst med enten "\n" og links

# Typer
Mit Virk består af nogle forskellige former for typer og undertyper, deres struktur er beskrevet nedenfor.

- [Information](#information)
- [System](#system)
- [Gyldighedsperiode](#gyldighedsperiode)
- [Part](#part)
- [PartType](#parttype)
- [Link](#link)
- [Myndighed](#myndighed)
- [SagsTilstand](#sagstilstand)
- [TilladelsesTilstand](#tilladelsestilstand)
- [Tilstand](#tilstand)
- [Sag](#sag)
- [Frist](#frist)
- [Besked](#besked)
- [ErDuOppe](#erduoppe)
- [Tilladelse](#tilladelse)
- [Gyldighed (kun PULL)](#gyldighed)
- [Person (kun PULL)](#person)

## Information
_Information er fælles for alle og er automatisk en del af alle informationstyper ([Besked](#besked), [Sag](#sag), [Frist](#frist) og [Tilladelse](#tilladelse))_

Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
id |  | Text | 100 | Myndighedens eget id for informationen. Bruges af myndigheden hvis de vil overskrive data på en allerede eksisterende information. Id skal kun være unikt pr informationstype. Hvis myndigheden ikke angivet et id, så system genereres der et UUID som sættes på informationen.
system |  | [System](#system) |  | Intern information sat af VO. Må ikke findes i den indkomne information.
gyldighedsperiode |  | [Gyldighedsperiode](#gyldighedsperiode) |  | Dato og tidspunkt for hvornår informationen er gyldig fra og til.
myndighed |  | [Myndighed](#myndighed) | | Afsender myndighed
primaerPart |  | [Part](#Part) | | Den part som denne information er tiltænkt.
informationsGruppe |  | Text | 50 | En måde at grupper informationstyper sammen i en gruppe. F.eks. 'ERST_START_VIRKSOMHED'. Benyttes af Virk Guidemotor til at afslutte et trin i et guidet forløb.
bemyndigelser | | [[Privilegier]](#privilegier) | | 

### Note:
Eksempel på bemyndigelser:
```
{ 
 ...,
 bemyndigelser: [ 
  { 
   privilegier: [ 
    "PRIVILEGIE_A" 
   ] 
  } 
 ] 
}
```

## Privilegier
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
privilegier | x |[Text] |  | Et array af privilegier (strings)


## System
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
uuid | x | Text |  | Unik id for informationen, som er en kombination af {myndighedCvr}.{informationsType}.{id}. Dette uuid benyttes når man vil finde/hente informationen og ved 'skjul' af informationen.
transaktionsId | x | Text |  | Er unikt for hver indsendt opdatering af information. {myndighedCvr}.{informationsType}.{id}.{modtagetDato}
modtagetDato | x | Timestamp |  | Dato og tidspunkt for modtagelse af information i VO
certifikatSerienummer | x | Text | | Serienummer på det certifikat der blev benyttet til at sende beskeden
paaVegneAf |  | Text | | Angiver hvis information er på vegne af en anden myndighed
skjult |  | Boolean |  | Sættes af systemet hvis information er markeret som skjult.

## Gyldighedsperiode
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
fraDato |  | Timestamp |  | Fra hvornår informationen er gyldig (Hvis ikke sat - så vis fra 'nu'). ('fraDato' skal være før 'tilDato')
tilDato |  | Timestamp |  | Fra hvornår informationen er IKKE længer er gyldig (Hvis ikke sat - så vis den uendeligt) ('tilDato' skal være efter 'fraDato')

## Part
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
partType | x | [PartType](#parttype) |  | OBS! Til at starte med er det kun CVR-nummer. Senere kan det evt. også være CPR, CVRRID, P_ENHED
identifikator | x | Text |  | 	Kan f.eks. værer CVR-nummer

## PartType
Enum | 
--- |
CPR |
CVR |

## Link
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
url | x | URL | 2048 | URL kan både være en absolut eller en relativ URL. Hvis den er relativ er den relativ til Virk. Hvis man vil linke til Virk-indhold, skal URL'en være relativ.
titel | x | Text | 50 |
ariaLabel |  | Text | 140 | Hvis ikke angivet så benyttes titel

## Myndighed
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
cvr | x | Text | 8 | Myndighedens CVR-nummer
navn |  | Text | 200 | Hvis navn ikke er udfyldt, tages myndighedsnavnet fra ERTS-Dist

## SagsTilstand
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
tilstand | x | [Tilstand](#tilstand) |  | Intern tilstand som kan bruges af VO til at afgøre en sags tilstand maskinelt
status |  | Text | 30 | Brugervendt tekst (Hvis ikke angivet, så bruge default værdi - se 'Tilstand')

## TilladelsesTilstand
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
tilstand | x | [Gyldighed](#gyldighed) |  | Intern tilstand som kan bruges af VO til at afgøre en tilladelses tilstand maskinelt
status |  | Text | 30 | Brugervendt tekst (Hvis ikke angivet, så bruge default værdi - se 'tilstand')

## Tilstand
Enum | SagsTilstand
--- | ---
OPRETTET | Oprettet
AFVENTER_MYNDIGHED | Under behandling
AFVENTER_PRIMAERPART | Afventer Virksomhed
AFVENTER_TREDJEPART | Afventer trejdepart
AFGJORT_GODKENDT | Afgjort
AFGJORT_IKKE_GODKENDT | Afvist
AFSLUTTET | Afsluttet

## Sag
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
titel | x | Text | 70 |
beskrivelse | x | Text | 140 |
detaljeretBeskrivelse |  | Markdown | 1000 | Kun linjeskift og links er tilladt i Markdown
handlingsLink |  | [Link](#link) |  |
sagsTilstand | x | [Sagstilstand](#sagstilstand) |  |
sagsNummer | x | Text | 100 | Myndighedens sagsnummer
referenceSagsNummer |  | Text | 100 | Reference til en anden myndigheds sag
fristDato |  | Timestamp | |

## Frist
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
titel | x | Text | 70 |
beskrivelse | x | Text | 140 |
detaljeretBeskrivelse |  | Markdown | 1000 | Kun linjeskift og links er tilladt i Markdown
handlingsLink |  | [Link](#link) |  |
fristDato | x | Timestamp | |
overskedet | x | Boolean | | Sættes til 'true' af myndigheden hvis Fristen er overskredet. (default: 'false')

## Besked
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
titel | x | Text | 45 |
beskrivelse |  | Text | 250 | linjeskift er tilladt
handlingsLink |  | [Link](#link) |  | Dato og tidspunkt for hvornår informationen er gyldig fra og til.

## ErDuOppe
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
tidspunkt | x | Timestamp |  | Hvis endpoint er oppe retuneres den tid som servicen har
serviceNavn |  | Text |  | Projektnavnet på end-pointet

## Tilladelse
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
titel | x | Text | 70 | 	Fx navn på tatoveringssted: "Tattoo Vesterbro" eller navn på autorisation: "Fuld autorisation som elinstallatørvirksomhed (EFUL-09654)"
beskrivelse |  | Text | 140 | 
detaljeretBeskrivelse |  | Markdown | 1000 | Kun linjeskift og links er tilladt i Markdown
tilladelsesNummer |  | Text | 50 | f.eks. 'TAST-nummer'
tilladelsesType |  | Text | 50 | 
tilladelsesTilstand | x | [TilladelsesTilstand](#tilladelsestilstand) |  | 
godkendelsesDato |  | Timestamp |  | 
udloebsDato |  | Timestamp |  | 
paamindelsesDato |  | Timestamp |  | 
handlingsLink |  | [Link](#link) |  | 
personer |  | [[Person]](#person) |  | 
personRedigerLink |  | [Link](#link) |  | 
eksternPart |  | Text | 70 | 
registreringsNummer |  | Text | 20 | Fx en nummerplade
genparter |  | [Text] | 50 pr. tekst | 
genpartRedigerLink |  | [Link](#link) |  | 

## Gyldighed

Enum | Brugervendt tekst
--- | ---
KAN_FORNYES | Kan fornyes
GYLDIG | Gyldig
UDLOEBET | Udløbet

## Person
_En informationstype som til at beskrive personer ved visning af Autorisationer og Tilladelser._

Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
navn | x | Text |  | Navn på personen
rolle | x | Text |  | Personens rolle
