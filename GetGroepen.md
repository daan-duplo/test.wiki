# GetGroepen

**Endpoint**: `GET /GetGroepen`  
**Privacy**: ⚠️ Gemiddeld

## 📋 Beschrijving

Haalt groepsrelaties op uit het VVS systeem.

**Response bevat**: 4 velden zoals `GroepId`, `OpvangLocatieId`, etc.

**Privacy**: Bevat indirecte persoonsinformatie via VluchtelingId.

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
