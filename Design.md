# System Design

Document Extractor is a Python command-line application for one intake-form template. It turns a document into 13 field values and shows which values need human review.

## How a form moves through the pipeline

1. **Ingestion.** `app/extract.py` reads a PNG or JPEG or renders up to four PDF pages as PNGs. The live evaluation used single-page synthetic PNGs.
2. **Extraction.** The live path sends the page images and requested field list to Claude. The model returns a value, confidence score, and optional note for each field. Pydantic checks the structure against `IntakeForm` in `app/schema.py`. Fixture mode loads a hand-written response.
3. **Validation.** `app/validate.py` checks required fields, formats, date relationships, and case types. A field can also get a warning from a model note or a confidence score below 0.85. The validator retains the raw value and computes a normalized value for display where applicable.
4. **Reporting.** `run.py` shows one form's values, warnings, errors, and review status. `benchmark.py` compares raw values with the answer key, tracks evaluated fields and failed documents, and reports the flagged field names.

## Design decisions

- Preserve what the form says so a reviewer can confirm it. The revised prompt copies the source case type and leaves category checks to the validator.
- Score transcription and review separately. A short phone number can be read correctly and still need review. A changed email address can look valid and pass a format check.
- Use fixtures for offline demonstrations and deterministic tests. Use live model responses for extraction measurements.
- Keep the sample data synthetic. The confidence threshold is a review heuristic. A larger labeled study would be needed to evaluate calibration.

The current CLI shows review information for inspection alongside the original form. Review decisions are made by the person reading the report.

[[Results]] · [[Appendix]]
