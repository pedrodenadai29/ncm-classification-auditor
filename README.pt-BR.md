# Auditoria Assistida de NCM/TIPI

![Python](https://img.shields.io/badge/Python-16324F?style=flat-square) ![scikit-learn](https://img.shields.io/badge/scikit--learn-096B66?style=flat-square) ![RapidFuzz](https://img.shields.io/badge/RapidFuzz-365B89?style=flat-square) ![OpenPyXL](https://img.shields.io/badge/OpenPyXL-635084?style=flat-square)

**Demonstração:** Ferramenta Python de linha de comando; planilha de entrada não incluída.

[English](README.md) · [GitHub Actions](https://github.com/pedrodenadai29/ncm-classification-auditor/actions)

## Visão geral

Ferramenta de linha de comando em Python para apoiar a revisão de classificações NCM em planilhas Excel. Compara descrições de itens com o catálogo NCM/TIPI, ranqueia candidatos e gera uma planilha de resultado com recomendações e justificativas.

## Demonstração visual

![Tabela de auditoria com descrições, duas opções e a pontuação da primeira](docs/demo-preview.jpg)

Seleção de colunas da planilha gerada com 12 itens, formatada para esta prévia. Todos os códigos são fictícios. A pontuação ajuda a ordenar a revisão e não valida o enquadramento fiscal.

## Exemplo ilustrativo

Descrições quase iguais podem omitir atributos importantes. O auditor organiza a fila de revisão e mostra os motivos da comparação com o catálogo.

| Situação | Como interpretar |
| --- | --- |
| “Tubo 25 mm” | Faltam características para distinguir candidatos. Solicite a especificação do material e a aplicação. |
| “Tubo de aço 25 mm” | Confira se o material aparece nas justificativas e valide as demais características técnicas antes da decisão fiscal. |

## Como revisar uma sugestão de NCM?

1. Em NCM.xlsx, coloque o catálogo de referência em **Tabela Completa** e os itens a revisar em **Tabela a Tratar**. Preserve os códigos como texto.
2. Execute a auditoria. Na aba **Auditoria NCM**, compare a descrição original com as justificativas das três melhores opções, quando houver.
3. Se os candidatos diferirem em material ou finalidade, confirme esses atributos na ficha técnica. A pontuação ordena a revisão e não mede a probabilidade de acerto fiscal.

## Fluxo de trabalho

```mermaid
flowchart TD
    A["Tabela Completa"] --> C["Normalização"]
    B["Tabela a Tratar"] --> C
    C --> D["Comparação"]
    D --> E["Candidatos"]
    E --> F["Revisão técnica"]
```

**Para explorar o código** · [script.py](script.py)

## Funcionalidades

- Leitura do catálogo na aba `Tabela Completa` e dos itens na aba `Tabela a Tratar`.
- Identificação flexível de cabeçalhos e normalização de descrições.
- Preservação de códigos NCM como texto.
- Busca lexical por TF-IDF de caracteres, similaridade por tokens e fuzzy matching.
- Sinais técnicos, âncoras fiscais e termos automotivos na classificação de candidatos.
- Ranking de até três NCMs por item e geração de justificativas.
- Processamento em lotes e exportação Excel formatada.

## Tecnologias e arquitetura

Python 3.10+, Pandas, NumPy, openpyxl, SciPy, scikit-learn/TF-IDF e RapidFuzz. A ferramenta processa planilhas localmente; não foi identificado serviço web ou banco centralizado.

## Requisitos e execução

Crie e ative um ambiente virtual Python:

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux/macOS
source .venv/bin/activate
```

Instale as dependências e execute a ferramenta:

```bash
python -m pip install -r requirements.txt
python script.py
```


Parâmetros disponíveis:

```bash
python script.py --input NCM.xlsx --output NCM_Auditado_Resultado.xlsx --batch-size 100
```

## Dados de entrada e resultado

A entrada padrão é `NCM.xlsx`, com as abas `Tabela Completa` e `Tabela a Tratar`. A saída padrão é `NCM_Auditado_Resultado.xlsx`, com a aba `Auditoria NCM`, dados originais, opções ranqueadas e justificativas.

A escala de confiança é heurística; não representa probabilidade estatística de acerto nem decisão fiscal automática. A classificação definitiva exige análise técnica das regras e notas legais aplicáveis por profissional habilitado.

## Dados, segurança e privacidade

Os arquivos operacionais de entrada e saída não são distribuídos. Utilize localmente uma cópia autorizada e atualizada do catálogo e da base a tratar. Não versione planilhas com códigos, descrições ou informações comerciais de clientes e produtos.

## Testes e documentação

Consulte `PROJECT_CONTEXT.md`, `CHANGELOG.md` e `docs/INPUT_DATA.md`.
