# GetVerhuizingen

**Endpoint**: `GET /GetVerhuizingen`  
**Privacy**: ⚠️ GEMIDDELD

## 📋 Beschrijving

Haalt verhuisbewegingen op tussen verschillende opvanglocaties. Toont wanneer vluchtelingen verplaatst zijn 
van oude naar nieuwe locaties.

## 🔧 Parameters

| Parameter | Type | Verplicht | Beschrijving |
|-----------|------|-----------|---------------|
| `From` | integer | ❌ | Offset voor paginering (start index) |
| `LastSyncDate` | string | ❌ | Datum/tijd voor incrementele sync - haalt alleen records op die na deze timestamp zijn gewijzigd |

## 📤 Response Schema

### Verhuizing

| Veld | Type |
|------|------|
| `VerhuizingId` | integer |
| `DatumVerhuizing` | string |
| `LocatieOud` | string |
| `GemeenteOud` | string |
| `LocatieNieuw` | string |
| `GemeenteNieuw` | string |
| `VluchtelingId` | integer |

## 🛡️ Privacy

**PII Velden**:
- `VluchtelingId`


## 💻 Voorbeeld

```python
import requests
response = requests.get("https://app-test.vluchtelingenvolgsysteem.nl/rest/intelligencedashboard/v1/GetVerhuizingen")
data = response.json()
```

[← Home](Home)
