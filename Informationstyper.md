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

# Typer
Mit Virk består af nogle forskellige former for typer og undertyper, deres struktur er beskrevet nedenfor.

## Information
_Information er fælles for alle og er automatisk en del af alle informationstyper ([Besked](#besked), [Sag](#sag), [Frist](#frist) og [Tilladelse](#tilladelse))_

Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
id |  | Text | 100 | Myndighedens eget id for informationen. Bruges af myndigheden hvis de vil overskrive data på en allerede eksisterende information. Id skal kun være unikt pr informationstype. Hvis myndigheden ikke angivet et id, så system genereres der et UUID som sættes på informationen.
system |  | [System](#system) |  | Intern information sat af VO. Må ikke findes i den indkomne information.
gyldighedsperiode |  | [Gyldighedsperiode](#gyldighedsperiode) |  | Dato og tidspunkt for hvornår informationen er gyldig fra og til. 
myndighed |  | [Myndighed](#myndighed) | | Afsender myndighed
primaerPart |  | [PrimaerPart](#primaerpart) | | Den part som denne information er tiltænkt.
informationsGruppe |  | Text | 50 | En måde at grupper informationstyper sammen i en gruppe. F.eks. 'ERST_START_VIRKSOMHED'. Benyttes af Virk Guidemotor til at afslutte et trin i et guidet forløb.

## Besked
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
titel | x | Text | 45 | 
beskrivelse |  | Text |  | linjeskift er tilladt
handlingsLink |  | [Link](#link) |  | Dato og tidspunkt for hvornår informationen er gyldig fra og til. 

## Sag
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
titel | x | Text | 70 |
beskrivelse | x | Text | 140 | 	
detaljeretBeskrivelse |  | Markdown | 1000 | Kun linjeskift og links er tilladt i Markdown
handlingsLink |  | Link |  | 	
sagsTilstand | x | Sagstilstand |  | 
sagsNummer | x | Text | 100 | Myndighedens sagsnummer
referenceSagsNummer |  | Text | 100 | Reference til en anden myndigheds sag
fristDato |  | Timestamp | | 

## Frist
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
titel | x | Text | 70 |
beskrivelse | x | Text | 140 | 	
detaljeretBeskrivelse |  | Markdown | 1000 | Kun linjeskift og links er tilladt i Markdown
handlingsLink |  | Link |  | 	
fristDato | x | Timestamp | | 
overskedet | x | Boolean | | Sættes til 'true' af myndigheden hvis Fristen er overskredet. (default: 'false')

## Tilladelse

## Tilladelse

## Gyldighedsperiode
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
fraDato |  | Timestamp |  | Fra hvornår informationen er gyldig (Hvis ikke sat - så vis fra 'nu'). ('fraDato' skal være før 'tilDato')
tilDato |  | Timestamp |  | Fra hvornår informationen er IKKE længer er gyldig (Hvis ikke sat - så vis den uendeligt) ('tilDato' skal være efter 'fraDato')

## Myndighed
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
cvr | x | Text | 8 | Myndighedens CVR-nummer
navn |  | Text | 200 | Hvis navn ikke er udfyldt, tages myndighedsnavnet fra ERTS-Dist

## Link
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
url | x | URL | 2048 | URL kan både være en absolut eller en relativ URL. Hvis den er relativ er den relativ til Virk. Hvis man vil linke til Virk-indhold, skal URL'en være relativ.
titel | x | Text | 50 | 
ariaLabel |  | Text | 140 | Hvis ikke angivet så benyttes titel

## ErDuOppe
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
tidspunkt | x | Timestamp |  | Hvis endpoint er oppe retuneres den tid som servicen har
serviceNavn |  | Text |  | Projektnavnet på end-pointet