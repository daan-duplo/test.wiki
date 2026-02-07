# GetVerhuizingen

**Endpoint**: `GET /GetVerhuizingen`  
**Privacy**: ⚠️ Gemiddeld

## 📋 Beschrijving

Haalt verplaatsingen op uit het VVS systeem.

**Response bevat**: 7 velden zoals `VerhuizingId`, `DatumVerhuizing`, etc.

**Privacy**: Bevat indirecte persoonsinformatie via VluchtelingId.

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
