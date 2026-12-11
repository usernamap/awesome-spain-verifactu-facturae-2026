# Awesome Spain Facturae 3.2.2, Veri*Factu & Crea y Crece E-Invoicing (2026)

Curated pure-documentation developer & FinOps reference for **Spanish Facturae 3.2 / 3.2.2 (`<fe:Facturae>` — FACe / Crea y Crece)**, **Veri*Factu**, **NIF / CIF / NIE Mod-23 validation**, **live EU VIES Art. 138 & OpenPeppol (ICD `9920`)**, and **ISO 20022 SEPA XML (`pain.001`, `pain.008`, `camt.053`)**.

> **Free Stateless Tools, REST API (OpenAPI 3.1) & Remote MCP (26 Read-Only Tools)**:
> - **Visor y Conversor Facturae 3.2.2 XML -> JSON / Peppol UBL / PDF/A-3**: [Visor Facturae Online](https://compliance.bltech.tech/es/visor-facturae-xml-online)
> - **Verificador NIF/CIF, VIES Art. 138 y Peppol España**: [VeriFactu, NIF, VIES & Peppol 2026](https://compliance.bltech.tech/es/verifactu-nif-vies-peppol-2026) · [Spanish NIF/CIF Spec (`/vat/es`)](https://compliance.bltech.tech/vat/es)
> - **Docs & 1-Click Cursor/VS Code Remote MCP**: [27 REST Endpoints](https://compliance.bltech.tech/docs/api) · [Remote MCP Setup](https://compliance.bltech.tech/docs/mcp) · [Live Status & GDPR Trust Center](https://compliance.bltech.tech/status)

---

## Copy-Paste Zero-Dependency API Examples

### Parse Facturae 3.2.2 XML -> Canonical ERP JSON
```bash
curl -sS -X POST https://compliance.bltech.tech/v1/parse/einvoice \
  -H "Content-Type: application/xml" \
  --data-binary @facturae_322.xml
```

### Convert Facturae 3.2.2 XML -> Peppol BIS 3.0 UBL or Printable Hybrid PDF/A-3
```bash
curl -sS -X POST https://compliance.bltech.tech/v1/convert/einvoice \
  -H "Content-Type: application/json" \
  -H "Accept: application/pdf" \
  -o facturae_pdfa3.pdf \
  -d '{"xml":"<fe:Facturae ...>...</fe:Facturae>","target_format":"pdfa3"}'
```

---

## Related European E-Invoicing & SEPA Hubs
- [eu-b2b-compliance-mcp](https://github.com/usernamap/eu-b2b-compliance-mcp) · [awesome-iso20022-sepa-xml](https://github.com/usernamap/awesome-iso20022-sepa-xml) · [awesome-eu-peppol-einvoicing-2026](https://github.com/usernamap/awesome-eu-peppol-einvoicing-2026)
- [awesome-france-facturx-2026](https://github.com/usernamap/awesome-france-facturx-2026) · [awesome-germany-erechnung-xrechnung-zugferd-2026](https://github.com/usernamap/awesome-germany-erechnung-xrechnung-zugferd-2026) · [awesome-belgium-peppol-2026](https://github.com/usernamap/awesome-belgium-peppol-2026) · [awesome-poland-ksef-2026](https://github.com/usernamap/awesome-poland-ksef-2026) · [awesome-italy-fatturapa-sdi](https://github.com/usernamap/awesome-italy-fatturapa-sdi)
