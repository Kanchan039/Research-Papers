# PAPER-004: From Legal Text to Legal Graphs: Judgment Prediction with Graph Neural Networks

**Authors:** Ziv Barretto, Lipika Dey, Partha Das  
**Affiliation:** Ashoka University, Sonipat, India  
**Year:** Not specified in the manuscript  
**Venue:** Not specified in the manuscript  
**Project Repository:** https://github.com/ziv1010/LegalGraph-LJP

---

## 1. PROBLEM

The paper focuses on **Legal Judgment Prediction (LJP)** — predicting the outcome of a legal case using information available before the final judicial decision.

The authors address the problem of predicting whether an appeal or petition will be:

- **Allowed:** The court grants the requested relief.
- **Dismissed/Denied:** The court does not grant the requested relief.

This is particularly challenging in the Indian legal system because:

- Court judgments are often very long and contain complex legal language.
- Documents may contain noisy OCR text and multilingual passages.
- A single legal dispute may involve several hearings.
- Relevant information is distributed across facts, arguments, statutes, precedents, and procedural history.
- The final judgment itself contains the outcome, which can accidentally leak into the model's input.

A model might therefore achieve high accuracy by identifying phrases that directly reveal the final decision rather than actually learning from the legal arguments and evidence.

**Main problem:** How can we predict Indian court judgment outcomes by representing the relationships between legal cases, arguments, entities, statutes, and precedents, while reducing information leakage and making predictions explainable?

---

## 2. MOTIVATION

Most traditional legal judgment prediction approaches treat a judgment as a text document and use machine learning or deep learning models to predict its outcome.

However, legal information is naturally relational.

For example:

- A case refers to one or more statutes.
- A statute contains different provisions.
- A judgment may cite previous court decisions.
- Different parties present arguments.
- A case is heard by a particular court and judge.

These relationships contain important information that may be lost when the entire judgment is represented as plain text.

The authors are motivated by three main issues:

1. **Preserving legal relationships:** Representing cases and their associated legal entities as a graph rather than treating each judgment as an isolated document.

2. **Avoiding outcome leakage:** Ensuring that the model does not receive information that directly reveals the final judicial decision.

3. **Improving explainability:** Identifying which legal entities, arguments, and relationships influence a prediction.

The paper also considers the fact that legal disputes evolve over multiple hearings. Predictions should therefore be capable of changing as new facts and arguments become available.

---

## 3. EXISTING WORK

The paper discusses previous research in the following areas.

### A. Legal Judgment Prediction

Earlier approaches used manually designed features and traditional classifiers. Later approaches introduced CNNs, RNNs, and Transformer-based models to capture information from long legal documents.

Some research also models dependencies between legal tasks, such as relationships between charges, law articles, and penalties.

The authors focus instead on binary judgment outcome prediction in Indian High Court cases using heterogeneous graphs.

### B. Indian Legal Datasets

The paper discusses several existing legal datasets:

- **ILDC:** Indian Legal Documents Corpus, developed for court judgment prediction and explanation.
- **NyayaAnumana:** A larger Indian legal judgment prediction dataset.
- **ECHR:** European Court of Human Rights dataset.
- **CAIL:** Chinese legal judgment prediction dataset.
- **SJP:** Swiss-Judgment-Prediction dataset.

The authors identify a limitation in existing Indian datasets: they generally represent judgments as individual documents rather than explicitly modelling the evolution of a dispute across multiple hearings.

### C. Legal Information Extraction

Legal Named Entity Recognition (NER) identifies entities such as:

- Courts
- Judges
- Petitioners and respondents
- Lawyers
- Statutes
- Legal provisions
- Previous judgments or precedents

Rhetorical Role Labelling identifies the functional role of sentences in a judgment, such as facts, arguments, issues, reasoning, and decisions.

The paper uses the OpenNyAI legal NLP pipeline to extract these entities and rhetorical roles.

### D. Graph Neural Networks

Previous graph-based legal approaches have explored relationships between legal documents, citations, and law articles.

However, the authors argue that citation-only or homogeneous graphs cannot fully represent the different types of relationships present in legal cases.

They therefore use a **Heterogeneous Graph Transformer (HGT)**.

### E. Explainability and Information Leakage

Previous explainability methods include attention analysis, rationale extraction, and precedent-based explanations.

The paper highlights two important concerns:

- A model may use information from the final decision, resulting in outcome leakage.
- A model may learn shortcuts from recurring judges, lawyers, parties, or frequently appearing legal authorities.

The proposed framework attempts to address these problems through preprocessing, graph construction, and robustness tests.

---

## 4. GAP

The paper identifies several gaps in existing legal judgment prediction research.

1. **Limited representation of legal relationships:** Many approaches focus on text or citation networks rather than representing different legal entities and their relationships in a single heterogeneous graph.

2. **Limited multi-hearing modelling:** Existing Indian legal datasets largely treat each judgment as a single document instead of modelling the complete timeline of a dispute.

3. **Outcome leakage:** Models may learn from decision-bearing sections or phrases that directly reveal the final outcome.

4. **Identity-based shortcuts:** Models may rely on judges, lawyers, parties, or frequently occurring authorities rather than the substantive legal arguments.

5. **Limited structural explainability:** A prediction should be traceable to the legal entities and relationships that influenced it.

6. **Limited temporal analysis:** There is a need to understand how predictions evolve as additional hearings and evidence become available.

The paper attempts to address these gaps through a leakage-aware heterogeneous legal graph and network-analytics framework.

---

## 5. MAIN IDEA

The main idea is to convert Indian court judgments into a **heterogeneous legal knowledge graph** and use a Graph Neural Network to predict the outcome of a case.

Instead of directly feeding the entire judgment into a text classifier, the framework extracts legal information and represents it through different types of nodes and relationships.

For example:

A case may be connected to:
- Facts
- Petitioner arguments
- Respondent arguments
- Judges
- Courts
- Lawyers
- Statutes
- Legal provisions
- Previous judgments

The graph is then processed using a Heterogeneous Graph Transformer (HGT).

The model predicts whether the appeal or petition will be allowed or dismissed.

The framework also includes:
- Leakage-aware preprocessing.
- Multi-hearing case consolidation.
- Counterfactual-based explainability.
- Robustness testing.
- Hearing-wise prediction analysis.

**Central idea:** Legal judgments should be represented not merely as text documents, but as structured networks of legal entities, arguments, and authorities.

---

## 6. METHOD

The proposed framework is called **LegalGraph-LJP**.

The pipeline consists of four major stages.

### Stage 1: Dataset Construction and Information Extraction

The authors collect Indian High Court judgments from five legal domains:

1. Family and matrimonial cases.
2. Financial fraud.
3. Land and property.
4. Motor accidents.
5. Sexual offences.

They use the OpenNyAI legal NLP pipeline to extract:

- Legal named entities.
- Sentence-level rhetorical roles.
- Structured summaries.

The extracted entities include courts, judges, petitioners, respondents, lawyers, statutes, provisions, precedents, case numbers, organisations, locations, and dates.

The rhetorical roles help identify which parts of the judgment contain facts, arguments, reasoning, and decisions.

### Stage 2: Outcome Labelling and Multi-Hearing Consolidation

**Outcome labelling:**

The authors use a consistency-checked LLM prompt to generate binary outcome labels from pre-outcome text.

The labels are represented as:

- +1: Appeal or petition allowed.
- -1: Appeal or petition dismissed, denied, or procedurally closed without relief.

Procedural-neutral outcomes, such as adjournment or remand, are mapped to the negative class.

The labels are stored separately from the input features.

**Multi-hearing consolidation:**

A legal dispute may have several hearings. The authors group judgments using court-assigned registration numbers.

They then:

1. Group documents belonging to the same dispute.
2. Sort hearings chronologically.
3. Merge the hearings into a consolidated case timeline.
4. Maintain sentence and entity offsets.
5. Assign the final hearing's outcome label to the consolidated case.

This produces a representation of the dispute as it evolves over time.

### Stage 3: Leakage-Aware Graph Construction

This is one of the most important parts of the proposed framework.

The authors remove information that could directly reveal the final outcome.

They exclude sentences carrying the following rhetorical roles:

- Analysis
- Issue
- Ratio
- Lower-court ruling
- Final ruling

They also replace selected outcome-related phrases with a generic mask token.

For example, phrases such as "petition stands disposed of" and "appeal allowed" are masked.

The framework then constructs a heterogeneous graph.

Let:

\[
G=(V,E)
\]

where:

- \(V\) represents the set of nodes.
- \(E\) represents the set of edges or relationships.

**Types of nodes:**

- Case nodes.
- Section or argument nodes.
- Party nodes.
- Judge nodes.
- Court nodes.
- Lawyer nodes.
- Statute nodes.
- Provision nodes.
- Precedent nodes.

**Types of relationships:**

- Case-to-section.
- Case-to-entity.
- Cites-statute.
- Cites-provision.
- Cites-precedent.
- Provision-belongs-to-statute.
- Other bridging relationships connecting legal entities to arguments.

The graph has two layers:

1. **Local case-star graph:** Each case has a central case node connected to its sections and extracted entities.

2. **Global authority graph:** Normalised statutes, provisions, and precedents are shared across different cases.

Courts, judges, lawyers, parties, and section nodes remain case-local to reduce identity-based shortcuts.

No decision node is created.

### Stage 4: Node Representation and Graph Learning

Each node receives a feature representation containing:

- Dense text embeddings.
- Structural features such as entity mention counts.
- Rhetorical role indicators.
- Citation frequencies.

The authors compare two text encoders:

1. BGE-M3.
2. InLegalBERT.

They use a two-layer **Heterogeneous Graph Transformer (HGT)**.

The HGT learns from different types of nodes and relationships using type-specific transformations and relation-aware attention.

A final Multi-Layer Perceptron (MLP) classification head is applied to the central case node.

The model predicts the binary outcome:

\[
\hat{y}_i \in \{0,1\}
\]

where 1 represents an allowed appeal or petition and 0 represents a dismissed or denied case.

### Training Setup

- Optimiser: Adam.
- Class imbalance: Balanced class reweighting.
- Early stopping: Based on validation loss.
- Train/validation/test split: 70/15/15.
- Cross-validation: Five-fold.
- Splitting is performed using case identifiers so that nodes belonging to the same case do not appear across different splits.

### Stage 5: Explainability and Robustness Analysis

The authors perform additional network analysis on the trained model.

They investigate:

- Which node types and relationships influence predictions.
- Whether explanations are faithful to the model's behaviour.
- Whether the model depends on judges, lawyers, or parties.
- Whether high-frequency legal authorities act as shortcuts.
- How predictions change as additional hearings are included.

They use relation-aware counterfactual masking, statistical tests, graph community analysis, and identity/hub removal experiments.

---

## 7. MATHEMATICS

This section records the mathematical concepts relevant to understanding the paper.

### A. Graph Representation

The legal graph is represented as:

\[
G=(V,E)
\]

For a heterogeneous graph, nodes and edges have different types.

We can write:

\[
V=\bigcup_{t\in\mathcal{T}_V}V_t
\]

where \(V_t\) is the set of nodes of type \(t\).

Similarly:

\[
E=\bigcup_{r\in\mathcal{T}_E}E_r
\]

where \(E_r\) represents edges of relationship type \(r\).

For example:

- Case -- cites --> Statute.
- Case -- heard by --> Court.
- Provision -- belongs to --> Statute.
- Case -- contains --> Argument.

The graph structure allows the model to learn from both the content of legal entities and their relationships.

### B. Node Embeddings

Each node is represented by a vector.

Let:

\[
\mathbf{h}_v \in \mathbb{R}^{d}
\]

denote the embedding of node \(v\).

The initial node representation combines text embeddings and structural features:

\[
\mathbf{h}_v^{(0)}
=
[\mathbf{e}_v \, || \, \mathbf{s}_v]
\]

where:

- \(\mathbf{e}_v\) is the text embedding.
- \(\mathbf{s}_v\) is the structural feature vector.
- \(||\) denotes concatenation.

### C. Heterogeneous Graph Transformer

The HGT learns representations by passing information between connected nodes.

Unlike a standard GNN, it accounts for the types of nodes and relationships.

A simplified message-passing representation is:

\[
\mathbf{h}_v^{(l+1)}
=
\operatorname{Aggregate}
\left(
\left\{
\mathbf{m}_{u\rightarrow v}^{(l)}
:
u\in\mathcal{N}(v)
\right\}
\right)
\]

where:

- \(\mathcal{N}(v)\) is the neighbourhood of node \(v\).
- \(\mathbf{m}_{u\rightarrow v}\) is the message from node \(u\) to node \(v\).
- \(l\) denotes the graph layer.

The HGT uses type-specific transformations and relation-aware attention when computing these messages.

### D. Binary Classification

The final case representation is passed to an MLP.

The model produces a probability:

\[
P(y_i=1\mid G_i)
=
\sigma(f_\theta(\mathbf{h}_{c_i}))
\]

where:

- \(c_i\) is the central case node.
- \(f_\theta\) is the classification network.
- \(\sigma\) is the sigmoid function.

The predicted outcome is:

\[
\hat{y}_i=
\begin{cases}
1, & P(y_i=1\mid G_i)\geq 0.5\\
0, & \text{otherwise}
\end{cases}
\]

### E. Accuracy

The paper evaluates prediction accuracy.

\[
Accuracy=
\frac{\text{Number of correct predictions}}
{\text{Total number of predictions}}
\]

### F. Macro-F1

Macro-F1 calculates the F1 score separately for each class and then takes their average.

\[
Macro\text{-}F1
=
\frac{1}{C}
\sum_{c=1}^{C}F1_c
\]

where:

\[
F1_c=
2\frac{Precision_c\times Recall_c}
{Precision_c+Recall_c}
\]

This is useful when the classes are imbalanced.

### G. Counterfactual Attribution

The authors use relation-aware counterfactual masking to estimate the importance of different graph components.

Suppose the original prediction probability is:

\[
p=P(y=1\mid G)
\]

After masking a particular relation or node group, the probability becomes:

\[
p_{\text{masked}}
=
P(y=1\mid G_{\text{masked}})
\]

The probability change is:

\[
\Delta p=p-p_{\text{masked}}
\]

A larger change indicates that the removed graph component had a stronger influence on the prediction.

This is a model-dependence measure. It does not, by itself, establish that the masked component is a legally valid or causal reason for the actual judicial outcome.

### H. Cosine Similarity

The paper uses cosine similarity to compare case embeddings.

For two vectors \(u\) and \(v\):

\[
\operatorname{cosine}(u,v)
=
\frac{u\cdot v}
{\|u\|\|v\|}
\]

This helps identify similar cases and compare cases with opposite predicted or actual labels.

### I. Normalised Mutual Information (NMI)

The authors compare structural communities with clusters in the learned embedding space.

NMI measures the similarity between two cluster assignments:

\[
NMI(X,Y)
=
\frac{2I(X;Y)}
{H(X)+H(Y)}
\]

where:

- \(I(X;Y)\) is mutual information.
- \(H(X)\) and \(H(Y)\) are entropies.

The reported NMI is 0.022, indicating weak alignment between the structural communities and the embedding clusters.

### J. Temporal Prediction

For a case with multiple hearings, the model can produce predictions at different stages:

\[
\hat{y}^{(1)},\hat{y}^{(2)},\ldots,\hat{y}^{(T)}
\]

where \(T\) is the number of accumulated hearing stages.

This allows the authors to study how predictions change as new facts, arguments, and legal authorities are added.

---

## 8. DATA

### Dataset Source

The authors construct a corpus of Indian High Court judgments.

The dataset covers five legal domains:

| Legal domain | Number of cases |
|---|---:|
| Family / matrimonial | 14,930 |
| Financial fraud | 14,325 |
| Land / property | 13,446 |
| Motor accidents | 15,110 |
| Sexual offences | 14,745 |
| **Total** | **72,556** |

The final dataset contains 72,556 unique multi-hearing case timelines derived from more than 80,000 raw judgment records.

The abstract describes the dataset as containing over 73,000 cases, while the final consolidated dataset table reports 72,556.

### Data Processing

The authors use OpenNyAI for:

- Named Entity Recognition.
- Rhetorical Role Labelling.
- Structured section summaries.

The extracted entities include courts, judges, parties, lawyers, statutes, provisions, precedents, case numbers, organisations, locations, and dates.

### Outcome Labels

The task is binary classification:

- 1: Appeal or petition allowed, or relief granted.
- 0: Appeal or petition dismissed, denied, or procedurally closed without relief.

The labels are generated using an LLM-based labelling process.

### Important Data Characteristics

- Multiple hearings may belong to the same underlying dispute.
- Hearings are consolidated chronologically.
- The final hearing provides the outcome label.
- Decision-bearing information is removed from model inputs.
- The data covers five legal domains.

**Repository:** https://github.com/ziv1010/LegalGraph-LJP

---

## 9. EXPERIMENTS

The authors perform several experiments to evaluate the framework.

### A. Encoder Comparison

They compare:

- BGE-M3.
- InLegalBERT.

Both encoders are evaluated using the same graph structures.

### B. Structural Ablation Experiments

The authors evaluate different graph configurations to understand which components contribute to prediction performance.

The configurations include:

1. **Networked:** Full case-star and global authority graph.
2. **Party + arguments:** Focuses on party-specific arguments.
3. **Text-only:** Removes entity nodes to isolate textual information.
4. **Network–Names:** Removes parties, judges, and lawyers.
5. **Isolated:** Disables global cross-case authority sharing.
6. **Hierarchical encoding:** Uses chunking to address long text sections.
7. **Section-separated:** Encodes different sections independently.
8. **Case-node minimised:** Removes the central text channel.
9. **Entity-resolved:** Applies canonical entity resolution.
10. **Central authorities removed:** Removes frequently occurring procedural authorities.

### C. Comparison with LLMs

The authors compare their graph-based approach with InLegalLlama.

They evaluate:

- Continued-pretraining checkpoint (CPT).
- Supervised fine-tuning checkpoint (SFT).

The LLMs are given leakage-filtered pre-outcome sections and prompted to generate a JSON outcome and rationale.

### D. Explainability Experiments

They compare counterfactual attribution with:

- Attention-based ranking.
- Random ranking.

They evaluate explanation faithfulness using sufficiency and comprehensiveness.

### E. Structural Analysis

They compare:

- Leiden communities obtained from a TF-IDF case-similarity graph.
- HDBSCAN clusters obtained from the learned case embeddings.

### F. Robustness Experiments

They remove different groups of graph nodes and evaluate how much model performance changes.

The experiments include:

- Removing all identity features.
- Removing parties.
- Removing the top 10 hub authorities.
- Removing the top 50 hub authorities.

### G. Temporal Experiments

They reconstruct stage-wise graphs for 309 multi-hearing timelines.

They study whether the model can predict outcomes from the first hearing and whether it corrects initially incorrect predictions as more information becomes available.

---

## 10. RESULTS

### A. Main Prediction Results

The best reported configuration is the entity-resolved, section-separated BGE-M3 model with learning-rate decay.

| Metric | Result |
|---|---:|
| Accuracy | 80.63% |
| Macro-F1 | 0.796 |

The paper reports that BGE-M3 generally performs better than InLegalBERT.

The Text-only configuration also performs worse than the full graph configuration, indicating that entity relationships contribute useful predictive information.

### B. Comparison with InLegalLlama

| Model | Cross-domain accuracy | Macro-F1 |
|---|---:|---:|
| LegalGraph-LJP (best reported) | 80.63% | 0.796 |
| InLegalLlama (CPT) | 62.5% | 0.565 |
| InLegalLlama (SFT) | 61.5% | Not reported in the cited comparison |

The authors report that the graph-based model outperforms the InLegalLlama CPT baseline by more than 18 percentage points in accuracy.

The CPT model also produces valid labels in only 53.2% of generations under the structured prompt. The SFT model produces valid labels in 78.7% of generations.

### C. Explainability Results

Counterfactual attribution performs better than attention and random ranking on the reported faithfulness measures.

| Ranker | Sufficiency AUC | Comprehensiveness AUC |
|---|---:|---:|
| Counterfactual | 0.853 | 0.088 |
| Attention | 0.772 | 0.040 |
| Random | 0.794 | 0.056 |

The authors report that the top three evidence groups account for approximately 66% of total counterfactual importance.

### D. Structural Representation Results

The NMI between structural communities and learned embedding clusters is:

\[
NMI=0.022
\]

This indicates weak alignment between the two representations.

The authors interpret this as evidence that the HGT learns outcome-oriented representations rather than simply reproducing the original legal network structure.

### E. Robustness Results

| Masking experiment | Accuracy drop |
|---|---:|
| All identities | 3.1 percentage points |
| Parties only | 1.5 percentage points |
| Top 10 hubs | Approximately 0 |
| Top 50 hubs | 0 |

The model is relatively robust to the removal of high-frequency hub authorities.

However, identity features still influence predictions to some extent.

### F. Temporal Results

The temporal analysis is conducted on 309 multi-hearing timelines.

Key findings:

- 42.4% of cases show a change in prediction across the analysed stages.
- 57.6% remain stable.
- 45.4% of cases have a correct prediction from the first hearing.
- 74.5% of initially incorrect predictions are corrected by the final accumulated stage.

The authors associate these corrections with newly added factual information and legal authorities.

---

## 11. BASELINES

The paper compares its framework with the following baselines and alternative configurations.

### A. Text Encoder Baselines

- BGE-M3.
- InLegalBERT.

### B. Graph Structure Baselines

- Text-only.
- Full Network.
- Isolated graph.
- Network–Names.
- Party + arguments.
- Section-separated encoding.
- Hierarchical encoding.
- Entity-resolved graph.
- Central authorities removed.

### C. Generative LLM Baseline

- InLegalLlama CPT.
- InLegalLlama SFT.

### D. Explainability Baselines

- Attention-based ranking.
- Random ranking.

The experiments are designed to determine whether the gains come from graph structure, legal entity information, text representations, or the proposed preprocessing.

---

## 12. CONTRIBUTION

The paper makes three main contributions.

### 1. Large-Scale Indian Legal Dataset

The authors construct a dataset of 72,556 consolidated Indian High Court case timelines covering five legal domains.

The dataset explicitly considers multi-hearing disputes.

### 2. Leakage-Aware Heterogeneous Graph Framework

The authors introduce LegalGraph-LJP, which represents cases, legal entities, arguments, statutes, provisions, and precedents through a heterogeneous graph.

The framework includes safeguards against outcome leakage and identity-based shortcuts.

### 3. Explainability and Network Analytics

The paper introduces a network-analytics layer that investigates:

- Counterfactual attribution.
- Statistical grounding.
- Structural communities.
- Identity and hub robustness.
- Temporal prediction changes across hearings.

The overall contribution is an attempt to make legal judgment prediction more structurally interpretable and auditable.

---

## 13. LIMITATIONS

The paper explicitly identifies the following limitations.

1. **Weak supervision:** Outcome labels are generated using an LLM rather than being entirely manually annotated.

2. **Possible latent leakage:** Although explicit decision phrases are removed, other structural or procedural patterns may still correlate with final outcomes.

3. **Historical bias:** The model may reproduce biases present in historical judicial decisions.

4. **Identity influence:** Removing identity features causes a measurable accuracy drop, suggesting that identity-related information still contributes to predictions.

5. **Human oversight:** The framework is intended for judicial analytics and decision support, not automated adjudication.

### Additional Questions to Investigate

- How representative are the five selected legal domains of the wider Indian judicial system?
- How well does the model generalise to High Courts or legal domains not represented in the training data?
- How reliable are LLM-generated outcome labels?
- Are the reported improvements stable across different random seeds and data splits?
- Does the model distinguish legally relevant relationships from correlations in historical case outcomes?
- Can the explanation identify legally valid reasons, rather than merely features that influence the model?

---

## 14. MY QUESTIONS

1. How exactly does a Heterogeneous Graph Transformer differ from a standard Graph Neural Network?

2. Why is a heterogeneous graph more suitable than a homogeneous graph for representing legal cases?

3. How does the model decide which relationships are important when predicting the outcome?

4. If judges and lawyers are kept as case-local nodes, can the model still learn patterns associated with particular judges within individual cases?

5. How reliable are the outcome labels generated using an LLM?

6. If the final decision and reasoning sections are removed, is the remaining information sufficient to predict the actual outcome?

7. What is the mathematical justification for using counterfactual masking as an explanation method?

8. Does a large change in prediction probability after masking a node mean that the node represents a legally valid reason?

9. How does the model distinguish genuine legal reasoning from historical correlations?

10. How does the model handle cases where two legally similar cases receive different outcomes?

11. Can the framework provide a formal guarantee that no outcome-related information has leaked into the input graph?

12. Can the model's predictions be verified using legal rules or formal logic?

---

## 15. MY IDEAS

This paper is particularly relevant to research on the reliability and explainability of LLMs and AI systems in the legal domain.

Some possible directions to explore:

### A. Formal Verification of Legal Predictions

The graph model identifies which legal entities and relationships influence a prediction.

A possible extension is to check whether the extracted relationships satisfy formal legal constraints.

For example:

- Does a cited provision actually belong to the stated statute?
- Is a precedent being used in the correct legal context?
- Does the extracted argument correspond to the relevant party?
- Are the relationships between legal entities consistent with the source judgment?

This could connect graph-based legal NLP with knowledge representation, logic, and automated reasoning.

### B. Reliability of Extracted Legal Knowledge

The graph is constructed from information extracted from legal judgments.

However, errors in Named Entity Recognition, rhetorical role labelling, or entity linking can propagate through the graph.

A possible research question is:

**How can we quantify and verify the reliability of a legal knowledge graph constructed from noisy legal documents?**

One direction would be to associate confidence or verification information with individual nodes and edges.

### C. Formal Verification of Explanations

Counterfactual masking identifies graph components that influence model predictions.

However, model influence does not necessarily mean legal validity.

A useful distinction is:

- **Predictive explanation:** Which features influence the model?
- **Legal explanation:** Which facts, rules, and precedents legally justify an outcome?

A possible direction is to combine graph explanations with rule-based or logic-based verification.

### D. Multi-Hearing Reliability

The paper studies how predictions change as hearings accumulate.

A possible extension is to investigate whether prediction changes are supported by newly introduced evidence.

For example:

- Which new facts caused the prediction to change?
- Which new legal provisions or precedents influenced the prediction?
- Was the prediction change justified by the new information?
- Can the system detect an unjustified or unstable prediction?

### E. Combining LLMs, Knowledge Graphs, and Formal Methods

An LLM could extract legal facts, arguments, and relationships from judgments.

These could be represented in a knowledge graph and then checked against formal constraints.

The overall objective would be to move from merely predicting a legal outcome to producing a traceable and verifiable chain of evidence.

---

## 16. IMPORTANT REFERENCES

1. **Heterogeneous Graph Transformer (HGT)**  
   Hu, Z., Dong, Y., Wang, K., and Sun, Y. (2020).  
   Heterogeneous Graph Transformer. WWW 2020.

2. **BGE-M3**  
   Chen, J., Xiao, S., Zhang, P., Luo, K., Lian, D., and Liu, Z. (2024).  
   BGE M3-Embedding: Multi-Lingual, Multi-Functionality, Multi-Granularity Text Embeddings Through Self-Knowledge Distillation.

3. **InLegalBERT**  
   Paul, S., Mandal, A., Goyal, P., and Ghosh, S. (2023).  
   Pre-trained Language Models for the Legal Domain: A Case Study on Indian Law. ICAIL 2023.

4. **ILDC for CJPE**  
   Malik, V. et al. (2021).  
   ILDC for CJPE: Indian Legal Documents Corpus for Court Judgment Prediction and Explanation. ACL-IJCNLP 2021.

5. **NyayaAnumana and InLegalLlama**  
   Nigam, S. K. et al. (2025).  
   NyayaAnumana and INLegalLlama: The Largest Indian Legal Judgment Prediction Dataset and Specialized Language Model for Enhanced Decision Analysis. COLING 2025.

6. **Legal Judgment Prediction: A Survey**  
   Feng, Y., Li, C., and Ng, V. (2022).  
   Legal Judgment Prediction: A Survey of the State of the Art. IJCAI 2022.

7. **Legal Judgment Prediction via Relational Learning**  
   Dong, Q. and Niu, S. (2021).  
   Legal Judgment Prediction via Relational Learning. SIGIR 2021.

8. **Legal Judgment Prediction via First-Order Logic**  
   Zhang, Y. et al. (2025).  
   RLJP: Legal Judgment Prediction via First-Order Logic Rule-Enhanced with Large Language Models. arXiv:2505.21281.

9. **OpenNyAI**  
   Kalamkar, P. et al. (2022).  
   Named Entity Recognition in Indian Court Judgments. NLLP 2022.

10. **Identification of Rhetorical Roles in Indian Legal Judgments**  
    Bhattacharya, P. et al. (2019).  
    Identification of Rhetorical Roles of Sentences in Indian Legal Judgments. JURIX 2019.

---

**Paper Repository:** https://github.com/ziv1010/LegalGraph-LJP
