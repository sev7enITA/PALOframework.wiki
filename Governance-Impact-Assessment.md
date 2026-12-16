# Governance Impact Assessment in PALO

A **Governance Impact Assessment (GIA)** checks whether a change is still covered by the evidence that supported an earlier approval. In the PALO staging trial, the Case File ties PolicyWatcher’s native receipts to the candidate revision and every source in the release request. The accountable person makes the release decision.

## TikTok staging case

PolicyWatcher’s layout check passed for both the European Economic Area (EEA) and US editions of TikTok’s terms. Its source check showed that the evidence covered the EEA edition.

| Requested scope | Result with native receipts and with GIA |
| --- | --- |
| EEA only, matching candidate receipt | Ready for release review |
| EEA + US, EEA receipt only | On hold pending separate US evidence |
| EEA only, earlier revision’s receipt | On hold pending evidence for the candidate revision |

Codex, an AI reviewer already familiar with the cases, reviewed each request twice with identical PolicyWatcher receipts and reversed the order of the workflows. Decisions and reasons agreed in all six paired reviews.

| Round | Receipts only | Receipts with GIA |
| --- | ---: | ---: |
| 1 | 8.272 s | 8.787 s |
| 2 | 8.872 s | 7.887 s |
| Total | 17.144 s | 16.674 s |

The browser timing includes tool latency. Each workflow was faster in one round. The trial leaves repeatable time savings and human reviewer time open.

Read the workflow, comparison with other frameworks and discussion. [PALO news](https://paloframework.org/research/governance-impact-assessment/) · [Complete accessible infographic](https://paloframework.org/research/governance-impact-assessment/infographic.html) · [GitHub discussion](https://github.com/sev7enITA/PALOframework/discussions/73)

[![Complete PALO infographic with the release workflow and TikTok staging results](https://paloframework.org/research/governance-impact-assessment/PALO-GIA-Infographic-EN.png)](https://paloframework.org/research/governance-impact-assessment/infographic.html)
