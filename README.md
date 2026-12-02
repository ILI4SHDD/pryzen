# Pryzen | Product- en prijsopvolger

Website waarmee gebruikers producten uit webshops volgen en de prijsontwikkeling bekijken.

## Functies (versie 1)

1. Account aanmaken en inloggen
2. Product toevoegen via een URL
3. Lijst van gevolgde producten bekijken
4. Prijsgeschiedenis als grafiek
5. Prijsgrens instellen
6. E-mail bij prijs onder de grens
7. Product verwijderen

## Later

- Browserextensie om producten toe te voegen
- Chatbot op de website die vragen beantwoordt over prijsdalingen, favorieten en gevolgde producten (bonus)
- Mobiele app met hetzelfde account en dezelfde database, met meldingen bij prijsdalingen (bonus)
- Een deel van de website herschrijven met React (bonus)

## Technologie

- Frontend: gewone HTML, CSS en JavaScript
- Backend en scraper: Node.js
- Scraper: Cheerio
- Database: MySQL
- Hosting: de school of Combell

## Hoe werkt het volgen van prijzen?

De scraper leest alleen de huidige prijs op de pagina die de gebruiker opgeeft en slaat die op. Daarmee wordt de grafiek getekend. Acties en oude prijzen worden niet apart bijgehouden: het einde van een actie is gewoon een stijging in de grafiek.

## Webshops

Eerste tests met de scraper:

- Vanden Borre: werkt (naam, sku en prijs worden gevonden)
- Coolblue: geeft een 403-fout
- Amazon: kan niet gescrapet worden

Nog niet beslist welke webshops uiteindelijk ondersteund worden.

## Stand van zaken

- Frontend V1: dashboard met zijbalk, loginpagina en registratiepagina (alleen het uiterlijk, nog niets functioneel)
- Scraper: eerste test gelukt, prijsgeschiedenis wordt in een JSON-bestand bewaard
- Nog te doen: backend, database, accounts, grafiek, e-mailmeldingen

## Mappen

- front-end: de website
- backend: de server en API (Node.js)
- scraper: haalt prijzen op
- extension: de browserextensie



> ⚠️ **LET OP!!!** Dit is een jaarproject voor school! Niks serieus, nog volop in aanbouw en er kan dus nog van alles kapot gaan! 🚧🔧
