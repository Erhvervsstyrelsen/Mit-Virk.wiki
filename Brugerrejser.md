For at give dig/jer en forståelse for hvordan de forskellige informationstyper kan bruges, vises her, to forskellige brugerrejser, hvor de forskellige informationstyper bliver brugt.

Der vises både kodeeksempel og screenshot af hvordan de data der bliver PUSH'et, bliver fremvist på Mit Virk siden.

# Styrelsen for Grøn Omstilling
_Dette er en fiktiv styrelse, og bruges blot som eksempel, for disse brugerrejser._

## Rejse 1: Virksomhederne skal indberette co2-regnskab
**_Baggrund_**

Styrelsen for Grøn omstilling er ansvarlig for at modtage og offentliggøre virksomhedernes årlige co2-regnskab. Virksomhederne er forpligtede at indsende co2-regnskab for det foregående år hvert år den 1. juni. Styrelsen ønsker at sikre, at virksomhederne overholder fristen for aflevering af regnskab. Derfor ønsker de at vise virksomhederne først en Besked om mulighed for at indberette og siden en Frist for at indberette.

**_Forløb_**

Styrelsen gennemfører følgende forløb for opnå de ønskede resultater.

### Part 1 - Besked

Der er åbent for indberetning af regnskabet fra den 1. februar. Styrelsen sender en meddelelse af typen Besked til Mit Virk den 1. januar. Meddelelsen har en gyldighedsperiode der løber fra 1. februar til 1. juni, og derfor vises beskeden på Mit Virk fra 1. februar.

I beskeden gør styrelsen virksomhederne opmærksomme på, at der nu er åbent for indberetning af co2-regnskab, og at fristen for indberetning er 1. juni. Der linkes også til indberetningsløsningen for co2-regnskab. Virksomheden kan se beskeden på overblikssiden på Mit Virk.

Hvis virksomheden indberetter sit co2-regnskab inden fristen den 1. juni, sender styrelsen en ny meddelelse med samme ID som den oprindelige meddelelse, men hvor ”Gyldig til” datoen er sat til dag dato. Så vises beskeden ikke længere for virksomheden på Mit Virk.

**Data**
```json
{
  "id": "99999999-Besked-1647939617022",
  "gyldighedsperiode": {
    "fraDato": "2022-02-01T00:00:00.000Z",
    "tilDato": "2022-06-01T00:00:00.000Z"
  },
  "primaerPart": {
    "partType": "CVR",
    "identifikator": "10150817"
  },
  "myndighed": {
    "cvr": "99999999",
    "navn": "Styrelsen for Grøn Omstilling"
  },
  "titel": "Indberetning af CO2-regnskab",
  "beskrivelse": "Der er nu åbent for indberetning af CO2-regnskab for 2021. Frist: 1. juni 2022",
  "handlingsLink": {
    "url": "https://sgo.dk/co2-regnskab/indberet",
    "titel": "Indberet CO2-regnskab",
    "ariaLabel": "Indberet CO2-regnskab"
  }
}
```

**Visuelt**
![Brugerrejse 1 - Besked](https://github.com/Erhvervsstyrelsen/Mit-Virk/blob/main/brugerrejse_1_part_1.png)

### Part 2 - Frist

Den 1. april (to måneder før fristdato) skal virksomhederne kunne se en frist på Mit Virk. Styrelsen sender en meddelelse af typen Frist til Mit Virk den 1. januar. Meddelelsen har en gyldighedsperiode der løber fra 1. april til 1. juni, og derfor vises fristen på Mit Virk fra 1. april. Fristen indeholder fristdato, beskrivelse af hvad det drejer sig om og et link til indberetningsløsningen. Virksomheden kan se fristen under ”Aktiviteter der afventer virksomhed” på Mit Virk.

Hvis virksomheden ikke har indsendt regnskabet den 1. juni, sender styrelsen en ny meddelelse af typen Frist med samme ID som den oprindelige meddelelse. Fristen er nu markeret som overskredet, og beskrivelsen af hvad det drejer sig om indeholder nu konsekvenser af for sen indberetning. Virksomheden kan se den overskredne frist under ”Aktiviteter der afventer virksomhed” på Mit Virk.

Virksomheden indberetter nu sit co2-regnskab, og styrelsen sender en ny meddelelse af typen Frist med samme ID som den oprindelige meddelelse, men hvor ”Gyldig til” datoen er sat til dag dato. Så vises (den overskredne) frist ikke længere for virksomheden på Mit Virk. 

**Data - (overskredet er false)**
```json
{
  "id": "99999999-Frist-1647942128403",
  "primaerPart": {
    "partType": "CVR",
    "identifikator": "10150817"
  },
  "myndighed": {
    "cvr": "99999999",
    "navn": "Styrelsen for Grøn Omstilling"
  },
  "titel": "CO2-regnskab",
  "beskrivelse": "Indberetning af CO2-regnskab for 2021",
  "handlingsLink": {
    "url": "https://sgo.dk/co2-regnskab/indberet",
    "titel": "Indberet CO2-regnskab",
    "ariaLabel": "Indberet CO2-regnskab"
  },
  "detaljeretBeskrivelse": "[Se tidligere CO2-regnskaber](https://sgo.dk/co2-regnskaber)\\nFor support ring +45 12 34 56 78",
  "fristDato": "2022-06-01T00:00:00.000Z",
  "overskredet": false
}
```

**Visuelt - (overskredet er false)**
![Brugerrejse 1 - Frist](https://github.com/Erhvervsstyrelsen/Mit-Virk/blob/main/brugerrejse_1_part_2.png)

**Data - (overskredet er true)**
```json
{
  "id": "99999999-Frist-1647942128403",
  ...,
  "overskredet": false
}
```

**Visuelt - (overskredet er true)**
![Brugerrejse 1 - Frist](https://github.com/Erhvervsstyrelsen/Mit-Virk/blob/main/brugerrejse_1_part_2_5.png)

## Rejse 2: Virksomheder ansøger om tilladelse til kørsel med alternativt grønt brændstof
**_Baggrund_**

Styrelsen for Grøn omstilling er ansvarlig for at virksomheder, der har køretøjer, som anvender alternative grønne brændstoffer, har en tilladelse til dette. Virksomhederne ansøger styrelsen om tilladelser, og skal kunne fremvise tilladelsen til politiet på forlangende. Eksterne certificerede aktører (f.eks. Teknologisk Institut) kontrollerer at tilladelsens betingelser overholdes. Styrelsen ønsker at virksomhederne kan følge med i behandlingen af deres ansøgning, så de bidrager til at få sagen fuldt oplyst. Styrelsen ønsker også at virksomhederne efterfølgende kan deres tilladelse(er) og holde øje med, hvornår de udløber. 

**_Forløb_**

Styrelsen gennemfører følgende forløb for opnå de ønskede resultater.