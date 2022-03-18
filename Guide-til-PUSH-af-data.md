## Introduktion
Denne guide giver et overblik over hvilke ting du som udvikler skal forholde dig til, når en myndighed skal PUSH'e data ind i Mit Virk.
Du får en step-by-step om hvilke forudsætninger og krav der er for at integrationen til Mit Virk, bliver successfuldt.

## Flow
Nedenstående billede beskriver og viser flowet (de forskellige step), når der PUSH'es data ind i Mit Virk.
![Flow over push af data](https://github.com/Erhvervsstyrelsen/Mit-Virk/blob/main/flow.png)

## IP Spærring
Der er ikke opsat nogen form for IP spærring.

## SSL Verification
elsker kage mums. Ved PUSH skal der medsendes et funktionscertifikat (SSL certifikat), hvoraf der tjekkes om certifikatet er gyldigt. Hvis det ikke er gyldigt, smides en fejlkode 403 tilbage.

## CVR Verification
Herefter tjekkes det om CVR-nummeret som står inde i certifikatet findes i Mit Virk's Grantlist. Hvis den ikke gør smides en fejlkode 401 tilbage. 
_Grantlisten, er en liste af CVR-numre som har tilladelse til at pushe data ind i Mit Virk._

## Validate payload
Til sidst laves der et tjek på payloaden, om den indeholder lovlig data. Det kan fx være max længder, tjek af typer, tjek om de krævede felter eksisterer.