# Telehealth Compounding-Pharmacy Webhook & Reconciliation Schemas

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25538554.svg)](https://doi.org/10.5281/zenodo.25538554)

Generic, sanitized JSON Schemas and an OpenAPI 3.1 contract modeling direct-to-patient telehealth integrations with compounding-pharmacy order APIs. This repository is the open-source companion artifact to *"Integrating a Direct-to-Patient Telehealth Platform with Compounding-Pharmacy Order APIs: An Experience Report on Prescription Payloads, Webhooks and Reconciliation"* (DOI: [10.2139/ssrn.7824818](https://doi.org/10.2139/ssrn.7824818)).

> **Disclaimer:** All schemas are partner-agnostic architectural templates and contain no proprietary vendor identifiers, credentials, or patient data.

## Architectural Patterns Modeled

- **Canonical Prescription Model (`schemas/canonical-prescription.schema.json`):** Partner-independent model (one item per submission payload, ancillary supplies as separate prescriptions, structured dosing sig rendered deterministically alongside a PDF document, explicit `NKDA` vs. `KNOWN_ALLERGIES` vs. `UNKNOWN` coding, versioned catalogue mapping, and transactional outbox idempotency key).
- **Raw Webhook Event Store (`schemas/webhook-event.schema.json`):** Persists unmodified incoming webhook payloads prior to asynchronous processing, enabling correlation via partner acknowledgement IDs, duplicate/out-of-order handling, and deterministic replay after bug fixes.
- **Authenticated Webhook Receiver (`openapi/pharmacy-webhook-receiver.openapi.yaml`):** OpenAPI 3.1 specification supporting HTTP Basic over TLS or signed webhooks (`X-Webhook-Signature`, `X-Webhook-Id`, `X-Webhook-Timestamp`) with immediate `202 Accepted` responses.
- **Reconciliation & Volume Anomaly Layer (`schemas/reconciliation-job.schema.json`):** Scheduled comparison of expected acknowledgements and shipment-tracking windows against received events, trailing-baseline daily volume drop alerts, and circuit-broken status-query polling as a safety net.

## Repository Structure

```text
.
├── CITATION.cff
├── LICENSE
├── README.md
├── openapi/
│   └── pharmacy-webhook-receiver.openapi.yaml
└── schemas/
    ├── canonical-prescription.schema.json
    ├── reconciliation-job.schema.json
    └── webhook-event.schema.json
```

## How to Cite

If you use these schemas or architectural patterns in your platform or publication, please cite the accompanying experience report:

### APA

Khrypchenko, I. (2026). *Integrating a direct-to-patient telehealth platform with compounding-pharmacy order APIs: An experience report on prescription payloads, webhooks and reconciliation*. SSRN Electronic Journal. https://doi.org/10.2139/ssrn.7824818

### BibTeX

```bibtex
@article{khrypchenko2026pharmacy,
  author  = {Khrypchenko, Ihor},
  title   = {Integrating a Direct-to-Patient Telehealth Platform with Compounding-Pharmacy Order APIs: An Experience Report on Prescription Payloads, Webhooks and Reconciliation},
  journal = {SSRN Electronic Journal},
  year    = {2026},
  doi     = {10.2139/ssrn.7824818},
  url     = {https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7824818}
}
```

## License

Released under the [MIT License](LICENSE).
