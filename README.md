# MEDEGNAN CORE

**La méthodologie publique du conseil pour l'Afrique francophone.**

MEDEGNAN CORE est le référentiel méthodologique ouvert du cabinet MEDEGNAN CONSULTING (Cotonou, Bénin). Il décrit les 12 fonctions universelles d'une entreprise, les protocoles d'intervention, les formats de livrables et les typologies utilisés quotidiennement par notre réseau de consultants certifiés.

## Pourquoi ouvrir CORE ?

Parce que la méthode doit précéder l'outil. En Afrique francophone, le conseil souffre de méthodes importées, mal adaptées, et d'un manque de référentiels partagés. CORE est publié librement pour que tout entrepreneur, tout consultant, toute école de commerce africaine puisse s'en emparer.

## Qui peut utiliser CORE ?

CORE réunit deux corpus distincts :

- **La doctrine** (12 fonctions, typologies, formats de livrables) est sous **Apache 2.0** — tout le monde peut la copier, modifier, distribuer, utiliser commercialement, à condition de conserver la mention de paternité.
- **La jurisprudence G290** (dossier [`jurisprudence/`](./jurisprudence/)), c'est-à-dire les règles SOCLE qui émergent des missions conduites sur la plateforme MPOS, est publiée sous **FSL-MEDEGNAN** (variante de la Functional Source License de Sentry) pour une durée de **24 mois**, puis bascule automatiquement en Apache 2.0. Pendant ces 24 mois, chaque règle est utilisable pour toute finalité, sauf pour construire un produit directement concurrent de MPOS.

Voir [GOVERNANCE.md](./GOVERNANCE.md) pour qui décide de quoi.

## Comment est-ce lié à MPOS ?

[MPOS](https://mpos.medegnan.com) est la plateforme SaaS commerciale qui met CORE en œuvre : dossiers clients, moteurs de diagnostic, génération de livrables, suivi de missions, Mobile Money. MPOS n'est pas obligatoire pour utiliser CORE ; CORE n'est pas obligatoire pour utiliser MPOS. Les deux coexistent et se renforcent.

## Les 12 fonctions

| Code | Fonction |
|------|----------|
| F01 | Stratégie et gouvernance |
| F02 | Marketing et communication |
| F03 | Commercial et ventes |
| F04 | Approvisionnement et achats |
| F05 | Logistique et stock |
| F06 | Production et services |
| F07 | Ressources humaines et organisation |
| F08 | Administration et finance |
| F09 | Information, données et outils de gestion |
| F10 | Juridique et conformité |
| F11 | Ressources, déchets et impact social |
| F12 | Innovation, partenariats et diversification |

Chaque fonction est documentée dans [`12-fonctions/`](./12-fonctions/).

## Structure du repo

- [`12-fonctions/`](./12-fonctions/) — un fichier par fonction, référentiel complet (Apache 2.0).
- [`typologies/`](./typologies/) — typologies partagées : missions, fuites, livrables (Apache 2.0).
- [`formats-livrables/`](./formats-livrables/) — gabarits de livrables professionnels (Apache 2.0).
- [`jurisprudence/`](./jurisprudence/) — règles SOCLE issues du moteur G290, modèle DOSP 24 mois rolling (FSL-MEDEGNAN puis Apache 2.0).
- [`GOVERNANCE.md`](./GOVERNANCE.md) — qui décide quoi, triple test d'anonymisation, quorum à deux signatures, sas 14 jours, badges DOCTRINE.

## Édité par

[MEDEGNAN CONSULTING](https://medegnan.com) — Cotonou, Bénin. Contact : contact@medegnan.com (officiel : contactmedegnan@gmail.com).

## Contribuer

Voir [CONTRIBUTING.md](./CONTRIBUTING.md). Toute suggestion d'amélioration ou de correction est bienvenue par issue ou pull request.

## Licences

- **Apache 2.0** pour l'ensemble du dépôt sauf `jurisprudence/active/` — voir [LICENSE](./LICENSE).
- **FSL-MEDEGNAN** pour `jurisprudence/active/`, avec bascule automatique en Apache 2.0 après 24 mois (dossier `jurisprudence/apache/`) — voir [LICENSE-FSL-MEDEGNAN](./LICENSE-FSL-MEDEGNAN).
