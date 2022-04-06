## Introduktion
Denne guide giver et overblik over hvilke ting du som udvikler skal forholde dig til, når din myndighed skal PUSH'e data ind i Mit Virk.
Du får en step-by-step om hvilke forudsætninger og krav der er for at integrationen til Mit Virk, bliver successfuldt.

## IP Spærring
Der er ikke opsat IP spærring.

# Flow
Nedenstående billede beskriver og viser flowet (de forskellige step), når der PUSH'es data ind i Mit Virk.
![Flow over push af data](https://github.com/Erhvervsstyrelsen/Mit-Virk/blob/main/flow.png)

## SSL Verification
Ved PUSH skal der medsendes et funktionscertifikat (SSL certifikat), hvoraf der tjekkes om certifikatet er gyldigt. Hvis det ikke er gyldigt, smides en fejlkode 403 tilbage.

## CVR Verification
Herefter tjekkes det om CVR-nummeret som står inde i certifikatet findes i Mit Virk's Grantlist. Hvis den ikke gør smides en fejlkode 401 tilbage. 
_Grantlisten, er en liste af CVR-numre som har tilladelse til at pushe data ind i Mit Virk._

## Validate payload
Til sidst laves der et tjek på payloaden, om den indeholder lovlig data. Det kan fx være max længder, tjek af typer, tjek om de krævede felter eksisterer.

Hvis alt går godt, og vi gemmer data'ene successfuldt, svarer servicen tilbage med en 201.

# Swagger
En fuld oversigt over endpoints og datamodeller findes her: [Swagger](https://api.virk.dk/vo/v1/openapi)

# Miljøer
## Produktion
`https://api.virk.dk`

## Test
`https://api.pilot.virk.dk`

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
```shell
curl --request POST \
  --url https://api.virk.dk/vo/v1/besked \
  --header 'Content-Type: application/json' \
  --cert <sti til certifikat>  \ 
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
```php
$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://api.virk.dk/vo/v1/besked",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 30,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "POST",
  CURLOPT_POSTFIELDS => "{\n        \"id\": \"TUI-30714024-1646664363363\",\n        \"gyldighedsperiode\": {\n          \"fraDato\": \"2022-03-06T14:47:50.499Z\",\n          \"tilDato\": \"2022-03-10T14:47:50.499Z\"\n        },\n        \"primaerPart\": {\n          \"partType\": \"CVR\",\n          \"identifikator\": \"30714024\"\n        },\n        \"myndighed\": {\n          \"cvr\": \"10150817\"\n        },\n        \"titel\": \"suppe\",\n        \"beskrivelse\": \"test-beskrivelse-1\",\n        \"handlingsLink\": {\n          \"url\": \"www.dr.dk\",\n          \"titel\": \"DANMARKS RADIO\",\n          \"ariaLabel\": \"DANMARKS RADIO\"\n        }\n      }",
  CURLOPT_HTTPHEADER => [
    "Content-Type: application/json"
  ],
]);

$response = curl_exec($curl);
$err = curl_error($curl);

curl_close($curl);
```

## Java
```java
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.virk.dk/vo/v1/besked"))
    .header("Content-Type", "application/json")
    .method("POST", HttpRequest.BodyPublishers.ofString("{\n        \"id\": \"TUI-30714024-1646664363363\",\n        \"gyldighedsperiode\": {\n          \"fraDato\": \"2022-03-06T14:47:50.499Z\",\n          \"tilDato\": \"2022-03-10T14:47:50.499Z\"\n        },\n        \"primaerPart\": {\n          \"partType\": \"CVR\",\n          \"identifikator\": \"30714024\"\n        },\n        \"myndighed\": {\n          \"cvr\": \"10150817\"\n        },\n        \"titel\": \"suppe\",\n        \"beskrivelse\": \"test-beskrivelse-1\",\n        \"handlingsLink\": {\n          \"url\": \"www.dr.dk\",\n          \"titel\": \"DANMARKS RADIO\",\n          \"ariaLabel\": \"DANMARKS RADIO\"\n        }\n      }"))
    .build();

HttpResponse<String> response = HttpClient.newHttpClient().send(request, HttpResponse.BodyHandlers.ofString());
System.out.println(response.body());
```

## Node.js
```javascript
var axios = require("axios").default;

var options = {
  method: 'POST',
  url: 'https://api.virk.dk/vo/v1/besked',
  headers: {'Content-Type': 'application/json'},
  data: {
    id: 'TUI-30714024-1646664363363',
    gyldighedsperiode: {fraDato: '2022-03-06T14:47:50.499Z', tilDato: '2022-03-10T14:47:50.499Z'},
    primaerPart: {partType: 'CVR', identifikator: '30714024'},
    myndighed: {cvr: '10150817'},
    titel: 'suppe',
    beskrivelse: 'test-beskrivelse-1',
    handlingsLink: {url: 'www.dr.dk', titel: 'DANMARKS RADIO', ariaLabel: 'DANMARKS RADIO'}
  }
};

axios.request(options).then(function (response) {
  console.log(response.data);
}).catch(function (error) {
  console.error(error);
});
```