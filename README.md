# NCM/TIPI Classification Auditor

[Português (Brasil)](README.pt-BR.md) · [Automated checks](https://github.com/pedrodenadai29/ncm-classification-auditor/actions) · [Visual portfolio](https://github.com/pedrodenadai29/pedrodenadai29/blob/main/docs/portfolio-previews.md)

## Overview

Python command-line tool for assisting Brazilian NCM/TIPI classification review in Excel. It compares item descriptions with a reference catalog, ranks candidates and exports recommendations with explanations.

## How should I review an NCM suggestion?

1. In NCM.xlsx, put the reference catalog in **Tabela Completa** and the items under review in **Tabela a Tratar**. Keep codes as text.
2. Run the audit. In **Auditoria NCM**, compare the original description with the explanations for up to three candidates.
3. If candidates differ in material or intended use, verify those attributes against the technical specification. Scores prioritize review and do not measure the probability of a correct tax classification.

**Explore the code** · [script.py](script.py)

## Features

- Flexible header detection, description normalization and preservation of NCM codes as text.
- Character TF-IDF, token similarity and fuzzy matching with technical and fiscal signals.
- Up to three ranked candidates per item, supporting explanations, batch processing and formatted Excel export.

## Visual demonstration

Command-line processing and an Excel result are the primary demonstration outputs. No verified synthetic workbook screenshot is included.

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

For configuration details and limitations in Portuguese, see [README.pt-BR.md](README.pt-BR.md).
