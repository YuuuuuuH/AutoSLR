# AutoSLR: Project Overview and Weekly Plan

AutoSLR is an agent-assisted system for systematic literature review (SLR). It combines review automation with literature-evolution visual analytics, allowing researchers to inspect evidence and compare methods.


The planned outputs are a working system, reference annotations and experiments, a dissertation, and a reproducible demonstration. 


## Current Status

1. Terra alone

| Step | Who | In | Removed | of which | Kept | of which |
|---|---|---:|---:|---|---:|---|
| 1. Title and abstract | Terra | 16,248 | 13,503 | ✓ 13,495 right · ✗ 8 relevant lost | 2,745 | ✓ 737 relevant · ✗ 2,008 not relevant |
| | **After step 1** | | | | **2,745** | ✓ 737 relevant · ✗ **2,008** not relevant |
| During full text retrieval | | 2,745 | 19 | ✗ 1 relevant lost | 2,726 | |
| 2. Full text | Terra | 2,726 | 1,105 | ✓ 1,070 right · ✗ 35 relevant lost | 1,621 | ✓ 701 relevant · ✗ 920 not relevant |
| **Final** | | | | | **1,621** | **701 of 745 relevant (94.1%); 57% FP** |

2. Luna the decision alone

| Step | Who | In | Removed | of which | Kept | of which |
|---|---|---:|---:|---|---:|---|
| 1. Title and abstract | Luna | 16,248 | 14,805 | ✓ 14,709 right · ✗ **96** relevant lost | 1,443 | ✓ 649 relevant · ✗ 794 not relevant |
| 2. Full text | not run yet | | | | | |

Luna keeps half as many papers as Terra, but loses 96 relevant papers at step 1 against Terra's 8. Even at its most inclusive cutoff (include probability ≥ 0.01) it keeps 2,586 papers and still loses 24; its probabilities are coarse, so it cannot be tuned to Terra's recall.


![Router + Terra screening flowchart](../figures/Router_Terra.png)
3. Router + Terra

At each step the router (TF-IDF) looks first: it removes clear misses, keeps clear hits, and sends only the unsure papers to Terra.

| Step | Who | In | Removed | of which | Kept | of which |
|---|---|---:|---:|---|---:|---|
| 1. Title and abstract | Router | 16,248 | 10,020 | ✓ 10,018 right · ✗ 2 relevant lost | 443 | ✓ 281 relevant · ✗ 162 not relevant |
| | Terra | 5,785 | 3,635 | ✓ 3,628 right · ✗ 7 relevant lost | 2,150 | ✓ 455 relevant · ✗ 1,695 not relevant |
| | **After step 1** | | | | **2,593** | ✓ 736 relevant · ✗ **1,857** not relevant |
| During full text retrieval| | 2,593 | 56 | ✗ 1 relevant lost | 2,537 | |
| 2. Full text | Router | 2,537 | 669 | ✓ 664 right · ✗ 5 relevant lost | 667 | ✓ 489 relevant · ✗ 178 not relevant |
| | Terra| 1,201 | 422 | ✓ 396 right · ✗ 26 relevant lost | 779 | ✓ 215 relevant · ✗ 564 not relevant |
| **Final** | | | | | **1,446** | **704 of 745 relevant (94.5%); 53% FP** |

| | Terra alone | Router + Terra |
|---|---:|---:|
| Relevant papers found | 701 | 702|
| Papers in the final list | 1,621 | 1,503 |
| Of which should not be there | 920 (57%) | **801 (53%)** |
| Terra calls (step 1 + step 2) | 16,248 + 2,726 | **5,785 + 1,435** (−62%) |
| Cost | $57.5 | **$26.1** (−55%) |


## Milestones

| Date | Target |
|---|---|
| 1 November | First end-to-end application case |
| 20 December | System v1 and pilot results |
| 10 January | Formal experiment configuration frozen |
| 31 January | Experiments complete |
| 20 February | Full dissertation draft |
| 20 March | Final package ready |


## Detailed Weekly Work Board

The planning target is completion by 28 March 2027, which before submission date in early April. Assuming 20 hours per working week.

| Week | Dates | Status | Focus | Deliverable |
|---|---|---|---|---|
| W0 |---|Done|First Meeting|---|
| W1 | 28 Sep | Done | Research question, scope and SLR background | One-page proposal |
| W2 | 5 Oct |Done|Human SLR methods, AgentSLR review|Updated overview|
| W3 | 12 Oct |Done|Define the research scope|The proposal|
| W4 | 19 Oct |Done|Writing|Background Chapter|
| W5 | 26 Oct |Done|---|---|
| W6 | 2 Nov |Done|Implement AgentSLR| Comparable baseline|
| W7 | 9 Nov |Done|Screening stage one of titles and abstracts|Results of inclusion and exclusion|
| W8 | 16 Nov |Done|Retrieve PDF of included papers and run OCR|PDF files and OCR results|
| W9 | 23 Nov |In Progress|Initial screening of the entire text|Results of inclusion, exclusion and Scores|
| W10 | 30 Nov |Done|Improve with TF-IDF as filtering stage 1 |Improved results|
| W11 | 7 Dec |Plan|Automated full-text retrieval: PMC → OpenAlex → Publisher TDM API|Agent MCP|
| W12 | 14 Dec |---|---|---|
| W13 | 21 Dec |---|---|---|
| W14 | 28 Dec |---|---|---|
| W15 | 4 Jan |---|---|---|
| W16 | 11 Jan |---|---|---|
| W17 | 18 Jan |---|---|---|
| W18 | 25 Jan |---|---|---|
| W19 | 1 Feb |---|---|---|
| W20 | 8 Feb |---|---|---|
| W21 | 15 Feb |---|---|---|
| W22 | 22 Feb |---|---|---|



## Evaluation Scope

TBC
