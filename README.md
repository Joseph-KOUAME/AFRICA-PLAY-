# AFRICA PLAY
Plateforme musicale africaine — administration web en priorité.

## Périmètre
- ADMIN : portail web professionnel.
- ARTISTE et AUDITEUR : applications futures, non développées à cette étape.
- Socle partagé : identité, données, sécurité et contrats d’intégration.

## Méthode SMART BUILD 360
Configuration → fondations → accès sécurisés → interface → modules métier → intégration et recette → mise en service autorisée.

## Organisation cible
`apps/admin`, `apps/artiste`, `apps/auditeur`, `packages/ui`, `packages/database`, `packages/security`, `packages/shared`, `supabase`, `docs`, `tests`, `config`, `scripts`, `.github/workflows`.
Conserver les chemins existants équivalents.

## Références
Les cahiers originaux, décisions validées et registre des exigences dans `docs/` font autorité. Les contradictions non arbitrées bloquent les travaux concernés. Inclure les évolutions vidéo, FIRST 30 et SMART CATALOG 360 sans inventer leurs paramètres non validés.

## Démarrage
Étape actuelle : inventaire et organisation locale. Ne lancer aucune installation, migration ou commande distante avant vérification du projet existant. Les commandes de démarrage seront documentées après validation des outils.

## Sécurité
DEVELOPMENT local, STAGING isolé, PRODUCTION protégée. Aucun secret dans Git. Aucun accès aux anciens projets Supabase. Données fictives pour les tests. Voir AGENTS.md et CLAUDE.md.
