# Evaluation Results

The live benchmark ran on November 20, 2026 with `claude-sonnet-5-5`. Both prompts processed the same three synthetic PNG forms. Each form had 13 labeled fields. An exact match requires equality with the raw answer-key value, including capitalization, punctuation, and nulls.

| Sample | Original prompt | Revised prompt |
| --- | ---: | ---: |
| Clean | 13/13 | 13/13 |
| Older incident | 13/13 | 13/13 |
| Messy | 11/13 | 12/13 |
| **Total** | **37/39 (94.9%)** | **38/39 (97.4%)** |

All three documents processed successfully in both runs. On the messy form, the revised prompt preserved the written case type, `Dog bite`. The model silently changed the email domain from `outlok.com` to `outlook.com` in both runs. The changed value passed syntax validation.

## Review flags

Eight fields were designated for review after inspecting the source forms and agreeing on a rubric. The reference set covers the older incident date and seven fields on the messy form. It includes the first-name initial and the suspected email typo.

| Prompt | Reference flags caught | Reference flags missed | Extra flags | Precision | Recall |
| --- | ---: | ---: | ---: | ---: | ---: |
| Original | 6 | 2 | 0 | 100% | 75% |
| Revised | 6 | 2 | 2 | 75% | 75% |

Both runs missed the name and email flags. The revised run added two referral-source flags. The saved reports identify the flagged fields and do not preserve their trigger messages.

These are two observed runs on three synthetic forms from one template. The prompt was revised after seeing the first result on these same images. Broader accuracy, calibration, cost, and latency remain unmeasured.

## Offline verification

On the merged benchmark revision, `1fa5233`, all 20 tests passed and all 39 fixture values matched. Fixture mode checks scoring and review behavior with fixed input. [[Appendix]] · [Merged pull request](https://github.com/EthanTH04/Document-Extraction/pull/8)
