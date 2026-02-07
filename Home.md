# VVS Intelligence Dashboard API Documentation

**Last Updated**: 2026-02-07 20:55:18  
**API Version**: 1.0.0  
**Base URL**: `https://app-test.vluchtelingenvolgsysteem.nl/rest/intelligencedashboard/v1`

## 📋 Overzicht

Het VVS (Vluchtelingen Volgsysteem) Intelligence Dashboard API biedt toegang tot vijf verschillende endpoints.

## 🔗 Beschikbare Endpoints

| Endpoint | Beschrijving | Privacy | Incrementeel |
|----------|--------------|---------|--------------|
| [GetPersonen](GetPersonen) | Vluchtelingengegevens | ⚠️ Hoog | ✅ Ja |
| [GetLocaties](GetLocaties) | Opvanglocaties | ✅ Laag | ✅ Ja |
| [GetVerhuizingen](GetVerhuizingen) | Verplaatsingen | ⚠️ Gemiddeld | ✅ Ja |
| [GetGroepen](GetGroepen) | Groepsrelaties | ⚠️ Gemiddeld | ❌ Nee |
| [GetGemeentes](GetGemeentes) | Gemeente statistieken | ✅ Laag | ❌ Nee |

## 🎯 Quick Start

```python
import requests

base_url = "https://app-test.vluchtelingenvolgsysteem.nl/rest/intelligencedashboard/v1"
response = requests.get(f"{base_url}/GetLocaties")
data = response.json()
```

## 🏗️ Medallion Architecture

- **Landing**: Exacte kopie van API response
- **Bronze**: Schema validatie, ts_brons_loaded
- **Silver**: Business logic, PII filtering
- **Gold**: Analytics-ready datasets

## 🛡️ Privacy & Compliance

**GetPersonen** bevat bijzondere persoonsgegevens:
- ✅ Minimale opslag Landing/Bronze
- ⚠️ Verplichte filtering Silver/Gold
- 🔒 Toegangscontrole en logging
