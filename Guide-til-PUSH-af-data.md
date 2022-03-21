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
```php
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://dev2.virk.dk/graphql",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 30,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "POST",
  CURLOPT_POSTFIELDS => "{\"query\":\"query MVFrist {\\n  mvFristCollection(service: \\\"regnskab\\\") {\\n    total\\n    items {\\n      id\\n      titel\\n    }\\n  }\\n}\",\"variables\":{\"limit\":20,\"skip\":0,\"service\":\"virksomhedsaendringer\"},\"operationName\":\"MVFrist\"}",
  CURLOPT_HTTPHEADER => [
    "Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJjdnIiOiIzMDcxNDAyNCIsImNuIjoiTXVzdGFmYSBIYWtpbWkiLCJvcmciOiJOSU5FQ09OU1VMVCBBL1MiLCJ1aWQiOiJDVlI6MzA3MTQwMjQtUklEOjQ0OTQxMzg1IiwibWFpbCI6Im11aEBuaW5lLmRrIiwiaXNuZW1pZGFkbWluaXN0cmF0b3IiOmZhbHNlLCJyb2xlcyI6WyJESUFfQURNSU4iLCJFUl9BRE1JTiIsIk1JVFZJUktfQ01TX0FETUlOIiwiVklSS19DTVNfQURNSU4iLCJWSVJLX01ZTkRJR0hFRCJdLCJjcmVkdHlwZSI6Ik1PQ0VTIiwic3ViIjoiQz1ESyxPPU5JTkVDT05TVUxUIEEvUyAvLyBDVlI6MzA3MTQwMjQsQ049TXVzdGFmYSBIYWtpbWksU2VyaWFsPUNWUjozMDcxNDAyNC1SSUQ6NDQ5NDEzODUiLCJpYXQiOjE2NDc4NTMzMTksImV4cCI6MTY0Nzg1NTExOSwiaWF0X3MiOiIyMDIyLTAzLTIxVDA5OjAxOjU5LjAwMFoiLCJleHBfcyI6IjIwMjItMDMtMjFUMDk6MzE6NTkuMDAwWiIsImF1ZCI6IlZpcmsiLCJpc3MiOiJWaXJrL05lbUxvZ2luIn0.e4jIjVEiWMU6qxTcZMDhnt01LLdahwseOQHhnfcxgZnD22rF9kibPGDUVsQM4MN_RbNh2Pna2IjsP8LK40LD3r6iXAeBdxGxpADEQT63Zk-QCdJki1LLHSifZNsWj167js_Z_nFFYfv3iYSAUlX2lpv7oP3qroWfgtXHAZMWtB9dl1WgTyYTlAfBffIbU2Fno0oj2xzUgF4qa0O4NJI63HglXlD5_80P6m8APYeuVplaUaBSHXTO7TgRcLABFD7j3UvmvyYw5TJDAzeyGHp0MikdjpE40I3vgm63ADd8h1fqsVIGkWvgz9FYsJJyx-9MJgJy7P2SGEaSdtIble8pQw",
    "Content-Type: application/json"
  ],
]);

$response = curl_exec($curl);
$err = curl_error($curl);

curl_close($curl);

if ($err) {
  echo "cURL Error #:" . $err;
} else {
  echo $response;
}
?>
```

## Java
```java
HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.virk.dk/vo/v1/besked"))
    .header("Content-Type", "application/json")
    .header("ssl-client-verify", "SUCCESS")
    .method("POST", HttpRequest.BodyPublishers.ofString("{\n        \"id\": \"TUI-30714024-1646664363363\",\n        \"gyldighedsperiode\": {\n          \"fraDato\": \"2022-03-06T14:47:50.499Z\",\n          \"tilDato\": \"2022-03-10T14:47:50.499Z\"\n        },\n        \"primaerPart\": {\n          \"partType\": \"CVR\",\n          \"identifikator\": \"30714024\"\n        },\n        \"myndighed\": {\n          \"cvr\": \"10150817\"\n        },\n        \"titel\": \"suppe\",\n        \"beskrivelse\": \"test-beskrivelse-1\",\n        \"handlingsLink\": {\n          \"url\": \"www.dr.dk\",\n          \"titel\": \"DANMARKS RADIO\",\n          \"ariaLabel\": \"DANMARKS RADIO\"\n        }\n      }"))
    .build();

HttpResponse<String> response = HttpClient.newHttpClient().send(request, HttpResponse.BodyHandlers.ofString());
System.out.println(response.body());
```

## Node.js
```javascript
const http = require("https");

const options = {
  "method": "POST",
  "hostname": "api.virk.dk",
  "port": null,
  "path": "/vo/v1/besked",
  "headers": {
    "Content-Type": "application/json",
    "ssl-client-verify": "SUCCESS",
    "Content-Length": "572"
  }
};

const req = http.request(options, function (res) {
  const chunks = [];

  res.on("data", function (chunk) {
    chunks.push(chunk);
  });

  res.on("end", function () {
    const body = Buffer.concat(chunks);
    console.log(body.toString());
  });
});

req.write(JSON.stringify({
  id: 'TUI-30714024-1646664363363',
  gyldighedsperiode: {fraDato: '2022-03-06T14:47:50.499Z', tilDato: '2022-03-10T14:47:50.499Z'},
  primaerPart: {partType: 'CVR', identifikator: '30714024'},
  myndighed: {cvr: '10150817'},
  titel: 'suppe',
  beskrivelse: 'test-beskrivelse-1',
  handlingsLink: {url: 'www.dr.dk', titel: 'DANMARKS RADIO', ariaLabel: 'DANMARKS RADIO'}
}));
req.end();
```