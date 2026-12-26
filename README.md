# MeterMate

**A bill tells you how much electricity you paid for. A meter file shows when you used it.** MeterMate gives an energy analyst a way to investigate both.

The Streamlit app opens as **Energy Insight**. Choose a starting point for the data you have.

| Start with | Open | What to look for |
|---|---|---|
| A bill PDF or photograph | [Bill Extractor](app/pages/1_Bill_Extractor.py) | Check extracted costs, rates and consumption against the original. |
| An ESB Networks HDF file or Excel sheet | [Meter Analysis](app/pages/2_Meter_Analysis.py) | Use the heatmap to spot recurring peaks or unexpected overnight demand. |

## Why the extraction process matters

Two suppliers can place the same charge in completely different parts of a page. The [bill pipeline](app/orchestrator.py) combines text extraction, provider detection and field extraction with confidence information. The [verification code](app/bill_verification.py) handles checks on the result.

Start with fictitious data. Bills can include names, account details and meter identifiers. Review the [model integration](app/llm_extraction.py) and configured external services before using real documents. Running the interface locally does not guarantee local processing.

## Run locally

Use Python in a virtual environment. For scanned documents, install the system tools in [packages.txt](packages.txt) for OCR and PDF conversion.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r app/requirements.txt
python -m streamlit run app/main.py
```

See the [test guide](app/tests/README.md) for the comparison, extraction and data quality checks.
