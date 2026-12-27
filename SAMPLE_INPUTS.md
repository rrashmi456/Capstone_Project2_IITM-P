# Sample Inputs

Use one row from `sample_tickets.csv` at a time. Copy its `ticket_text` into the notebook's `TICKET_TEXT` variable (Cell 8), then run the notebook from that cell onward.

Expected categories are included for checking your results. Priority is provisional and should be reviewed by a technician.

## Optional OCR screenshots

The `sample_screenshots/` folder contains synthetic examples:
- `network_timeout_sample.png`
- `dns_resolution_sample.png`
- `application_503_sample.png`

To test OCR, set `SCREENSHOT_PATH` in Cell 8, for example:

```python
SCREENSHOT_PATH = "sample_screenshots/network_timeout_sample.png"
```

Install both the Python package (`pip install pytesseract`) and the separate Tesseract OCR engine to use OCR. If OCR is unavailable, set `SCREENSHOT_PATH = None` and test using ticket text only.

All sample data and screenshots are fictional. Service status returned by the notebook is simulated, not live monitoring data.
