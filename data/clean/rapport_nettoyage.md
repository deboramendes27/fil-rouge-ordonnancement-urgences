# Relatório de limpeza

Linhas finais: 336 233
Etapas do percurso: 1 598 130

## Efeito de cada regra

| Regra | Linhas / valores |
| --- | --- |
| linhas lidas | 336 253 |
| delai_box_min incoerente -> NaN | 13 |
| delai_traitement_min incoerente -> NaN | 0 |
| delai_bio_presc_min incoerente -> NaN | 351 |
| delai_bio_sample_min incoerente -> NaN | 66 |
| sap_dap recuperada de data Excel | 43 790 |
| sap_dap convertida de cmHg | 44 624 |
| sap_dap fora da faixa -> NaN | 1 602 |
| sao2 com sufixo AA | 34 839 |
| heart_rate fora de [20, 250] -> NaN | 160 |
| temperature fora de [30, 45] -> NaN | 3 |
| sao2 fora de [50, 100] -> NaN | 333 |
| ccmu ausente | 43 131 |
| linhas removidas (idade > 110 ou DTS <= 0) | 20 |
| long_stay (> 72 h) | 3 350 |
| left_early | 21 395 |
| etapas com duração negativa -> NaN | 34 |
| percurso sem local de cuidado (TAC real não confiável) | 132 539 |
| TAC real > DTS (incoerência) | 227 |

## Ausentes após a limpeza (%)

| Coluna | % |
| --- | --- |
| attente_sortie_min | 98.6 |
| duree_triage_min | 64.4 |
| dt_bio_sample | 51.1 |
| delai_bio_sample_min | 51.1 |
| delai_bio_presc_min | 50.3 |
| dt_bio_presc | 50.2 |
| zone_box | 47.3 |
| duree_box_min | 44.6 |
| dt_box | 44.4 |
| delai_box_min | 44.4 |
| sao2 | 33.0 |
| sap | 28.5 |
| dap | 28.5 |
| heart_rate | 27.4 |
| temperature | 20.5 |
| diagnostic_code | 16.8 |
| ccmu | 12.8 |
| delai_traitement_min | 11.4 |
| dt_start_treatment | 11.4 |
| motif | 8.5 |
| specialty | 8.5 |
| tac_reel_min | 0.5 |
| arrival_mode | 0.4 |