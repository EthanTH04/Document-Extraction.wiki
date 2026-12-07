# Development Log

## September 28, 2026

The initial Python extraction and validation pipeline, sample forms, and fixture demo were recorded in the agent log. Local validation passed 18 tests, and the messy fixture raised six review flags. [Agent log](https://github.com/EthanTH04/Document-Extraction/blob/main/AGENT-LOG.md)

## November 20, 2026

Added field-by-field benchmark scoring and ran Claude Sonnet 5.5 on the three synthetic forms. The original prompt matched 37 of 39 fields. After revising the prompt to preserve original wording, the rerun matched 38 of 39. The case type matched in the rerun. The email domain still changed without a review flag. [[Results]]

## December 2, 2026

Merged the benchmark, prompt revision, and Sonnet 5.5 default into main. The merged version passed 20 tests and matched all 39 fixture values in offline mode. Drafted the report's Method and Results chapters from the live runs. [Benchmark pull request](https://github.com/EthanTH04/Document-Extraction/pull/8)

## December 6, 2026

Completed the comparison against the agreed review labels. Both runs caught six of eight expected flags. Verified the three offline demo runs again and exported the 25-page report. [[Results]] · [[Appendix]]
