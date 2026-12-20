# Installation and Quick Check

This artifact is a **Simple Package**: it contains only documents and data.
**No installation, build, or special software is required.**
Setting it up takes less than 5 minutes.

## 1. Requirements

- A spreadsheet program: Microsoft Excel 2016 or later, or LibreOffice Calc 7 or later
- A PDF viewer
- A text editor or Markdown viewer


The artifact has been checked on macOS 15.

## 2. Getting the artifact

**Option A: from Zenodo (recommended)**

1. Go to artifact link.
2. Download `<<artifact-name>>.zip`.
3. Unzip it:
   - Windows / macOS: double-click the file.
   - Linux: `unzip <<artifact-name>>.zip`

**Option B: from GitHub**

```bash
git clone <<https://github.com/ORG/REPO.git>>
```

## 3. Quick check that the package works

Follow these steps to confirm that all files are present and readable.

1. **Folder structure.** The top-level folder should contain:
   `README.md`, `INSTALL.md`, `LICENSE`, `accepted-paper/`, `annotations/`,
   `codebook/`, `weakness-mitigation_result.xlsx`,
   and `Visulaization-weakness-mitigation-mapping-hierarchy/`.

2. **Consolidated results.** Open `weakness-mitigation_result.xlsx`. You should see:
   - sheet `Weakness - 6+ Sources` with 25 architectural weaknesses supported by six or more sources;
   - sheet `Weakness - Under 6 Sources` with 18 architectural weaknesses supported by fewer than six sources;
   - sheet `Cybersecurity Tactics` with 37 existing cybersecurity mitigation tactics;
   - sheet `AI Security Tactics- 4+ Sources` with 23 AI-specific mitigation tactics supported by four or more sources;
   - sheet `AI Security Tactics - Under 4` with 10 AI-specific mitigation tactics supported by fewer than four sources;
   - sheet `References` with the resources reviewed in the study.

4. **Hierarchy diagrams.** Open `weakness-mitigation-mapping-hierarchy-data/<<diagram>>.pdf`.
   It should show the weakness `<<W01 – name>>` and the tactics mapped to it.
   Check that these tactics match the rows for `<<W01>>` in the `<<Mappings>>` sheet.

5. **Codebook and annotations.** Open `codebook/<<codebook>>.pdf` and one file from
   `annotations/Phase/<<coding.xlsx>>`. Both should open without errors.


## 4. Troubleshooting

- **The workbook opens in read-only or protected view:** click *Enable Editing*. The
  workbook contains no macros and no external links.
- **Characters look wrong in the CSV files:** open them with UTF-8 encoding
  (in Excel: *Data → From Text/CSV → File origin: UTF-8*).
- **Other problems:** contact Faiza Tahir, faiza.tahir@uni-paderborn.de.
