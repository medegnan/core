# MEDEGNAN CORE — Jurisprudence G290

**La jurisprudence de méthode qui voyage entre les cabinets utilisateurs de MPOS, selon un modèle Delayed Open Source Publication (DOSP) 24 mois rolling.**

> « La méthode voyage, la donnée jamais. »
> — Règle cardinale G290, signée le 26/12/2026 par le Gérant de MEDEGNAN CONSULTING.

## Ce qu'est la jurisprudence

Chaque mission conduite sur la plateforme MPOS produit des corrections, des seuils, des libellés, des motifs. Une fois anonymisées et validées selon la procédure G290, les règles **universelles** (dites SOCLE) s'ajoutent à cette jurisprudence et deviennent utilisables par tous les cabinets qui adoptent MPOS, puis par tous après 24 mois.

Ce qui ne circule jamais : les chiffres, noms, adresses, cibles personnalisées, taux négociés. La procédure d'anonymisation applique le triple test EDPB 2026 (voir [GOVERNANCE.md](../GOVERNANCE.md)).

## Structure

```
jurisprudence/
├── README.md               ← ce fichier
├── active/                 ← règles SOCLE publiées sous FSL-MEDEGNAN (24 mois)
│   └── <code-regle>.md     ← une règle = un fichier markdown
└── apache/                 ← règles dont le Change Date est passé — Apache 2.0
    └── <code-regle>.md     ← bascule automatique mensuelle
```

## Mécanique DOSP 24 mois rolling

Toute règle commence dans `active/` sous licence [FSL-MEDEGNAN](../LICENSE-FSL-MEDEGNAN). Le premier commit git marque la date d'origine. **24 mois plus tard**, un cron mensuel déplace automatiquement le fichier vers `apache/`, où il devient disponible sous Apache 2.0 — la même licence que le reste de CORE.

Ce modèle est inspiré de la [Functional Source License](https://fsl.software/) de Sentry (2023), adaptée au contexte MEDEGNAN.

## Pourquoi ce modèle

- **Pour les cabinets utilisateurs de MPOS** : vous accédez immédiatement à l'intégralité de la jurisprudence, dans le cadre de votre abonnement SX.
- **Pour les non-abonnés** : vous consultez `active/` librement pour apprendre et pour un usage interne non concurrent ; vous utilisez `apache/` sans contrainte, pour toute finalité, commerciale ou non.
- **Pour MEDEGNAN** : la fenêtre de 24 mois protège la valeur du produit sans fermer la méthode. Après 24 mois, chaque règle rejoint le commun librement redistribuable.

## Ce qui est dans une règle

Chaque fichier `.md` contient :

1. **Métadonnées** YAML : code, fonction CORE (F01 à F12), secteur visé, scope, date d'origine, change date, contributeurs anonymisés ou nommés, graphe de parenté.
2. **Énoncé** de la règle (une phrase).
3. **Portée** et conditions d'application.
4. **Motif** méthodologique.
5. **Protocole** d'application (pas-à-pas).
6. **Exemple** illustratif anonymisé.
7. **Références** doctrinales et croisement avec les 12 fonctions CORE.

## Contribuer

Ce dépôt ne reçoit pas de pull request externe directement sur `active/`. Les règles SOCLE sont proposées exclusivement depuis le moteur MPOS, suivent la validation à deux signatures décrite dans [GOVERNANCE.md](../GOVERNANCE.md), puis sont publiées ici automatiquement.

Pour une proposition de **méthode** à verser à la jurisprudence commune, écrivez à methode@medegnan.com ou ouvrez une issue avec le label `proposition-jurisprudence`.

## Compteur public

Le compteur vivant « X règles SOCLE actives, Y nouvelles ce mois, Z libérées Apache 2.0 depuis 2 ans » est publié sur [mpos.medegnan.com](https://mpos.medegnan.com) et rafraîchi toutes les 15 minutes sur la base du contenu de ce dépôt.

## Historique

- **2026-12-26** — Ouverture de la jurisprudence G290, modèle DOSP 24 mois rolling signé par le Gérant.
