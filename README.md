# cXML 1.2, SAP OCI 4.0/5.0 & SAP Ariba CIF 3.0 Reference Samples

Verified, production-ready PunchOut catalog & e-Procurement payload examples maintained by **[Maillon PunchOut](https://maillonapp.fr/en/)** for **SAP Ariba**, **Coupa**, **Ivalua**, **Oxalys**, and **SAP SRM / S/4HANA (OCI)**.

Every sample in this repository passes strict DTD, total reconciliation, UN/CEFACT Recommendation 20 unit, and official 8-digit UN UNSPSC checks.

---

## Files Included

| File | Protocol / Portal | What it demonstrates |
| :--- | :--- | :--- |
| [`cxml-punchout-setup-request.xml`](./cxml-punchout-setup-request.xml) | cXML 1.2 (`Ariba`, `Coupa`, `Ivalua`, `Oxalys`) | Authenticated `PunchOutSetupRequest` with `NetworkID`, `SharedSecret`, `BuyerCookie`, and HTTPS `BrowserFormPost` |
| [`cxml-punchout-order-message.xml`](./cxml-punchout-order-message.xml) | cXML 1.2 (`Ariba`, `Coupa`, `Ivalua`, `Oxalys`) | Valid cart return (`PunchOutOrderMessage`) with exact ex-VAT total reconciliation, `xml:lang`, UN/CEFACT UOM, and 8-digit UNSPSC |
| [`cxml-order-request-po.xml`](./cxml-order-request-po.xml) | cXML 1.2 Purchase Order | Incoming `OrderRequest` with `ShipTo`, `BillTo`, line items, and UNSPSC |
| [`sap-oci-40-return.txt`](./sap-oci-40-return.txt) | SAP OCI 4.0 / 5.0 (`SAP SRM`, `S/4HANA`) | Contiguous 1-based `[1..N]` indices, `<= 40` char `NEW_ITEM-DESCRIPTION`, dot-decimal pricing, `PRICEUNIT`, `LEADTIME`, and `MATGROUP` |
| [`ariba-catalog-v3.cif`](./ariba-catalog-v3.cif) | SAP Business Network CIF 3.0 | Static UTF-8 `.cif` catalog (`CIF_I_V3.0`, `LOADMODE: F`, `CODEFORMAT: UNSPSC`, `ITEMCOUNT`, `DATA`/`ENDOFDATA`) |

---

## Free 100% Browser-Side Tools (No Signup, Zero Server Upload)

Validate your own payloads, classify Excel catalogs, or generate `.cif` files directly in your browser without exposing confidential prices or `SharedSecret`s:

- **cXML 1.2 & SAP OCI 4.0/5.0 Validator (line-by-line diagnostics):** [https://maillonapp.fr/en/cxml-validator/](https://maillonapp.fr/en/cxml-validator/)
- **158,525 Official UNSPSC Lookup & 500-Row Excel Bulk Classifier:** [https://maillonapp.fr/en/unspsc-code-lookup/](https://maillonapp.fr/en/unspsc-code-lookup/)
- **SAP Ariba CIF 3.0 (.cif) Catalog Generator:** [https://maillonapp.fr/en/ariba-cif-catalog-generator/](https://maillonapp.fr/en/ariba-cif-catalog-generator/)
- **Version française (Outils UNSPSC, cXML, OCI & CIF):** [https://maillonapp.fr/fr/](https://maillonapp.fr/fr/)

---

## Quick UN/CEFACT Rec 20 Unit Reference

Procurement portals reject free-text units such as `PIECE`, `PCS`, `BOX`, or `KG`. Always send official uppercase UN/CEFACT codes:

| Raw ERP Label | UN/CEFACT Code | Description |
| :--- | :---: | :--- |
| Piece / Each / Unit | `EA` | Single unit |
| Box / Boîte | `BX` | Box |
| Carton / Case | `CT` | Master carton |
| Pack / Lot / Ream | `PK` | Pack / bundle |
| Pair / Paire | `PR` | Pair (gloves, safety boots) |
| Kilogram / kg | `KGM` | Kilogram |
| Meter / m | `MTR` | Meter |
| Roll / Rouleau | `RO` | Roll (tape, stretch film) |
| Pallet / Palette | `PF` | Pallet |

Full reference & troubleshooting guides:
- [Fix `Invalid UnitOfMeasure` (UN/CEFACT Table)](https://maillonapp.fr/en/cxml-invalid-unit-of-measure-uncefact/)
- [Fix cXML `PunchOutOrderMessage` Total Mismatch](https://maillonapp.fr/en/cxml-punchout-total-mismatch-error/)
- [Fix Missing `xml:lang`, Unescaped `&`, & DTD Errors](https://maillonapp.fr/en/cxml-missing-xml-lang-dtd-error/)
- [Fix SAP OCI 4.0 40-Character Truncation & Index Gaps](https://maillonapp.fr/en/sap-oci-40-char-description-index-error/)
- [Fix 401 `SharedSecret`, HTTPS & Iframe `SameSite=None; Partitioned` Cookies](https://maillonapp.fr/en/punchout-sharedsecret-https-cookie-error/)

---

## Need a Turnkey PunchOut Gateway for an SME Supplier?

**[Maillon PunchOut Gateway](https://app.maillonapp.fr)** hosts a live cXML 1.2 & SAP OCI 4.0/5.0 PunchOut catalog directly from an Excel/CSV price list, PrestaShop, or Shopify store — with per-buyer negotiated pricing, a built-in UAT Simulator, shareable Buyer IT Sheet, and automated Purchase Order PDF/CSV delivery.

- **Try the pre-filled 1-click Demo (no signup):** [https://app.maillonapp.fr](https://app.maillonapp.fr)

## License

MIT — feel free to copy, adapt, and use these sample payloads in your PunchOut integrations and UAT tests.
