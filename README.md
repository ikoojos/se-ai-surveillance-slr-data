# se-ai-surveillance-slr-data
This repository holds the data behind the systematic literature review

From Predictive Models to Operational Systems: A Systematic Literature Review of Reported Software Engineering Evidence from Disease Surveillance , Simon, E. I.-O., Emedolu, B. O., and Ponce de Leon Ferreira de Carvalho, A. C.

It contains the data extracted from the 31 included studies, the records excluded after data extraction, the quality-assessment scores, the search strings, the screening counts and the coding guide. All data come from published studies and were coded by the authors.


# Review in brief
Sources: IEEE Xplore, SpringerLink, Scopus and PubMed, searched between 10 and 31 March 2026 for publications from 2016 to March 2026, plus one round of backward and forward snowballing via Google Scholar.
Selection (PRISMA 2020): 2,062 records identified; 238 duplicates removed; 1,824 screened at title and abstract; 1,598 excluded; 226 reports sought; 49 abstract-only reports not assessed; 177 assessed in full text; 151 excluded (14 of them after data extraction); 26 studies retained; snowballing added 5; 31 included.
Synthesis: narrative synthesis; frequencies describe how often a practice is reported in the published text and do not show whether it was practised.


# Search strings

Stage 1 (two blocks, used to size the domain literature; about 37,000 records on 10 March 2026):

TITLE-ABS-KEY(
  ("artificial intelligence" OR "machine learning" OR "deep learning" OR "AI" OR "ML" OR
   "neural network" OR "predictive model" OR "data-driven" OR "time series forecasting")
  AND ("infectious disease" OR epidemic OR pandemic OR outbreak OR "communicable disease" OR
   "epidemic intelligence" OR "disease surveillance" OR "public health surveillance"))

Final string (three blocks, Scopus syntax; adapted to each source):

TITLE-ABS-KEY(
  ("artificial intelligence" OR "machine learning" OR "deep learning" OR "neural network" OR
   "predictive model" OR "data-driven" OR "time series forecasting")
  AND ("infectious disease" OR epidemic OR pandemic OR outbreak OR "communicable disease" OR
   "epidemic intelligence" OR "disease surveillance" OR "public health surveillance")
  AND ("software system" OR "software engineering" OR "software architecture" OR
   "system architecture" OR "data pipeline" OR "data integration" OR MLOps OR DevOps OR
   "requirements engineering" OR "software quality" OR "technical debt"))

Screening of each source followed relevance ranking in batches of 100 records, with the stopping rule described in the paper (Section 3.3). The per-source counts are in screening_counts.csv.

Coding guide (summary)

The full definitions are in the paper (Sections 3.1, 3.5 and 3.8).

Modelling family (one primary category per study): classical ML, deep learning (DL) or hybrid.
 DL: deep architectures in which representation learning is central (for example LSTM, CNN, GNN, Transformer).

 Hybrid: components from different technique families (for example a neural network with a tree-based learner, classical ML with DL, or ML with a metaheuristic optimiser).
Combinations within one family are classified by that family. An ensemble with a statistical component (for example ARIMA) is classified by its dominant ML component. A single feed-forward neural network counts as classical ML.

A technique is classified by its role in the study. For example, logistic regression trained as a predictive classifier alongside other learners counts as ML; used alone or only as a baseline it counts as statistical.
Deployment status: operational use, prototype or proof of concept, or retrospective experiment on historical data.

Software engineering evidence: requirements engineering, development and delivery processes, design and implementation artefacts, software testing, maintenance and operational practices, and user-facing features. "Not reported" means the text does not mention it, not that it was absent.

ML-level or system-level risk (Table 2): whether a reported limitation concerns the ML component and its data, or the surrounding software system.

Technical-debt evidence level: (i) direct, where the study reports debt, deferred work or an engineering trade-off; (ii) technical-debt-related risk, where a limitation could plausibly create future maintenance, adaptation, reliability or governance cost (the authors' interpretation); (iii) quality or reporting limitation, with no debt inference.

Governance evidence: ethics review or approval, privacy and data-protection mechanisms, legal or regulatory framework, bias and fairness, transparency and explainability, accountability and human oversight.

# Notes and limits
The data describe what the published studies report. They do not describe how the underlying systems were built or operated.
Some free-text cells summarise or quote short passages from the original papers. Please cite the original studies for the full text.
Status values in the extraction file: INCLUDE (31 studies). The 14 records excluded after extraction are in a separate file.

# Contact

Emmanuel Iko-Ojo Simon, University of São Paulo, ikoojo@icmc.usp.br
