# Bilan — chaîne de veille cybersécurité « Chez Mama Ngo »

> Entreprise fictive (cas d'audit du cours). Destinataire du brief : Mme Ngo (DG) et le référent informatique.
> Équipe : TAMO FOTSO Ulriche Sorel, TAKAM FONKOU Daryl, BATOSINE TCHOUHO Dorian, MAMATI TSAFACK Lumière Karelle Didier.

## 1. Ce qui a réellement tourné (retour honnête)

La préparation (fiche besoin, 14 sources, workflows, compétence Hermes, coffre, registre, README) était prête le 6 décembre. **La chaîne n'a été montée et exécutée que dans la nuit du 6 au 7 décembre 2026**, par TAMO FOTSO Ulriche Sorel seul ; les autres membres n'étaient pas disponibles cette nuit-là. Nous n'avons donc **pas** plusieurs semaines d'historique : une collecte manuelle, une collecte planifiée (7 h), un export, un brief. Rien n'a été antidaté. La chaîne reste publiée et continue de tourner.

| Étape | Résultat réel |
|---|---|
| Collecte n8n (workflow 1) | 2 exécutions réussies : manuelle le 07/12 à 02 h 37, puis **planifiée à 07 h 00** (1 min 14 s) |
| Export du lundi (workflow 2) | 4 exécutions réussies (04 h 14 → 07 h 27) ; le 1er export était vide (qualification pas faite), relancé après qualification : 3 éléments |
| Brouillon Hermes | 1 brouillon, commité tel quel (`baeb16b`) |
| Relecture humaine | déplacement (`52c5bd2`) puis corrections (`a72fff3`, 12 lignes ajoutées, 10 retirées) |
| Publication (workflow 3) | 5 exécutions : 2 annulées (tests), 2 erreurs (identifiant Notion mal saisi dans `.env` ; redémarrage de n8n), puis réussite à 08 h 54 : page Notion + message Telegram |
| Total n8n | 11 exécutions le 07/12 : 7 succès, 2 erreurs, 2 annulations (capture de l'onglet Exécutions jointe) |
| Commits | [nombre : `git log --oneline` ] |

## 2. Les chiffres

- Éléments bruts lus dans les 9 flux : **5 761** ; après filtre « 7 derniers jours » et dédoublonnage : **139** écrits dans le registre.
- Classement : **13** éléments envoyés à l'IA (ils touchaient l'inventaire) ; **126** classés par règle (« hors sujet »). **0** urgent, donc aucune alerte Telegram.
- Éléments par source : The Hacker News 50 · CERT-FR avis 33 · Microsoft MSRC 29 · BleepingComputer 15 · CISA avis 8 · CISA KEV 3 · CERT-FR alertes 1 · Cybermalveillance 0 · ESET 0.
- Qualification humaine : **13** éléments « à lire » qualifiés [+ hors sujet si qualifiés : à mettre à jour] ; **3 retenus** (téléphone Android ×2, PC utilisé pour les jeux) ; part retenue : 3/13 = **23 %**.
- Accord IA / humain (sur les 13 « à lire ») : **3/13 = 23 %**. L'IA a classé les 13 éléments « à lire » ; nous en avons écarté 10.
- Briefs publiés : **1** (semaine du 2026-12-07).

## 3. Sources utiles ou inutiles

- Les 3 éléments retenus viennent de **The Hacker News** (classe B) : c'est la presse qui parle d'Android et des arnaques grand public.
- **CERT-FR** et **MSRC** (classe A) ont fourni beaucoup d'avis, mais sur des logiciels d'entreprise (Citrix, Atlassian, Laravel…) absents du restaurant : la règle les a classés hors sujet, à juste titre.
- **Cybermalveillance.gouv.fr** et **ESET** : 0 élément récent sur la période ; à surveiller avant de les retirer.
- Limite : sur une seule semaine, il est trop tôt pour juger une source.

## 4. Erreurs de l'IA repérées

**Classement (n8n, modèle gratuit `stealth/tinsel-alpha`)**
- Aucune discrimination : 13/13 en « à lire », aucun « urgent », aucun « hors sujet ». Des sujets sans lien (loi britannique, GitHub, boîtiers TV) ont été proposés.

**Rédaction (Hermes, modèle `nvidia/nemotron-3-ultra:free`)**
- Fiabilité fausse : The Hacker News noté « classe A » au lieu de B.
- Affirmations non vérifiées (« failles critiques », « sans aucune action de l'utilisateur ») : retirées.
- Mauvaise référence au plan d'audit : la mise à jour Android attribuée à A3 (qui ne porte que sur le verrouillage et la sauvegarde WhatsApp).
- Oubli important : le lien entre le logiciel espion TZRat et les codes Mobile Money (C03 / A1).
- Responsable inexistant : « référent informatique » alors qu'il n'est pas encore désigné (A8).
- Compte rendu exagéré : Hermes annonçait « 10 fichiers modifiés », Git en montrait 6.

## 5. Sécurité et confidentialité

- Aucun secret dans le dépôt : jetons dans les credentials chiffrés de n8n et dans la configuration de Hermes ; `.env` ignoré par Git ; crochet `pre-commit` anti-secrets ; vérification `git diff --staged` avant le premier commit.
- n8n n'écoute que sur `127.0.0.1:5678`.
- Seuls des contenus publics (titre, résumé, source) partent vers les modèles gratuits ; aucune donnée du restaurant ni note personnelle.
- Hermes limité à 2 groupes d'outils sur 26 : fichiers et compétences. Session de brief lancée dans le dossier du dépôt.
- **Incident à retenir** : dans l'application Hermes (bureau), l'agent a **modifié seul sa compétence** (« Self-improvement review : skill patched ») pendant l'accueil. Nous avons remis la version du dépôt. L'outil `skill_manage` reste disponible : c'est un risque (un agent qui réécrit ses propres consignes).

## 6. Ce que nous changerions

1. Lancer la chaîne dès le début du projet et la faire tourner plusieurs semaines, avec une permanence de qualification tournante entre les quatre membres.
2. Améliorer la consigne de classement (exemples d'éléments hors sujet) ou changer de modèle, puis mesurer à nouveau l'accord IA / humain.
3. Désactiver l'auto-amélioration de Hermes et retirer `skill_manage` pour la tâche planifiée.
4. Créer un groupe Telegram d'équipe pour les alertes, au lieu d'un compte personnel.
5. Ajouter au plan d'audit une action « mise à jour du téléphone Android », absente aujourd'hui.

## 7. Transparence

Les outils d'IA ont été utilisés pour configurer la chaîne et pour aider à la relecture du brief (assistant Claude). Chaque correction a été vérifiée par l'équipe contre le fichier `veille/semaine-2026-12-07.json` et le rapport d'audit. La qualification du registre a été faite par l'équipe.
