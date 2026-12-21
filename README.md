# NCM/TIPI Classification Auditor

![Python](https://img.shields.io/badge/Python-16324F?style=flat-square) ![scikit-learn](https://img.shields.io/badge/scikit--learn-096B66?style=flat-square) ![RapidFuzz](https://img.shields.io/badge/RapidFuzz-365B89?style=flat-square) ![OpenPyXL](https://img.shields.io/badge/OpenPyXL-635084?style=flat-square)

[Português (Brasil)](README.pt-BR.md) · [Automated checks](https://github.com/pedrodenadai29/ncm-classification-auditor/actions) · [Visual portfolio](https://github.com/pedrodenadai29/pedrodenadai29/blob/main/docs/portfolio-previews.md)

## Overview

Python command-line tool for assisting Brazilian NCM/TIPI classification review in Excel. It compares item descriptions with a reference catalog, ranks candidates and exports recommendations with explanations.

## Visual demonstration

![Sample audit table showing descriptions, two candidates and the first score](docs/demo-preview.jpg)

Selected columns from a 12-item Excel export, formatted for this preview. All codes are fictional. The score ranks candidates and does not certify a tax classification.

## Worked example

Similar descriptions can hide missing attributes. The auditor prioritizes review and exposes the reasons behind catalog matches.

| Scenario | How to read it |
| --- | --- |
| “Tubo 25 mm” | Request the material specification and intended use to distinguish candidates. |
| “Tubo de aço 25 mm” | Check whether the explanation reflects the steel specification and verify the remaining technical attributes before classification. |

## How should I review an NCM suggestion?

1. In NCM.xlsx, put the reference catalog in **Tabela Completa** and the items under review in **Tabela a Tratar**. Keep codes as text.
2. Run the audit. In **Auditoria NCM**, compare the original description with the explanations for up to three candidates.
3. If candidates differ in material or intended use, verify those attributes against the technical specification. Scores prioritize review and do not measure the probability of a correct tax classification.

## Workflow

```mermaid
flowchart TD
    A["Tabela Completa"] --> C["Normalization"]
    B["Tabela a Tratar"] --> C
    C --> D["Matching"]
    D --> E["Candidates"]
    E --> F["Technical review"]
```

**Explore the code** · [script.py](script.py)

## Features

- Flexible header detection, description normalization and preservation of NCM codes as text.
- Character TF-IDF, token similarity and fuzzy matching with technical and fiscal signals.
- Up to three ranked candidates per item, supporting explanations, batch processing and formatted Excel export.

## Technology stack

Python 3.10+, Pandas, NumPy, OpenPyXL, SciPy, scikit-learn and RapidFuzz.

## Installation and usage

Create and activate a Python virtual environment, then run:

```bash
python -m pip install -r requirements.txt
python script.py --input NCM.xlsx --output NCM_Auditado_Resultado.xlsx --batch-size 100
```

The input workbook requires sheets `Tabela Completa` and `Tabela a Tratar`; the output includes `Auditoria NCM`. The input workbook is not supplied.

## Data, security and limitations

Scores are heuristic, not calibrated probabilities or automatic fiscal decisions. A qualified professional must confirm the applicable legal notes and classification rules. Keep authorized, current catalogs and operational item data outside Git. The application processes files locally.

## Project documentation

[Project context](PROJECT_CONTEXT.md) · [Input data](docs/INPUT_DATA.md) · [Changelog](CHANGELOG.md) · [Security](SECURITY.md)
