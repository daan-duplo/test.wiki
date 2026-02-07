# GetPersonen

**Endpoint**: `GET /GetPersonen`  
**Privacy**: ⚠️ HOOG RISICO

## 📋 Beschrijving

Haalt alle vluchtelingengegevens op uit het VVS systeem. Dit endpoint bevat uitgebreide persoonsinformatie inclusief 
demografische gegevens, medische/zorgbehoeften, statusgegevens en identificatie-informatie. 

**Let op**: Dit endpoint bevat bijzondere persoonsgegevens volgens AVG Artikel 9 en vereist strikte privacy compliance.

## 🔧 Parameters

| Parameter | Type | Verplicht | Beschrijving |
|-----------|------|-----------|---------------|
| `From` | integer | ❌ | Offset voor paginering (start index) |
| `LastSyncDate` | string | ❌ | Datum/tijd voor incrementele sync - haalt alleen records op die na deze timestamp zijn gewijzigd |

## 📤 Response Schema

### Vluchteling

| Veld | Type |
|------|------|
| `VluchtelingId` | integer |
| `OpvanglocatieId` | integer |
| `OpvangCategorie` | string |
| `Status` | string |
| `Voornaam` | string |
| `Achternaam` | string |
| `Geslacht` | string |
| `Geboortedatum` | string |
| `Geboorteland` | string |
| `Geboorteplaats` | string |
| `Nationaliteit` | string |
| `Telefoonnummer` | string |
| `Email` | string |
| `BurgerlijkeStaat` | string |
| `Znummer` | string |
| `AankomstInNederland` | string |
| `Talen` | string |
| `Huisarts` | string |
| `Invoerdatum` | string |
| `ToestemmingGegevensverwerking` | boolean |
| `Beroep` | string |
| `BeroepInNederland` | string |
| `HoogstGenotenOpleiding` | string |
| `OpleidingInNederland` | string |
| `Huisdieren` | string |
| `ScherpeVoorwerpen` | boolean |
| `EigenVervoer` | boolean |
| `GeregistreerdInBasisregistratiePersonen` | boolean |
| `KomtVanParticulier` | boolean |
| `VoorkeurSoortOpvang` | string |
| `IntakeAfgerond` | boolean |
| `Leefgeld` | boolean |
| `RedFlag` | boolean |
| `MedicatieBehoefte` | boolean |
| `ExtraZorgBehoefte` | boolean |
| `Opmerking` | string |
| `Verwijderd` | boolean |
| `IdentificatieSoort` | string |
| `Identificatienummer` | string |
| `AlleenReizendeMinderjarige` | boolean |
| `Rolstoelafhankelijk` | boolean |
| `Prikkelarm` | boolean |
| `HeeftMantelzorger` | boolean |
| `Zorg24Uur` | boolean |
| `IntensieveBegeleiding` | boolean |
| `Thuiszorg` | boolean |
| `GgzZorg` | boolean |
| `PsychoGeriatischeZorg` | boolean |
| `Verslavingszorg` | boolean |
| `GeestelijkBeperkt` | boolean |
| `LichamelijkBeperkt` | boolean |
| `LastChangedDate` | string |
| `LastChangedUser` | string |

## 🛡️ Privacy

**PII Velden**:
- `Voornaam`
- `Achternaam`
- `Geboortedatum`


## 💻 Voorbeeld

```python
import requests
response = requests.get("https://app-test.vluchtelingenvolgsysteem.nl/rest/intelligencedashboard/v1/GetPersonen")
data = response.json()
```

[← Home](Home)
