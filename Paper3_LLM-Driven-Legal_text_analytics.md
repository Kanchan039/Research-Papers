# PAPER-003

## Title:
LLM Driven Legal Text Analytics: A Case Study For Food Safety Violation Cases

**Authors:** Suyog Joshi, Soumyajit Basu, Lipika Dey, Partha Pratim Das  
**Affiliation:** Ashoka University, Sonepat, India  
**Year:** 2026

**Case source:** https://indiankanoon.org/  
**Legal framework:** Food Safety and Standards Act, 2006 (India)

---

## 1. PROBLEM

Legal judgments contain large amounts of unstructured text, including facts, legal arguments, statutes, cited provisions, court reasoning, and final decisions. Manually examining hundreds or thousands of judgments is time-consuming and makes it difficult to identify recurring patterns across cases.

The paper studies how Large Language Models (LLMs), knowledge graphs, and semantic clustering can be used to analyze Indian food-safety violation cases.

The main objective is to identify patterns in court proceedings and possible structural or procedural weaknesses in food-safety enforcement by analyzing legal judgments at scale.

---

## 2. MOTIVATION

- Food safety violations remain a public-health concern despite the existence of food-safety regulations.
- The Food Safety and Standards Act, 2006 provides the central legal framework in India, but enforcement may face procedural and institutional challenges.
- Legal judgments contain evidence about how enforcement actions are challenged and how courts interpret statutory provisions (Legal bindings).
- Manual analysis of a large collection of judgments is difficult because legal documents are long, dense, and use specialized terminology.
- LLMs can extract structured information from judgments, while knowledge graphs can connect cases to statutes, provisions, parties, courts, and precedents.
- Clustering case summaries can reveal recurring legal themes that may not be obvious from reading individual cases.

The paper uses court judgments as an evidence source for understanding patterns in food-safety enforcement.

---

## 3. EXISTING WORK
### a. Paper-wise Review

| Paper | What was studied / proposed | What the authors took from it |
|---|---|---|
| Ariai et al. (2024) | Survey of NLP tasks, datasets, models and challenges in the legal domain. | Background on legal NLP tasks such as summarisation, NER and structured information extraction. |
| Skylaki et al. (2020) | Traditional legal Named Entity Recognition (NER), treating entity recognition as a token-classification task. | Foundation for understanding traditional approaches to extracting legal entities. |
| Deußer et al. (2024) | Evaluation of legal NER approaches, including rule-based systems and LLMs. GPT-4 showed strong performance compared with smaller models. | Motivation for using LLMs to identify legal entities and resolve contextual ambiguities. |
| Hagag et al. (2024) – LegalLens | Used GPT-4 to identify and label violation-related entities in unstructured legal text. | Demonstrates the application of LLMs for extracting structured violation-related information. |
| Pereira et al. (2025) | Used GPT-4o to extract relevant factors from Brazilian consumer-law judgments without additional fine-tuning. | Supports prompt-based legal information extraction without training a domain-specific model. |
| Davenport (2025) | Explored hierarchical segmentation, chain-of-thought prompting and multi-stage summarisation for lengthy legal documents. | Motivation for using LLMs to summarise long and complex legal judgments. |
| Litaina et al. (2024) | Used GPT-3.5 and Gemini for contract analysis, including entity and relationship extraction. | Demonstrates LLM-based structured information extraction and evaluates precision and recall. |
| Dhani et al. (2024) | Developed an Indian legal Knowledge Graph connecting cases, judicial orders, statutes and parties; also explored Graph Neural Networks for legal case similarity and citation recommendations. | Motivation for representing legal entities and their relationships through a Knowledge Graph. |
| Nguyen et al. (2025) | Explored combining rule-based, abductive and case-based reasoning approaches with LLMs for legal analysis. | Shows the potential of integrating LLMs with structured legal reasoning approaches. |

---


## 4. IDENTIFIED GAPS


Previous research has explored several individual components of legal text analytics:

1. **Legal NER and Information Extraction:** Traditional NLP models and LLMs have been used to extract legal entities, provisions, parties and other relevant information from legal documents.

2. **Legal Document Summarisation:** LLMs have demonstrated the ability to summarise lengthy legal judgments and extract important facts, arguments and decisions.

3. **Legal Knowledge Graphs:** Previous studies have used knowledge graphs to represent relationships between cases, statutes, provisions and legal entities, enabling structured legal information retrieval.

4. **LLM-based Legal Reasoning:** Researchers have explored combining LLMs with rule-based, case-based and other reasoning approaches for legal analysis.

Although these capabilities have been explored in previous studies, this paper focuses on integrating them into an end-to-end legal text analytics pipeline for Indian food safety judgments.

The authors combine:
- LLM-based entity and information extraction.
- LLM-based case summarisation.
- Statute-and-provision-level Knowledge Graph construction.
- Semantic embedding and clustering of legal judgments.
- Cross-country legal provision alignment.

The objective is to identify patterns in food safety violations and investigate possible regulatory and procedural gaps.

**Important observation:** The paper does not establish that these individual techniques are entirely new. Its primary contribution is their integration and application to the Indian food safety domain.

---

## 5. MAIN IDEA

The authors develop an end-to-end LLM-driven legal text analytics pipeline.

The pipeline has three major components:

1. **Legal knowledge graph:** Represents the Food Safety and Standards Act, 2006, its statutes/provisions, and individual cases with their associated entities and relationships.
2. **LLM-driven case processing:** Uses LLMs to summarize judgments and extract structured information such as parties, courts, dates, statutes, provisions, legal issues, reasoning, and decisions.
3. **Semantic clustering:** Converts case summaries into embeddings and applies K-means clustering to identify groups of semantically similar cases.

The authors apply the pipeline to 782 Indian food-safety-related cases from 2022–2024 and analyze the resulting patterns.

---

## 6. METHOD

### 6.1 Knowledge graph design

The paper designs two connected knowledge-graph components.

**Regulatory knowledge graph**
- Country.
- Law or Act.
- Statute/section.
- Provision or subsection.
- Descriptions and hierarchical relationships.

The graph uses relationships such as `part-of` to connect provisions and statutes.

**Case knowledge graph**
- Case.
- Petitioner/appellant.
- Respondent.
- Judge.
- Court.
- Date.
- Statutes and provisions cited.
- Precedents.
- Case summary and decision.

Cases are connected to the relevant law and provision nodes that they cite. This makes it possible to query the corpus by legal provision, case, party, or other extracted entities.

### 6.2 Case-document collection

- Judgments were collected from IndianKanoon using a custom crawler built with Selenium and BeautifulSoup.
- The search covered judgments dated 1 January 2022 to 31 December 2024.
- A week-long search window was used because IndianKanoon limits search results to 400 cases.
- The initial crawl collected 7,233 cases.
- Duplicates, incorrectly formatted files, and files exceeding the GPT-4o-mini context limit were removed.
- After filtering, 7,040 files remained for initial processing.
- Many retrieved cases concerned tobacco products; these were removed from the food-safety analysis.
- The final dataset contained 782 unique cases.

### 6.3 LLM-driven case processing

The pipeline uses two parallel processing threads.

**Thread 1: Case summarization**
- Produces a structured summary of the court proceedings.
- Extracts the case overview, key facts, legal issues and arguments, court reasoning, and final decision.

**Thread 2: Entity extraction**
- Extracts petitioners and respondents.
- Extracts judges, courts, dates, organizations, and geographical locations.
- Extracts statutes, provisions, and precedents.
- Extracts the type of case and the decision outcome.

The paper reports using GPT-3.5 for case summarization and information extraction in the dataset analysis.

### 6.4 Semantic clustering

- Convert the structured case summaries into contextual embeddings.
- Apply K-means clustering to group semantically similar cases.
- Choose the number of clusters using the Silhouette score and Davies–Bouldin (DB) index together.
- Generate a descriptive label for each cluster using an LLM.

The authors test three embedding/labeling combinations:

1. OpenAI `text-embedding-3-large` + GPT-4o.
2. Google `gemini-embedding-001` + Gemini-2.5-Flash.
3. Alibaba `qwen3-embedding-8b` + Qwen3-235B-A22B-Instruct-2507.

### 6.5 Cluster-label robustness

- Generate embeddings of cluster labels using `all-MiniLM-L6-v2`.
- Compute pairwise cosine similarity between labels from different model pipelines.
- Use a similarity threshold of 0.55 to identify semantically aligned labels.
- Manually inspect divergent labels and case assignments.

---

## 7. MATHEMATICS, MODELS AND EVALUATION

### 7.1 Text Embeddings

Each case summary is converted into a numerical vector representation using an embedding model.

The three embedding models used in the experiments are:

- **Experiment 1:** OpenAI `text-embedding-3-large`
- **Experiment 2:** Google `gemini-embedding-001`
- **Experiment 3:** Alibaba `qwen3-embedding-8b`

Each case summary is represented as:

$$
x_i \in \mathbb{R}^d
$$

where:
- $$\(x_i\)$$ represents the semantic embedding of the $\(i\)$-th case summary.
- $\(d\)$ represents the embedding dimension.

These vectors capture semantic information from the summaries and are used as inputs to K-means clustering.

### 7.2 K-means Clustering

K-means partitions the case-summary vectors into $\(k\)$ clusters by minimising the within-cluster sum of squared distances.

$$
\min_{C_1,\ldots,C_k}
\sum_{j=1}^{k}
\sum_{x_i \in C_j}
\|x_i-\mu_j\|^2
$$

where:
- $\(C_j\)$ represents the $\(j\)$-th cluster.
- $\(\mu_j\)$ represents the centroid (mean vector) of cluster $\(C_j\).$
- $\(x_i\)$ represents an individual case-summary embedding.

The objective is to group semantically similar case summaries together while minimising the distance between data points and their respective cluster centroids.

### 7.3 Silhouette Score

The Silhouette Score measures how well a data point fits within its assigned cluster compared with other clusters.

For a data point $\(i\)$:

$$
s(i)=\frac{b(i)-a(i)}{\max(a(i),b(i))}
$$

where:
- $\(a(i)\)$: Average distance from point $\(i\)$ to other points in its own cluster.
- $\(b(i)\)$: Lowest average distance from point $\(i\)$ to points in another cluster.

The score ranges from -1 to +1:
- Close to +1: Point is well matched to its own cluster.
- Close to 0: Point lies near a cluster boundary.
- Close to -1: Point may be assigned to the wrong cluster.

A higher average Silhouette Score generally indicates better-defined clusters.

### 7.4 Davies–Bouldin Index (DBI)

The Davies–Bouldin Index measures within-cluster scatter relative to the separation between clusters.

- Lower DBI indicates more compact and better-separated clusters.
- Higher DBI indicates greater overlap or poorer separation.

The paper jointly considers the Silhouette Score and DBI to select the optimal number of clusters.

The expression used in the manuscript is:

$$
k^*=\arg\max_{k\in[2,20]}
\frac{S(k)}{DB(k)}
$$

where:
- $\(S(k)\)$ represents the Silhouette Score for $\(k\)$ clusters.
- $\(DB(k)\)$ represents the Davies–Bouldin Index for $\(k\)$ clusters.
- $\(k^*\)$ represents the selected optimal number of clusters.

### 7.5 Cluster Visualisation: t-SNE

t-SNE (t-distributed Stochastic Neighbour Embedding) is used to reduce high-dimensional case-summary embeddings into two dimensions for visualisation.

It helps visualise the distribution and separation of clusters.

**Important:** t-SNE is used for visualisation, not for performing K-means clustering or selecting the optimal number of clusters.

### 7.6 Cluster Labelling Using LLMs

After K-means clustering, LLMs are used to generate descriptive labels for the resulting clusters.

Three LLMs are used:

| Experiment | Cluster Labelling Model |
|---|---|
| 1 | GPT-4o |
| 2 | Gemini-2.5-Flash |
| 3 | Qwen3-235B-A22B-Instruct-2507 |

The LLMs interpret the case summaries belonging to each cluster and generate a descriptive label representing the common legal theme.

### 7.7 Semantic Similarity Between Cluster Labels

To compare the cluster labels generated by the three LLMs, the authors use Sentence-BERT (SBERT), specifically `all-MiniLM-L6-v2`.

SBERT converts each generated cluster label into a numerical vector.

The cosine similarity between two label embeddings $\(u\)$ and $\(v\)$ is calculated as:

$$
\operatorname{cos}(u,v)=
\frac{u\cdot v}{\|u\|\|v\|}
$$

where:
- $\(u\)$ and $\(v\)$ represent the SBERT embeddings of two cluster labels.
- $\(u\cdot v\)$ represents their dot product.
- $\(\|u\|\)$ and $\(\|v\|\)$ represent their vector magnitudes.

A cosine similarity threshold of **0.55** is used to identify label pairs treated as semantically aligned.

The reported pairwise semantic consensus is:

| Model Pair | Semantic Consensus |
|---|---:|
| Gemini–Qwen | 94.4% |
| GPT–Gemini | 88.2% |
| GPT–Qwen | 88.2% |
| **Average** | **90.3%** |

**Interpretation:** The results indicate that the three LLMs generated broadly similar cluster descriptions. However, this does not establish that the clusters are legally correct or that 90.3% of the cases were correctly classified.

### 7.8 Summary Evaluation

The paper evaluates generated case summaries against the original court judgments using two metrics.

**1. BERTScore**
- Measures contextual semantic similarity between generated summaries and original documents.
- Uses contextual representations to compare the meaning of text.
- It does not directly measure factual correctness.

**2. ROUGE-L**
- Measures textual overlap using the Longest Common Subsequence (LCS).
- Evaluates how much of the reference text's sequence is reflected in the generated summary.
- It does not guarantee that important legal facts or decisions are preserved.

Reported average scores:

| Metric | Average Score |
|---|---:|
| BERTScore | 0.624 |
| ROUGE-L | 0.275 |

These metrics assess similarity to the source document; they do not independently establish whether every extracted legal fact, provision or court decision is correct.

### 7.9 Overall Experimental Configuration

| Component | Model / Algorithm / Tool | Purpose |
|---|---|---|
| Web scraping | Selenium and BeautifulSoup | Collect judgments from IndianKanoon.org |
| Case summarisation | GPT-3.5 | Generate structured case summaries |
| Entity and relationship extraction | GPT-3.5 | Extract information for knowledge graph construction |
| Summary embeddings | `text-embedding-3-large` | Represent case summaries as vectors |
| Summary embeddings | `gemini-embedding-001` | Represent case summaries as vectors |
| Summary embeddings | `qwen3-embedding-8b` | Represent case summaries as vectors |
| Clustering | K-means | Group semantically similar case summaries |
| Cluster selection | Silhouette Score and Davies–Bouldin Index | Select the number of clusters |
| Visualisation | t-SNE | Visualise high-dimensional embeddings in two dimensions |
| Cluster labelling | GPT-4o, Gemini-2.5-Flash, Qwen3-235B-A22B-Instruct-2507 | Generate descriptive cluster labels |
| Label embeddings | SBERT (`all-MiniLM-L6-v2`) | Convert cluster labels into vectors |
| Label comparison | Cosine Similarity | Compare semantic similarity between generated labels |
| Summary evaluation | BERTScore and ROUGE-L | Evaluate generated summaries against original judgments |

**Important distinction:** K-means uses embeddings of the case summaries. SBERT and cosine similarity are used later to compare the LLM-generated cluster labels. The knowledge graph is a separate analytical branch, not the input to this K-means experiment.
---

## 8. DATA

### Case corpus

- Initial cases collected: **7,233**.
- Files remaining after initial cleaning: **7,040**.
- Final unique cases used for analysis: **782**.
- Period: **1 January 2022 – 31 December 2024**.
- Source: IndianKanoon.
- Collection tools: Selenium and BeautifulSoup.

### Information extracted

- Petitioners and respondents.
- Court and judges.
- Case date.
- Organizations and locations.
- Statutes and provisions.
- Precedents.
- Case facts and legal arguments.
- Court reasoning.
- Final decision and case type.

### Regulatory information

The regulatory knowledge graph is based on the Food Safety and Standards Act, 2006, including its statutes/sections and provisions.

---

## 9. EXPERIMENTS

### 9.1 Summary quality

The authors compare LLM-generated summaries with the original legal documents using BERTScore and ROUGE-L.

Reported averages:
- BERTScore: **0.624**.
- ROUGE-L: **0.275**.

The paper interprets these as indicating a degree of semantic and structural similarity between summaries and their source judgments. The authors note that part of this experiment could not be replicated due to resource constraints.

### 9.2 Case clustering

Three embedding and labeling pipelines are evaluated:

| Embedding model | Cluster-label model |
|---|---|
| OpenAI text-embedding-3-large | GPT-4o |
| Google gemini-embedding-001 | Gemini-2.5-Flash |
| Alibaba qwen3-embedding-8b | Qwen3-235B-A22B-Instruct-2507 |

The experiments are repeated, and the authors compare the number of clusters and the semantic consistency of the resulting labels.

### 9.3 Cluster-label agreement

- Cluster-label embeddings are generated using all-MiniLM-L6-v2.
- Pairwise cosine similarities are calculated.
- A threshold of 0.55 is used for semantic alignment.
- The authors manually inspect low-similarity labels and case assignments.

### 9.4 Corpus-level analysis

The final clusters are used to analyze:
- Who files cases against whom.
- Which side receives favorable judgments.
- Common legal issues and case types.
- Frequently cited statutory provisions.
- Procedural weaknesses identified in court reasoning.

---

## 10. RESULTS

### 10.1 Case-level findings

The paper reports that:
- **96%** of the analyzed cases were filed by individuals or organizations against state authorities.
- **60%** of these cases resulted in decisions in favor of the appellants or petitioners.

These figures describe the analyzed case corpus; they should not be interpreted as estimates of all food-safety violations or all enforcement actions in India.

### 10.2 Number of clusters

The three pipelines produced similar numbers of clusters on average:

- GPT-4o pipeline: **17 clusters**.
- Gemini pipeline: **18 clusters**.
- Qwen pipeline: **16 clusters**.

### 10.3 Cluster-label agreement

The average semantic consensus across model pairs was reported as **90.3%**.

Pairwise agreement reported in the paper:
- Gemini and Qwen: **94.4%**.
- GPT-4o and Gemini: **88.2%**.
- GPT-4o and Qwen: **88.2%**.

GPT-generated labels were selected for final insight extraction because the authors considered them more understandable and appropriately granular.

### 10.4 Recurring themes and procedural issues

The analysis highlights recurring themes including:
- Quashing of food-safety cases and criminal proceedings.
- Appeals and remedies under the Food Safety and Standards Act.
- Food-safety compliance and violation cases.
- Bail applications in food-safety cases.
- Import and customs disputes.
- Licensing and regulatory challenges.
- Procedural violations in food-safety prosecutions.

The paper discusses examples where courts questioned whether the proper authority initiated prosecution, whether inspection and testing procedures were followed, whether evidence was sufficient, and whether the affected party received the required opportunity to appeal.

The authors identify possible weaknesses involving jurisdictional boundaries, evidence collection, and ambiguity in penalty-related procedures.

---

## 11. BASELINES

The paper does not present a conventional supervised classification benchmark with train/test baselines.

Instead, it compares three alternative embedding-plus-labeling pipelines:

1. OpenAI embeddings with GPT-4o labels.
2. Gemini embeddings with Gemini-2.5-Flash labels.
3. Qwen embeddings with Qwen3 labels.

The comparison studies whether the resulting cluster structures and themes remain similar across different embedding and LLM choices.

The paper also uses BERTScore and ROUGE-L to assess summary similarity, and SBERT cosine similarity to assess cluster-label alignment.

---

## 12. CONTRIBUTION

The paper makes the following contributions:

1. **LLM-driven legal analytics pipeline:** Presents an end-to-end approach for processing legal judgments and extracting structured case information.
2. **Legal knowledge graph:** Designs a graph connecting statutes, provisions, cases, parties, courts, judges, and precedents.
3. **Case summarization and entity extraction:** Uses LLMs to convert unstructured legal judgments into structured representations.
4. **Semantic clustering:** Applies embeddings and K-means to discover recurring themes across food-safety cases.
5. **Cross-model robustness analysis:** Compares cluster labels produced using three different embedding and LLM combinations.
6. **Evidence-based case study:** Analyzes 782 Indian food-safety-related judgments from 2022–2024 and reports recurring procedural and enforcement issues.

The main contribution is an applied pipeline combining LLM extraction, legal knowledge graphs, and semantic clustering for corpus-level legal analysis.

---

## 13. LIMITATIONS

The following are limitations or methodological considerations evident from the study:

1. **Corpus coverage:** The analysis is based on cases retrieved from IndianKanoon using a particular search strategy and time window. It may not represent every food-safety case in India.
2. **Filtering decisions:** A large number of retrieved files were removed, including cases related mainly to tobacco products. Filtering choices affect the final corpus.
3. **LLM extraction errors:** Summaries and extracted entities may contain omissions, incorrect normalizations, or hallucinations. Similarity scores alone do not establish factual faithfulness.
4. **Limited manual validation:** The paper reports automated similarity measures and manual inspection, but does not provide a comprehensive expert-annotated gold standard for every extracted field.
5. **Clustering dependence:** Results may depend on the embedding model, the choice of K-means, the selected cluster count, and the cluster-labeling LLM.
6. **Interpretation of case outcomes:** A favorable judgment for an appellant does not necessarily establish that enforcement is generally ineffective or that the underlying food-safety violation did not occur.
7. **Causal claims:** The case analysis identifies patterns and possible procedural gaps; it does not by itself establish causal relationships between those gaps and the prevalence of food-safety violations.
8. **Reproducibility and resources:** The paper notes that part of the summary evaluation could not be replicated due to resource constraints.

---

## 14. MY QUESTIONS
Dear Ma'am,

While reading your paper on LLM-driven legal text analytics, I had a few initial ideas and potential extensions that I wanted to share with you:

1. **Adding a Verification Layer:** Since LLMs are used at multiple stages (summarisation, entity extraction, and cluster labelling), we could introduce a verification layer at these steps to evaluate the reliability of the outputs. This could potentially form a framework for *Evidence-Based Verification in LLM-Driven Pipelines*.

2. **Pipeline and Knowledge Graph Extension:** We could extend the current work by expanding the dataset, refining the knowledge graph, experimenting with alternative clustering techniques, and testing the pipeline across different LLM backends to analyse performance variations. Some of these directions are also mentioned as future work in the paper.

3. **Selection Bias Analysis:** The reduction in the dataset from 7,040 to 782 cases could be investigated further to determine whether the filtering criteria unintentionally introduced selection bias by excluding relevant cases.

4. **Appeal and Review Case Study:** We could apply the pipeline to appealed or reviewed cases, using the subsequent court decisions as outcome labels to analyse whether important nuances were missed in the initial judgments. Specifically, for a given case, we could use information from the original judgment to predict the likely outcome and compare that prediction with the decision in the subsequent appeal or review. This could help us develop a framework for understanding judicial decision-making patterns.

5. **Improving Evaluation Metrics:** The reported BERTScore and ROUGE-L scores for the generated summaries leave room for improvement. We could explore techniques to improve summary quality and investigate the incorporation of a scoring mechanism that explicitly accounts for antonyms or contradictory statements in semantic similarity calculations.

Please let me know your thoughts on these directions whenever you have time.

---
