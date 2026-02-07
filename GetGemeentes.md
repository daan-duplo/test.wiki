# GetGemeentes

**Endpoint**: `GET /GetGemeentes`  
**Privacy**: ✅ Laag

## 📋 Beschrijving

Haalt gemeente statistieken op uit het VVS systeem.

**Response bevat**: 6 velden zoals `GemeendeId`, `Naam`, etc.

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
