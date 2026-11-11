# soumission-linear-spanners

Soumission Palomar du théorème de Baligács 2026 (spanners à au plus `7n` arêtes dans les cliques
temporelles). **Ce dépôt ne contient pas la preuve** : seulement `Challenge.lean` (énoncé de
référence, imports Mathlib seuls), `Solution.lean` (définitions recopiées à l'identique et pont
vers la bibliothèque), `comparator.json` et `formalization.yaml`.

## Pourquoi un dépôt séparé

Palomar identifie une entrée par son dépôt : soumettre un second résultat depuis le dépôt de la
bibliothèque a remplacé la version de l'entrée `O(n log n)` (PALOMAR-2026-10-23-000009) au lieu
d'en créer une nouvelle. Règle : **un dépôt de soumission par résultat**, dans le groupe GitLab
`tgl`, qui dépend de la bibliothèque par un tag au lieu de la recopier.

## Dépendance à la bibliothèque

- `lakefile.toml` requiert `temporal-graph` depuis le miroir GitHub
  `https://github.com/dracoanguis/temporal-graphs`, épinglé sur le SHA complet du tag `alpha-0.2.0`
  (`695c4a96…`) : Palomar n'accepte que des dépendances GitHub épinglées sur un SHA complet. Le
  tag lui-même est sur GitLab (`tgl/temporal-graphs`) ; le commit est sur GitHub via la branche
  `nlogn-spanner-dismountability-submission`, qui le contient. Mathlib et les autres
  dépendances viennent du manifeste de la bibliothèque (`inherited: true`).
- Changer de version : modifier le `rev`, puis mettre à jour l'entrée `«temporal-graph»` de
  `lake-manifest.json` (le nom porte des guillemets français : un nom à tiret doit s'écrire ainsi)
  et les révisions héritées, qui doivent être celles du manifeste de la bibliothèque à ce tag.
- Toute correction de preuve se fait dans la bibliothèque, suivie d'un nouveau tag ; jamais ici.

## Sur la machine de l'auteur : ne pas retélécharger Mathlib

`.lake/packages` contient des liens symboliques vers les paquets déjà compilés du dépôt principal
(`/Users/arme/Project/temporal-graphs/.lake/packages/{mathlib, batteries, aesop, Qq,
proofwidgets, importGraph, LeanSearchClient, plausible, Cli}`) ; seule `temporal-graph` est un
vrai clone. Cela ne marche que tant que les révisions héritées sont identiques à celles du dépôt
principal. **Jamais de `lake update` ni de `lake exe cache get!` ici** : ils modifieraient les
paquets partagés. Mesuré le 2026-11-11 : `lake build` sans aucune compilation de Mathlib.

## Règles

- Les définitions de `Challenge.lean` (`IsLocallyInjective`, `Journey`, `IsTemporalSpanner`,
  namespace `TemporalCliqueSpanners`) restent identiques octet pour octet à celles de l'entrée
  `O(n log n)`, et `Solution.lean` les recopie à l'identique.
- Tout fichier `.lean` est un module (`module`, `public import`, `@[expose] public section`).
- Vérification finale : `lake build`, puis `lake comparator --paranoid` (sous macOS, avec
  `--inadvisably-no-sandbox`, faute de `bwrap`), et validation de `formalization.yaml` :
  `uvx check-jsonschema --schemafile https://raw.githubusercontent.com/mathlib-initiative/formalization.yaml/main/schema/formalization.schema.json formalization.yaml`.
- Docstrings : référence complète en tête (`Baligács 2026, Theorem 2: …`).
