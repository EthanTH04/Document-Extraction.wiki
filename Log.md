# Development Log

This retrospective groups documented project activity by week. Each heading uses the Monday of that week in Pacific time.

## Week of September 21, 2026

Created the repository and committed the initial README on September 21. [Initial commit](https://github.com/EthanTH04/Document-Extraction/commit/834d964)

## Week of September 28, 2026

Recorded the initial Python extraction and validation pipeline, sample forms, and fixture demo in the agent log. Local validation passed 18 tests, and the messy fixture raised six review flags. [Agent log](https://github.com/EthanTH04/Document-Extraction/blob/main/AGENT-LOG.md)

## Week of October 26, 2026

Opened the project scope, Wiki, LaTeX paper, and code documentation issues on October 28. Updated the project scope and README and created the first Wiki Home page on November 1. [Project Foundation milestone](https://github.com/EthanTH04/Document-Extraction/milestone/1) · [Wiki Home](https://github.com/EthanTH04/Document-Extraction/wiki)

## Week of November 2, 2026

Started the LaTeX research report on November 8. Added the initial report source, bibliography, and build setup. [Paper branch](https://github.com/EthanTH04/Document-Extraction/tree/docs/initialize-latex-paper)

## Week of November 16, 2026

Added field-by-field benchmark scoring and ran Claude Sonnet 5.5 on the three synthetic forms on November 20. The original prompt matched 37 of 39 fields. After revising the prompt to preserve original wording, the rerun matched 38 of 39. The case type matched in the rerun. The email domain still changed without a review flag. [Results](https://github.com/EthanTH04/Document-Extraction/wiki/Results)

## Week of November 30, 2026

Merged the benchmark, prompt revision, and Sonnet 5.5 default into main on December 2. The merged version passed 20 tests and matched all 39 fixture values in offline mode. Drafted the Method and Results chapters from the live runs. By December 6, the comparison against the agreed review labels showed that both runs caught six of eight expected flags. Verified the three offline demo runs again, exported the 25-page report, and published the expanded Wiki. [Benchmark pull request](https://github.com/EthanTH04/Document-Extraction/pull/8) · [Wiki Results](https://github.com/EthanTH04/Document-Extraction/wiki/Results) · [Appendix](https://github.com/EthanTH04/Document-Extraction/wiki/Appendix)

## Week of December 7, 2026

Committed the browser viewer and added uploads for PDF, PNG, and JPEG forms. The viewer can replay the saved samples and run Claude extraction on an uploaded form. The automated suite passed 24 tests, and the changes were pushed to the browser viewer branch. [Viewer commit](https://github.com/EthanTH04/Document-Extraction/commit/d7ce9f1) · [Upload commit](https://github.com/EthanTH04/Document-Extraction/commit/9f862a1)
