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

### Part 1 - Sag

Styrelsen modtager en ansøgning fra en virksomhed den 19. januar, og sagen oprettes i styrelsens sagssystem. Styrelsen sender en meddelelse af typen Sag til Mit Virk. Meddelelsen har ikke nogen gyldighedsperiode og vises straks, og indtil en ny meddelelse på samme ID fremsendes.

Virksomheden kan nu se sagen under ”Aktiviteter” på Mit Virk. Sagen indeholder beskrivelse af, hvilken sag det er (eksempelvis sagsnummer) samt evt. andet info til virksomheden. Sagen har tilstanden OPRETTET og for virksomheden vises status som ”Modtaget”

Den 20. januar tildeles sagen en sagsbehandler i styrelsen, og der sendes en ny meddelelse af typen Sag til Mit Virk med samme ID som den oprindelige meddelelse. I den nye meddelelse har sagen tilstanden AFVENTER_MYNDIGHED og for virksomheden vises status som ”Under behandling”. Meddelelsen overskriver den tidligere meddelelse og virksomheden kan nu se sagen under ”Aktiviteter” på Mit Virk, men med status ”Under behandling”.

Sagsbehandleren i styrelsen gennemgår den indsendte ansøgning og finder ud af, at der mangler dokumentation for co2 udledningen på det alternative brændstof. Sagsbehandleren sender 7. februar anmodning om yderligere dokumentation til virksomhedens digitale postkasse og samtidig sender sagssystemet endnu en meddelelse af typen Sag til Mit Virk med samme ID som den oprindelige meddelelse.

Sagen har tilstanden AFVENTER_PRIMAERPART, og vises nu for virksomheden med status ”Mangler dokumentation”. I beskrivelsen henvises til den digitale postkasse. Meddelelsen indeholder også en frist til den 17. februar for indsendelse af dokumentation. Sagen vises for virksomheden på Mit Virk både under ”Aktiviteter der afventer virksomhed” og ”Aktiviteter”. Fristen 17. februar vises.

Den 17. februar modtager styrelsen den manglende dokumentation, og ansøgningen færdigbehandles og godkendes de følgende dage. Den 20. februar sender sagsbehandleren en godkendelse af ansøgningen til virksomhedens digitale postkasse og samtidig sender sagssystemet endnu en meddelelse af typen Sag til Mit Virk med samme ID som den oprindelige meddelelse. I den nye meddelelse har sagen tilstanden AFGJORT, og for virksomheden vises status som ”Godkendt”. Virksomheden kan nu se sagen under ”Aktiviteter” på Mit Virk, med status ”Godkendt”.

Den 1. marts lukker styrelsen sagen, og der sendes en ny meddelelse af typen Sag til Mit Virk med samme ID som den oprindelige meddelelse. I den nye meddelelse har sagen tilstanden AFSLUTTET, Og sagen vises nu ikke længere for virksomheden på Mit Virk. 

**Data - (sagstilstand er OPRETTET)**
```json
{
  "id": "99999999-Sag-1648112577152",
  "primaerPart": {
    "partType": "CVR",
    "identifikator": "10150817"
  },
  "myndighed": {
    "cvr": "99999999",
    "navn": "Styrelsen for Grøn Omstilling"
  },
  "titel": "Ansøgning om tilladelse",
  "beskrivelse": "Ansøgning om tilladelse til kørsel med alternative grønne brændstoffer",
  "sagsTilstand": {
    "tilstand": "OPRETTET",
    "status": "Modtaget"
  },
  "sagsNummer": "XYZ-123-456-789"
}
```

**Visuelt - (sagstilstand er OPRETTET)**
![Brugerrejse 2 - Sag](https://github.com/Erhvervsstyrelsen/Mit-Virk/blob/main/brugerrejse_2_part_1.png)

**Data - (sagstilstand er AFVENTER_MYNDIGHED)**
```json
{
  "id": "99999999-Sag-1648112577152",
  ...,
  "sagsTilstand": {
    "tilstand": "AFVENTER_MYNDIGHED",
    "status": "Under behandling"
  }
}
```

**Visuelt - (sagstilstand er AFVENTER_MYNDIGHED)**
![Brugerrejse 2 - Sag](https://github.com/Erhvervsstyrelsen/Mit-Virk/blob/main/brugerrejse_2_part_1_1.png)

**Data - (sagstilstand er AFVENTER_PRIMAERPART)**
```json
{
  "id": "99999999-Sag-1648112577152",
  ...,
  "sagsTilstand": {
    "tilstand": "AFVENTER_PRIMAERPART",
    "status": "Mangler dokumentation"
  },
  "fristDato": "2022-04-17T00:00:00.000Z"
}
```

**Visuelt - (sagstilstand er AFVENTER_PRIMAERPART)**
![Brugerrejse 2 - Sag](https://github.com/Erhvervsstyrelsen/Mit-Virk/blob/main/brugerrejse_2_part_1_2.png)

**Data - (sagstilstand er AFGJORT)**
```json
{
  "id": "99999999-Sag-1648112577152",
  ...,
  "sagsTilstand": {
    "tilstand": "AFGJORT_GODKENDT",
    "status": "Godkendt"
  }
}
```

**Visuelt - (sagstilstand er AFGJORT)**
![Brugerrejse 2 - Sag](https://github.com/Erhvervsstyrelsen/Mit-Virk/blob/main/brugerrejse_2_part_1_3.png)

**Data - (sagstilstand er AFSLUTTET)**
```json
{
  "id": "99999999-Sag-1648112577152",
  ...,
  "sagsTilstand": {
    "tilstand": "AFSLUTTET"
  }
}
```

**Visuelt - (sagstilstand er AFSLUTTET)**
Sagen vises ikke, hvis sagstilstanden er sat til AFSLUTTET.

### Part 2 - Tilladelse

Styrelsen har nu givet tilladelse til at virksomhedens køretøj må anvende det alternative grønne brændstof. Tilladelsen er gældende fra 1. april 2022.

Styrelsen sender den 1. marts en meddelelse af typen Tilladelse til Mit Virk. Meddelelsen har en gyldighedsperiode der løber fra 1. april 2022 til 1. marts 2024, og derfor vises tilladelsen på Mit Virk fra 1. april 2022 til 1. marts 2024 eller indtil der sendes endnu en meddelelse af typen Tilladelse med samme ID som den oprindelige meddelelse. I meddelelsen har tilladelsen statussen GYLDIG og for virksomheden vises status som ”Gyldig”.

Tilladelsen vises for virksomheden på Mit Virk under ”Virksomhedens oplysninger – Tilladelser”. Visningen indeholder en række informationer til virksomheden om tilladelsen, herunder tilladelsesnummer, udløbsdato, bilens registreringsnummer, navnet på virksomhedens transportansvarlige samt link til at ændre transportansvarlig. Der oplyses også om, at kontrolinstansen er Teknologisk institut.

Den 1. januar 2024 (to måneder før tilladelsen udløber) sender styrelsen en meddelelse af typen Tilladelse til Mit Virk med samme ID som den oprindelige meddelelse. I meddelelsen har tilladelsen nu status KAN_FORNYES og for virksomheden vises status som ”Kan fornys”. Meddelelsen er nu tilføjet et link til fornyelse af tilladelse, og linket udstilles for virksomheden på tilladelsen på Mit Virk.

Virksomheden vælger ikke at forny sin tilladelse, så den 1. marts sender styrelsen en meddelelse af typen Tilladelse til Mit Virk med samme ID som den oprindelige meddelelse. I meddelelsen har tilladelsen nu status UDLOEBET, og tilladelsen vises ikke længere for virksomheden på Mit Virk.

**Data - (status er GYLDIG)**
```json
{
  "id": "99999999-Tilladelse-1648114797063",
  "myndighed": {
    "cvr": "99999999",
    "navn": "Styrelsen for Grøn Omstilling"
  },
  "primaerPart": {
    "partType": "CVR",
    "identifikator": "10150817"
  },
  "titel": "Kørsel med alternative grønne brændstoffer",
  "tilladelsesType": "BUS",
  "tilladelsesTilstand": {
    "tilstand": "GYLDIG",
    "status": "Gyldig"
  },
  "tilladelsesNummer": "BUS-14985",
  "detaljeretBeskrivelse": "Ved skift af køretøj kan tilladelsen overføres ved at skifte registreringsnr. \\n [Skift registreringsnr.](/sgo.dk/registreringsnummer/skift) \\n Tilladelsen kan fornyes.",
  "godkendelsesDato": "2022-03-01T00:00:00.000Z",
  "paamindelsesDato": "2024-01-01T00:00:00.000Z",
  "personer": [
    {
      "navn": "Christian Vestergaard",
      "rolle": "Transportansvarlige"
    },
    {
      "navn": "Mads Andreasen",
      "rolle": "Transportansvarlige"
    }
  ],
  "personRedigerLink": {
    "url": "sgo.dk/transportansvarlige",
    "titel": "Rediger transportansvarlige",
    "ariaLabel": "Rediger transportansvarlige for tilladelsen BUS-14985"
  },
  "eksternPart": "Teknologisk institut",
  "registreringsNummer": "SZ-25-428"
}
```
**Visuelt - (status er GYLDIG)**
![Brugerrejse 2 - Tilladelse](https://github.com/Erhvervsstyrelsen/Mit-Virk/blob/main/brugerrejse_2_part_2.png)

**Data - (status er KAN_FORNYES)**
```json
{
  "id": "99999999-Tilladelse-1648114797063",
  "myndighed": {
    "cvr": "99999999",
    "navn": "Styrelsen for Grøn Omstilling"
  },
  "primaerPart": {
    "partType": "CVR",
    "identifikator": "10150817"
  },
  "titel": "Kørsel med alternative grønne brændstoffer",
  "tilladelsesType": "BUS",
  "tilladelsesTilstand": {
    "tilstand": "KAN_FORNYES",
    "status": "Kan fornyes"
  },
  "tilladelsesNummer": "BUS-14985",
  "detaljeretBeskrivelse": "Ved skift af køretøj kan tilladelsen overføres ved at skifte registreringsnr. \\n [Skift registreringsnr.](/sgo.dk/registreringsnummer/skift) \\n Tilladelsen kan fornyes.",
  "godkendelsesDato": "2022-03-01T00:00:00.000Z",
  "paamindelsesDato": "2024-01-01T00:00:00.000Z",
  "personer": [
    {
      "navn": "Christian Vestergaard",
      "rolle": "Transportansvarlige"
    },
    {
      "navn": "Mads Andreasen",
      "rolle": "Transportansvarlige"
    }
  ],
  "personRedigerLink": {
    "url": "sgo.dk/transportansvarlige",
    "titel": "Rediger transportansvarlige",
    "ariaLabel": "Rediger transportansvarlige for tilladelsen BUS-14985"
  },
  "eksternPart": "Teknologisk institut",
  "registreringsNummer": "SZ-25-428",
  "handlingsLink": {
    "url": " sgo.dk/fornytilladelse",
    "titel": "Forny",
    "ariaLabel": "Forny tilladelse BUS-14985"
  }
}
```
**Visuelt - (status er KAN_FORNYES)**
![Brugerrejse 2 - Tilladelse](https://github.com/Erhvervsstyrelsen/Mit-Virk/blob/main/brugerrejse_2_part_2_1.png)