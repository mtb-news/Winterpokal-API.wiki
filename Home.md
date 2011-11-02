# API-Dokumentation

Wir bieten für den Winterpokal ein HTTP-API an.

Es ist damit möglich, Daten aus dem Winterpokal auszulesen und neue Einträge anzulegen.

## Authentifizierung

Die Authentifizierung geschieht momentan über ein Token, welches im HTTP-Request-Header mitgeschickt werden muss. 

Ohne dieses Token können keine API-Funktionen benutzt werden.

Das Token ist ein 36 Zeichen langer String, welcher für jeden Benutzer unterschiedlich ist. Es kann jederzeit ein neues Token erzeugt werden (TODO: Link einfügen).

Das Token ist mit der gleichen Vorsicht wie ein Password zu behandeln.

## Datenformat

Die API liefert die Daten im JSON-Format. POST-Daten an die API werden ebenfalls in JSON erwartet.
