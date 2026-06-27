<!-- Copyright (c) 2026 Tim Menzies, MIT License https://opensource.org/licenses/MIT -->
<a href="https://timm.fyi"><img align="right" alt="Author" src="https://img.shields.io/badge/Author-timm-dc143c?logo=readme&logoColor=white"></a><img align="right" alt="Language" src="https://img.shields.io/badge/Language-CSV-000080?logo=files&logoColor=white"><img align="right" alt="License" src="https://img.shields.io/badge/License-MIT-32cd32?logo=open-source-initiative&logoColor=white"><img align="right" alt="Purpose" src="https://img.shields.io/badge/Purpose-Data·TextMining-7b68ee?logo=githubcopilot&logoColor=white">

### [https://github.com/aiez/textz](https://github.com/aiez/textz)
Example text-mining datasets: four software-engineering
systematic-review "reading" corpora (Hall, Wahono, Radjenovic,
Kitchenham). Each ships two ways — `NAME.csv` (processed feature
table) and `NAME_raw.csv` (raw abstracts). Self-describing CSV
headers; data only, no code. Feeds the textmine demos in
[ezr](https://github.com/aiez/ezr).

```bash
git clone https://github.com/aiez/konfig ../konfig
git clone https://github.com/aiez/textz textz && cd textz
make help
```

**Sections:** [NAME](#name) | [DATA](#data) | [FILES](#files) | [LICENSE](#license) | [AUTHOR](#author)

## NAME

    textz - text-mining example datasets (SE systematic reviews)

## DATA

    Each review = two CSVs:
      NAME.csv      processed: one row per document, label column
                    marks the relevant/included papers
      NAME_raw.csv  raw: document text for tokenize/stem/tf-idf

    Used as:  ezr textmine ../textz/Hall.csv     (processed, CNB)
              ezr test_textmine                  (Hall + Hall_raw)

## FILES

    Hall        Wahono       Radjenovic       Kitchenham
    (each as NAME.csv + NAME_raw.csv)

## LICENSE

    MIT. https://choosealicense.com/licenses/mit/

## AUTHOR

    Tim Menzies <timm@ieee.org>
