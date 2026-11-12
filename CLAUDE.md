# soumission-linear-spanners

Soumission Palomar du théorème de Baligács 2026 (spanners à au plus `7n` arêtes dans les cliques
temporelles). **Ce dépôt ne contient pas la preuve** : seulement `LinearSpanners/Challenge.lean`
(énoncé de référence, imports Mathlib seuls), `LinearSpanners/Solution.lean` (définitions
recopiées à l'identique et pont vers la bibliothèque), `comparator.json` et `formalization.yaml`.

## Pourquoi un dépôt séparé

Palomar identifie une entrée par son dépôt : soumettre un second résultat depuis le dépôt de la
bibliothèque a remplacé la version de l'entrée `O(n log n)` (PALOMAR-2026-10-23-000009) au lieu
d'en créer une nouvelle. Règle : **un dépôt de soumission par résultat**, dans le groupe GitLab
`tgl`, qui dépend de la bibliothèque par un tag au lieu de la recopier.

## Dépendance à la bibliothèque

- **Thin wrapper** (exigé par Palomar, 2026-11-12) : `formalization.yaml` déclare
  `repository.role: thin-wrapper` et `repository.substantive_formalization` =
  `dracoanguis/temporal-graphs` au SHA complet `6f15fa35…`. Le dépôt substantiel subit les mêmes
  contrôles que le dépôt soumis (tout `.lean` en module, etc.) : d'où ce commit de la branche
  `nlogn-spanner-dismountability-submission` (`alpha-0.2.0` avec racine en module et sans
  blueprint Verso), et non `695c4a9` (`main`), dont la racine et le blueprint ne sont pas des
  modules. Le soumetteur doit être auteur ou mainteneur responsable de la bibliothèque.
- `lakefile.toml` requiert `temporal-graph` depuis le miroir GitHub au même SHA `6f15fa35…`
  (Palomar n'accepte que des dépendances GitHub épinglées sur un SHA complet ; les tags sont sur
  GitLab `tgl/temporal-graphs`). Garder ce `rev`, l'entrée du manifeste et la `revision` du YAML
  identiques. Mathlib et les autres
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
- **Pas de nom de premier niveau partagé avec une dépendance** (refus Palomar du 2026-11-12) : la
  bibliothèque à `6f15fa3` a ses propres `Challenge.lean`/`Solution.lean` à la racine, là où
  Palomar chercherait les sources. D'où les modules `LinearSpanners.Challenge` et
  `LinearSpanners.Solution` (bibliothèques Lake `LinearSpannersChallenge`/`LinearSpannersSolution`),
  référencés dans `comparator.json` et dans `alignment` de `formalization.yaml`.
- Vérification finale : `lake build`, puis `lake comparator --paranoid` (sous macOS, avec
  `--inadvisably-no-sandbox`, faute de `bwrap`), et validation de `formalization.yaml` :
  `uvx check-jsonschema --schemafile https://raw.githubusercontent.com/mathlib-initiative/formalization.yaml/main/schema/formalization.schema.json formalization.yaml`.
- Docstrings : référence complète en tête (`Baligács 2026, Theorem 2: …`).
