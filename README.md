<div align="center">

# XFacture API

**API made for French developers to become compliant.**  
Generate fully compliant Factur-X invoices with a single REST call.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11+-3776ab?logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=next.js)](https://nextjs.org)
[![Status: In Development](https://img.shields.io/badge/Status-In%20Development-orange)]()

</div>

---

## What is XFacture?

XFacture is an API platform that lets developers generate **Factur-X** compliant invoices — the EU e-invoicing standard (EN 16931) — from a structured JSON data.

This is built to facilitate the migration of existing invoice infrastructure to the new requirements by the French Government and to become compliant.

The API is simple: send invoice data in JSON+PDF format. Get back a **Factur-X** pdf with xml embedded in it.

---

## Architecture

![API flow](assets/API Flow.png)
![XFacture Architecture](assets/XFacture.png)

> The platform is split into a **Next.js frontend** (Vercel), a **FastAPI backend** with an API Gateway layer, a dedicated **invoice engine**, and a **data layer** (PostgreSQL + Redis).

---


## Project Structure

```
xfacture/
├── xfacture-engine/       # Python/FastAPI backend
│   ├── app/
│   │   ├── api/           # REST endpoints
│   │   ├── models/        # Pydantic models (EN 16931)
│   │   ├── services/      # XML builder, PDF generator
│   │   └── core/          # Config, logging
│   └── Dockerfile
│
├── xfacture-frontend/     # Next.js frontend
│   └── app/
│
└── docs/
    └── architecture.png   # Architecture diagram
```

---

## Project Roadmap

- [x] EN 16931 Pydantic models with full business rule validation
- [x] CII XML builder (UN/CEFACT D16B)
- [x] Factur-X PDF/A-3 generation
- [x] Auth system (OAuth2 + JWT)
- [x] API key management
- [x] Developer dashboard
- [ ] Usage analytics & billing
- [ ] Webhook system
- [ ] SDK — Python
- [ ] SDK — TypeScript
- [ ] Self-hosting documentation
- [ ] Invoice template customization

---

## Contributing

Contributions are welcome. Please open an issue before submitting a pull request for large changes.

---
