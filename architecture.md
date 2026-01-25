# 📜 Document d'Architecture de Référence : SLM - Systemic Language Model

**Statut du document :** Initial
**Version :** 1.0
**Auteur :** Architecte Logiciel Senior
**Date :** 2026-01-25

---

## 1. Vision Générale

### Objectif du Projet

SLM vise à fournir un assistant conversationnel intelligent de niveau professionnel, spécifiquement conçu pour les développeurs, en adhérant à un modèle 100 % open-source et auto-hébergé.

L'objectif n'est pas de remplacer le développeur, mais d'augmenter ses capacités en fournissant un système cognitif capable d'interagir avec l'environnement de développement (codebase, outils CLI, systèmes de gestion de version) de manière sécurisée et traçable.

### Principes Fondamentaux

| Principe              | Description                                                                                                                                                                                                        | Impact Architectural                                                                |
| :-------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------- |
| **Open-Source (OSS)** | Transparence totale du code source, du pipeline de raisonnement et de l'intégration des outils.                                                                                                                    | Fichiers de configuration et logiciels lisibles/modifiables.                        |
| **Local-First**       | Priorité à l'exécution locale pour la faible latence, la confidentialité des données et la minimisation des coûts d'infrastructure.                                                                                | Gestion locale des modèles (poids et inférence) et de la mémoire cognitive.         |
| **Auto-Hébergé**      | Déploiement via conteneurisation (Docker) pour une maîtrise complète de l'environnement d'exécution par l'utilisateur.                                                                                             | Conception modulaire favorisant le montage de volumes persistants.                  |
| **Contrôle Humain**   | Chaque action potentiellement destructrice (modification de fichier, push Git, appel API) est déclenchée par le runtime SLM, mais soumise à une validation ou une vérification post-exécution (Human-in-the-Loop). | Le système propose, le développeur valide l'application finale (ex: Pull Request).  |
| **SLM au Cœur**       | Le projet est centré sur le **Système Cognitif (Runtime)** et non uniquement sur le modèle de langage (LLM) sous-jacent.                                                                                           | Le modèle est un composant _callable_ servant l'inférence, non la logique centrale. |

---

## 2. Vue d’Ensemble de l’Architecture

Le système est structuré autour de trois couches distinctes, garantissant la maintenabilité et l'évolutivité.

### Composants Majeurs

1.  **SLM Core (Moteur Central)** : Le cœur non-IA. Gère le pipeline de raisonnement, l'exécution des outils, le contexte et la mémoire. Il est agnostique du modèle de langage et de l'intégration finale.
2.  **Assistant Runtime (Produit)** : L'interface et la couche de session. Gère l'I/O (CLI, API Web/Socket), les sessions utilisateur, l'authentification (pour les intégrations externes) et l'orchestration du Core.
3.  **Intégrations & Tooling** : Les interfaces qui exposent les capacités du monde extérieur au SLM Core. Cela inclut l'accès au système de fichiers (via un wrapper sécurisé), Git, et les API externes (ex: GitHub App).

\`\`\`mermaid
graph TD
A[Utilisateur / Application Externe] --> B(Assistant Runtime: I/O, Session);
B --> C(SLM Core: Pipeline de Raisonnement);
C --> D(Modèle de Langage (LLM/SLM));
C --> E(Système de Tooling Sécurisé);
E --> F[Outils Internes: Filesystem, Git];
E --> G[Outils Externes: GitHub API, Registries, APIs de projet];
C --> H[Mémoire (Court/Long Terme)];

    subgraph Core
        C
        D
        E
        F
    end

    subgraph Runtime
        B
        G
        H
    end

\`\`\`

### 2.4. Structure du Code Représentative

Bien que l'architecture soit agnostique du langage, l'implémentation est structurée pour découpler les couches. Une structure typique se présente comme suit, reflétant les rôles définis ci-dessus :

| Dossier              | Composant Architectural         | Rôle Principal                                                                        |
| :------------------- | :------------------------------ | :------------------------------------------------------------------------------------ |
| \`slm-core/\`        | SLM Core, SLM-RT, Pipeline      | Logique de raisonnement déterministe, Orchestration.                                  |
| \`slm-tooling/\`     | Tooling System, Outils Internes | Wrappers sécurisés pour Filesystem, Git, Bash.                                        |
| \`slm-model-iface/\` | SLM-Model Interface             | Interfaces et adaptateurs pour les différents modèles d'inférence (GGML, ONNX, etc.). |
| \`slm-runtime/\`     | Assistant Runtime, Mémoire      | Gestion des sessions, I/O (CLI, API), Mémoire Courte/Longue.                          |
| \`integrations/\`    | Intégrations & Tooling          | Logique des App externes (GitHub App, Aether Office).                                 |

---

## 3. SLM Core (Moteur Central)

Le SLM Core est le moteur d'exécution du système cognitif. Il implémente la logique déterministe nécessaire pour transformer une requête utilisateur en un plan d'action vérifié.

### Rôle du Runtime (SLM-RT)

Le Runtime est l'ordonnanceur. Il est responsable de :

1.  **Gestion du Pipeline** : Découpage de la requête et pilotage des étapes (voir section 5).
2.  **Tool Orchestration** : Sélection, formatage des arguments et exécution séquentielle des appels d'outils.
3.  **Boucle de Vérification** : Analyse des résultats d'exécution et décision d'itération (auto-correction).

### Rôle du Modèle (SLM-Model)

Le modèle de langage est un service d'inférence. Il est sollicité par le SLM-RT pour des tâches spécifiques :

- **Classification** : Déterminer l'intention utilisateur.
- **Planification** : Générer le plan d'action (séquence d'outils) sous forme structurée (JSON, XML, ou format interne).
- **Transformation** : Générer le code, les commandes \`bash\`, ou les modifications de fichiers (\`oldString\`/\`newString\`).
- **Synthèse** : Rédiger la réponse finale ou les résumés de contexte.

### Raisonnement vs Exécution

- **Raisonnement (SLM-RT)** : Déterministe. Toute la logique d'appel, de vérification d'état, de gestion de session et de sécurité est codée dans le runtime. C'est l'implémentation de l'intelligence stratégique.
- **Exécution (SLM-Model & Tooling)** : Probabiliste/Effectrice. Le modèle fournit la créativité et la compréhension sémantique ; les outils appliquent les changements au monde réel. Le SLM-RT s'assure que l'exécution probabiliste est canalisée et vérifiée logiquement.

---

## 4. Système Conversationnel

Le système assure la cohérence des interactions à travers le temps et les projets.

### Gestion des Sessions

Chaque interaction utilisateur avec un projet spécifique est encapsulée dans une **Session**. Une session est un état isolé contenant :

- L'historique des messages bruts (mémoire courte).
- Les métadonnées du projet (chemins, dépendances, conventions de style).
- L'état actuel du SLM-RT (plan en cours, résultats d'exécution intermédiaires).

### Mémoire Courte (Context Window Management)

La mémoire courte correspond à l'historique direct de la conversation. Pour gérer les limites de tokens :

- Un mécanisme de **Fenêtrage** (Windowing) dynamique est utilisé, donnant la priorité aux instructions initiales et aux messages les plus récents.
- Des **Résumés Transactionnels** sont générés périodiquement par le SLM-Model (ou via une heuristique) et injectés dans l'historique pour condenser les échanges passés sans perdre le fil.

### Mémoire Longue (Retrieval-Augmented Generation - RAG)

La mémoire longue est essentielle pour l'intégration à la codebase. Elle est gérée via un système RAG :

- **Stockage Vectoriel Local** : L'indexation de la codebase (fichiers source, documentation, logs de tests) est stockée localement dans une base de données vectorielle persistante (volume Docker).
- **Sélection de Contexte** : Avant la planification, le SLM-RT utilise l'intention de l'utilisateur et les mots-clés pour interroger la base vectorielle. Les _chunks_ de code les plus pertinents sont récupérés et injectés dans le _prompt_ du Modèle pour guider la génération.
- **Persistance** : L'index vectoriel doit survivre aux redémarrages (voir section 9).

---

## 5. Cognition & Raisonnement

Le traitement d'une requête utilisateur suit un pipeline strict, conçu pour la fiabilité et l'auto-correction.

### Pipeline de Traitement d’une Requête

1.  **Intention & Classification** : Le SLM-Model classifie la requête (ex: \`bug_fix\`, \`feature_add\`, \`code_review\`, \`info_query\`).
2.  **Recherche de Contexte (RAG)** : La mémoire longue et l'état de la session sont consultés pour enrichir le _prompt_ de planification.
3.  **Planification (Chain of Thought - CoT)** : Le SLM-Model génère un plan séquentiel d'actions (Tool Calls) sous format structuré (ex: \`[{"tool": "glob", "args": {...}}, {"tool": "read", "args": {...}}, ...]\`).
4.  **Exécution Séquentielle** : Le SLM-RT exécute le premier outil du plan dans le Tooling Sandbox.
5.  **Observation** : Le SLM-RT capture l'intégralité de la sortie de l'outil (stdout, stderr, code de retour).
6.  **Vérification des Résultats** : Le SLM-RT évalue si l'observation valide l'étape.
    - Si l'étape est validée (ex: \`edit\` réussi), on passe à la suivante.
    - Si l'étape échoue (ex: \`bash\` retourne un code d'erreur), on entre dans la boucle d'auto-correction.
7.  **Auto-Correction/Ré-Planification** : En cas d'échec, le SLM-RT soumet l'erreur observée, le plan original, et le contexte au SLM-Model pour générer une nouvelle étape de correction ou un plan révisé.
8.  **Synthèse & Réponse** : Une fois le plan terminé et vérifié (ou si la boucle atteint une limite d'itération), le SLM-Model synthétise le résultat pour l'utilisateur.

---

## 6. Tooling & Intégrations

Le Tooling System est la couche d'interaction du SLM avec le système de fichiers et les services externes. Il est central à l'architecture "Agentic".

### Outils Internes

Ces outils sont les fonctions primitives du SLM Core, exécutées directement par le runtime (simulant les fonctions natives \`Read\`, \`Edit\`, \`Glob\`, \`Grep\`) ou via un Bash wrapper sécurisé.

- \`filesystem\`: \`Read\`, \`Write\`, \`Edit\`, \`Glob\`.
- \`repository\`: \`git status\`, \`git diff\`, \`git commit\`.
- \`system\`: \`bash\` (exécuté dans un sandbox).

### Outils Exposés par les Applications

Les applications (comme l'intégration Aether Office ou la GitHub App) peuvent exposer des outils supplémentaires au SLM Core via une interface standardisée (ex: une fonction Go/TS avec une description JSDoc/docstring et un schéma de paramètres).

- \`gh\`: Opérations GitHub (issues, PRs).
- \`package_manager\`: \`npm install\`, \`pnpm build\`, \`cargo test\`.
- \`api_client\`: Interface générique pour appeler des API internes au projet.

### Sécurité et Sandbox

Le Tooling System doit opérer dans un environnement de type **sandbox strict** :

- **Isolation du Répertoire** : Les opérations \`filesystem\` et \`bash\` sont obligatoirement limitées au répertoire de travail du projet en cours.
- **Liste Blanche Bash** : Les commandes \`bash\` sont filtrées pour interdire explicitement les commandes destructrices ou sortant du périmètre (ex: \`rm -rf /\`, \`curl sensitive_external_api\`, accès aux variables d'environnement non nécessaires).
- **Auditabilité** : Chaque appel d'outil est logué dans la session à des fins d'audit, supportant le principe de Contrôle Humain.

---

## 7. Auto-Amélioration Contrôlée

Le système vise à améliorer son propre comportement (prompts de raisonnement, utilisation des outils) en apprenant de ses erreurs, mais toujours sous contrôle humain.

### Observation et Analyse d’Échecs

Le SLM-RT surveille les événements qui indiquent une faiblesse du raisonnement :

- Échec de la boucle de vérification (section 5) après un nombre maximal d'itérations.
- Code d'erreur non-zéro d'une commande \`bash\`.
- Création d'un artefact non conforme (ex: un commit qui ne passe pas le linter après une tâche \`fix\`).

Lorsqu'un échec est détecté, l'ensemble du contexte (Plan initial, Observations, Erreurs, Historique du Modèle) est stocké.

### Propositions d’Amélioration

Le SLM-RT peut déclencher une tâche d'auto-analyse post-mortem où le SLM-Model est invité à :

1.  Identifier la cause racine de l'échec (ex: "Le Modèle a mal interprété le format de sortie de l'outil \`glob\`").
2.  Générer une correction : soit une mise à jour du _system prompt_ pour cette classe de tâches, soit une modification proposée du code source interne du runtime.

### Validation Humaine (Criticalité)

**Aucune auto-modification du code ou des prompts internes n'est appliquée automatiquement en production.**
Les propositions d'amélioration sont sérialisées et transmises à l'utilisateur ou à la communauté de mainteneurs sous forme de _patch_ ou d'une Pull Request interne/externe. Cette étape assure la stabilité et maintient le développeur dans la boucle de contrôle qualité.

---

## 8. Intégration GitHub (GitHub App)

L'intégration GitHub permet au SLM d'opérer directement sur les dépôts, agissant comme un coéquipier capable de soumettre des contributions.

### Lecture des Dépôts et Contexte

La GitHub App fournit les identifiants d'API au Tooling System. Le SLM peut alors :

- Lire les fichiers de dépôts privés/publics (pour la RAG).
- Consulter les _issues_ et les _Pull Requests_ (pour le contexte et la planification des tâches).
- Utiliser les _webhooks_ pour être notifié des événements pertinents (nouveau commentaire, fermeture de PR).

### Génération de Pull Request

C'est la conclusion d'une tâche de codage réussie :

1.  Le SLM-RT exécute \`git checkout -b <new_branch>\`.
2.  Les modifications de fichiers sont appliquées via l'outil \`edit\`/\`write\`.
3.  Le SLM-RT exécute \`git add .\` puis \`git commit -m "..."\`.
4.  L'outil \`gh\` est utilisé pour \`gh pr create\` (via l'API ou le binaire \`gh\` si disponible et configuré).

### Limites et Garde-fous

- **Jamais de Merge/Approbation** : Le SLM ne doit jamais avoir les permissions de fusionner ou d'approuver ses propres Pull Requests.
- **Pas de Force Push** : Les opérations Git sont limitées aux commandes non-destructrices.
- **Scope Limité** : L'App ne demande que le strict minimum de permissions (lecture du code, écriture des PRs) pour minimiser la surface d'attaque en cas de compromission du sandbox.

---

## 9. Déploiement & Distribution

L'architecture est optimisée pour un déploiement local et persistant.

### Docker

Le conteneur Docker est le format de distribution par défaut, fournissant un environnement Linux stable et isolé. L'image est construite pour être minimaliste et inclure uniquement le SLM-RT et les dépendances nécessaires (Rust, Python, Go, Node.js pour l'exécution d'outils internes/externes).

### Auto-Hébergement et Persistance

La conception "Local-First" nécessite de persister l'état en dehors du conteneur éphémère. Les mappings de volumes requis sont :

| Volume               | Contenu                                                                           | Rôle                           |
| :------------------- | :-------------------------------------------------------------------------------- | :----------------------------- |
| \`/root/slm/config\` | Fichiers de configuration, clés d'API, SLM System Prompts.                        | Configuration et identifiants. |
| \`/root/slm/models\` | Poids des modèles de langage (LLM/SLM) locaux.                                    | Inférence locale.              |
| \`/root/slm/data\`   | Base de données vectorielle (Mémoire Longue), logs d'erreurs d'auto-amélioration. | Persistance cognitive.         |
| \`/root/workspace\`  | Le répertoire de travail actuel (monté depuis le système hôte) où le SLM opère.   | Sandbox du projet.             |

Ce modèle assure que les capacités cognitives (mémoire) survivent aux mises à jour du conteneur.

---

## 10. Choix Techniques et Limites

Des choix architecturaux délibérés ont été faits pour garantir la sécurité et l'alignement avec la philosophie OSS/Local-First.

### Ce que le Système Fait Volontairement

- **Priorité à l'Exécution Déterministe** : Maximiser la logique dans le SLM-RT (code classique, testable) et minimiser la dépendance à la créativité non contrôlable du Modèle.
- **Focus Métier** : Se concentrer sur les outils et les tâches de développement (Git, Filesystem, CLI).
- **Utilisation de Modèles Légers** : L'architecture est conçue pour fonctionner avec des Small Language Models (SLM) ou des modèles open-source quantifiés, ce qui est compatible avec le _Local-First_ sur du matériel standard (ex: modèles 7B ou 13B).

### Ce qu’il ne Fait PAS Volontairement

- **Pas d'Interaction UI/UX Avancée** : Le SLM est un moteur en arrière-plan et non une application de bureau interactive. L'interaction est principalement via CLI ou API.
- **Pas de Tâches Généralistes** : Le système refuse d'exécuter des requêtes non liées à l'ingénierie logicielle (ex: gestion d'email, réservation de vol).
- **Pas d'Accès Réseau Non-Justifié** : Le réseau est utilisé uniquement pour les appels Git/Registry/API explicitement autorisés. Pas d'accès web généralisé (sauf si un outil de \`webfetch\` est explicitement fourni par le Runtime et restreint).
- **Pas de Téléchargement Automatique de Dépendances Binaires** : Les modèles et dépendances critiques doivent être pré-téléchargés ou montés via volume.

### Raisons de Ces Choix

Ces limites sont mises en place pour :

- **Sécurité** : Réduire le risque d'exécution arbitraire de code ou d'exfiltration de données.
- **Maintenabilité** : Simplifier le périmètre du Core et faciliter la vérification du comportement.
- **Conformité Local-First** : Éviter les dépendances cloud et garantir la portabilité.

---

## 11. Évolutivité et Futur

L'architecture est conçue pour permettre une évolution continue sans nécessiter une refonte du SLM Core.

### Évolution par Découplage

L'architecture modulaire permet :

- **Ajout de Nouveaux Modèles** : Le SLM-Model est un composant de service. Il suffit d'implémenter l'interface d'inférence (ex: via ONNX Runtime, GGML/GGUF, ou un serveur d'inférence local) pour supporter de nouveaux modèles. Le reste du pipeline (raisonnement) reste inchangé.
- **Amélioration du Raisonnement** : Les avancées en planification (CoT, Tree of Thought) sont intégrées uniquement dans le SLM-RT, permettant une mise à jour rapide de l'intelligence stratégique sans dépendre d'un nouveau modèle.

### Ajout de Nouveaux Outils

L'ajout de nouvelles capacités est géré via un système de _plugins_ ou d'implémentations d'interface :

- Chaque nouvel outil est une fonction avec un schéma d'entrée/sortie et une description sémantique claire.
- Le SLM-Model utilise ces descriptions pour générer le plan (étape 3 du pipeline).
- Les extensions communautaires peuvent être facilement intégrées en tant que nouveaux outils dans le Tooling Sandbox, sous réserve de respecter les contraintes de sécurité.

### Extensions Communautaires

La communauté est encouragée à développer :

- Des **Runtimes Alternatifs** : Interfaces (ex: un _plugin_ pour VS Code, une App pour un IDE spécifique).
- Des **Tooling Packs** : Collections d'outils spécifiques à un langage ou un framework (ex: outils pour interagir avec le \`kubectl\` ou un système de _build_ spécifique). Ces packs étendent les capacités sans toucher au Core.
