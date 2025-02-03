### **Summary Performance Tables**

**Table 1: Average Performance on Source Datasets (From the original Text2KGBench [repository](https://github.com/cenguix/Text2KGBench/wiki) with the addition of GPT-4o results)**
|       Dataset       |       Model       | Variant  |    P     |    R     |    F1    |    OC    |    SH    |    RH    |    OH    |
| :-----------------: | :---------------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: |
| **Wikidata-TekGen** | **OpenAI GPT-4o** | **All**  | **0.48** | **0.43** | **0.44** | **0.99** | **0.03** | **0.01** | **0.03** |
|                     | **OpenAI-GPT-4o** |  Unseen  | **0.47** | **0.48** | **0.48** | **0.98** | **0.00** | **0.02** | **0.06** |
|                     |    **Vicuna**     |   All    |   0.38   |   0.35   |   0.35   |   0.84   |   0.17   |   0.13   |   0.17   |
|                     |  **Alpaca LoRA**  |   All    |  _0.32_  |  _0.26_  |  _0.27_  |   0.87   |  _0.18_  |   0.13   |   0.17   |
| **DBpedia-WebNLG**  | **OpenAI GPT-4o** |   All    | **0.54** | **0.46** | **0.49** | **1.00** | **0.05** | **0.00** | **0.15** |
|                     |    **Vicuna**     |   All    |   0.34   |   0.27   |   0.30   |   0.93   |   0.12   |   0.07   |   0.28   |
|                     |  **Alpaca LoRA**  |   All    |  _0.32_  |  _0.23_  |  _0.25_  |  _0.91_  |  _0.16_  |  _0.09_  |  _0.38_  |

**Table 2: Average Performance on Recreated Datasets**
|       Dataset       |             Model             | Variant |    P     |    R     |    F1    |    OC    |    SH    |    RH    |    OH    |
| :-----------------: | :---------------------------: | :-----: | :------: | :------: | :------: | :------: | :------: | :------: | :------: |
| **DBpedia-WebNLG**  |       **OpenAI-GPT-4o**       |   All   |   0.52   |   0.39   |   0.43   | **1.00** | **0.06** | **0.00** | **0.13** |
|                     | **Qwen2_5-32B-Instruct-Q4KM** |   All   | **0.53** | **0.42** | **0.46** |   0.98   |   0.07   |   0.02   |   0.17   |
| **Wikidata-TekGen** |       **OpenAI-GPT-4o**       |   All   |   0.13   |   0.14   |   0.13   | **0.69** | **0.07** | **0.31** | **0.11** |
|                     |       **OpenAI-GPT-4o**       | Unseen  | **0.21** | **0.21** | **0.21** | **0.88** | **0.03** | **0.12** | **0.07** |
|                     | **Qwen2_5-32B-Instruct-Q4KM** |   All   | **0.16** | **0.19** | **0.17** |   0.63   |   0.21   |   0.37   |   0.34   |
|                     | **Qwen2_5-32B-Instruct-Q4KM** | Unseen  |   0.16   |   0.16   |   0.16   |   0.70   |   0.16   |   0.30   |   0.31   |

**Table 3: Average Performance on Odeuropa Dataset**
|       Dataset       |       Model       | Variant  |    P     |    R     |    F1    |    OC    |    SH    |    RH    |    OH    |
| :-----------------: | :---------------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: |
| **odeuropa**        | **OpenAI-GPT-4o** | All      | **0.28** | **0.20** | **0.22** | **0.99** | **0.01** | **0.01** | **0.01** |
|                     | **OpenAI-GPT-4o** | Unseen   |   0.14   |   0.14   |   0.14   |   0.50   | **0.01** | **0.00** | **0.01** |
|                     | **Qwen2_5-32B-Instruct-Q4KM** | All      |   0.17   |   0.15   |   0.15   |   0.93   |   0.06   |   0.07   |   0.08   |
|                     | **Qwen2_5-32B-Instruct-Q4KM** | Unseen   |   0.17   |   0.17   |   0.17   |   0.47   | **0.01** | **0.03** | **0.02** |

**Note:**
- **P**: Precision, **R**: Recall, **F1**: F1 Score, **OC**: Ontology Conformance, **SH**: Subject Hallucination, **RH**: Relation Hallucination, **OH**: Object Hallucination.
- **Bold numbers** indicate the best performance for each metric within each table section (dataset).
- _Italic numbers_ indicate the worst performance for each metric within each table section (dataset) in Table 1.

---

### **Detailed Performance Tables for Wikidata-TekGen Dataset**

**Table 4: Wikidata-TekGen - OpenAI-GPT-4o - All Test Cases**
| **Ontology** | **P**    | **R**    | **F1**   | **OC**   | **SH**   | **RH**   | **OH**   |
| ------------ | -------- | -------- | -------- | -------- | -------- | -------- | -------- |
| 1. Movie     | 0.45     | 0.32     | 0.35     | 0.99     | 0.06     | 0.01     | 0.07     |
| 2. Music     | 0.46     | 0.32     | 0.36     | 1.00     | 0.03     | 0.00     | 0.05     |
| 3. Sport     | 0.64     | 0.56     | 0.58     | 0.99     | 0.07     | 0.01     | 0.04     |
| 4. Book      | 0.45     | 0.39     | 0.40     | 1.00     | 0.02     | 0.00     | 0.04     |
| 5. Military  | 0.29     | 0.29     | 0.28     | 1.00     | 0.03     | 0.00     | 0.03     |
| 6. Computer  | 0.37     | 0.35     | 0.35     | 0.94     | 0.01     | 0.06     | 0.00     |
| 7. Space     | **0.78** | **0.74** | **0.75** | 1.00     | 0.04     | 0.00     | 0.02     |
| 8. Politics  | 0.37     | 0.35     | 0.35     | 1.00     | 0.02     | 0.00     | 0.03     |
| 9. Nature    | 0.43     | 0.41     | 0.42     | 1.00     | 0.03     | 0.00     | 0.03     |
| 10. Culture  | 0.58     | 0.60     | 0.58     | 0.99     | **0.01** | 0.01     | 0.03     |
| **Average**  | **0.48** | **0.43** | **0.44** | **0.99** | **0.03** | **0.01** | **0.03** |

**Table 5: Wikidata-TekGen - Vicuna-13B - All Test Cases (From the original Text2KGBench [repository](https://github.com/cenguix/Text2KGBench/wiki))**
| **Ontology**       | **P**   | **R**   | **F1**  | **OC**  | **SH**  | **RH**  | **OH**  |
|--------------------|---------|---------|---------|---------|---------|---------|---------|
| 1. Movie           | 0.33    | 0.23    | 0.25    | 0.89    | 0.26    | 0.11    | 0.26    |
| 2. Music           | 0.42    | 0.28    | 0.32    | 0.94    | 0.16    | **0.06**| 0.22    |
| 3. Sport           | 0.57    | 0.52    | 0.52    | 0.85    | 0.22    | 0.15    | 0.13    |
| 4. Book            | 0.31    | 0.25    | 0.26    | 0.92    | 0.16    | 0.08    | 0.23    |
| 5. Military        | _0.24_  | 0.25    | _0.24_  | 0.80    | 0.19    | _0.20_  | 0.26    |
| 6. Computer        | 0.38    | 0.35    | 0.35    | 0.85    | 0.15    | 0.15    | 0.11    |
| 7. Space           | **0.68**| **0.67**| **0.66**| 0.93    | 0.15    | 0.07    | **0.08**|
| 8. Politics        | 0.34    | 0.32    | 0.33    | 0.92    | 0.17    | 0.08    | 0.15    |
| 9. Nature          | 0.25    | 0.27    | 0.25    | _0.68_  | **0.10**| _0.32_  | 0.14    |
| 10. Culture        | 0.31    | 0.32    | 0.31    | 0.59    | 0.15    | 0.41    | 0.12    |
| **Average**        | 0.38    | 0.35    | 0.35    | 0.84    | 0.17    | 0.13    | 0.17    |

**Table 6: Wikidata-TekGen - Alpaca-LoRA-13B - All Test Cases (From the original Text2KGBench [repository](https://github.com/cenguix/Text2KGBench/wiki))**
| **Ontology**       | **P**   | **R**   | **F1**  | **OC**  | **SH**  | **RH**  | **OH**  |
|--------------------|---------|---------|---------|---------|---------|---------|---------|
| 1. Movie           | 0.28    | 0.14    | 0.17    | 0.92    | 0.25    | 0.08    | 0.24    |
| 2. Music           | 0.33    | 0.19    | 0.22    | 0.91    | 0.18    | 0.09    | 0.24    |
| 3. Sport           | 0.51    | 0.44    | 0.45    | 0.96    | 0.18    | 0.04    | 0.11    |
| 4. Book            | 0.25    | 0.17    | 0.19    | 0.94    | 0.17    | 0.06    | 0.19    |
| 5. Military        | 0.21    | 0.21    | 0.21    | 0.93    | 0.21    | 0.07    | 0.26    |
| 6. Computer        | 0.39    | 0.27    | 0.29    | 0.83    | 0.17    | 0.17    | 0.13    |
| 7. Space           | **0.58**| **0.55**| **0.55**| 0.90    | 0.14    | 0.10    | 0.10    |
| 8. Politics        | 0.22    | 0.21    | 0.21    | 0.90    | 0.19    | 0.10    | 0.15    |
| 9. Nature          | 0.28    | 0.26    | 0.27    | 0.93    | 0.22    | 0.07    | 0.20    |
| 10. Culture        | _0.15_  | _0.16_  | _0.15_  | _0.54_  | _0.16_  | _0.46_  | _0.14_  |
| **Average**        | 0.32    | 0.26    | 0.27    | 0.87    | 0.18    | 0.13    | 0.17    |

---

### **Detailed Performance Tables for DBpedia-WebNLG Dataset**

**Table 7: DBpedia-WebNLG - OpenAI-GPT-4o - All Test Cases**
| **Ontology**       | **P**   | **R**   | **F1**  | **OC**  | **SH**  | **RH**  | **OH**  |
|--------------------|---------|---------|---------|---------|---------|---------|---------|
| 1. University      | 0.63    | 0.47    | 0.53    | 1.00    | 0.00    | 0.00    | 0.02    |
| 2. Musical Work    | 0.29    | 0.26    | 0.27    | 1.00    | 0.31    | 0.00    | 0.17    |
| 3. Airport         | 0.50    | 0.40    | 0.43    | 1.00    | 0.00    | 0.00    | 0.10    |
| 4. Building        | 0.58    | 0.49    | 0.52    | 1.00    | 0.00    | 0.00    | 0.09    |
| 5. Athlete         | 0.55    | 0.44    | 0.47    | 1.00    | 0.00    | 0.00    | 0.14    |
| 6. Politician      | 0.58    | 0.52    | 0.54    | 1.00    | 0.02    | 0.00    | 0.16    |
| 7. Company         | 0.74    | 0.59    | 0.64    | 1.00    | 0.00    | 0.00    | 0.25    |
| 8. Celestial Body  | 0.66    | 0.64    | 0.64    | 1.00    | 0.00    | 0.00    | 0.32    |
| 9. Astronaut       | 0.67    | 0.60    | 0.63    | 1.00    | 0.00    | 0.00    | 0.28    |
| 10. Comics Character| 0.53   | 0.50    | 0.51    | 1.00    | 0.61    | 0.00    | 0.25    |
| **Average**        | **0.54**| **0.46**| **0.49**| **1.00**| **0.05**| **0.00**| **0.15**|

**Table 8: DBpedia-WebNLG - Vicuna-13B - All Test Cases (From the original Text2KGBench [repository](https://github.com/cenguix/Text2KGBench/wiki))**
| **Ontology**       | **P**   | **R**   | **F1**  | **OC**  | **SH**  | **RH**  | **OH**  |
|--------------------|---------|---------|---------|---------|---------|---------|---------|
| 1. University      | 0.31    | 0.19    | 0.23    | 0.92    | 0.11    | 0.08    | 0.21    |
| 2. Musical Work    | 0.20    | 0.18    | 0.18    | 0.89    | 0.32    | 0.11    | 0.27    |
| 3. Airport         | 0.33    | 0.24    | 0.27    | 0.92    | 0.03    | 0.08    | 0.27    |
| 4. Building        | 0.48    | 0.33    | 0.38    | 0.98    | 0.02    | 0.02    | 0.22    |
| 5. Athlete         | 0.33    | 0.26    | 0.29    | 0.92    | 0.01    | 0.08    | 0.13    |
| 6. Politician      | 0.39    | 0.28    | 0.32    | 0.89    | 0.11    | 0.11    | 0.29    |
| 7. Company         | 0.49    | 0.37    | 0.41    | 1.00    | 0.09    | 0.00    | 0.36    |
| 8. Celestial Body  | 0.48    | 0.46    | 0.46    | 0.97    | 0.05    | 0.03    | 0.46    |
| 9. Astronaut       | 0.40    | 0.28    | 0.32    | 0.87    | 0.06    | 0.13    | 0.28    |
| 10. Comics Character| 0.41   | 0.41    | 0.40    | 0.97    | 0.64    | 0.03    | 0.28    |
| **Average**        | 0.34    | 0.27    | 0.30    | 0.93    | 0.12    | 0.07    | 0.28    |

**Table 9: DBpedia-WebNLG - Alpaca-LoRA-13B - All Test Cases (From the original Text2KGBench [repository](https://github.com/cenguix/Text2KGBench/wiki))**
| **Ontology**       | **P**   | **R**   | **F1**  | **OC**  | **SH**  | **RH**  | **OH**  |
|--------------------|---------|---------|---------|---------|---------|---------|---------|
| 1. University      | 0.29    | 0.16    | 0.20    | 0.89    | 0.13    | 0.11    | 0.26    |
| 2. Musical Work    | 0.18    | 0.15    | 0.15    | 0.85    | 0.32    | 0.15    | 0.33    |
| 3. Airport         | 0.28    | 0.18    | 0.20    | 0.94    | 0.12    | 0.06    | 0.45    |
| 4. Building        | 0.35    | 0.27    | 0.29    | 0.93    | 0.17    | 0.07    | 0.32    |
| 5. Athlete         | 0.38    | 0.30    | 0.32    | 0.94    | 0.11    | 0.06    | 0.27    |
| 6. Politician      | 0.39    | 0.27    | 0.30    | 0.92    | 0.15    | 0.08    | 0.38    |
| 7. Company         | 0.35    | 0.21    | 0.25    | 0.95    | 0.17    | 0.05    | 0.44    |
| 8. Celestial Body  | 0.52    | 0.44    | 0.47    | 0.96    | 0.12    | 0.04    | 0.49    |
| 9. Astronaut       | 0.34    | 0.21    | 0.25    | 0.87    | **0.08**| 0.13    | 0.58    |
| 10. Comics Character| **0.52**| **0.41**| **0.45**| 0.93    | **0.62**| 0.07    | 0.42    |
| **Average**        | 0.32    | 0.23    | 0.25    | 0.91    | 0.16    | 0.09    | 0.38    |

---

### **Detailed Performance Tables for DBpedia-WebNLG Recreated Dataset**

**Table 10: DBpedia-WebNLG Recreated - OpenAI-GPT-4o - All Test Cases**
| Ontology                | Precision | Recall | F1 Score | Ontology Conformance | Subject Hallucination | Relation Hallucination | Object Hallucination |
| ----------------------- | --------- | ------ | -------- | -------------------- | --------------------- | ---------------------- | -------------------- |
| 10_city                 | 0.17      | 0.11   | 0.13     | 1.00                 | 0.03                  | 0.00                   | 0.24                 |
| 11_meanoftransportation | 0.39      | 0.25   | 0.29     | 1.00                 | 0.02                  | 0.00                   | 0.19                 |
| 12_company              | 0.54      | 0.37   | 0.42     | 1.00                 | 0.09                  | 0.00                   | 0.19                 |
| 13_celestialbody        | 0.64      | 0.41   | 0.47     | 1.00                 | 0.00                  | 0.00                   | 0.24                 |
| 14_musicalwork          | 0.28      | 0.23   | 0.24     | 1.00                 | 0.31                  | 0.00                   | 0.14                 |
| 15_athlete              | 0.62      | 0.42   | 0.48     | 1.00                 | 0.00                  | 0.00                   | 0.10                 |
| 16_university           | 0.55      | 0.37   | 0.43     | 1.00                 | 0.00                  | 0.00                   | 0.02                 |
| 17_sportsteam           | 0.63      | 0.51   | 0.55     | 1.00                 | 0.02                  | 0.00                   | 0.08                 |
| 18_politician           | 0.54      | 0.41   | 0.45     | 1.00                 | 0.02                  | 0.00                   | 0.15                 |
| 19_food                 | 0.71      | 0.62   | 0.65     | 1.00                 | 0.02                  | 0.00                   | 0.05                 |
| 1_writtenwork           | 0.67      | 0.48   | 0.54     | 0.99                 | 0.07                  | 0.01                   | 0.17                 |
| 2_airport               | 0.45      | 0.35   | 0.38     | 1.00                 | 0.00                  | 0.00                   | 0.09                 |
| 3_artist                | 0.46      | 0.34   | 0.38     | 1.00                 | 0.00                  | 0.00                   | 0.06                 |
| 4_film                  | 0.43      | 0.36   | 0.38     | 1.00                 | 0.00                  | 0.00                   | 0.06                 |
| 5_monument              | 0.26      | 0.22   | 0.23     | 1.00                 | 0.00                  | 0.00                   | 0.04                 |
| 6_comicscharacter       | 0.50      | 0.40   | 0.44     | 1.00                 | 0.49                  | 0.00                   | 0.14                 |
| 7_scientist             | 0.74      | 0.56   | 0.62     | 0.99                 | 0.00                  | 0.01                   | 0.16                 |
| 8_astronaut             | 0.77      | 0.56   | 0.63     | 1.00                 | 0.01                  | 0.00                   | 0.18                 |
| 9_building              | 0.57      | 0.45   | 0.49     | 1.00                 | 0.00                  | 0.00                   | 0.09                 |

**Table 11: DBpedia-WebNLG Recreated - Qwen2_5-32B-Instruct-Q4KM - All Test Cases**
| Ontology | Precision | Recall | F1 Score | Ontology Conformance | Subject Hallucination | Relation Hallucination | Object Hallucination |
|----------|-----------|--------|----------|----------------------|-----------------------|------------------------|----------------------|
| 10_city | 0.19 | 0.14 | 0.16 | 0.98 | 0.05 | 0.02 | 0.41 |
| 11_meanoftransportation | 0.37 | 0.25 | 0.29 | 0.94 | 0.03 | 0.06 | 0.26 |
| 12_company | 0.70 | 0.50 | 0.57 | 0.99 | 0.01 | 0.01 | 0.27 |
| 13_celestialbody | 0.69 | 0.55 | 0.59 | 0.99 | 0.00 | 0.01 | 0.32 |
| 14_musicalwork | 0.26 | 0.22 | 0.23 | 0.99 | 0.34 | 0.01 | 0.21 |
| 15_athlete | 0.57 | 0.44 | 0.49 | 1.00 | 0.01 | 0.00 | 0.11 |
| 16_university | 0.54 | 0.35 | 0.41 | 0.98 | 0.02 | 0.02 | 0.04 |
| 17_sportsteam | 0.62 | 0.52 | 0.55 | 0.98 | 0.01 | 0.02 | 0.08 |
| 18_politician | 0.64 | 0.51 | 0.55 | 0.98 | 0.05 | 0.02 | 0.20 |
| 19_food | 0.69 | 0.64 | 0.65 | 1.00 | 0.02 | 0.00 | 0.05 |
| 1_writtenwork | 0.64 | 0.46 | 0.52 | 0.96 | 0.05 | 0.04 | 0.18 |
| 2_airport | 0.48 | 0.39 | 0.42 | 0.97 | 0.01 | 0.03 | 0.13 |
| 3_artist | 0.44 | 0.35 | 0.38 | 1.00 | 0.00 | 0.00 | 0.06 |
| 4_film | 0.41 | 0.35 | 0.37 | 0.99 | 0.03 | 0.01 | 0.10 |
| 5_monument | 0.28 | 0.24 | 0.25 | 1.00 | 0.00 | 0.00 | 0.08 |
| 6_comicscharacter | 0.56 | 0.50 | 0.52 | 1.00 | 0.62 | 0.00 | 0.27 |
| 7_scientist | 0.71 | 0.57 | 0.62 | 0.96 | 0.03 | 0.04 | 0.17 |
| 8_astronaut | 0.77 | 0.59 | 0.66 | 0.98 | 0.01 | 0.02 | 0.21 |
| 9_building | 0.57 | 0.49 | 0.52 | 0.98 | 0.01 | 0.02 | 0.10 |

---

### **Detailed Performance Tables for Wikidata-TekGen Recreated Dataset**

**Table 12: Wikidata-TekGen Recreated - OpenAI-GPT-4o - All Test Cases**
| Ontology | Precision | Recall | F1 Score | Ontology Conformance | Subject Hallucination | Relation Hallucination | Object Hallucination |
|----------|-----------|--------|----------|----------------------|-----------------------|------------------------|----------------------|
| 10_culture | 0.03 | 0.03 | 0.03 | 0.88 | 0.07 | 0.12 | 0.08 |
| 1_movie | 0.19 | 0.23 | 0.20 | 0.83 | 0.03 | 0.17 | 0.06 |
| 2_music | 0.10 | 0.12 | 0.10 | 0.85 | 0.03 | 0.15 | 0.06 |
| 3_sport | 0.10 | 0.11 | 0.10 | 0.53 | 0.03 | 0.47 | 0.08 |
| 4_book | 0.09 | 0.09 | 0.09 | 0.58 | 0.12 | 0.42 | 0.08 |
| 5_military | 0.23 | 0.24 | 0.23 | 0.69 | 0.03 | 0.31 | 0.07 |
| 6_computer | 0.04 | 0.07 | 0.04 | 0.49 | 0.22 | 0.51 | 0.34 |
| 7_space | 0.23 | 0.27 | 0.24 | 0.66 | 0.05 | 0.34 | 0.20 |
| 8_politics | 0.07 | 0.08 | 0.07 | 0.61 | 0.12 | 0.39 | 0.10 |
| 9_nature | 0.20 | 0.21 | 0.21 | 0.81 | 0.03 | 0.19 | 0.03 |

**Table 13: Wikidata-TekGen Recreated - Qwen2_5-32B-Instruct-Q4KM - All Test Cases**
| Ontology   | Precision | Recall | F1 Score | Ontology Conformance | Subject Hallucination | Relation Hallucination | Object Hallucination |
| ---------- | --------- | ------ | -------- | -------------------- | --------------------- | ---------------------- | -------------------- |
| 10_culture | 0.12      | 0.17   | 0.13     | 0.56                 | 0.17                  | 0.44                   | 0.46                 |
| 1_movie    | 0.16      | 0.20   | 0.17     | 0.69                 | 0.19                  | 0.31                   | 0.30                 |
| 2_music    | 0.08      | 0.09   | 0.08     | 0.83                 | 0.08                  | 0.17                   | 0.23                 |
| 3_sport    | 0.09      | 0.09   | 0.09     | 0.34                 | 0.22                  | 0.66                   | 0.60                 |
| 4_book     | 0.02      | 0.03   | 0.02     | 0.28                 | 0.40                  | 0.72                   | 0.71                 |
| 5_military | 0.36      | 0.38   | 0.36     | 0.93                 | 0.08                  | 0.07                   | 0.14                 |
| 6_computer | 0.10      | 0.12   | 0.11     | 0.44                 | 0.38                  | 0.56                   | 0.42                 |
| 7_space    | 0.15      | 0.19   | 0.16     | 0.40                 | 0.54                  | 0.60                   | 0.33                 |
| 8_politics | 0.22      | 0.25   | 0.23     | 0.91                 | 0.05                  | 0.09                   | 0.09                 |
| 9_nature   | 0.34      | 0.37   | 0.35     | 0.92                 | 0.04                  | 0.08                   | 0.09                 |

**Table 14: Wikidata-TekGen Recreated - OpenAI-GPT-4o - Unseen Test Cases**
| Ontology   | Precision | Recall | F1 Score | Ontology Conformance | Subject Hallucination | Relation Hallucination | Object Hallucination |
| ---------- | --------- | ------ | -------- | -------------------- | --------------------- | ---------------------- | -------------------- |
| 10_culture | 0.12      | 0.12   | 0.12     | 1.00                 | 0.00                  | 0.00                   | 0.00                 |
| 1_movie    | 0.23      | 0.23   | 0.23     | 0.96                 | 0.00                  | 0.04                   | 0.04                 |
| 2_music    | 0.20      | 0.21   | 0.20     | 0.79                 | 0.00                  | 0.21                   | 0.04                 |
| 3_sport    | 0.06      | 0.06   | 0.06     | 0.69                 | 0.00                  | 0.31                   | 0.08                 |
| 4_book     | 0.23      | 0.25   | 0.23     | 0.80                 | 0.05                  | 0.20                   | 0.00                 |
| 5_military | 0.36      | 0.36   | 0.36     | 1.00                 | 0.00                  | 0.00                   | 0.18                 |
| 6_computer | 0.25      | 0.25   | 0.25     | 0.90                 | 0.05                  | 0.10                   | 0.10                 |
| 7_space    | 0.10      | 0.10   | 0.10     | 0.90                 | 0.10                  | 0.10                   | 0.10                 |
| 8_politics | 0.17      | 0.17   | 0.17     | 0.92                 | 0.08                  | 0.08                   | 0.08                 |
| 9_nature   | 0.40      | 0.40   | 0.40     | 0.85                 | 0.03                  | 0.15                   | 0.08                 |

**Table 15: Wikidata-TekGen Recreated - Qwen2_5-32B-Instruct-Q4KM - Unseen Test Cases**
| Ontology   | Precision | Recall | F1 Score | Ontology Conformance | Subject Hallucination | Relation Hallucination | Object Hallucination |
| ---------- | --------- | ------ | -------- | -------------------- | --------------------- | ---------------------- | -------------------- |
| 10_culture | 0.12      | 0.12   | 0.12     | 0.88                 | 0.00                  | 0.12                   | 0.12                 |
| 1_movie    | 0.04      | 0.04   | 0.04     | 0.73                 | 0.12                  | 0.27                   | 0.21                 |
| 2_music    | 0.04      | 0.04   | 0.04     | 0.75                 | 0.20                  | 0.25                   | 0.29                 |
| 3_sport    | 0.12      | 0.12   | 0.12     | 0.35                 | 0.18                  | 0.65                   | 0.43                 |
| 4_book     | 0.00      | 0.00   | 0.00     | 0.25                 | 0.44                  | 0.75                   | 0.75                 |
| 5_military | 0.43      | 0.43   | 0.43     | 0.96                 | 0.00                  | 0.04                   | 0.21                 |
| 6_computer | 0.20      | 0.20   | 0.20     | 0.67                 | 0.18                  | 0.33                   | 0.34                 |
| 7_space    | 0.10      | 0.10   | 0.10     | 0.60                 | 0.30                  | 0.40                   | 0.30                 |
| 8_politics | 0.08      | 0.08   | 0.08     | 0.92                 | 0.08                  | 0.08                   | 0.17                 |
| 9_nature   | 0.45      | 0.45   | 0.45     | 0.85                 | 0.10                  | 0.15                   | 0.25                 |

---

### **Detailed Performance Tables for Odeuropa Dataset**

**Table 16: Odeuropa - OpenAI-GPT-4o - All Test Cases**
| Ontology             | Precision | Recall | F1 Score | Ontology Conformance | Subject Hallucination | Relation Hallucination | Object Hallucination |
| -------------------- | --------- | ------ | -------- | -------------------- | --------------------- | ---------------------- | -------------------- |
| l12_smell_emission   | 0.22      | 0.13   | 0.15     | 0.98                 | 0.03                  | 0.02                   | 0.01                 |
| l13_olfactory_experience | 0.35      | 0.26   | 0.29     | 1.00                 | 0.00                  | 0.00                   | 0.02                 |

**Table 17: Odeuropa - Qwen2_5-32B-Instruct-Q4KM - All Test Cases**
| Ontology             | Precision | Recall | F1 Score | Ontology Conformance | Subject Hallucination | Relation Hallucination | Object Hallucination |
| -------------------- | --------- | ------ | -------- | -------------------- | --------------------- | ---------------------- | -------------------- |
| l12_smell_emission   | 0.10      | 0.09   | 0.09     | 0.91                 | 0.10                  | 0.09                   | 0.09                 |
| l13_olfactory_experience | 0.23      | 0.20   | 0.20     | 0.94                 | 0.02                  | 0.06                   | 0.08                 |

**Table 18: Odeuropa - OpenAI-GPT-4o - Unseen Test Cases**
| Ontology             | Precision | Recall | F1 Score | Ontology Conformance | Subject Hallucination | Relation Hallucination | Object Hallucination |
| -------------------- | --------- | ------ | -------- | -------------------- | --------------------- | ---------------------- | -------------------- |
| l12_smell_emission   | 0.09      | 0.09   | 0.09     | 0.50                 | 0.01                  | 0.00                   | 0.01                 |
| l13_olfactory_experience | 0.20      | 0.20   | 0.20     | 0.50                 | 0.00                  | 0.00                   | 0.01                 |

**Table 19: Odeuropa - Qwen2_5-32B-Instruct-Q4KM - Unseen Test Cases**
| Ontology                 | Precision | Recall | F1 Score | Ontology Conformance | Subject Hallucination | Relation Hallucination | Object Hallucination |
| ------------------------ | --------- | ------ | -------- | -------------------- | --------------------- | ---------------------- | -------------------- |
| l12_smell_emission       | 0.15      | 0.15   | 0.15     | 0.47                 | 0.01                  | 0.04                   | 0.02                 |
| l13_olfactory_experience | 0.19      | 0.20   | 0.20     | 0.48                 | 0.00                  | 0.02                   | 0.01                 |

---

### **Dataset Statistics Tables**

**Table 20: Dataset Statistics for Wikidata-TekGen, DBpedia-WebNLG (From the original Text2KGBench [repository](https://github.com/cenguix/Text2KGBench/wiki))**
| wikidata-tekgen |           |           |            | dbpedia-webnlg |           |           |            | dbpedia-webnlg |           |           |            |
| --------------- | --------- | --------- | ---------- | -------------- | --------- | --------- | ---------- | -------------- | --------- | --------- | ---------- |
| **Ontology**    | **Types** | **Rels.** | **Sents.** | **Ontology**   | **Types** | **Rels.** | **Sents.** | **Ontology**   | **Types** | **Rels.** | **Sents.** |
| Movie           | 12        | 15        | 2,800      | University     | 15        | 46        | 156        | Transport      | 20        | 68        | 314        |
| Music           | 13        | 13        | 2,243      | Music          | 15        | 35        | 290        | Monument       | 14        | 26        | 92         |
| Sport           | 15        | 11        | 1,693      | Airport        | 14        | 39        | 306        | Food           | 12        | 24        | 398        |
| Book            | 20        | 12        | 1,810      | Building       | 14        | 38        | 275        | Written Work   | 10        | 44        | 322        |
| Military        | 13        | 9         | 750        | Athlete        | 17        | 37        | 293        | Sports Team    | 14        | 24        | 235        |
| Computer        | 15        | 12        | 743        | Politician     | 19        | 40        | 319        | City           | 11        | 23        | 348        |
| Space           | 15        | 7         | 666        | Company        | 10        | 28        | 153        | Artist         | 20        | 39        | 386        |
| Politics        | 13        | 9         | 695        | Celestial      | 8         | 27        | 194        | Scientist      | 15        | 47        | 259        |
| Nature          | 14        | 13        | 1,558      | Astronaut      | 16        | 38        | 154        | Film           | 18        | 44        | 264        |
| Culture         | 15        | 8         | 516        | Comics         | 10        | 18        | 102        |                |           |           |            |
| **Total**       |           |           | **13,474** | **Total**      |           |           |            |                |           |           | **4,860**  |


**Table 21: Recreated Dataset Statistics for Wikidata-TekGen and DBpedia-WebNLG, and Odeuropa**
| wikidata-tekgen |           |           |            | dbpedia-webnlg |           |           |            | dbpedia-webnlg |           |           |            | **odeuropa**         |           |           |            |
| --------------- | --------- | --------- | ---------- | -------------- | --------- | --------- | ---------- | -------------- | --------- | --------- | ---------- | -------------------- | --------- | --------- | ---------- |
| **Ontology**    | **Types** | **Rels.** | **Sents.** | **Ontology**   | **Types** | **Rels.** | **Sents.** | **Ontology**   | **Types** | **Rels.** | **Sents.** | **Ontology**         | **Types** | **Rels.** | **Sents.** |
| Movie           | 12        | 15        | 2544       | University     | 15        | 46        | 156        | Transport      | 20        | 68        | 314        | Smell Emission       | 10        | 5         | 742        |
| Music           | 13        | 13        | 2237       | Music          | 15        | 35        | 290        | Monument       | 14        | 26        | 92         | Olfactory Experience | 10        | 5         | 583        |
| Sport           | 15        | 11        | 1523       | Airport        | 14        | 39        | 306        | Food           | 12        | 24        | 398        |                      |           |           |            |
| Book            | 20        | 12        | 1043       | Building       | 14        | 38        | 275        | Written Work   | 10        | 44        | 322        |                      |           |           |            |
| Military        | 13        | 9         | 642        | Athlete        | 17        | 37        | 293        | Sports Team    | 14        | 24        | 235        |                      |           |           |            |
| Computer        | 15        | 12        | 475        | Politician     | 19        | 40        | 319        | City           | 11        | 23        | 348        |                      |           |           |            |
| Space           | 15        | 7         | 397        | Company        | 10        | 28        | 153        | Artist         | 20        | 39        | 386        |                      |           |           |            |
| Politics        | 13        | 9         | 572        | Celestial      | 8         | 27        | 194        | Scientist      | 15        | 47        | 259        |                      |           |           |            |
| Nature          | 14        | 13        | 1490       | Astronaut      | 16        | 38        | 154        | Film           | 18        | 44        | 264        |                      |           |           |            |
| Culture         | 15        | 8         | 253        | Comics         | 10        | 18        | 102        |                |           |           |            |                      |           |           |            |
| **Total**       |           |           | **11176**  | **Total**      |           |           |            |                |           |           | **4,860**  | **Total**            |           |           | **1325**   |

**Note:**
- **Types**: Number of Types in the Ontology.
- **Rels.**: Number of Relations in the Ontology.
- **Sents.**: Number of Aligned Sentences for each Ontology.