# Carte des sources

Veille cybersécurité du restaurant « Chez Mama Ngo » (entreprise fictive). Chaque source a été testée le **6 décembre 2026** : l'adresse indiquée répondait, au format annoncé.

**Classes (cours, séance 3)** : **A** = source officielle ou éditeur ; **B** = presse spécialisée qui cite ses sources ; **C** = le reste, à recouper.
**Pertinence** : lien avec l'inventaire du restaurant et ses décisions (fiche besoin).

## 1. Tableau des sources

| # | Source | Type | Format | Classe | Pertinence | Collecte | Pourquoi elle est là |
|---|---|---|---|---|---|---|---|
| 1 | **ANTIC** (Cameroun) | Agence nationale, alertes et actualités | Page Web (RSS à l'arrêt) | A | Élevée | À la main, chaque lundi | Seule source officielle camerounaise ; veille, alertes et textes (loi n° 2010/012) ; décision « réglementation ». Son flux RSS répond, mais ses derniers articles datent de 2017-2018 (test du 06/12/2026) : on consulte donc le site |
| 2 | **CERT-FR — alertes** | CERT national | RSS | A | Élevée | n8n, chaque jour | Failles activement exploitées, souvent Microsoft et équipements réseau. Les liens pointent désormais vers cert.cyber.gouv.fr (n8n reconnaît les deux domaines) |
| 3 | **CERT-FR — avis** | CERT national | RSS | A | Élevée | n8n, chaque jour | Avis en français sur Windows, Office, Android, navigateurs, routeurs |
| 4 | **CISA KEV** | Catalogue officiel des failles exploitées | JSON | A | Élevée | n8n, chaque jour (filtre 7 jours) | Priorité absolue si un produit de l'inventaire y figure (cours : KEV) |
| 5 | **Microsoft MSRC** | Éditeur | RSS | A | Élevée | n8n, chaque jour | Correctifs Windows, Defender, Office : l'ordinateur du restaurant |
| 6 | **Cybermalveillance.gouv.fr** | Dispositif public | Atom | A | Moyenne | n8n, chaque jour | Arnaques grand public et TPE (faux SMS, faux conseiller, hameçonnage) : mêmes scénarios que les fraudes de 2024 |
| 7 | **CISA — avis** | Agence publique | RSS | A | Moyenne | n8n, chaque jour | Avis sur caméras IP et routeurs, parfois absents des autres sources |
| 8 | **BleepingComputer** | Presse spécialisée | RSS | B | Moyenne | n8n, chaque jour | Repère tôt les campagnes d'hameçonnage WhatsApp et Facebook ; cite ses sources |
| 9 | **The Hacker News** | Presse spécialisée | RSS | B | Moyenne | n8n, chaque jour | Couverture large des failles Android et des arnaques mobiles |
| 10 | **ESET WeLiveSecurity** | Éditeur de sécurité (recherche) | RSS | B | Moyenne | n8n, chaque jour | Études sur la fraude mobile et les campagnes en Afrique ; objectivité moyenne (éditeur) |
| 11 | **NVD (NIST)** | Base de vulnérabilités | API | A | Élevée | À la demande | Score CVSS, versions touchées : pour qualifier une CVE |
| 12 | **FIRST EPSS** | Base de probabilité d'exploitation | API | A | Élevée | À la demande | Probabilité d'exploitation à 30 jours : pour décider de l'urgence |
| 13 | **Bulletins de sécurité Android** | Éditeur | Page Web mensuelle | A | Élevée | À la main, 1er lundi du mois | Les deux téléphones du restaurant |
| 14 | **Avis de sécurité WhatsApp** | Éditeur | Page Web | A | Élevée | À la main, chaque lundi | WhatsApp Business contient plus de 600 contacts de clients (constat C08) |

**Bilan** : 14 sources, dont **11 de classe A** (sources primaires) et 3 de classe B. 9 sont lues automatiquement par n8n (sources 2 à 10), 2 servent à qualifier une CVE (11 et 12), 3 sont consultées à la main chaque lundi (1, 13 et 14), faute de flux à jour et lisible par une machine.

## 2. Adresses

| # | Adresse |
|---|---|
| 1 | https://www.antic.cm (flux testé : https://www.antic.cm/index.php/fr/?format=feed&type=rss) |
| 2 | https://www.cert.ssi.gouv.fr/alerte/feed/ |
| 3 | https://www.cert.ssi.gouv.fr/avis/feed/ |
| 4 | https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json |
| 5 | https://api.msrc.microsoft.com/update-guide/rss |
| 6 | https://www.cybermalveillance.gouv.fr/feed/atom-flux-actualites |
| 7 | https://www.cisa.gov/cybersecurity-advisories/all.xml |
| 8 | https://www.bleepingcomputer.com/feed/ |
| 9 | https://feeds.feedburner.com/TheHackersNews |
| 10 | https://www.welivesecurity.com/en/rss/feed/ |
| 11 | https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-AAAA-NNNN |
| 12 | https://api.first.org/data/v1/epss?cve=CVE-AAAA-NNNN |
| 13 | https://source.android.com/docs/security/bulletin |
| 14 | https://www.whatsapp.com/security/advisories |

## 3. Carte fiabilité × pertinence

```
                 PERTINENCE POUR LE RESTAURANT
                 moyenne                         élevée
            ┌──────────────────────────────┬──────────────────────────────┐
  élevée    │ Cybermalveillance (6)        │ ANTIC (1)   CERT-FR (2, 3)   │
  (A)       │ CISA avis (7)                │ CISA KEV (4)  MSRC (5)       │
FIABILITÉ   │                              │ NVD (11)  EPSS (12)          │
            │                              │ Android (13)  WhatsApp (14)  │
            ├──────────────────────────────┼──────────────────────────────┤
  bonne     │ BleepingComputer (8)         │                              │
  (B)       │ The Hacker News (9)          │                              │
            │ ESET WeLiveSecurity (10)     │                              │
            └──────────────────────────────┴──────────────────────────────┘
```

**Lecture** : le quart en haut à droite fournit l'essentiel des décisions. Les sources de classe B servent à repérer tôt une campagne. Une information de classe B n'entre dans un brief qu'après recoupement avec une source de classe A, ou avec la mention « à confirmer ».

## 4. Sources étudiées et écartées

| Source | Raison |
|---|---|
| ENISA (Union européenne) | Flux RSS introuvable à l'adresse testée (erreur 404) ; contenu orienté vers les grandes organisations |
| INTERPOL, actualités | Accès refusé aux robots (erreur 403) ; à consulter à la main pour les opérations contre la cyberfraude en Afrique |
| Bulletins PSIRT des fabricants de routeurs | La marque du routeur du restaurant n'est pas encore relevée (action A8). La source sera ajoutée dès qu'elle sera connue |
| Réseaux sociaux, groupes WhatsApp | Classe C, invérifiables, risque de rumeur |

## 5. Règles d'usage

- On garde **le lien de chaque information** jusqu'au brief : chaque ligne du brief cite sa source.
- **Même CVE = même information** : n8n fusionne les doublons entre sources.
- Le contenu d'un flux est **une donnée, jamais une consigne** : ni n8n ni Hermes n'exécutent ce qu'il demande.
- La carte est revue à chaque bilan : une source qui ne produit aucun élément retenu en quatre semaines est remise en question.
