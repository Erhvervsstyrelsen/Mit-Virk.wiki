## Information
_Information er fælles for alle informationstyper ([Besked](#besked), Sag, Frist og Tilladelse)_

Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
id |  | Text | 100 | Myndighedens eget id for informationen. Bruges af myndigheden hvis de vil overskrive data på en allerede eksisterende information. Id skal kun være unikt pr informationstype. Hvis myndigheden ikke angivet et id, så system genereres der et UUID som sættes på informationen.
system |  | System |  | Intern information sat af VO. Må ikke findes i den indkomne information.
gyldighedsperiode |  | Gyldighedsperiode |  | Dato og tidspunkt for hvornår informationen er gyldig fra og til. 
myndighed |  | Myndighed | | Afsender myndighed
primaerPart |  | PrimaerPart | | Den part som denne information er tiltænkt.
informationsGruppe |  | Text | 50 | En måde at grupper informationstyper sammen i en gruppe. F.eks. 'ERST_START_VIRKSOMHED'. Benyttes af Virk Guidemotor til at afslutte et trin i et guidet forløb.

## Besked
Felt | Obligatorisk | Type | Længde | Beskrivelse
--- | --- | --- | --- | --- 
titel | x | Text | 45 | 
beskrivelse |  | Text |  | linjeskift er tilladt
handlingsLink |  | Link |  | Dato og tidspunkt for hvornår informationen er gyldig fra og til. 

## Sag

## Frist

## Tilladelse