# Search Strategy

Supplementary material for the systematic literature review on multimodal knowledge graphs (MMKG).

## Search string

Applied to any fields in every database and journal:

```
("multimodal knowledge graph*" OR "multi-modal knowledge graph*" OR MMKG)
```
## Library search
A pilot of the search strings was conducted in the university’s online library to assess their effectiveness in identifying relevant studies and to refine the search strategy prior to the database and journal searches. The searches were performed on the entire library using the initial combination of keywords, synonyms, and boolean operations: "multimodal knowledge graph*" OR "multi-modal knowledge graph*" OR MMKG) in the title field AND (evaluation OR assessment OR benchmark* OR validation) AND (usefulness OR utility OR effectiveness OR usability OR applicability OR "practical value") in any fields. This search yielded no results. It was felt that the search fields were too restrictive. 

A second pilot was conducted using the same search strings but expanded to search across all fields. This yielded 15 search results which was not adequate. Given the relevant newness of the field, it was decided that the initial search strings were too narrow. A further pilot was conducted using the following strings: "multimodal knowledge graph*" OR "multi-modal knowledge graph*" OR MMKG” broadened to any field. This yielded 1025 results. After applying three (scope, article type, language) of the five-selection criterions, this yielded results of 422 potentially relevant papers that needed to be screened for actual relevance and quality. The results were labelled and exported to Microsoft Excel for screening. The selection criterion of two or more modalities required each abstract to be reviewed to establish whether the paper met that selection criteria. Therefore, the screening for quality and piloting of the selection criteria became part of the same process.

## Database search

To ensure that relevant articles were not missed in the library search, a database search was conducted. Results are in [`database_search.csv`](database_search.csv) and summarized below (Table 1).

| Database | Initial results | Filtering / refinement | Final papers exported | Notes |
|---|---|---|---|---|
| ACM Digital Library | 16 | Of the 16 results, 7 were articles and 9 were conference proceedings. From the conference proceedings, 7 papers were identified as relevant. One additional paper was retained because it referenced a relevant MMKG paper. | 16 | All 16 potentially relevant papers were exported to Microsoft Excel and labelled. |
| IEEE Electronic Library | 188 | Scope did not reduce results. Results consisted of 151 conference papers, 33 journal articles, 2 early access articles, and 2 magazine articles. The 2 magazine articles were excluded. | 186 | All 186 potentially relevant papers were exported to Microsoft Excel and labelled. |
| Scopus | 708 | Language filter reduced results to 672. Filtering by keywords "Multimodal Knowledge Graph" and "Multi-modal Knowledge Graph" reduced results to 269. Two review articles were excluded. | 267 | All 276 potentially relevant were exported to Microsoft Excel and labelled. The final set comprised 146 conference papers and 121 articles. Additionally, 176 MMKG-related preprint articles were identified in Scopus. Preprints will be part of future work. |
| Web of Science | 394 | Scope reduced results to 373. Restricting to English-language papers reduced results to 372. | 372 | All 372 potentially relevant papers were exported to Microsoft Excel and labelled. |

## Journal search

To ensure that relevant works were not omitted by the database-driven search, a journal-driven search was also conducted. Results are in [`journal_search.csv`](journal_search.csv).

### Table 2. Journals with the highest impact factors among venues that regularly publish MMKG research

| Journal | Results |
|---|---|
| Information Fusion | 8 |
| IEEE Transactions on Pattern Analysis and Machine Intelligence | 1 |
| IEEE Transactions on Neural Networks and Learning Systems | 1 |
| IEEE Transactions on Cybernetics | 0 |
| Data Mining and Knowledge Discovery | 6 |
| Knowledge-based Systems | 115 |
| IEEE Transactions on Knowledge and Data Engineering | 10 |
| IEEE Transactions on Image Processing | 0 |
| Expert Systems with Applications | 48 |

### Table 3. Journals selected to broaden coverage

These journals span knowledge representation, multimodal learning, and information quality, ensuring comprehensive coverage of evaluation criteria for MMKG.

| Journal | Results |
|---|---|
| Artificial Intelligence | 0 |
| Journal of Artificial Intelligence Research | 0 |
| ACM Transactions on Knowledge Discovery from Data | 1 |
| Information Processing & Management | 23 |
| Data Mining and Knowledge Discovery | 7 |
| IEEE Transactions on Multimedia | 29 |
| Pattern Recognition | 22 |
| Journal of Machine Learning Research | 0 |
| Semantic Web | 0 |
| Journal of Web Semantics | 2 |

## Deduplication method
The search strategy yielded 1,264 records from the library and database searches, with an additional 274 articles identified through the targeted journal searches. In total, 1,538 records entered the deduplication process. Following export to Microsoft Excel, a hybrid deduplication approach was employed, combining AI-assisted identification with manual verification.
Duplicate records were detected using shared DOIs, exact title matches, and comparison of key bibliographic metadata, including author names, publication year, publication venue, abstracts, URLs, and database-specific identifiers. Records demonstrating a high degree of correspondence across these elements were considered to represent the same publication and were removed. Most of the duplicates were identified and removed automatically due to clear matches across multiple fields.
Records for which duplication status was less certain were subjected to manual review. In most cases, these records were retained, as the apparent ambiguity typically arose from the same research being published in different formats, such as conference proceedings and subsequent journal articles. Where multiple versions of the same work were identified, the most recent published version, whether a journal article or conference paper, was retained. This process ensured that a single unique record was maintained for each study prior to the screening stage. Following deduplication, 664 articles remained for quality screening and assessed against the selection criterion requiring two or more modalities.

