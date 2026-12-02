# Fil rouge – Ordonnancement d'urgences

**Équipe :** Débora Mendes, Mylena Higa et Isadora Sousa · École Centrale de Lille, G3 IA & Santé

Comparaison de trois métaheuristiques – **algorithme génétique**, **recherche tabou** et **recuit simulé** – pour l'ordonnancement multi-compétences des soins des 10 patients de la « Table de compétences » du fil rouge.

## Contenu

| Fichier / dossier | Description |
|---|---|
| `02_otimizacao.ipynb` | Notebook principal : modélisation, bloc commun (décodeur, évaluation, budget), les trois métaheuristiques et la comparaison finale |
| `01_limpeza.ipynb` | Nettoyage de la base des urgences 2016–2020 (contexte ; non utilisé dans la comparaison) |
| `Rapport_Fil_rouge_Ordonnancement_urgences.pdf` | Rapport de synthèse des résultats |
| `data/instance_10_patients.json` | Instance des slides et solution de référence de l'enseignant |
| `results/comparacao/` | Tableaux de comparaison (CSV) et figures |
| `results/<mode>/<méthode>/meta/seed_*/` | Résultat de chaque exécution (30 graines × 2 modes × 5 méthodes) |
| `results/tuning/` | Résultats de l'ajustement des paramètres |

## Résultat principal

| Mode | Meilleure méthode | F moyenne | Exécutions au meilleur connu |
|---|---|---|---|
| simultané (réaliste) | Recuit simulé | 0,6914 | 100 % |
| flexible | Recherche tabou | 0,6694 | 97 % |

Par rapport à la solution de l'enseignant (F = 1) : Cmax 15 → 11, durée de séjour moyenne −37 %.

## Exécution

```
pip install numpy pandas matplotlib scipy nbformat
jupyter nbconvert --to notebook --execute 02_otimizacao.ipynb
```
Avec `RELANCER = False` (par défaut), le notebook relit les résultats enregistrés (environ 30 s). Avec `RELANCER = True`, il recalcule les 300 exécutions (environ 40 min).

La base de données brute des urgences et les données nettoyées ne sont pas versionnées (données de patients).
