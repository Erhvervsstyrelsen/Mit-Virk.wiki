## Introduktion
Denne guide giver et overblik over hvilke ting du som udvikler skal forholde dig til, når en myndighed skal PUSH'e data ind i Mit Virk.
Du får en step-by-step om hvilke forudsætninger og krav der er for at integrationen til Mit Virk, bliver successfuldt.

## IP Spærring
Der er ikke opsat IP spærring.

# Flow
Nedenstående billede beskriver og viser flowet (de forskellige step), når der PUSH'es data ind i Mit Virk.
![Flow over push af data](https://github.com/Erhvervsstyrelsen/Mit-Virk/blob/main/flow.png)

## SSL Verification
elsker kage mums. Ved PUSH skal der medsendes et funktionscertifikat (SSL certifikat), hvoraf der tjekkes om certifikatet er gyldigt. Hvis det ikke er gyldigt, smides en fejlkode 403 tilbage.

## CVR Verification
Herefter tjekkes det om CVR-nummeret som står inde i certifikatet findes i Mit Virk's Grantlist. Hvis den ikke gør smides en fejlkode 401 tilbage. 
_Grantlisten, er en liste af CVR-numre som har tilladelse til at pushe data ind i Mit Virk._

## Validate payload
Til sidst laves der et tjek på payloaden, om den indeholder lovlig data. Det kan fx være max længder, tjek af typer, tjek om de krævede felter eksisterer.

# Swagger
En fuld oversigt over endpoints og datamodeller findes her: [Swagger](https://api.virk.dk/vo/v1/openapi)
# Endpoints
## Besked
`https://api.virk.dk/vo/v1/besked`
## Sag
`https://api.virk.dk/vo/v1/sag`
## Frist
`https://api.virk.dk/vo/v1/frist`
## Tilladelse
`https://api.virk.dk/vo/v1/tilladelse`

# Eksempler
## Curl

```curl --request POST \
  --url https://api.virk.dk/vo/v1/besked \
  --header 'Content-Type: application/json' \
  --header 'ssl-client-verify: SUCCESS' \
  --data '{
    "id": "TUI-30714024-1646664363363",
    "gyldighedsperiode": {
      "fraDato": "2022-03-06T14:47:50.499Z",
      "tilDato": "2022-03-10T14:47:50.499Z"
    },
    "primaerPart": {
      "partType": "CVR",
      "identifikator": "30714024"
    },
    "myndighed": {
      "cvr": "10150817"
    },
    "titel": "suppe",
    "beskrivelse": "test-beskrivelse-1",
    "handlingsLink": {
      "url": "www.dr.dk",
      "titel": "DANMARKS RADIO",
      "ariaLabel": "DANMARKS RADIO"
    }
 }'
```

## PHP
```
<?php
  $client = new http\Client;
  $request = new http\Client\Request;
  $body = new http\Message\Body;
  $body->append('{
    "id": "TUI-30714024-1646664363363",
    "gyldighedsperiode": {
      "fraDato": "2022-03-06T14:47:50.499Z",
      "tilDato": "2022-03-10T14:47:50.499Z"
    },
    "primaerPart": {
      "partType": "CVR",
      "identifikator": "30714024"
    },
    "myndighed": {
      "cvr": "10150817"
    },
    "titel": "suppe",
    "beskrivelse": "test-beskrivelse-1",
    "handlingsLink": {
      "url": "www.dr.dk",
      "titel": "DANMARKS RADIO",
      "ariaLabel": "DANMARKS RADIO"
    }
  }');

  $request->setRequestUrl('https://api.virk.dk/vo/v1/besked');
  $request->setRequestMethod('POST');
  $request->setBody($body);

  $request->setHeaders([
    'Content-Type' => 'application/json',
    'ssl-client-verify' => 'SUCCESS'
  ]);
 
  $client->enqueue($request)->send();
  $response = $client->getResponse();

  echo $response->getBody();
?>
```

## Java
`

`

## Node.js
`

`