# GetLocaties

**Endpoint**: `GET /GetLocaties`  
**Privacy**: ✅ LAAG RISICO

## 📋 Beschrijving

Haalt alle opvanglocaties op met details over capaciteit, faciliteiten, geschiktheid en geografische ligging. 
Deze data is publiek en bevat geen persoonsgegevens.

## 🔧 Parameters

| Parameter | Type | Verplicht | Beschrijving |
|-----------|------|-----------|---------------|
| `From` | integer | ❌ | Offset voor paginering (start index) |
| `LastSyncDate` | string | ❌ | Datum/tijd voor incrementele sync - haalt alleen records op die na deze timestamp zijn gewijzigd |

## 📤 Response Schema

### Opvanglocatie

| Veld | Type |
|------|------|
| `OpvanglocatieId` | integer |
| `VeiligheidsregioCode` | string |
| `Naam` | string |
| `Status` | string |
| `Deeplink` | integer |
| `VvsActief` | boolean |
| `Ingangsdatum` | string |
| `Einddatum` | string |
| `Telefoonnummer` | string |
| `TelefoonnummerGemeente` | string |
| `Categorie` | string |
| `SoortLocatie` | string |
| `Verblijfsduur` | string |
| `CapaciteitMaximaal` | integer |
| `BeddenBezet` | integer |
| `BeddenGeblokkeerd` | integer |
| `LeeftijdMinimaal` | integer |
| `LeeftijdMaximaal` | integer |
| `Lift` | boolean |
| `Speelgoedgelegenheden` | boolean |
| `Winkelcentra` | boolean |
| `OpenbaarVervoer` | boolean |
| `WaterrijkGebied` | boolean |
| `Opmerkingen` | string |
| `Straat` | string |
| `Nummer` | integer |
| `Toevoeging` | string |
| `Postcode` | string |
| `Plaats` | string |
| `Gemeente` | string |
| `Latitude` | number |
| `Longitude` | number |
| `GeschiktVoorKinderen0Tot6Jaar` | boolean |
| `GeschiktVoorKinderen6Tot12Jaar` | boolean |
| `GeschiktVoorKinderen12Tot18Jaar` | boolean |
| `GeschiktVoorFamilie` | boolean |
| `GeschiktVoorGezin` | boolean |
| `GeschiktVoorOuderen` | boolean |
| `GeschiktVoorLichamelijkeBeperking` | boolean |
| `GeschiktVoorVisueleBeperking` | boolean |
| `GeschiktVoorAuditieveBeperking` | boolean |
| `GeschiktVoorMentaleBeperking` | boolean |
| `GeschiktVoorLhbtiq` | boolean |
| `GeschiktVoorHuisdieren` | boolean |
| `GebruikApiLcvs` | boolean |
| `LastChangedDate` | string |
| `LastChangedUser` | string |


## 💻 Voorbeeld

```python
import requests
response = requests.get("https://app-test.vluchtelingenvolgsysteem.nl/rest/intelligencedashboard/v1/GetLocaties")
data = response.json()
```

[← Home](Home)
