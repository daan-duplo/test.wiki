# VVS Intelligence Dashboard API Documentation

**Last Updated**: 2026-02-07 21:18:22  
**API Version**: 1.0.0  
**Base URL**: `https://app-test.vluchtelingenvolgsysteem.nl/rest/intelligencedashboard/v1`

## 📋 Overzicht

Het VVS (Vluchtelingen Volgsysteem) Intelligence Dashboard API biedt toegang tot 5 verschillende endpoints.

## 🔗 Beschikbare Endpoints

| Endpoint | Beschrijving | Privacy | Incrementeel |
|----------|--------------|---------|--------------|\n| [GetGemeentes](GetGemeentes) | Gemeente statistieken | ✅ Laag | ❌ Nee |\n| [GetGroepen](GetGroepen) | Groepsrelaties | ⚠️ Gemiddeld | ❌ Nee |\n| [GetLocaties](GetLocaties) | Opvanglocaties | ✅ Laag | ✅ Ja |\n| [GetPersonen](GetPersonen) | Vluchtelingen | ⚠️ Hoog | ✅ Ja |\n| [GetVerhuizingen](GetVerhuizingen) | Verplaatsingen | ⚠️ Gemiddeld | ✅ Ja |\n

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
