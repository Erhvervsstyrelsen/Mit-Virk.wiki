## Introduktion til informationstyper på Mit Virk
> **Denne introduktion er målrettet forretningspersoner i myndigheder, der ønsker at udstille data på Mit Virk.**<br>Dokumentationen omkring krav til opsætning findes under: [Teknisk guide til aflevering af data](2-Teknisk-guide-til-aflevering-af-data).<br>Den tekniske dokumentation omkring datamodellen kan findes her: [https://api.virk.dk/vo/openapi/](https://api.dev2.virk.dk/vo/openapi/?urls.primaryName=V2).

På Virk kan myndigheder udstille vigtige oplysninger, der er relevante for den enkelte virksomheds drift. Når myndighederne udstiller data på Virk, kan virksomhederne hurtigt få et overblik over, hvad de skal gøre for at leve op til krav fra myndighederne og de kan let handle på det.

Når virksomhederne logger sig på Virk, finder de data, som indtil videre er fordelt på tre overordnede informationstyper:

- Frister
- Sager
- Tilladelser (består af flere forskellige typer tilladelser)

Virks model for dataudstillingen sikrer, at informationerne kan præsenteres ensartet og transparent, og at virksomhederne får let adgang til handling via links til myndighedernes selvbetjeningsløsninger.
### Informationstypen "Frister"
"Frister" handler om deadlines. Med denne information fortæller myndigheden, at der er en kommende deadline, som virksomheden skal overholde. Fristen kan for eksempel handle om, at virksomheden skal indberette nogle oplysninger inden en bestemt dato.<br>Informationen om frister omfatter typisk en beskrivelse af opgaven, selve tidsfristen og et link til, hvor man kan efterkomme kravet eller læse mere.
### Informationstypen "Sager"
"Sager" dækker over sager, som virksomheden har i gang hos myndigheden, for eksempel afgørelser på en ansøgning fra virksomheden. Virksomhederne kan følge status på deres sager og se, om de selv eller myndigheden har bolden. Virksomheden har eventuelt adgang til at handle på sagen via links til myndighedens selvbetjeningsløsninger, for eksempel ved at uploade dokumenter.
### Informationstyper vedrørende "Tilladelser"

Der findes en række forskellige typer under fællesbetegnelsen "Tilladelser". Det omfatter autorisationer, certifikater, licenser med mere, som en virksomhed skal have for at kunne udføre bestemte opgaver eller være lovligt på markedet. Virk viser indtil videre tilladelser inden for fem kategorier:

- **Teknisk autorisation:** Autorisationer med mere, som kræves for at udføre bestemte tekniske eller sundhedsfarlige opgaver, for eksempel installationsarbejde eller håndtering af asbest.
- **Tilladelser for bus:** Tilladelser til at drive erhvervsmæssig transport med bus.
- **Tilladelser for varebil:** Tilladelser til at drive erhvervsmæssig transport med varevogn.
- **Tilladelser for erhvervsmæssig persontransport (EPT):** Tilladelser til at drive erhvervsmæssig persontransport (taxi).
- **Tilladelser for godstransport:** Tilladelser til at drive erhvervsmæssig transport med lastbil.

Inden for alle fem kategorier får virksomheden relevant information om for eksempel tilladelsens gyldighedsdatoer, påmindelser om fornyelse, links til fornyelse og – hvor det er relevant – oplysninger om ansvarlige personer eller kopier af godkendte dokumenter.

Der kan tilføjes flere kategorier til Virks model for dataudstillingen, i takt med at myndighederne ønsker at udstille flere tilladelser og beviser.
## Alle felter og undertyper i informationstyperne

De tre overordnede informationstyper er bygget op af en række undertyper og simple felter, som tilsammen udgør hver enkelt informationstype.<br>Nogle felter og undertyper er unikke for en given informationstype, mens andre går igen på tværs af flere informationstyper.<br>Både informationstyperne og undertyperne er beskrevet skematisk nedenfor.

For alle informationstyperne gælder det, at nogle felter er påkrævede, mens andre er valgfri.<br>Tabellerne nedenfor angiver, hvilke undertyper og/eller simple felter de enkelte informationstyper består af. 

### Informationstyperne
<details>
<summary><span style="font-size: 1.3em;">Frister</span></summary>

| Felt | Påkrævet | Type | Beskrivelse | Eksempel |
|---|:---:|---|---|---|
| `Id` | ✓ | Tekst | Myndighedens eget id for informationen.<br>(Myndigheden skal sikre, at dette id er unikt inden for myndigheden og inden for informationstypen.<br>Hvis id'et ikke er unikt inden for myndigheden og inden for informationstypen, vil der være risiko for utilsigtede overskrivninger.)<br>(Maksimalt 100 tegn.) | INFO-550e8400-e29b-41d4-a716-4466 |
| `Systemnavn` | ✓ | Tekst | Myndighedens eget systemnavn.<br>(Myndigheden skal sikre, at dette navn er unikt inden for myndigheden.<br>Hvis systemnavnet ikke er unikt inden for myndigheden, vil der være risiko for utilsigtede overskrivninger.)<br>(Maksimalt 20 tegn.) | Nemrefusion |
| `Afsender-CVR` | ✓ | CVR-nummer | CVR-nummeret for den myndighed, der er registreret som afsender på informationen | 10150817 |
| `Afsendernavn` | ✓ | Tekst | Angiver navnet på den myndighed, der vises som afsender af informationen i Mit Virk.<br>(Maksimalt 200 tegn.) | Erhvervsstyrelsen |
| `Modtager` | ✓ | Modtager | Angiver hvilken virksomhed informationen er tiltænkt. | `cvr`: 30004000 |
| `Titel` | ✓ | Tekst | Fristens titel<br>(Maksimalt 70 tegn.) | Frist for momsindberetning |
| `Frist-tidspunkt` | ✓ | Tidspunkt | Dato og klokkeslæt for, hvornår fristen skal vises som overskredet. | 2025-06-06T12:00:00Z |
| `Visningsperiode` |  | Visningsperiode | Angiver perioden, hvor informationen skal vises i Mit Virk. Hvis perioden ikke er angivet, vises informationen fra det tidspunkt, hvor informationen oprettes og til "for evigt". | `fra`: 2025-01-01T12:00:00Z<br>`til`: 2026-01-01T12:00:00Z |
| `Beskrivelse` |  | Tekst | Brugervendt tekst, der beskriver fristen. Teksten kan indeholde links og afsnitsskift.<br>(Maksimalt 1000 tegn.) | Dette er en tekst med et &#91;link&#93;(https&#58;//www.eksempel.dk) og et afsnitsskift.<br><br>Her er et nyt afsnit. |
| `Handlingslink` |  | Link | Link til den primære handling, som kan udføres i forbindelse med fristen. Linket består af en url og en linktekst. | `url`: https&#58;//www.eksempel.dk/indberet-moms/<br>`linktekst`: Indberet moms |
| `Andre links` |  | Liste af Link | Hvis der er behov for at linke til andet end den primære handling, så kan man tilføje et eller flere andre links. Hvert link består af en url og en linktekst. | - Link 1:<br>&nbsp;&nbsp;&nbsp;`url`: https&#58;//www.eksempel.dk/goer-noget-andet/<br>&nbsp;&nbsp;&nbsp;`linktekst`: Gør noget andet<br>- Link 2:<br>&nbsp;&nbsp;&nbsp;`url`: https&#58;//www.eksempel.dk/goer-noget-tredje/<br>&nbsp;&nbsp;&nbsp;`linktekst`: Gør noget tredje |
| `Referencenummer` |  | Referencenummer | Myndighedens egen reference til informationen. Denne vises til brugeren i Mit Virk, så brugeren kan referere til den i forbindelse med eventuelle henvendelser direkte til myndigheden.  Referencen består af en ledetekst og et id. | `id`: 12345<br>`ledetekst`: Journalnummer |

</details>

<details>
<summary><span style="font-size: 1.3em;">Sager</span></summary>

| Felt | Påkrævet | Type | Beskrivelse | Eksempel |
|---|:---:|---|---|---|
| `Id` | ✓ | Tekst | Myndighedens eget id for informationen.<br>(Myndigheden skal sikre, at dette id er unikt inden for myndigheden og inden for informationstypen.<br>Hvis id'et ikke er unikt inden for myndigheden og inden for informationstypen, vil der være risiko for utilsigtede overskrivninger.)<br>(Maksimalt 100 tegn.) | INFO-550e8400-e29b-41d4-a716-4466 |
| `Systemnavn` | ✓ | Tekst | Myndighedens eget systemnavn.<br>(Myndigheden skal sikre, at dette navn er unikt inden for myndigheden.<br>Hvis systemnavnet ikke er unikt inden for myndigheden, vil der være risiko for utilsigtede overskrivninger.)<br>(Maksimalt 20 tegn.) | Nemrefusion |
| `Afsender-CVR` | ✓ | CVR-nummer | CVR-nummeret for den myndighed, der er registreret som afsender på informationen | 10150817 |
| `Afsendernavn` | ✓ | Tekst | Angiver navnet på den myndighed, der vises som afsender af informationen i Mit Virk.<br>(Maksimalt 200 tegn.) | Erhvervsstyrelsen |
| `Modtager` | ✓ | Modtager | Angiver hvilken virksomhed informationen er tiltænkt. | `cvr`: 30004000 |
| `Titel` | ✓ | Tekst | Sagens titel<br>(Maksimalt 70 tegn.) | Slutafregning - Faste omkostninger |
| `Referencenummer` | ✓ | Referencenummer | Myndighedens egen reference til informationen. Denne vises til brugeren i Mit Virk, så brugeren kan referere til den i forbindelse med eventuelle henvendelser direkte til myndigheden.  Referencen består af en ledetekst og et id. | `id`: X26-AA-11-BB<br>`ledetekst`: Sagsnummer |
| `Afventer` | ✓ | Tekst | Angiver hvilken part, en sag afventer handling fra. (Kan kun angives som VIRKSOMHED, MYNDIGHED eller TREDJEPART) | VIRKSOMHED |
| `Visningsperiode` |  | Visningsperiode | Angiver perioden, hvor informationen skal vises i Mit Virk. Hvis perioden ikke er angivet, vises informationen fra det tidspunkt, hvor informationen oprettes og til "for evigt". | `fra`: 2025-01-01T12:00:00Z<br>`til`: 2026-01-01T12:00:00Z |
| `Beskrivelse` |  | Tekst | Brugervendt tekst, der beskriver sagen. Teksten kan indeholde links og afsnitsskift.<br>(Maksimalt 1000 tegn.) | Dette er en tekst med et &#91;link&#93;(https&#58;//www.eksempel.dk) og et afsnitsskift.<br><br>Her er et nyt afsnit. |
| `Handlingslink` |  | Link | Link til den primære handling, som kan udføres i forbindelse med sagen. Linket består af en url og en linktekst. | `url`: https&#58;//www.eksempel.dk/upload_dokumentation/<br>`linktekst`: Indsend dokumenter |
| `Andre links` |  | Liste af Link | Hvis der er behov for at linke til andet end den primære handling, så kan man tilføje et eller flere andre links. Hvert link består af en url og en linktekst. | - Link 1:<br>&nbsp;&nbsp;&nbsp;`url`: https&#58;//www.eksempel.dk/goer-noget-andet/<br>&nbsp;&nbsp;&nbsp;`linktekst`: Gør noget andet<br>- Link 2:<br>&nbsp;&nbsp;&nbsp;`url`: https&#58;//www.eksempel.dk/goer-noget-tredje/<br>&nbsp;&nbsp;&nbsp;`linktekst`: Gør noget tredje |
| `Frist-tidspunkt` |  | Tidspunkt | Hvis sagen har en frist, angives dato og klokkeslæt for, hvornår fristen skal vises som overskredet. | 2025-06-06T12:00:00Z |

</details>

<details>
<summary><span style="font-size: 1.3em;">Tekniske Autorisationer</span></summary>

| Felt | Påkrævet | Type | Beskrivelse | Eksempel |
|---|:---:|---|---|---|
| `Id` | ✓ | Tekst | Myndighedens eget id for informationen.<br>(Myndigheden skal sikre, at dette id er unikt inden for myndigheden og inden for informationstypen.<br>Hvis id'et ikke er unikt inden for myndigheden og inden for informationstypen, vil der være risiko for utilsigtede overskrivninger.)<br>(Maksimalt 100 tegn.) | INFO-550e8400-e29b-41d4-a716-4466 |
| `Systemnavn` | ✓ | Tekst | Myndighedens eget systemnavn.<br>(Myndigheden skal sikre, at dette navn er unikt inden for myndigheden.<br>Hvis systemnavnet ikke er unikt inden for myndigheden, vil der være risiko for utilsigtede overskrivninger.)<br>(Maksimalt 20 tegn.) | Nemrefusion |
| `Afsender-CVR` | ✓ | CVR-nummer | CVR-nummeret for den myndighed, der er registreret som afsender på informationen | 10150817 |
| `Afsendernavn` | ✓ | Tekst | Angiver navnet på den myndighed, der vises som afsender af informationen i Mit Virk.<br>(Maksimalt 200 tegn.) | Erhvervsstyrelsen |
| `Modtager` | ✓ | Modtager | Angiver hvilken virksomhed informationen er tiltænkt. | `cvr`: 30004000 |
| `Titel` | ✓ | Tekst | Tilladelsens titel<br>(Maksimalt 70 tegn.) | Fuld autorisation som elinstallatørvirksomhed (EFUL-09654) |
| `Visningsperiode` |  | Visningsperiode | Angiver perioden, hvor informationen skal vises i Mit Virk. Hvis perioden ikke er angivet, vises informationen fra det tidspunkt, hvor informationen oprettes og til "for evigt". | `fra`: 2025-01-01T12:00:00Z<br>`til`: 2026-01-01T12:00:00Z |
| `Beskrivelse` |  | Tekst | Brugervendt tekst, der beskriver tilladelsen. Teksten kan indeholde links og afsnitsskift.<br>(Maksimalt 1000 tegn.) | Dette er en tekst med et &#91;link&#93;(https&#58;//www.eksempel.dk) og et afsnitsskift.<br><br>Her er et nyt afsnit. |
| `Handlingslink` |  | Link | Link til den primære handling, som kan udføres i forbindelse med tilladelsen. Linket består af en url og en linktekst. | `url`: https&#58;//example.com/indberetning/<br>`linktekst`: Gå til indberetning |
| `Andre links` |  | Liste af Link | Hvis der er behov for at linke til andet end den primære handling, så kan man tilføje et eller flere andre links. Hvert link består af en url og en linktekst. | - Link 1:<br>&nbsp;&nbsp;&nbsp;`url`: https&#58;//www.eksempel.dk/goer-noget-andet/<br>&nbsp;&nbsp;&nbsp;`linktekst`: Gør noget andet<br>- Link 2:<br>&nbsp;&nbsp;&nbsp;`url`: https&#58;//www.eksempel.dk/goer-noget-tredje/<br>&nbsp;&nbsp;&nbsp;`linktekst`: Gør noget tredje |
| `Referencenummer` |  | Referencenummer | Myndighedens egen reference til informationen. Denne vises til brugeren i Mit Virk, så brugeren kan referere til den i forbindelse med eventuelle henvendelser direkte til myndigheden.  Referencen består af en ledetekst og et id. | `ledetekst`: Autorisationsnummer<br>`id`: AUT#12345 |
| `Gyldig-fra-tidspunkt` |  | Tidspunkt | Dato og klokkeslæt for, hvornår tilladelsen er gyldig fra. | 2025-06-06T12:00:00Z |
| `Udløbstidspunkt` |  | Tidspunkt | Dato og klokkeslæt for, hvornår tilladelsen holder op med at være gyldig. | 2025-06-06T12:00:00Z |
| `Påmindelse-om-fornyelse-tidspunkt` |  | Tidspunkt | Dato og klokkeslæt for, hvornår myndigheden ønsker at påminde virksomheden, om at tilladelsen bør fornyes. På dette tidspunkt skifter tilladelsen status fra 'Gyldig' til 'Kan fornyes'. Hvis feltet ikke er sat, vil tilladelsen aldrig skifte status til 'Kan fornyes'. | 2025-06-06T12:00:00Z |
| `Kontrolinstans` |  | Tekst | Navnet på den eksterne part, der udfører kontrol på vegne af den afsendende myndighed.<br>(Maksimalt 70 tegn.) | TEKNIQ Kvalitet ApS |
| `FagligtAnsvarlige` |  | Liste af string | Liste af navne på den eller de personer, som er fagligt ansvarlige for tilladelsen. | - Tekst 1:<br>&nbsp;&nbsp;&nbsp;Hans Hansen<br>- Tekst 2:<br>&nbsp;&nbsp;&nbsp;Hanne Hansdottir |
| `RedigerFagligtAnsvarlige` |  | Link | Link til at redigere listen af fagligt ansvarlige for tilladelsen. Linket består af en url og en linktekst. | `url`: https&#58;//example.com/indberetning/<br>`linktekst`: Gå til indberetning |

</details>

<details>
<summary><span style="font-size: 1.3em;">Varebilstilladelser</span></summary>

| Felt | Påkrævet | Type | Beskrivelse | Eksempel |
|---|:---:|---|---|---|
| `Id` | ✓ | Tekst | Myndighedens eget id for informationen.<br>(Myndigheden skal sikre, at dette id er unikt inden for myndigheden og inden for informationstypen.<br>Hvis id'et ikke er unikt inden for myndigheden og inden for informationstypen, vil der være risiko for utilsigtede overskrivninger.)<br>(Maksimalt 100 tegn.) | INFO-550e8400-e29b-41d4-a716-4466 |
| `Systemnavn` | ✓ | Tekst | Myndighedens eget systemnavn.<br>(Myndigheden skal sikre, at dette navn er unikt inden for myndigheden.<br>Hvis systemnavnet ikke er unikt inden for myndigheden, vil der være risiko for utilsigtede overskrivninger.)<br>(Maksimalt 20 tegn.) | Nemrefusion |
| `Afsender-CVR` | ✓ | CVR-nummer | CVR-nummeret for den myndighed, der er registreret som afsender på informationen | 10150817 |
| `Afsendernavn` | ✓ | Tekst | Angiver navnet på den myndighed, der vises som afsender af informationen i Mit Virk.<br>(Maksimalt 200 tegn.) | Erhvervsstyrelsen |
| `Modtager` | ✓ | Modtager | Angiver hvilken virksomhed informationen er tiltænkt. | `cvr`: 30004000 |
| `Titel` | ✓ | Tekst | Tilladelsens titel<br>(Maksimalt 70 tegn.) | VUB-bevis (Varebil under 3.500 kg) - 2023-0001 |
| `Visningsperiode` |  | Visningsperiode | Angiver perioden, hvor informationen skal vises i Mit Virk. Hvis perioden ikke er angivet, vises informationen fra det tidspunkt, hvor informationen oprettes og til "for evigt". | `fra`: 2025-01-01T12:00:00Z<br>`til`: 2026-01-01T12:00:00Z |
| `Beskrivelse` |  | Tekst | Brugervendt tekst, der beskriver tilladelsen. Teksten kan indeholde links og afsnitsskift.<br>(Maksimalt 1000 tegn.) | Dette er en tekst med et &#91;link&#93;(https&#58;//www.eksempel.dk) og et afsnitsskift.<br><br>Her er et nyt afsnit. |
| `Handlingslink` |  | Link | Link til den primære handling, som kan udføres i forbindelse med tilladelsen. Linket består af en url og en linktekst. | `url`: https&#58;//example.com/indberetning/<br>`linktekst`: Gå til indberetning |
| `Andre links` |  | Liste af Link | Hvis der er behov for at linke til andet end den primære handling, så kan man tilføje et eller flere andre links. Hvert link består af en url og en linktekst. | - Link 1:<br>&nbsp;&nbsp;&nbsp;`url`: https&#58;//www.eksempel.dk/goer-noget-andet/<br>&nbsp;&nbsp;&nbsp;`linktekst`: Gør noget andet<br>- Link 2:<br>&nbsp;&nbsp;&nbsp;`url`: https&#58;//www.eksempel.dk/goer-noget-tredje/<br>&nbsp;&nbsp;&nbsp;`linktekst`: Gør noget tredje |
| `Referencenummer` |  | Referencenummer | Myndighedens egen reference til informationen. Denne vises til brugeren i Mit Virk, så brugeren kan referere til den i forbindelse med eventuelle henvendelser direkte til myndigheden.  Referencen består af en ledetekst og et id. | `ledetekst`: Tilladelsesnummer<br>`id`: T12345 |
| `Gyldig-fra-tidspunkt` |  | Tidspunkt | Dato og klokkeslæt for, hvornår tilladelsen er gyldig fra. | 2025-06-06T12:00:00Z |
| `Udløbstidspunkt` |  | Tidspunkt | Dato og klokkeslæt for, hvornår tilladelsen holder op med at være gyldig. | 2025-06-06T12:00:00Z |
| `Påmindelse-om-fornyelse-tidspunkt` |  | Tidspunkt | Dato og klokkeslæt for, hvornår myndigheden ønsker at påminde virksomheden, om at tilladelsen bør fornyes. På dette tidspunkt skifter tilladelsen status fra 'Gyldig' til 'Kan fornyes'. Hvis feltet ikke er sat, vil tilladelsen aldrig skifte status til 'Kan fornyes'. | 2025-06-06T12:00:00Z |
| `Registreringsnummer` |  | Tekst | Registreringsnummeret på det køretøj, som tilladelsen gælder for.<br>(Maksimalt 20 tegn.) | YE54451 |

</details>

<details>
<summary><span style="font-size: 1.3em;">EPT-tilladelser</span></summary>

| Felt | Påkrævet | Type | Beskrivelse | Eksempel |
|---|:---:|---|---|---|
| `Id` | ✓ | Tekst | Myndighedens eget id for informationen.<br>(Myndigheden skal sikre, at dette id er unikt inden for myndigheden og inden for informationstypen.<br>Hvis id'et ikke er unikt inden for myndigheden og inden for informationstypen, vil der være risiko for utilsigtede overskrivninger.)<br>(Maksimalt 100 tegn.) | INFO-550e8400-e29b-41d4-a716-4466 |
| `Systemnavn` | ✓ | Tekst | Myndighedens eget systemnavn.<br>(Myndigheden skal sikre, at dette navn er unikt inden for myndigheden.<br>Hvis systemnavnet ikke er unikt inden for myndigheden, vil der være risiko for utilsigtede overskrivninger.)<br>(Maksimalt 20 tegn.) | Nemrefusion |
| `Afsender-CVR` | ✓ | CVR-nummer | CVR-nummeret for den myndighed, der er registreret som afsender på informationen | 10150817 |
| `Afsendernavn` | ✓ | Tekst | Angiver navnet på den myndighed, der vises som afsender af informationen i Mit Virk.<br>(Maksimalt 200 tegn.) | Erhvervsstyrelsen |
| `Modtager` | ✓ | Modtager | Angiver hvilken virksomhed informationen er tiltænkt. | `cvr`: 30004000 |
| `Titel` | ✓ | Tekst | Tilladelsens titel<br>(Maksimalt 70 tegn.) | Tilladelse til erhvervsmæssig persontransport - TTEPT-987 |
| `Visningsperiode` |  | Visningsperiode | Angiver perioden, hvor informationen skal vises i Mit Virk. Hvis perioden ikke er angivet, vises informationen fra det tidspunkt, hvor informationen oprettes og til "for evigt". | `fra`: 2025-01-01T12:00:00Z<br>`til`: 2026-01-01T12:00:00Z |
| `Beskrivelse` |  | Tekst | Brugervendt tekst, der beskriver tilladelsen. Teksten kan indeholde links og afsnitsskift.<br>(Maksimalt 1000 tegn.) | Dette er en tekst med et &#91;link&#93;(https&#58;//www.eksempel.dk) og et afsnitsskift.<br><br>Her er et nyt afsnit. |
| `Handlingslink` |  | Link | Link til den primære handling, som kan udføres i forbindelse med tilladelsen. Linket består af en url og en linktekst. | `url`: https&#58;//example.com/indberetning/<br>`linktekst`: Gå til indberetning |
| `Andre links` |  | Liste af Link | Hvis der er behov for at linke til andet end den primære handling, så kan man tilføje et eller flere andre links. Hvert link består af en url og en linktekst. | - Link 1:<br>&nbsp;&nbsp;&nbsp;`url`: https&#58;//www.eksempel.dk/goer-noget-andet/<br>&nbsp;&nbsp;&nbsp;`linktekst`: Gør noget andet<br>- Link 2:<br>&nbsp;&nbsp;&nbsp;`url`: https&#58;//www.eksempel.dk/goer-noget-tredje/<br>&nbsp;&nbsp;&nbsp;`linktekst`: Gør noget tredje |
| `Referencenummer` |  | Referencenummer | Myndighedens egen reference til informationen. Denne vises til brugeren i Mit Virk, så brugeren kan referere til den i forbindelse med eventuelle henvendelser direkte til myndigheden.  Referencen består af en ledetekst og et id. | `ledetekst`: Tilladelsesnummer<br>`id`: T12345 |
| `Gyldig-fra-tidspunkt` |  | Tidspunkt | Dato og klokkeslæt for, hvornår tilladelsen er gyldig fra. | 2025-06-06T12:00:00Z |
| `Udløbstidspunkt` |  | Tidspunkt | Dato og klokkeslæt for, hvornår tilladelsen holder op med at være gyldig. | 2025-06-06T12:00:00Z |
| `Påmindelse-om-fornyelse-tidspunkt` |  | Tidspunkt | Dato og klokkeslæt for, hvornår myndigheden ønsker at påminde virksomheden, om at tilladelsen bør fornyes. På dette tidspunkt skifter tilladelsen status fra 'Gyldig' til 'Kan fornyes'. Hvis feltet ikke er sat, vil tilladelsen aldrig skifte status til 'Kan fornyes'. | 2025-06-06T12:00:00Z |
| `Registreringsnummer` |  | Tekst | Registreringsnummeret på det køretøj, som tilladelsen gælder for.<br>(Maksimalt 20 tegn.) | YE54451 |

</details>

<details>
<summary><span style="font-size: 1.3em;">Bustilladelser</span></summary>

| Felt | Påkrævet | Type | Beskrivelse | Eksempel |
|---|:---:|---|---|---|
| `Id` | ✓ | Tekst | Myndighedens eget id for informationen.<br>(Myndigheden skal sikre, at dette id er unikt inden for myndigheden og inden for informationstypen.<br>Hvis id'et ikke er unikt inden for myndigheden og inden for informationstypen, vil der være risiko for utilsigtede overskrivninger.)<br>(Maksimalt 100 tegn.) | INFO-550e8400-e29b-41d4-a716-4466 |
| `Systemnavn` | ✓ | Tekst | Myndighedens eget systemnavn.<br>(Myndigheden skal sikre, at dette navn er unikt inden for myndigheden.<br>Hvis systemnavnet ikke er unikt inden for myndigheden, vil der være risiko for utilsigtede overskrivninger.)<br>(Maksimalt 20 tegn.) | Nemrefusion |
| `Afsender-CVR` | ✓ | CVR-nummer | CVR-nummeret for den myndighed, der er registreret som afsender på informationen | 10150817 |
| `Afsendernavn` | ✓ | Tekst | Angiver navnet på den myndighed, der vises som afsender af informationen i Mit Virk.<br>(Maksimalt 200 tegn.) | Erhvervsstyrelsen |
| `Modtager` | ✓ | Modtager | Angiver hvilken virksomhed informationen er tiltænkt. | `cvr`: 30004000 |
| `Titel` | ✓ | Tekst | Tilladelsens titel<br>(Maksimalt 70 tegn.) | Fællesskabstilladelse (B654321) |
| `Visningsperiode` |  | Visningsperiode | Angiver perioden, hvor informationen skal vises i Mit Virk. Hvis perioden ikke er angivet, vises informationen fra det tidspunkt, hvor informationen oprettes og til "for evigt". | `fra`: 2025-01-01T12:00:00Z<br>`til`: 2026-01-01T12:00:00Z |
| `Beskrivelse` |  | Tekst | Brugervendt tekst, der beskriver tilladelsen. Teksten kan indeholde links og afsnitsskift.<br>(Maksimalt 1000 tegn.) | Dette er en tekst med et &#91;link&#93;(https&#58;//www.eksempel.dk) og et afsnitsskift.<br><br>Her er et nyt afsnit. |
| `Handlingslink` |  | Link | Link til den primære handling, som kan udføres i forbindelse med tilladelsen. Linket består af en url og en linktekst. | `url`: https&#58;//example.com/indberetning/<br>`linktekst`: Gå til indberetning |
| `Andre links` |  | Liste af Link | Hvis der er behov for at linke til andet end den primære handling, så kan man tilføje et eller flere andre links. Hvert link består af en url og en linktekst. | - Link 1:<br>&nbsp;&nbsp;&nbsp;`url`: https&#58;//www.eksempel.dk/goer-noget-andet/<br>&nbsp;&nbsp;&nbsp;`linktekst`: Gør noget andet<br>- Link 2:<br>&nbsp;&nbsp;&nbsp;`url`: https&#58;//www.eksempel.dk/goer-noget-tredje/<br>&nbsp;&nbsp;&nbsp;`linktekst`: Gør noget tredje |
| `Referencenummer` |  | Referencenummer | Myndighedens egen reference til informationen. Denne vises til brugeren i Mit Virk, så brugeren kan referere til den i forbindelse med eventuelle henvendelser direkte til myndigheden.  Referencen består af en ledetekst og et id. | `ledetekst`: Tilladelsesnummer<br>`id`: T12345 |
| `Gyldig-fra-tidspunkt` |  | Tidspunkt | Dato og klokkeslæt for, hvornår tilladelsen er gyldig fra. | 2025-06-06T12:00:00Z |
| `Udløbstidspunkt` |  | Tidspunkt | Dato og klokkeslæt for, hvornår tilladelsen holder op med at være gyldig. | 2025-06-06T12:00:00Z |
| `Påmindelse-om-fornyelse-tidspunkt` |  | Tidspunkt | Dato og klokkeslæt for, hvornår myndigheden ønsker at påminde virksomheden, om at tilladelsen bør fornyes. På dette tidspunkt skifter tilladelsen status fra 'Gyldig' til 'Kan fornyes'. Hvis feltet ikke er sat, vil tilladelsen aldrig skifte status til 'Kan fornyes'. | 2025-06-06T12:00:00Z |
| `Bekræftede kopier` |  | Liste af string | En liste af id'er for de bekræftede kopier, som findes til hovedtilladelsen. | - Tekst 1:<br>&nbsp;&nbsp;&nbsp;Bus universal Kopi 90321<br>- Tekst 2:<br>&nbsp;&nbsp;&nbsp;Bus universal Kopi 90322 |
| `Redigér-bekræftede-kopier-link` |  | Link | Angiver link, der vises på en given informationstype. Et link består af en url og en linktekst. | `url`: https&#58;//example.com/indberetning/<br>`linktekst`: Gå til indberetning |
| `Transportledere` |  | Liste af string | Liste af navne på den eller de transportledere, der er tilknyttet tilladelsen. | - Tekst 1:<br>&nbsp;&nbsp;&nbsp;Hans Hansen<br>- Tekst 2:<br>&nbsp;&nbsp;&nbsp;Hanne Hansdottir |
| `Redigér-transportledere-link` |  | Link | Link til at redigere listen af transportledere for tilladelsen. Linket består af en url og en linktekst. | `url`: https&#58;//example.com/indberetning/<br>`linktekst`: Gå til indberetning |

</details>

<details>
<summary><span style="font-size: 1.3em;">Gods (Lastbil)-tilladelser</span></summary>

| Felt | Påkrævet | Type | Beskrivelse | Eksempel |
|---|:---:|---|---|---|
| `Id` | ✓ | Tekst | Myndighedens eget id for informationen.<br>(Myndigheden skal sikre, at dette id er unikt inden for myndigheden og inden for informationstypen.<br>Hvis id'et ikke er unikt inden for myndigheden og inden for informationstypen, vil der være risiko for utilsigtede overskrivninger.)<br>(Maksimalt 100 tegn.) | INFO-550e8400-e29b-41d4-a716-4466 |
| `Systemnavn` | ✓ | Tekst | Myndighedens eget systemnavn.<br>(Myndigheden skal sikre, at dette navn er unikt inden for myndigheden.<br>Hvis systemnavnet ikke er unikt inden for myndigheden, vil der være risiko for utilsigtede overskrivninger.)<br>(Maksimalt 20 tegn.) | Nemrefusion |
| `Afsender-CVR` | ✓ | CVR-nummer | CVR-nummeret for den myndighed, der er registreret som afsender på informationen | 10150817 |
| `Afsendernavn` | ✓ | Tekst | Angiver navnet på den myndighed, der vises som afsender af informationen i Mit Virk.<br>(Maksimalt 200 tegn.) | Erhvervsstyrelsen |
| `Modtager` | ✓ | Modtager | Angiver hvilken virksomhed informationen er tiltænkt. | `cvr`: 30004000 |
| `Titel` | ✓ | Tekst | Tilladelsens titel<br>(Maksimalt 70 tegn.) | ADR-tilladelse - YE54451 |
| `Visningsperiode` |  | Visningsperiode | Angiver perioden, hvor informationen skal vises i Mit Virk. Hvis perioden ikke er angivet, vises informationen fra det tidspunkt, hvor informationen oprettes og til "for evigt". | `fra`: 2025-01-01T12:00:00Z<br>`til`: 2026-01-01T12:00:00Z |
| `Beskrivelse` |  | Tekst | Brugervendt tekst, der beskriver tilladelsen. Teksten kan indeholde links og afsnitsskift.<br>(Maksimalt 1000 tegn.) | Dette er en tekst med et &#91;link&#93;(https&#58;//www.eksempel.dk) og et afsnitsskift.<br><br>Her er et nyt afsnit. |
| `Handlingslink` |  | Link | Link til den primære handling, som kan udføres i forbindelse med tilladelsen. Linket består af en url og en linktekst. | `url`: https&#58;//example.com/indberetning/<br>`linktekst`: Gå til indberetning |
| `Andre links` |  | Liste af Link | Hvis der er behov for at linke til andet end den primære handling, så kan man tilføje et eller flere andre links. Hvert link består af en url og en linktekst. | - Link 1:<br>&nbsp;&nbsp;&nbsp;`url`: https&#58;//www.eksempel.dk/goer-noget-andet/<br>&nbsp;&nbsp;&nbsp;`linktekst`: Gør noget andet<br>- Link 2:<br>&nbsp;&nbsp;&nbsp;`url`: https&#58;//www.eksempel.dk/goer-noget-tredje/<br>&nbsp;&nbsp;&nbsp;`linktekst`: Gør noget tredje |
| `Referencenummer` |  | Referencenummer | Myndighedens egen reference til informationen. Denne vises til brugeren i Mit Virk, så brugeren kan referere til den i forbindelse med eventuelle henvendelser direkte til myndigheden.  Referencen består af en ledetekst og et id. | `ledetekst`: Tilladelsesnummer<br>`id`: T12345 |
| `Gyldig-fra-tidspunkt` |  | Tidspunkt | Dato og klokkeslæt for, hvornår tilladelsen er gyldig fra. | 2025-06-06T12:00:00Z |
| `Udløbstidspunkt` |  | Tidspunkt | Dato og klokkeslæt for, hvornår tilladelsen holder op med at være gyldig. | 2025-06-06T12:00:00Z |
| `Påmindelse-om-fornyelse-tidspunkt` |  | Tidspunkt | Dato og klokkeslæt for, hvornår myndigheden ønsker at påminde virksomheden, om at tilladelsen bør fornyes. På dette tidspunkt skifter tilladelsen status fra 'Gyldig' til 'Kan fornyes'. Hvis feltet ikke er sat, vil tilladelsen aldrig skifte status til 'Kan fornyes'. | 2025-06-06T12:00:00Z |
| `Bekræftede kopier` |  | Liste af string | En liste af id'er for de bekræftede kopier, som findes til hovedtilladelsen. | - Tekst 1:<br>&nbsp;&nbsp;&nbsp;Gods universal Kopi 90321<br>- Tekst 2:<br>&nbsp;&nbsp;&nbsp;Gods universal Kopi 90322 |
| `Redigér-bekræftede-kopier-link` |  | Link | Angiver link, der vises på en given informationstype. Et link består af en url og en linktekst. | `url`: https&#58;//example.com/indberetning/<br>`linktekst`: Gå til indberetning |
| `Transportledere` |  | Liste af string | Liste af navne på den eller de personer, som er transportledere for tilladelsen. | - Tekst 1:<br>&nbsp;&nbsp;&nbsp;Hans Hansen<br>- Tekst 2:<br>&nbsp;&nbsp;&nbsp;Hanne Hansdottir |
| `Redigér-transportledere-link` |  | Link | Link til at redigere listen af transportledere for tilladelsen. Linket består af en url og en linktekst. | `url`: https&#58;//example.com/indberetning/<br>`linktekst`: Gå til indberetning |

</details>

### Undertyperne

Det gælder for undertyperne som for informationstyperne, at de består af andre undertyper og/eller af simple felter, samt at nogle felter er påkrævede, mens andre er valgfri.<br>Tabellerne nedenfor angiver, hvilke undertyper og/eller simple felter de enkelte undertyper består af.

<details>
<summary><span style="font-size: 1.3em;">Modtager</span></summary>

Angiver hvilken virksomhed informationen er tiltænkt.

| Felt | Påkrævet | Type | Beskrivelse | Eksempel |
|---|:---:|---|---|---|
| `CVR` | ✓ | CVR-nummer | Et CVR-nummer (består af 8 cifre). | 10150817 |
| `Adgangsbegrænsning` |  | Liste af object | Giver mulighed for at angive adgangsbegrænsninger for informationen.<br>Adgangsbegrænsningen er struktureret som en DNF (Disjunktiv Normalform).<br>De privilegier der angives, skal matche de privilegier, som brugeren har via MitID Erhverv, som er delt med Virk. | - object 1:<br>&nbsp;&nbsp;&nbsp;`privilegier`: urn:dk:virk:read |

</details>

<details>
<summary><span style="font-size: 1.3em;">Visningsperiode</span></summary>

Angiver perioden, hvor informationen skal vises i Mit Virk. Hvis perioden ikke er angivet, vises informationen fra det tidspunkt, hvor informationen oprettes og til "for evigt".

| Felt | Påkrævet | Type | Beskrivelse | Eksempel |
|---|:---:|---|---|---|
| `Fra` |  | Tidspunkt | Dato og klokkeslæt for, hvornår informationen skal vises fra. Hvis den ikke er sat, vises informationen fra den oprettes. Fra-tidspunkt skal være før Til-tidspunkt. | 2025-06-06T12:00:00Z |
| `Til` |  | Tidspunkt | Dato og klokkeslæt for, hvornår informationen skal vises til. Hvis den ikke er sat, vises informationen til "for evigt". Til-tidspunkt skal være efter Fra-tidspunkt. | 2025-06-06T12:00:00Z |

</details>

<details>
<summary><span style="font-size: 1.3em;">Referencenummer</span></summary>

Myndighedens egen reference til informationen. Denne vises til brugeren i Mit Virk, så brugeren kan referere til den i forbindelse med eventuelle henvendelser direkte til myndigheden.  Referencen består af en ledetekst og et id.

| Felt | Påkrævet | Type | Beskrivelse | Eksempel |
|---|:---:|---|---|---|
| `Id` | ✓ | Tekst | Id'et for den reference, som myndigheden anvender.<br>(Maksimalt 100 tegn.) | X26-AA-11-BB |
| `Referencenummer-navn` | ✓ | Tekst | Navnet for eller beskrivelsen af den reference, som myndigheden anvender.<br>(Maksimalt 30 tegn.) | Sagsnummer |

</details>

<details>
<summary><span style="font-size: 1.3em;">Link</span></summary>

Angiver link, der vises på en given informationstype. Et link består af en url og en linktekst.

| Felt | Påkrævet | Type | Beskrivelse | Eksempel |
|---|:---:|---|---|---|
| `URL` | ✓ | Tekst | (Maksimalt 2048 tegn.) | https&#58;//example.com/indberetning/ |
| `Linktekst` | ✓ | Tekst | (Maksimalt 50 tegn.) | Gå til indberetning |

</details>

<details>
<summary><span style="font-size: 1.3em;">Tidspunkt</span></summary>

*Tidspunkt* er typen: _Tekst_.
Et tidsstempel i ISO-8601 format, UTC tid.

</details>

<details>
<summary><span style="font-size: 1.3em;">Part</span></summary>

*Part* er typen: _Tekst_.
Angiver hvilken part, en sag afventer handling fra. (Kan kun angives som VIRKSOMHED, MYNDIGHED eller TREDJEPART)

</details>
