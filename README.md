# Exploring Architectural Security Weaknesses and Tactics for LLM-based Agentic Software Systems

This repository contains the research materials and results supporting
the identification, classification, and mapping of architectural
security weaknesses and mitigation tactics in LLM-based agentic software
systems. It provides the underlying annotations, coding documentation,
consolidated taxonomy, and visual representations of the
weakness--mitigation relationships to support transparency and
reproducibility.

## Repository Contents

The repository is organized into the following resources:

``` text
.
├── annotations/
├── codebook/
├── weakness-mitigation_result.xlsx
└── weakness-mitigation-mapping-hierarchy-data/
```

### `annotations/`

This folder contains the source material and annotation records produced
during the analysis. It includes:

-   **Source resources and initial annotations:** the resources examined
    in the study and the corresponding initial annotation materials.
-   **MAXQDA extracted annotations:** to support qualitative analysis we provide the extracted annotation data.
-   **Selective coding records:** documentation of the three iterative
    rounds of selective coding, showing how the initial codes were
    progressively consolidated into the final set of weaknesses and
    mitigation tactics.

Together, these materials document the progression from source-level
annotations to the consolidated concepts reported in the study.

### `codebook/`

This folder contains the codebook used to guide the identification,
classification, and mapping of architectural weaknesses and mitigation
tactics. It explains:

-   the concepts and coding criteria used to identify and describe
    architectural weaknesses and mitigation tactics;
-   how AI-specific weaknesses and mitigation tactics were extracted,
    compared, and consolidated;
-   how mitigation tactics were classified as AI-specific tactics or
    existing cybersecurity tactics; and
-   how mitigation tactics were mapped to the architectural weaknesses
    they address, including the criteria used to establish and document
    these relationships.

The codebook is intended to make the coding and mapping process
understandable and consistently applicable.

### `weakness-mitigation_result.xlsx`

This Excel workbook presents the consolidated taxonomy and the final
results of the study. It contains:

-   **43 architectural weaknesses** identified in LLM-based agentic
    software systems;
-   **33 AI-specific mitigation tactics**; and
-   **37 existing cybersecurity mitigation tactics** mapped to the
    identified architectural weaknesses.

The workbook provides the consolidated results, including the weakness
and tactic descriptions and their corresponding mappings.

### `weakness-mitigation-mapping-hierarchy-data/`

This folder contains the data and visual materials used to represent the
hierarchy of weakness--mitigation relationships. The diagrams show how
the identified AI-specific and existing cybersecurity mitigation tactics
map to architectural weaknesses that received more than six references
in the reviewed resources. Thus, the visualizations focus on the more
frequently referenced weaknesses and illustrate the mitigation tactics
associated with them.

These visualizations provide a complementary view of the mappings
documented in the Excel workbook and show how individual tactics relate
to the selected architectural weaknesses.

## How the Materials Fit Together

The repository materials support different stages and views of the
research:

1.  **Annotations** preserve the source-level evidence and the
    progression of coding and consolidation.
2.  **The codebook** documents the concepts, definitions, and procedures
    used to identify and map weaknesses and mitigation tactics.
3.  **The Excel workbook** provides the consolidated taxonomy and final
    weakness--mitigation mappings.
4.  **The hierarchy materials** visualize the relationships between
    architectural weaknesses with more than six references and the
    AI-specific and existing cybersecurity mitigation tactics mapped to
    them.

Readers can consult the annotations and codebook to understand how the
results were derived, use the Excel workbook to inspect the consolidated
taxonomy and mappings, and refer to the hierarchy diagrams for a visual
overview of the selected relationships.

## Reproducibility and Transparency

These materials are provided to support inspection of the research
process and its results. They make available the annotation records,
coding decisions, consolidated taxonomy, and weakness--mitigation
mappings underlying the study. Together, they provide supporting
documentation for understanding and examining how the reported
architectural weaknesses and mitigation tactics were identified,
refined, classified, and related.
