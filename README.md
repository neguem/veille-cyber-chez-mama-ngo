# veille-cyber-chez-mama-ngo

Chaîne de veille cybersécurité du restaurant **« Chez Mama Ngo »** (entreprise fictive, Yaoundé), suite de l'audit technique du 5 décembre 2026.
Projet final du cours *Audit technique et veille technologique* (E. Fomekong, M1, 2026-2027).

**Équipe** : TAMO FOTSO Ulriche Sorel (IABD) · TAKAM FONKOU Daryl (Cybersécurité) · BATOSINE TCHOUHO Dorian (Cybersécurité) · MAMATI TSAFACK Lumière Karelle Didier (IABD)

## 1. Sujet et destinataire

| | |
|---|---|
| **Sujet** | Menaces et vulnérabilités qui touchent les outils d'un petit restaurant camerounais |
| **Destinataire** | Mme Ngo, Directrice Générale (non technicienne), et le référent informatique |
| **Décisions éclairées** | appliquer un correctif sous 48 h ; prévenir la caisse d'une arnaque ; activer une protection ; adapter le registre des données |
| **Livrable** | un brief d'une page chaque lundi, publié dans Notion après relecture humaine |
| **Cadrage complet** | [`fiche-besoin.yaml`](fiche-besoin.yaml) · [`sources.md`](sources.md) (14 sources, dont 11 primaires) |

## 2. La chaîne

```
Sources (RSS, JSON)                                         [chaque jour, 7 h]
   │
   ▼
n8n « Veille 1 » : collecte 9 sources → normalise → dédoublonne → préfiltre (inventaire)
   │                → classe avec l'IA (urgent / à lire / hors sujet) ──► Telegram : alerte « URGENT »
   ▼
Google Sheets « registre » ◄── NOUS : score de la grille /10, décision (retenu / écarté), commentaire
   │                                                         [lundi, 7 h]
   ▼
n8n « Veille 2 » : exporte les retenus de la semaine → veille/semaine-AAAA-MM-JJ.json
   │                                                         [lundi, 8 h]
   ▼
Hermes (compétence brief-veille, lecture/écriture de fichiers seulement)
   ├─► coffre/ : fiches Obsidian mises à jour
   └─► brouillons/brief-AAAA-MM-JJ.md
   │
   ▼
NOUS : relecture avec la liste de contrôle (section 7), corrections, déplacement vers valides/
   │
   ▼
n8n « Veille 3 » : détecte le fichier dans valides/ → page Notion « Briefs » ──► Telegram : « brief publié »
```

**Deux contrôles humains obligatoires** : la qualification de chaque élément dans le registre, et la relecture du brief. Rien ne part chez le destinataire sans le déplacement volontaire `brouillons/` → `valides/`.

| Outil | Rôle | Fichiers du dépôt |
|---|---|---|
| n8n | collecte, registre, alertes, export, publication | `n8n/1-collecte-quotidienne.json`, `2-export-du-lundi.json`, `3-publication-brief.json` |
| Google Sheets | registre de veille | modèle : `registre/registre-veille-modele.xlsx` |
| Hermes Agent | analyste : fiches et brouillon | `hermes/skills/brief-veille/SKILL.md` |
| Obsidian | carnet privé du veilleur | `coffre/` (17 fiches reliées, 2 modèles) |
| Notion | vitrine pour le destinataire | `notion/a-propos.md`, `notion/radar.md` (contenu à coller) |
| Telegram | alerte | bot créé avec @BotFather |
| GitHub | traçabilité | tout le dépôt, privé |

## 3. Arborescence

```
veille-cyber-chez-mama-ngo/
├── README.md                     # ce fichier : sujet, schéma, mode d'emploi
├── fiche-besoin.yaml             # cadrage : destinataire, décisions, périmètre, grille
├── sources.md                    # carte des 14 sources, classes, fiabilité × pertinence
├── n8n/                          # exports JSON des 3 workflows
├── hermes/skills/brief-veille/SKILL.md
├── coffre/                       # coffre Obsidian : actifs/, menaces/, textes/, modeles/
├── veille/                       # exports du lundi (n8n)
├── brouillons/                   # briefs écrits par Hermes
├── valides/                      # briefs relus et corrigés par nous
├── notion/                       # pages « À propos » et « Radar »
├── registre/                     # modèle du registre (xlsx à importer dans Google Sheets)
├── bilan.md                      # bilan final (à remplir avec les vrais chiffres)
├── docker-compose.yml            # n8n auto-hébergé, dossier du dépôt monté
├── .githooks/pre-commit          # bloque tout commit contenant un secret
├── .env.example                  # noms des variables, sans valeurs
└── .gitignore                    # .env, credentials, .obsidian/workspace*
```

## 4. Installation (étape 1 et 2 de l'énoncé)

### 4.1 Dépôt GitHub privé

```bash
cd veille-cyber-chez-mama-ngo
git init -b main
git config core.hooksPath .githooks        # active le blocage des secrets
git add .
git commit -m "chore: structure initiale du dépôt de veille"
# Créer le dépôt PRIVÉ sur github.com (sans README), puis :
git remote add origin https://github.com/COMPTE/veille-cyber-chez-mama-ngo.git
git push -u origin main
```

### 4.2 Variables

Copier `.env.example` en `.env` et remplir : `REGISTRE_SHEET_ID`, `TELEGRAM_CHAT_ID`, `NOTION_BRIEFS_DB_ID`, `GITHUB_REPO_URL`, `OPENROUTER_MODEL`. **Les jetons ne vont pas dans `.env`** : ils vont dans les credentials de n8n (chiffrés, hors du dépôt).

### 4.3 n8n

```bash
docker compose up -d          # http://localhost:5678, écoute seulement sur la machine locale
```

Réglages de sécurité déjà prévus dans `docker-compose.yml` : n8n limité au dossier du dépôt (`N8N_RESTRICT_FILE_ACCESS_TO`), nœuds d'exécution de commandes exclus (`NODES_EXCLUDE`), historique des exécutions conservé (`EXECUTIONS_DATA_PRUNE=false`, car il est évalué).

Importer les trois fichiers de `n8n/` (menu *Workflows → Import from File*), puis associer les credentials de la section 5 aux nœuds marqués en rouge.

### 4.4 Registre Google Sheets

Dans Google Drive : *Nouveau → Importer* `registre/registre-veille-modele.xlsx`, puis *Ouvrir avec Google Sheets* et *Fichier → Enregistrer au format Google Sheets*. Garder le nom d'onglet **registre** (utilisé par n8n). Les onglets **grille** et **indicateurs** servent à la qualification et au bilan.

## 5. Configurer les connexions

| Service | Étapes | Où va le secret |
|---|---|---|
| **Google Sheets** | console.cloud.google.com → nouveau projet → activer « Google Sheets API » → *Identifiants → Compte de service* → *Clés → Ajouter une clé → JSON*. Dans n8n : credential **Google API (Service Account)**, coller l'adresse e-mail et la clé privée du fichier JSON. Partager le Sheet avec l'adresse du compte de service (droit « Éditeur »). **Supprimer ensuite le fichier JSON téléchargé.** | credential n8n |
| **Notion** | notion.so/profile/integrations → *Nouvelle intégration interne* → copier le jeton. Créer la base **Briefs** avec les propriétés `Titre` (titre), `Semaine` (date), `Urgents` (nombre), `Lien GitHub` (URL). Sur la base : menu ⋯ → *Connexions* → ajouter l'intégration. Créer les pages **Radar** et **À propos** (contenu dans `notion/`). | credential n8n « Notion API » |
| **Telegram** | @BotFather → `/newbot` → jeton. Écrire un message au bot, puis lire l'identifiant de la discussion (`chat_id`) sur `https://api.telegram.org/bot<JETON>/getUpdates`. | credential n8n « Telegram API » ; `chat_id` dans `.env` |
| **OpenRouter** | openrouter.ai → *Keys* → nouvelle clé. Choisir un modèle gratuit (filtre « free ») et le mettre dans `OPENROUTER_MODEL`. Dans n8n : credential **Header Auth**, nom `Authorization`, valeur `Bearer <clé>`. | credential n8n |

**Avant chaque commit** : `git diff --staged` pour relire ce qui part. Le crochet `.githooks/pre-commit` bloque aussi les clés OpenRouter, les jetons Telegram, Notion et GitHub, les clés privées et le fichier `.env`.

Pour publier une branche de travail sur GitHub : `git push -u origin HEAD`.

## 6. Hermes (étape 3)

1. Copier la compétence : `cp -r hermes/skills/brief-veille ~/.hermes/skills/` (garder le dépôt comme source : toute modification se fait dans `hermes/` puis se recopie, et se commite).
2. Durcir Hermes comme en séance 2 : approbations en mode `manual`, `cron_mode: deny`, liste d'interdictions. Pour la tâche planifiée, **ne laisser que les outils de lecture et d'écriture de fichiers**.
3. Planifier la tâche **chaque lundi à 8 h** (une heure après l'export de 7 h) avec `hermes cron create`. La consigne de la tâche : *« Utilise la compétence brief-veille sur le dossier du dépôt veille-cyber-chez-mama-ngo. »* Vérifier la syntaxe exacte avec `hermes cron create --help`, et noter ici la commande réellement utilisée.
4. Modèle : palier gratuit (OpenRouter ou Nous Portal) ou Ollama en local. **Seul le contenu public de `veille/` et du coffre est lu** ; les sections « Notes personnelles » ne sont jamais données au modèle (règle écrite dans la compétence).

## 7. Routine de l'équipe

| Quand | Qui | Quoi | Commit |
|---|---|---|---|
| Chaque jour | n8n | collecte à 7 h ; alerte Telegram si urgent | — |
| Chaque jour ou tous les 2 jours | le membre de permanence | registre : score, décision, commentaire des nouvelles lignes | — |
| Lundi 8 h | Hermes | fiches du coffre + `brouillons/brief-AAAA-MM-JJ.md` | `docs(brief): brouillon semaine NN` |
| Lundi | le relecteur de la semaine | relecture, corrections, déplacement dans `valides/` | `docs(brief): relecture semaine NN` |
| Lundi | n8n | publication Notion + message « brief publié » | — |
| Après chaque brief | un membre | mise à jour de la page Notion **Radar** (et `notion/radar.md`) | `docs(radar): semaine NN` |
| À chaque modification d'un workflow | qui l'a modifié | export dans `n8n/` | `feat(n8n): …` ou `fix(n8n): …` |

**Liste de contrôle de relecture d'un brouillon**
1. Chaque information a sa source, sa classe, sa date et un lien qui fonctionne (cliquer sur chaque lien).
2. Aucun fait, aucune version, aucun chiffre absent de la source (Hermes peut inventer).
3. Une source de classe B seule porte « à confirmer ».
4. Les `[URGENT]` correspondent à des éléments vraiment urgents pour le restaurant.
5. Trois décisions au plus, chacune avec un responsable et un délai.
6. Lisible par Mme Ngo : pas de jargon sans explication, 300 mots au plus.
7. Aucune donnée interne (code, numéro, adresse).
8. Ligne finale complétée : nom du relecteur et date.

**Commits** (convention du cours) : `feat(n8n): alerte Telegram pour les urgents`, `fix(n8n): reconnaître cert.cyber.gouv.fr`, `docs(brief): relecture semaine 50`, `docs(sources): ajout du PSIRT du routeur`. Un brouillon et sa version validée = **deux commits distincts**.

## 8. Démonstration (soutenance)

1. Lancer « Veille 1 » à la main : montrer les nœuds de sources, le préfiltre, le classement par l'IA, l'alerte.
2. Ouvrir le registre : remplir le score et la décision d'une ligne.
3. Ouvrir un brouillon de Hermes, le corriger, montrer le `git diff`.
4. Déplacer le fichier dans `valides/` : la page Notion se crée et le message Telegram arrive.

## 9. Ce qui a été vérifié avant le premier commit (6 décembre 2026)

- Les 14 adresses de `sources.md` ont été testées : elles répondaient, au format annoncé. Deux constats : le flux RSS de l'ANTIC n'est plus alimenté depuis 2018 (consultation manuelle à la place), et le CERT-FR publie désormais ses liens sur cert.cyber.gouv.fr.
- Le code des nœuds Code (normalisation, KEV, lecture de la réponse IA, règle, export, page Notion) a été exécuté hors de n8n sur les flux réels du jour : 147 éléments récents et uniques, 14 retenus par le préfiltre ; 15 tests de cas limites réussis (réponse IA illisible, tentative d'injection, modèle indisponible, fichier non conforme).
- Le crochet pre-commit a été testé : il bloque une fausse clé OpenRouter, un faux jeton Telegram et un fichier `.env`.
- **Non vérifié** : l'import et l'exécution des workflows dans n8n lui-même, et les connexions aux services (à faire à l'étape 2, avec vos comptes).

## Configuration des connexions (Google Sheets et OpenRouter)

### OpenRouter
1. Compte créé sur openrouter.ai, clé générée (Keys → Create Key, nom `veille-n8n`).
2. Modèle principal : Nemotron 3 Nano Omni (free). Secours : Flint 1.1 (free).
3. La clé est stockée dans le credential n8n `OpenRouter - veille`, jamais dans le dépôt.
4. Règle : modèle gratuit, donc uniquement des contenus publics envoyés au modèle.

### Google Sheets
1. Projet Google Cloud `veille-cyber-mama-ngo`, API Google Sheets activée.
2. Compte de service `n8n-veille`, clé JSON téléchargée (jamais commitée).
3. Registre importé depuis `registre/registre-veille-modele.xlsx`, partagé en Éditeur avec le compte de service.
4. Credential n8n de type Google (compte de service), nœud en mode Document "By ID".
5. Test validé : une ligne ajoutée depuis n8n est apparue dans le registre.

### Difficultés rencontrées
- Aucun type "Service Account" dans la liste de n8n : utilisation du credential Google API.
- Erreur "No columns found" : onglet et ID du document à renseigner explicitement.

PS C:\Users\COMPUTER STORES\veille-cyber-chez-mama-ngo> git add README.md
>> git diff --staged
>> git commit -m "docs(securitelumiere): emplacement des secrets et hook pre-commit"    
>> git push
diff --git a/README.md b/README.md
index f94ca25..e608dcd 100644
--- a/README.md
+++ b/README.md
@@ -181,4 +181,7 @@ Dans Google Drive : *Nouveau → Importer* `registre/registre-veille-modele.xlsx
 
 ### Difficultés rencontrées
 - Aucun type "Service Account" dans la liste de n8n : utilisation du credent
ial Google API.
-- Erreur "No columns found" : onglet et ID du document à renseigner explicit
ement.
\ No newline at end of file
+- Erreur "No columns found" : onglet et ID du document à renseigner explicit
ement.
+
+## Secrets
+clé OpenRouter et JSON dans les credentials n8n, jamais dans le dépôt, rôle 
du hook pre-commit
\ No newline at end of file
[lumiere/openrouter-sheets d9e58fc] docs(securitelumiere): emplacement des secrets et hook pre-commit
 1 file changed, 4 insertions(+), 1 deletion(-)
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (3/3), 419 bytes | 419.00 KiB/s, done.
Total 3 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To https://github.com/neguem/veille-cyber-chez-mama-ngo
   11dc9cb..d9e58fc  lumiere/openrouter-sheets -> lumiere/openrouter-sheets