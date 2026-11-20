# Document Extractor

## Project Overview

Document Extractor is an AI-powered software system designed to extract, organize, and validate structured information from documents.

The system uses large language models (LLMs) to process documents, identify relevant fields, and convert unstructured information into structured data. Validation rules are applied to identify missing information, inconsistencies, and potential errors.

The project focuses on improving the accuracy, reliability, and efficiency of automated document processing.

## Project Objectives

1. Extract structured information from PDF documents and images using AI.
2. Validate extracted information for accuracy and completeness.
3. Support multiple document types through configurable extraction schemas.
4. Flag missing, invalid, or uncertain fields for human review.
5. Develop a modular architecture that supports additional document-processing functionality.
6. Evaluate extraction accuracy, validation performance, and system reliability.

## Current Implementation

The initial prototype focuses on extracting structured information from legal intake documents.

The existing implementation includes:

- AI-based document extraction using Claude.
- Structured data extraction and predefined field schemas.
- Field validation and confidence-based review flags.
- Synthetic test documents with expected outputs.
- Automated unit tests for validation functionality.

The extraction and validation components provide the foundation for supporting additional document types.

## Current Development Focus

The next development phase focuses on evaluating extraction and validation on labeled synthetic intake forms.

- Compare live extraction output with expected field values.
- Check when validation flags missing, invalid, or uncertain fields.
- Document observed errors and the limits of the evaluation.

## Future Development

Potential future improvements include:

- Additional document formats and extraction schemas.
- Expanded validation rules.
- Improved document-processing performance.

## Project Documentation

- [[Log]] — Weekly development progress and project updates.
- [[Design]] — System architecture and technical decisions.
- [[Results]] — Testing methodology and experimental results.
- [[Reading]] — Research papers and technical references.
- [[Appendix]] — Additional documentation and supporting materials.

## Project Status

**Current Phase:** Project Foundation

**Completed:** Initial extraction and validation prototype, synthetic test data, and validation unit tests.

**In Progress:** Project documentation and planning for extraction and validation evaluation.

**Next Milestone:** Evaluate the intake-form extraction pipeline on labeled synthetic samples.