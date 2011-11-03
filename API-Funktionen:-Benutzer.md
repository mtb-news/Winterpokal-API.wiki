# API Funktionen: Benutzer

* Benutzerinformationen abrufen

## Benutzerinformationen abrufen

### URL

`/api/v1/users/get/<ID>.json`

* `ID`: Benutzer-ID, z. B. `257`

### GET-Parameter

n/a

### Beispielausgabe

    {
        "status": "OK",
        "messages": [],
        "data": {
            "user": {
                "id": "257",
                "name": "rik",
                "entries": "11",
                "points": "39",
                "duration": "2238",
                "url": "http:\/\/winterpokal.mtb-news.de\/\/users\/view\/257"
            },
            "team": {
                "id": "581",
                "name": "Berliner mit Mandeln",
                "url": "http:\/\/winterpokal.mtb-news.de\/\/teams\/view\/21"
            }
        }
    }