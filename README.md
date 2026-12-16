# Azure Document OCR with Python

[![Approved scan to page-numbered text](docs/diagrams/architecture.png)](docs/diagrams/architecture.svg)

[Editable draw.io diagram](docs/diagrams/architecture.drawio)

## Business problem

Staff can read a scanned handbook on screen and still get no results when they search for a phrase on the page. Optical character recognition (OCR) turns the printed words into text. This project extracts text from approved scans and keeps the original page numbers so staff can find and check the source.

## Test locally

With Git and Python 3.11 or later, clone the project and run the offline demo. It uses a fictional response from the included example to show what happens after the OCR service returns its results.

```bash
git clone https://github.com/truthofsource/azure-document-ocr-python.git
cd azure-document-ocr-python
python -m ocr_project demo --output work/ocr-pages.json
python -m json.tool work/ocr-pages.json
python -m unittest discover -s tests -v
```

Look at the two entries in `pages`. Page 1 contains handbook text. Page 2 has an empty string and retains its page number. The output identifies its method as `fictional-offline-fixture`. You can run this example without an Azure account.

## How live OCR works

1. **Approve the input.** Python checks the file against its reviewed SHA-256 checksum and validates the selected pages. Azure receives the original document, so approval must cover sending the entire file even when only some pages need recognition.
2. **Submit once and save the receipt.** A SQLite ledger records the request and reserves its estimated cost. Azure Identity obtains the service token, and Azure AI Document Intelligence reads the selected pages with its `prebuilt-read` model.
3. **Collect the result.** The worker uses the saved operation address to check progress and validates the returned page numbers before writing JSON. If submission times out without a receipt, it holds the request for review to avoid a second charge.

## What was verified

All **35 offline tests** passed. They cover changed source files, missing permissions, missing or duplicate pages, interrupted requests, and protection against overwriting the original. [Validation record](docs/validation.md)

## Verify recognition in Azure

Use a fictional two-page scan with a different known phrase on each page. Run the analyze command once with a new request ID and a fresh output path such as `work/live-pages.json`. If the operation is still pending and has a saved receipt, resume that request using the same ID. Open the completed JSON beside the original. Check that each phrase appears under the correct page number and record any misread words. This gives you a recognition result you can inspect.

[Azure setup and commands](docs/COMMANDS.md) · [Platform architecture](docs/PLATFORM-ARCHITECTURE.md) · [Build from scratch](docs/BUILD-YOUR-OWN.md)
