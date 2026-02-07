# GetGroepen

**Endpoint**: `GET /GetGroepen`  
**Privacy**: ⚠️ GEMIDDELD

## 📋 Beschrijving

Haalt groepsrelaties op zoals families, gezinnen en koppels. Toont welke vluchtelingen bij elkaar horen 
en op welke locatie ze verblijven.

## 🔧 Parameters

| Parameter | Type | Verplicht | Beschrijving |
|-----------|------|-----------|---------------|
| `From` | integer | ❌ | Offset voor paginering (start index) |

## 📤 Response Schema

### Groep

| Veld | Type |
|------|------|
| `GroepId` | integer |
| `OpvangLocatieId` | integer |
| `Soort` | string |
| `Vluchtelings` | array |

## 🛡️ Privacy

**PII Velden**:
- `VluchtelingId`


## 💻 Voorbeeld

```python
import requests
response = requests.get("https://app-test.vluchtelingenvolgsysteem.nl/rest/intelligencedashboard/v1/GetGroepen")
data = response.json()
```

[← Home](Home)
