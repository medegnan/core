# Gouvernance de MEDEGNAN CORE

Ce document décrit qui décide quoi dans ce dépôt, et selon quel processus.
Il est opposable à toute contribution externe et à toute règle de jurisprudence
ajoutée dans [`jurisprudence/`](./jurisprudence/).

Date de publication : 26 décembre 2026.
Dernier amendement : 26 décembre 2026.

## Deux corpus, deux régimes

Ce dépôt réunit deux corpus distincts sous un même toit :

| Corpus | Dossiers | Licence | Qui décide |
|---|---|---|---|
| **Doctrine CORE** | `/12-fonctions/`, `/typologies/`, `/formats-livrables/`, racine | Apache 2.0 | MEDEGNAN CONSULTING (voir [CONTRIBUTING.md](./CONTRIBUTING.md)) |
| **Jurisprudence G290** | `/jurisprudence/active/`, `/jurisprudence/apache/` | FSL-MEDEGNAN 24 mois → Apache 2.0 | Gouvernance à deux signatures décrite ci-dessous |

Les deux corpus ne se mélangent pas. Une règle de jurisprudence ne peut pas
modifier la nomenclature des 12 fonctions, et vice versa.

## Architecture 3 couches de la jurisprudence

Posée dans la note de décision G290 signée le 26/12/2026 :

- **SOCLE** — règles universelles du métier conseil, applicables à toute installation.
  Propagation automatique après validation à deux signatures.
- **SECTORIELLE** — règles d'une fonction CORE (F01 à F12) ou d'un secteur donné.
  Propagation proposée au consultant assigné de chaque mission qui opère cette fonction.
- **ORGANISATION** — chiffres, noms, cibles, seuils calibrés sur une installation
  spécifique. Ne circule jamais, par construction.

**Règle juridique cardinale** : méthode oui, données jamais. Ce qui est publié dans
ce dépôt est exclusivement du SOCLE anonymisé. Rien d'autre.

## Procédure d'anonymisation (triple test EDPB 2026)

Avant qu'une règle entre dans `jurisprudence/active/`, le classificateur interne
G290 applique trois tests. Un seul échec bloque la propagation.

1. **No record isolation** — la règle doit avoir été observée dans au moins
   **5 missions distinctes** sur au moins **3 secteurs ou tailles d'organisation**.
2. **No linkage** — les métadonnées ne doivent identifier aucune mission ni
   installation en particulier. Seul le trimestre d'émergence est conservé ;
   la date fine est masquée.
3. **No inference** — le libellé et le motif ne doivent contenir ni nom propre
   d'entreprise, ni montant chiffré spécifique, ni adresse, ni pourcentage calibré
   à plus de deux décimales, ni nom de concurrent cité en clair.

Le code de référence est la fonction PostgreSQL `prive.classifier_regle_eligible_socle`
de la plateforme MPOS.

## Qui valide, qui révoque, qui tranche

| Opération | Scope | Quorum | Fenêtre | Self-approval |
|---|---|---|---|---|
| Proposer une règle | SOCLE | 1 personne porteuse de la prérogative `MOTEUR_REGLE_DECLARER` | — | — |
| Valider une règle | **SOCLE** | **2 signatures distinctes** (pattern Snowflake MPA) | 3 jours | Désactivé |
| Valider une règle | SECTORIELLE | 1 signature (consultant assigné) | 3 jours | Activé |
| Révoquer une règle | SOCLE | Gérant seul | — | — |
| Révoquer une règle | SECTORIELLE | Consultant assigné (opt-out ciblé) | — | — |

**Gérant obligatoire dans le quorum SOCLE** jusqu'à la réunion des trois
conditions suivantes :

- 50 règles SOCLE validées
- 12 mois d'opération G290 écoulés depuis l'ouverture
- 0 incident P1 lié à une règle SOCLE sur la période

Après activation du critère, le quorum devient « 2 parmi les personnes porteuses
de la prérogative `MOTEUR_REGLE_DECLARER` ». Tout incident P1 ultérieur réactive
automatiquement l'obligation Gérant jusqu'au bilan.

## Sas 14 jours avant retrait effectif

Une règle SOCLE révoquée par le Gérant entre d'abord en état « sous revue » pendant
**14 jours** (pattern Atlassian). Pendant cette période, la règle reste active sur
les installations mais une bande « sous revue depuis X jours » apparaît en tête de
l'espace Souscripteur. À l'expiration du délai sans annulation, la règle bascule
automatiquement en `ecartee`. Chaque révocation est inscrite comme incident
observable dans le registre des moteurs.

## Badge DOCTRINE

Seules les personnes porteuses du badge **DOCTRINE** peuvent faire partie du
quorum de validation. Le badge est acquis par contribution prouvée (pattern Linux
DCO sign-off), pas donné par titre. Les consultants qui ont contribué à au moins
une règle SOCLE validée obtiennent, en plus, un badge nommé public
« Contributeur SOCLE » ou « Contributeur SECTORIELLE F0X », visible sur
[trust.medegnan.com/contributeurs](https://trust.medegnan.com/contributeurs).

## Opt-out ciblé et poche de référence

Pour les cabinets utilisateurs de MPOS :

- **Pas d'opt-out global** sur la propagation SOCLE. Celui qui veut l'outil nu
  prend une licence différente, pas l'abonnement SX.
- **Opt-out symétrique SECTORIELLE** — un Souscripteur qui désactive sa
  contribution à la fonction F08 ne reçoit plus les règles F08 des autres
  (pattern Toast / Pave / Bombora).
- **Choix de la poche de référence** par l'administrateur de l'installation
  (mon cabinet / ma fonction / tout le réseau MPOS — pattern Peakon).

Le détail opérationnel vit dans l'écran `/mpos/jurisprudence` de la plateforme MPOS,
en trois sections : **Reçu**, **Contribué**, **Vu par l'écosystème**.

## Transparence

- Chaque règle publiée dans `jurisprudence/active/` indique son contributeur
  initial (nommé si la personne le souhaite, anonymisé sinon).
- Une Letter of Expert Determination G290 est publiée semestriellement sur
  [trust.medegnan.com](https://trust.medegnan.com), signée par un statisticien
  indépendant, attestant que la procédure d'anonymisation tient devant EDPB 2026
  et devant l'Autorité de Protection des Données Personnelles du Bénin (APDP).
- Un audit annuel ISO 27001 est conduit par un cabinet régional (Mazars Dakar ou
  équivalent). Son rapport est publié en français, adressé à l'APDP Bénin et à
  l'OHADA.

## Amendement de cette gouvernance

Cette gouvernance ne peut être amendée que par signature expresse du Gérant de
MEDEGNAN CONSULTING SARL. Chaque amendement est inscrit au CHANGELOG avec sa date
et son numéro de version. Les amendements n'ont pas d'effet rétroactif sur les
règles déjà publiées.

## Questions

Pour toute question sur cette gouvernance : write to governance@medegnan.com ou ouvrir une issue avec le label `governance`.
