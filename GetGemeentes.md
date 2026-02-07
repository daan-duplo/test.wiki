# GetGemeentes

**Endpoint**: `GET /GetGemeentes`  
**Privacy**: ✅ LAAG RISICO

## 📋 Beschrijving

Haalt gemeente-niveau statistieken op over aantallen vluchtelingen in gemeentelijke versus particuliere opvang. 
Bevat geaggregeerde cijfers zonder individuele persoonsinformatie.

## 🔧 Parameters

| Parameter | Type | Verplicht | Beschrijving |
|-----------|------|-----------|---------------|
| `From` | integer | ❌ | Offset voor paginering (start index) |

## 📤 Response Schema

### Gemeente

| Veld | Type |
|------|------|
| `GemeendeId` | integer |
| `Naam` | string |
| `BasisRegistratiePersonenGemeentelijkeOpvangAantal` | integer |
| `BasisRegistratiePersonenParticuliereOpvangAantal` | integer |
| `BasisRegistratiePersonenGemeentelijkeOpvangAantalLaatstGewijzigd` | string |
| `BasisRegistratiePersonenParticuliereOpvangAantalLaatstGewijzigd` | string |


## 💻 Voorbeeld

```python
import requests
response = requests.get("https://app-test.vluchtelingenvolgsysteem.nl/rest/intelligencedashboard/v1/GetGemeentes")
data = response.json()
```

[← Home](Home)
