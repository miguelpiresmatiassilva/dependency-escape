# Dependency-escape 🔓

[English](README.md) · [Português](README.pt-BR.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · [简体中文](README.zh-CN.md)

Skill permettant aux IA d'enquêter sur les dépendances d'un projet — bibliothèques, frameworks, services payants, images Docker, actions de CI — et de proposer des alternatives **gratuites, open source ou moins restrictives**, avec compatibilité, effort de migration et risque évalués avant tout changement.

Tout projet accumule des dépendances qui facturent un loyer : l'abonnement qui a dépassé le plan gratuit, la licence qui a changé et est devenue un piège, la bibliothèque abandonnée depuis 3 ans, le paquet géant pour une seule fonction. Cette skill trouve ces dépendances, classe chacune et livre un plan de migration ordonné — de « supprime-la, le natif le fait déjà » à la grande migration, une étape à la fois.

## Comment l'utiliser

Installe la skill dans ton IA (Claude, Muse, Copilot, Cursor...) et envoie le déclencheur avec le lien du dépôt ou le dossier du projet :

```
/deps https://github.com/utilisateur/projet
/deps ./mon-projet
```

C'est tout. L'IA inventorie les dépendances (package.json, requirements, Cargo, go.mod, Dockerfile, workflows...), classe chacune — 💸 payante, 🔒 restrictive, 💀 abandonnée, 🐘 lourde, ⚠️ risquée ou ✅ saine —, enquête sur des alternatives vérifiées et livre le rapport avec une note par dépendance et un plan de migration.

Ça marche aussi sans déclencheur : « analyse les dépendances de ce projet » ou « il y a une alternative gratuite à ça ? » activent la skill de la même façon.

## Ce que la skill enseigne

- **Inventaire complet** — 13 écosystèmes (JS, Python, Rust, Go, Java, PHP, Ruby, .NET, Flutter, Elixir, Docker, CI), dépendances directes et transitives, déclarées mais inutilisées, et services externes payants qui n'apparaissent pas dans le fichier de dépendances.
- **Classification avec critères** — payante, restrictive, abandonnée, lourde, risquée ou saine, avec les licences expliquées en langage pratique : permissive, copyleft faible, copyleft fort, source-available (qui n'est pas vraiment de l'open source) et sans licence.
- **Alternative vérifiée uniquement** — elle existe, elle est vivante, licence lue dans le fichier, elle couvre l'usage réel du projet. Sans vérification, pas de proposition. Sans bonne alternative, elle le dit.
- **Compatibilité avant enthousiasme** — API, version/runtime, licence, effort de migration de XS à XL, risque de ce qui peut casser en silence et comment tester.
- **Note par dépendance** — de 0 à 10 avec déductions justifiées, et les trois pires mises en avant pour que la moyenne ne cache pas le problème.
- **Plan de migration ordonné** — chaque étape est une PR séparée et testable. Jamais « tout changer d'un coup ».

## Limite honnête

La skill **propose, elle ne change rien toute seule** : une alternative n'est pas une migration automatique, et tout changement exige des tests dans le projet avant la production. Note et effort sont des estimations fondées sur le code — elle lit des fichiers, elle n'exécute pas le projet et ne mesure pas les performances. Une alternative gratuite peut coûter du temps de maintenance que le plan payant incluait ; le rapport montre le gain et le coût caché, et c'est le propriétaire du projet qui décide. Prix, licence et activité sont vérifiés à la source, à la date de l'analyse — et ils changent, alors revérifie avant d'exécuter le plan.

## Fichiers

- `SKILL.md` — la skill complète : déclencheur `/deps`, inventaire, classification, enquête d'alternatives, compatibilité, note et format du rapport.
- `exemplo-relatorio.md` — rapport d'exemple sur un projet fictif, montrant le format de livraison.

## Licence

MIT — utilise, copie et améliore librement.

Fait par [Miguel Pires](https://github.com/miguelpiresmatiassilva) · TexWeb
