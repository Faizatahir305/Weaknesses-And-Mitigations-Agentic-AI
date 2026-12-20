# Exploring Architectural Security Weaknesses and Tactics for LLM-based Agentic Software Systems

This repository contains the research materials and results supporting
the identification, classification, and mapping of architectural
security weaknesses and mitigation tactics in LLM-based agentic software
systems. It provides the underlying annotations, coding documentation,
consolidated taxonomy, and visual representations of the
weakness–mitigation relationships to support transparency and
reproducibility.

The materials accompany the paper *Exploring Architectural Security
Weaknesses and Tactics for LLM-based Agentic Software Systems* by Faiza
Tahir, Mohamed Soliman, Ubaid Ullah, and Eric Bodden, accepted at the
IEEE International Conference on Software Architecture (ICSA 2027).


**Contact:** Faiza Tahir (faiza.tahir@uni-paderborn.de)

## Repository Contents

The repository is organized into the following resources:

``` text
.
├── README.md
├── INSTALL.md
├── LICENSE
├── accepted-paper/
│   └── <<accepted-paper>>.pdf
├── annotations/
│   ├── Phase1-Initial_annotations-MAXQDA/
│   ├── Phase2-selective-coding/
│   └── Phase3-selective-coding/
├── codebook/
│   └── Weakness_and_Mitigation_Coding_Book.pdf
├── weakness-mitigation_result.xlsx
└── visualization-weakness-mitigation-mapping-hierarchy/
    ├── AI-Mitigation-Tactic-with-Weakness-Mapping-with-more-than-4-references.pdf
    ├── AI-Mitigation-Tactic-with-Weakness-Mapping-with-less-than-4-references.pdf
    └── Cybersecurity-Tactics-with-Weakness-Mapping-and-Mitigation.pdf
```

### `accepted-paper/`

This folder contains the accepted version of the paper.

### `annotations/`

This folder contains the source material and annotation records produced
during the analysis. It is organized by the phases of the analysis:

-   **`Phase1-Initial_annotations-MAXQDA/`:** the resources examined in
    the study, their initial annotations, and the annotation data
    extracted from MAXQDA to support qualitative analysis.
-   **`Phase2-selective-coding/`:** the first round of selective coding,
    in which the initial codes were compared and grouped.
-   **`Phase3-selective-coding/`:** the further rounds of selective
    coding, in which the codes were consolidated into the final set of
    weaknesses and mitigation tactics.

Together, these materials document the progression from source-level
annotations to the consolidated concepts reported in the study.

### `codebook/`

This folder contains `Weakness_and_Mitigation_Coding_Book.pdf`, the
codebook used to guide the identification, classification, and mapping
of architectural weaknesses and mitigation tactics. It explains:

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

The results are organized in the following sheets:

-   `Weakness - 6+ Sources`: 25 architectural weaknesses supported by
    six or more sources;
-   `Weakness - Under 6 Sources`: 18 architectural weaknesses supported
    by fewer than six sources;
-   `Cybersecurity Tactics`: 37 existing cybersecurity mitigation
    tactics;
-   `AI Security Tactics- 4+ Sources`: 23 AI-specific mitigation tactics
    supported by four or more sources;
-   `AI Security Tactics - Under 4`: 10 AI-specific mitigation tactics
    supported by fewer than four sources; and
-   `References`: the resources reviewed in the study.

The workbook provides the weakness and tactic descriptions and their
corresponding mappings.

### `visualization-weakness-mitigation-mapping-hierarchy/`

This folder contains the diagrams that represent the hierarchy of
weakness–mitigation relationships. The diagrams show how the identified
AI-specific and existing cybersecurity mitigation tactics map to
architectural weaknesses that received six or more references in the
reviewed resources. Thus, the visualizations focus on the more
frequently referenced weaknesses and illustrate the mitigation tactics
associated with them. The folder contains three diagrams:

-   AI-specific mitigation tactics with four or more references and the
    weaknesses they mitigate;
-   AI-specific mitigation tactics with fewer than four references and
    the weaknesses they mitigate; and
-   existing cybersecurity tactics and the weaknesses they mitigate.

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
    weakness–mitigation mappings.
4.  **The hierarchy diagrams** visualize the relationships between
    architectural weaknesses with six or more references and the
    AI-specific and existing cybersecurity mitigation tactics mapped to
    them.

## How to Use

No installation is required. The materials can be opened with a
spreadsheet program (Microsoft Excel or LibreOffice Calc) and a PDF
viewer. See `INSTALL.md` for how to obtain the artifact and a quick check
that all files are complete.

To trace the results reported in the paper:

1.  **Taxonomy of weaknesses and tactics.** Open
    `weakness-mitigation_result.xlsx`. The two `Weakness` sheets together
    contain the 43 architectural weaknesses, the two `AI Security
    Tactics` sheets contain the 33 AI-specific tactics, and the
    `Cybersecurity Tactics` sheet contains the 37 existing cybersecurity
    tactics reported in the paper.
2.  **Weakness–mitigation mappings.** For any weakness in the workbook,
    look up the tactics mapped to it, and check the supporting sources in
    the `References` sheet.
3.  **Hierarchy diagrams.** Open the diagrams in
    `visualization-weakness-mitigation-mapping-hierarchy/` and compare a
    weakness from the sheet `Weakness - 6+ Sources` with the tactics
    shown for it in the diagrams.
4.  **Derivation of the results.** Follow the codes from
    `annotations/Phase1-Initial_annotations-MAXQDA/` through
    `Phase2-selective-coding/` and `Phase3-selective-coding/` to see how
    the final weaknesses and tactics emerged. Use the codebook to see the
    criteria applied at each step.

The materials can also be reused, for example, to extend the taxonomy
with new resources by applying the criteria in the codebook, to map the
tactics to other weakness catalogues or threat models, or as a coding
guide for similar qualitative studies.

## Reproducibility and Transparency

These materials are provided to support inspection of the research
process and its results. They make available the annotation records,
coding decisions, consolidated taxonomy, and weakness–mitigation
mappings underlying the study. Together, they provide supporting
documentation for understanding and examining how the reported
architectural weaknesses and mitigation tactics were identified,
refined, classified, and related.

## License

The materials in this repository are licensed under the Creative Commons
Attribution 4.0 International License (CC BY 4.0). You may share and
adapt them for any purpose, provided that you give appropriate credit by
citing the paper. See `LICENSE` for details.

Third-party resources examined in the study remain the property of their
respective owners and are referenced, not redistributed.
