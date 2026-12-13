# Awesome Spain Facturae 3.2.2, Veri*Factu & Crea y Crece E-Invoicing (2026)

Curated pure-documentation developer & FinOps reference for **Spanish Facturae 3.2 / 3.2.2 (`<fe:Facturae>` — FACe / Crea y Crece)**, **Veri*Factu**, **NIF / CIF / NIE Mod-23 validation**, **live EU VIES Art. 138 & OpenPeppol (ICD `9920`)**, and **ISO 20022 SEPA XML (`pain.001`, `pain.008`, `camt.053`)**.

> **BLTECH tools, REST API and [27 MCP tools](https://compliance.bltech.tech/docs/mcp)**
> - **Visor y Conversor Facturae 3.2.2 XML -> JSON / Peppol UBL / PDF/A-3**: [Visor Facturae Online](https://compliance.bltech.tech/es/visor-facturae-xml-online)
> - **Verificador NIF/CIF, VIES Art. 138 y Peppol España**: [VeriFactu, NIF, VIES & Peppol 2026](https://compliance.bltech.tech/es/verifactu-nif-vies-peppol-2026) · [Spanish NIF/CIF Spec (`/vat/es`)](https://compliance.bltech.tech/vat/es)
> - **Docs & MCP configuration**: [REST examples](https://compliance.bltech.tech/docs/api) · [Remote MCP Setup](https://compliance.bltech.tech/docs/mcp) · [Service status](https://compliance.bltech.tech/status)

---

## Try a Facturae conversion

**Prueba con una factura de ejemplo.** En el [visor de Facturae](https://compliance.bltech.tech/es/visor-facturae-xml-online), elige **Cargar Ejemplo Facturae 3.2.2**. Compara el importe total y el saldo pendiente con el XML. La conversión no presenta la factura ante la administración.

BLTECH opera el servicio. Puedes probarlo sin clave. [Consulta los límites y los precios](https://compliance.bltech.tech/pricing) antes de procesar un lote.

### Read the sample XML as JSON

[Download the synthetic XML](https://github.com/usernamap/eu-b2b-compliance-mcp/blob/v2.28.8/examples/sample-facturae-322.xml) and save the raw file as `sample-facturae-322.xml`. The examples send that file to BLTECH. Inspect the returned `valid` field before using the extracted data.

```bash
curl -q -fsS -X POST https://compliance.bltech.tech/v1/parse/einvoice \
  -H "Content-Type: application/xml" \
  --data-binary @sample-facturae-322.xml
```

### Convert Facturae to a printable PDF in Python

Use the same complete XML file as above. The request sends the full XML file to BLTECH. Use UTF-8 encoded test XML. This example keeps the payment QR code off, checks for a successful PDF response and refuses to replace an existing file. Check the invoice details before using the result.

```python
import http.client
import json
from pathlib import Path

def convert_example(source, destination):
    if destination.exists():
        raise FileExistsError(destination)
    xml = source.read_text(encoding="utf-8-sig")
    payload = {"xml": xml, "target_format": "pdfa3", "include_epc_qr": False}
    conn = http.client.HTTPSConnection("compliance.bltech.tech", timeout=20)
    try:
        conn.request("POST", "/v1/convert/einvoice", json.dumps(payload),
                     {"Content-Type": "application/json", "Accept": "application/pdf"})
        res = conn.getresponse()
        if res.status != 200 or res.headers.get_content_type() != "application/pdf":
            raise ValueError(f"Conversion refused (HTTP {res.status})")
        pdf = res.read()
    finally:
        conn.close()
    if not (pdf.startswith(b"%PDF-") and pdf.rstrip().endswith(b"%%EOF")):
        raise ValueError("Invalid or incomplete PDF response")
    with destination.open("xb") as out:
        out.write(pdf)

convert_example(Path("sample-facturae-322.xml"), Path("sample-facturae-322.pdf"))
```

---

## Related European E-Invoicing & SEPA Hubs
- [eu-b2b-compliance-mcp](https://github.com/usernamap/eu-b2b-compliance-mcp) · [awesome-iso20022-sepa-xml](https://github.com/usernamap/awesome-iso20022-sepa-xml) · [awesome-eu-peppol-einvoicing-2026](https://github.com/usernamap/awesome-eu-peppol-einvoicing-2026)
- [awesome-france-facturx-2026](https://github.com/usernamap/awesome-france-facturx-2026) · [awesome-germany-erechnung-xrechnung-zugferd-2026](https://github.com/usernamap/awesome-germany-erechnung-xrechnung-zugferd-2026) · [awesome-belgium-peppol-2026](https://github.com/usernamap/awesome-belgium-peppol-2026) · [awesome-poland-ksef-2026](https://github.com/usernamap/awesome-poland-ksef-2026) · [awesome-italy-fatturapa-sdi](https://github.com/usernamap/awesome-italy-fatturapa-sdi)
