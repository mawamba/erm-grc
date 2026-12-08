# Plan des lots et prompts agents — Plateforme SaaS ERM / GRC (V1)

## Mode d'emploi

1. Placer `CLAUDE.md` à la racine du dépôt et ce fichier dans `docs/PLAN_LOTS_AGENTS.md`.
2. Convertir les 3 PDF en Markdown dans `docs/` (voir lot 0).
3. Pour chaque lot : une branche, un agent **Développeur** (prompt du lot), puis un agent **Relecteur** (prompt générique en fin de document), puis votre validation avant fusion.
4. Ne démarrer un lot que lorsque ses dépendances sont fusionnées sur `main`.

```
Lot 0 (cadrage) → Lot 1 (squelette) → Lot 2 (tenant + sécurité)
   → Lot 3 (organisation/processus) ─┐
   → Lot 4 (échelles/matrices/score/appétence) ─┤
                                     → Lot 5 (risques + workflow)
                                     → Lot 6 (contrôles + actions)
                                     → Lot 7 (cartographie + dashboards)
                                     → Lot 8 (notifications + exports)
                                     → Lot 9 (campagnes + snapshots)
                                     → Lot 10 (durcissement + déploiement)
```

---

## Décisions à prendre AVANT le lot 0 (à me confirmer ou corriger)

| # | Sujet | Proposition par défaut |
|---|---|---|
| D1 | Périmètre V1 | Phase 1 (socle ERM) uniquement |
| D2 | Cycle de vie du risque | Version du cahier des charges (§14), avec « Acceptation » comme décision de traitement possible, bloquée si risque > capacité |
| D3 | Capacité (Capacité > Tolérance > Appétence) | Retenue (spécifications fonctionnelles, règle R-003) |
| D4 | Hiérarchie organisationnelle | Configurable, niveau « Site » inclus |
| D5 | MFA | Configurable par tenant, **obligatoire** pour administrateurs et opérations privilégiées |
| D6 | Agrégation des scénarios | Reportée après V1 ; V1 = simulation par scénario isolé, sans agrégation |
| D7 | Classification par défaut | 1–4 Faible, 5–9 Modéré, 10–14 Élevé, 15–19 Très élevé, 20–25 Critique (configurable) |
| D8 | Fournisseur cloud | À choisir avant le lot 10 (voir lot 10) |
| D9 | Langues | Français + anglais |

---

## Lot 0 — Cadrage et conception (documents, pas de code applicatif)

**Objectif** : produire ce dont les agents ont besoin pour coder sans deviner.

**Livrables**
- Dépôt Git initialisé, arborescence `backend/ frontend/ infra/ docs/`.
- Les 3 PDF convertis en Markdown (`docs/01…`, `02…`, `03…`), tableaux compris.
- `docs/decisions/ADR-0001…` pour chaque décision D1 à D9.
- MCD, MLD et MPD (PostgreSQL) du périmètre V1, avec dictionnaire de données.
- Matrice rôles/permissions (rôle × action × périmètre).
- Workflows détaillés : risque et action (états, transitions, qui peut agir, règles SoD).
- Règles de calcul : score, classification, appétence/tolérance/capacité, escalade.

**Prompt agent**
```
Lis CLAUDE.md et les trois documents de docs/. Tu fais le lot 0 : conception uniquement, aucun code applicatif.
1. Liste les contradictions et ambiguïtés entre les trois documents. Pour chacune, propose une décision et écris-la en ADR (docs/decisions/), en appliquant les décisions D1 à D9 de docs/PLAN_LOTS_AGENTS.md.
2. Produis le MCD (diagramme Mermaid), le MLD et le MPD PostgreSQL pour le périmètre V1 (entités de la phase 1 uniquement), avec clés, contraintes, index, colonnes d'audit, tenant_id, stratégie de versioning des évaluations, échelles, matrices et politiques d'appétence.
3. Produis la matrice rôles/permissions et les workflows risque et action sous forme de tables d'états/transitions.
4. Décris précisément les règles de calcul (score, classification, position vs appétence/tolérance/capacité, règles R-001 à R-005).
Ne code rien. Termine par la liste des questions qui restent ouvertes pour moi.
```

**Critères d'acceptation** : aucune entité hors périmètre V1 ; chaque règle métier du cahier des charges est reliée à une table, un workflow ou une règle de calcul ; questions ouvertes tranchées par vous.

---

## Lot 1 — Squelette technique et CI

**Dépend de** : lot 0.

**Livrables** : monorepo, backend Spring Boot (module vide + health), frontend Vite/React/TS, `docker-compose` (PostgreSQL, Keycloak, MinIO, MailHog), Flyway initialisé, génération OpenAPI, pipeline CI (build, tests, lint, scan de secrets, SCA), i18n frontend, `README` de démarrage.

**Prompt agent**
```
Lis CLAUDE.md et le lot 1 de docs/PLAN_LOTS_AGENTS.md. Mets en place le squelette du projet :
- backend Spring Boot 3 / Java 21 / Maven avec la structure modulaire de CLAUDE.md, endpoints health/readiness, Flyway, springdoc-openapi, logs JSON avec correlation-id, gestion d'erreurs Problem Details ;
- frontend React + TypeScript + Vite avec i18n (fr/en), routing, client API généré depuis OpenAPI ;
- infra/docker-compose.yml : PostgreSQL, Keycloak, MinIO, MailHog ;
- CI (GitHub Actions ou équivalent) : build, tests, lint, détection de secrets, analyse des dépendances.
Rien de métier. Vérifie que `docker compose up` puis `./mvnw verify` et `npm test` fonctionnent sur une machine vierge, et documente-le dans README.md.
```

**Critères d'acceptation** : démarrage local en une commande ; CI verte ; aucune donnée sensible commitée.

---

## Lot 2 — Multi-tenant, identité, autorisations, audit

**Dépend de** : lot 1. **C'est le lot le plus critique : à faire relire avec le plus grand soin.**

**Livrables** : entité tenant (états TRIAL/ACTIVE/SUSPENDED/CLOSED/ARCHIVED), `TenantContext`, RLS PostgreSQL sur toutes les tables tenant-aware, authentification OIDC, MFA configurable, utilisateurs/rôles/permissions en base, périmètres d'accès, délégations temporaires avec expiration automatique, journal d'audit append-only, journal des connexions.

**Prompt agent**
```
Lis CLAUDE.md, docs/ (MPD, matrice rôles/permissions) et le lot 2 de docs/PLAN_LOTS_AGENTS.md. Implémente :
1. Tenants et TenantContext résolu depuis le jeton authentifié ; RLS PostgreSQL sur toutes les tables tenant-aware ; mécanisme qui empêche d'oublier tenant_id sur une nouvelle table (test d'architecture ou test SQL).
2. Authentification OAuth2/OIDC (Keycloak en dev), MFA configurable par tenant, obligatoire pour les opérations privilégiées.
3. Utilisateurs, rôles, permissions granulaires et périmètres (tenant, entité, direction, service, processus, activité) stockés en base ; moteur d'autorisation RBAC + périmètre + SoD.
4. Délégations avec dates, motif, traçabilité et expiration automatique.
5. Audit trail append-only (utilisateur, tenant, objet, action, ancienne/nouvelle valeur, motif, date, IP) et journal des connexions/échecs.
Tests obligatoires : isolation inter-tenant (lecture, écriture, export, IDOR), tentative de contournement du TenantContext, élévation de privilèges, expiration de délégation, SoD.
```

**Critères d'acceptation** : tests d'isolation inter-tenant verts ; impossible de lire les données d'un autre tenant même avec un identifiant valide ; audit complet des opérations sensibles.

---

## Lot 3 — Organisation et processus

**Dépend de** : lot 2.

**Livrables** : hiérarchie organisationnelle configurable (Organisation → Entité → Direction → Département → Service/Unité → Site), processus → sous-processus → activité → sous-activité, type (management/réalisation/support), finalité, pilote/copilote, versioning, activation/désactivation sans perte d'historique, écrans d'administration.

**Prompt agent**
```
Lis CLAUDE.md, le MPD et le lot 3 de docs/PLAN_LOTS_AGENTS.md. Implémente les modules organization et process : API REST, use cases, migrations, écrans React d'administration (arbres navigables, formulaires), i18n fr/en.
Règles : un processus actif a un pilote ; une activité active appartient à un processus actif ; désactivation logique avec conservation de l'historique ; versioning des processus ; filtrage par périmètre de l'utilisateur ; audit des modifications.
Tests : règles métier, autorisations par périmètre, isolation inter-tenant, e2e Playwright de création d'un processus et de ses activités.
```

**Critères d'acceptation** : création d'une organisation, d'un processus et d'activités ; un utilisateur hors périmètre ne voit rien.

---

## Lot 4 — Échelles, matrices, moteur de score, appétence/tolérance/capacité

**Dépend de** : lot 2.

**Livrables** : échelles de probabilité et gravité configurables (définitions, critères, exemples, justification, critères multidimensionnels), matrices 3×3/4×4/5×5 et autres, seuils de classification, versioning et validation par le Top Management, moteur de score configurable (défaut Gravité × Probabilité), politiques d'appétit/tolérance/capacité par catégorie, versionnées, règle « politique applicable à la date de l'évaluation ».

**Prompt agent**
```
Lis CLAUDE.md, docs/ (règles de calcul) et le lot 4 de docs/PLAN_LOTS_AGENTS.md. Implémente :
- échelles, matrices, seuils de classification, versionnés, avec workflow de validation par le Top Management ;
- un moteur de calcul de score configurable (formule par défaut Gravité × Probabilité, autres méthodes ajoutables sans modifier le code d'orchestration) ;
- politiques d'appétence, tolérance et capacité (ordre Capacité > Tolérance > Appétence) par catégorie de risque, versionnées, avec recherche de la politique applicable à une date donnée ;
- fonction pure `positionner(score, politique)` renvoyant : dans l'appétence / entre appétence et tolérance / au-dessus de la tolérance / au-dessus de la capacité.
Tests unitaires exhaustifs de la matrice par défaut (1–25 → classes), des bornes de seuils, du versioning et de la politique applicable à une date passée.
```

**Critères d'acceptation** : le score et la classification sont corrects sur tous les cas limites ; une échelle validée ne peut plus être modifiée (nouvelle version obligatoire).

---

## Lot 5 — Registre des risques, évaluations, workflow de validation

**Dépend de** : lots 3 et 4.

**Livrables** : risque (identité permanente) avec tous les attributs du cahier des charges (code, événement redouté, causes/conséquences multiples, catégorie, processus/activité, propriétaire, statut, confidentialité, pièces jointes), évaluations inhérentes versionnées et immuables après validation, workflow configurable (brouillon → évaluation → validation Pilote/Copilote → Risk Manager → Directeur des Risques), commandes métier avec idempotence, règle R-004, historique des validations/rejets, bibliothèques de causes/conséquences.

**Prompt agent**
```
Lis CLAUDE.md, le MPD, les workflows et le lot 5 de docs/PLAN_LOTS_AGENTS.md. Implémente le module risk :
- registre : RISK (permanent) et RISK_EVALUATION (versionné) ; code RSK-AAAA-NNNNNN unique par tenant ;
- commandes explicites CreateRisk, SubmitRisk, ValidateRisk, RejectRisk, EvaluateRisk, ReassessRisk avec Idempotency-Key ;
- moteur de workflow minimal configurable par tenant (états, transitions, rôles autorisés), SoD appliquée (créateur ≠ validateur final) ;
- une évaluation validée est immuable ; toute correction crée une nouvelle version ;
- règle R-004 : un risque actif sans propriétaire ne peut pas être validé ;
- causes/conséquences multiples, pièces jointes (S3, antivirus simulé en dev, hash SHA-256), recherche plein texte PostgreSQL ;
- écrans React : registre filtrable, fiche risque, formulaire d'évaluation, stepper de workflow, timeline d'historique.
Tests : transitions valides/invalides, SoD, immutabilité, idempotence, isolation inter-tenant, périmètres, e2e du cycle complet.
```

**Critères d'acceptation** : création → évaluation → validations successives → historique conservé ; rejet et nouvelle version ; aucun écrasement possible.

---

## Lot 6 — Contrôles et plans d'actions

**Dépend de** : lot 5.

**Livrables** : référentiel de contrôles réutilisables (type, nature, fréquence, responsable, preuve attendue), relation risque ↔ contrôle multiple, évaluation de conception/effectivité/efficacité, évaluation résiduelle, plans d'actions (responsable, priorité, échéance, budget, avancement, historique des changements), validation d'effectivité par le Pilote et d'efficacité par le Risk Manager, décision de traitement, règles R-001, R-002 (V1 : alerte + action + réévaluation) et R-005, réévaluation après action.

**Prompt agent**
```
Lis CLAUDE.md, docs/ et le lot 6 de docs/PLAN_LOTS_AGENTS.md. Implémente les modules control et action :
- contrôles mutualisables liés à plusieurs risques, avec preuves versionnées ;
- évaluation séparée de la conception, de l'effectivité et de l'efficacité ;
- calcul du risque résiduel à partir de l'évaluation des contrôles selon le moteur du lot 4 ;
- décision de traitement (accepter, réduire, transférer, éviter) ; acceptation bloquée si risque > capacité (R-003) ; traitement et escalade obligatoires si > tolérance (R-001) ;
- plans d'actions avec workflow : création → affectation → en cours → soumise → effectivité (Pilote) → efficacité (Risk Manager) → clôture ou réouverture ; une action terminée n'est pas automatiquement clôturée ; SoD : le propriétaire de l'action ne valide pas l'effectivité ;
- historique des changements d'échéance, responsable et statut ;
- R-005 : contrôle inefficace → action corrective + réévaluation.
Tests : chaque règle R-xxx, SoD, immutabilité des évaluations validées, isolation inter-tenant, e2e.
```

**Critères d'acceptation** : distinction effectivité/efficacité démontrée avec deux acteurs différents ; réévaluation après action.

---

## Lot 7 — Cartographie et tableaux de bord

**Dépend de** : lots 5 et 6.

**Livrables** : cartographie inhérente, résiduelle et comparative sur matrice configurable ; filtres (direction, processus, catégorie, site, niveau) ; drill-down matrice → liste → risque ; migration des risques ; repérage des risques hors appétence/tolérance ; tableaux de bord par rôle (DG, Directeur des Risques, Risk Manager, Pilote, Opérationnel) ; agrégats via requêtes optimisées ou vues matérialisées.

**Prompt agent**
```
Lis CLAUDE.md et le lot 7 de docs/PLAN_LOTS_AGENTS.md. Implémente la cartographie et les tableaux de bord :
- endpoints d'agrégation (comptage par cellule de matrice, par niveau, par catégorie, par périmètre) respectant strictement les droits et le périmètre de l'utilisateur ;
- vues frontend : matrice interactive (inhérent / résiduel / comparaison), flèches de migration, drill-down, filtres dynamiques, mise en évidence des dépassements d'appétence et de tolérance ;
- tableaux de bord par rôle avec widgets configurables simples.
Contraintes : tableau de bord < 3 s sur un jeu de données de test de 10 000 risques (génère-le), accessibilité WCAG 2.2 AA (la matrice ne doit pas reposer sur la couleur seule), i18n.
Tests : exactitude des agrégats, droits/périmètre, performance, isolation inter-tenant.
```

---

## Lot 8 — Notifications et exports

**Dépend de** : lots 5 et 6.

**Livrables** : notifications in-app et email (validation demandée, nouveau risque, échéance proche, retard, dépassement d'appétit/tolérance, réévaluation), déduplication, scheduler de rappels, rapports standard (registre, cartographie, risques hors tolérance, actions en retard, évolution), exports PDF/Excel/CSV asynchrones, journalisation des exports sensibles, contrôle des droits à l'export.

**Prompt agent**
```
Lis CLAUDE.md et le lot 8 de docs/PLAN_LOTS_AGENTS.md. Implémente :
- notifications in-app + email (MailHog en dev) pilotées par les événements via Transactional Outbox, avec déduplication et préférences utilisateur ;
- scheduler pour rappels d'échéance et actions en retard (idempotent) ;
- rapports standard et exports PDF/Excel/CSV générés de façon asynchrone, stockés sur S3, téléchargeables selon les droits ;
- journalisation de chaque export sensible dans l'audit.
Tests : idempotence du scheduler, déduplication, droits d'export, absence de fuite inter-tenant dans les fichiers générés.
```

---

## Lot 9 — Campagnes et snapshots

**Dépend de** : lots 5 à 8.

**Livrables** : campagnes (périmètre, méthodologie, dates, processus/activités concernés, évaluateurs/validateurs, relances), tableau de progression, blocage de clôture si éléments obligatoires non traités, snapshot officiel immuable, échelle/matrice figées par campagne.

**Prompt agent**
```
Lis CLAUDE.md et le lot 9 de docs/PLAN_LOTS_AGENTS.md. Implémente le module campagne : cycle préparation → configuration → lancement → évaluation → validation → consolidation → snapshot officiel → clôture → archivage.
- une évaluation d'une campagne utilise l'échelle et la matrice de cette campagne ;
- relances automatiques et tableau de progression ;
- clôture bloquée tant que des éléments obligatoires ne sont pas traités ;
- snapshot officiel immuable (les cartographies historiques doivent rester identiques même si les référentiels changent ensuite).
Tests : blocage de clôture, immutabilité du snapshot, cohérence historique après changement de politique d'appétit, isolation inter-tenant.
```

---

## Lot 10 — Durcissement, recette et mise en ligne

**Dépend de** : tous les lots.

**Décisions préalables (humaines)** : hébergeur et région (selon localisation des clients, coûts, souveraineté des données), nom de domaine, RPO/RTO visés, politique de conservation des données, fournisseur d'email transactionnel.

**Livrables** : environnements staging et production séparés, HTTPS/TLS, gestion des secrets, sauvegardes chiffrées avec restauration testée, supervision (logs, métriques, alertes), pipeline de déploiement, tests de sécurité (OWASP, inter-tenant, DAST), tests de performance, recette complète, documentation (installation, exploitation, guide administrateur, guide utilisateur).

**Prompt agent**
```
Lis CLAUDE.md et le lot 10 de docs/PLAN_LOTS_AGENTS.md. Prépare la mise en production sur [HÉBERGEUR CHOISI] :
1. Infrastructure as code (ou scripts documentés) pour staging et production : base PostgreSQL managée avec sauvegardes/PITR, stockage objet, conteneurs, reverse proxy/WAF, TLS, secrets managés.
2. Pipeline de déploiement staging → production avec migrations Flyway, rollback documenté.
3. Observabilité : logs JSON, métriques, health/readiness, alertes sur erreurs, latence et échecs de sauvegarde.
4. Sécurité : en-têtes HTTP, rate limiting, CORS strict, scan de dépendances et d'images, DAST contre staging, revue du checklist OWASP Top 10, test d'évasion inter-tenant automatisé.
5. Procédure de sauvegarde/restauration et test réel de restauration, avec temps mesuré.
6. Tests de charge sur les cibles : lecture < 500 ms, recherche < 1 s, validation < 2 s, dashboard < 3 s.
7. Documentation d'exploitation et plan de recette final couvrant la liste du cahier des charges (§35) et des spécifications fonctionnelles (§16), avec un état pour chaque critère.
Ne déploie en production qu'après mon accord explicite.
```

**Critères d'acceptation** : tous les critères de recette du cahier des charges (§35) et des spécifications fonctionnelles (§16) cochés avec preuve ; restauration testée ; test de sécurité inter-tenant vert sur staging.

---

## Prompt générique — agent Relecteur (à lancer après chaque lot)

```
Tu es relecteur indépendant. Tu n'as pas écrit ce code. Lis CLAUDE.md, le lot [N] de docs/PLAN_LOTS_AGENTS.md et le diff de la branche feat/lot-[N]-….
Vérifie, avec preuves (fichier:ligne) :
1. Isolation des tenants : tenant_id + RLS sur chaque nouvelle table ; aucun accès contournant le TenantContext ; IDOR impossible.
2. Autorisations : permissions et périmètre vérifiés côté backend sur chaque endpoint ; SoD respectée.
3. Immutabilité et historique : aucune modification ni suppression physique de données validées.
4. Audit : chaque opération sensible est tracée avec ancienne/nouvelle valeur.
5. Règles métier du lot conformes à docs/ ; écarts listés.
6. Tests : pertinents, non désactivés, couvrant les cas négatifs ; exécute-les.
7. Sécurité : secrets, injections, XSS, upload, validation des entrées.
8. Qualité : respect de l'architecture modulaire, DTO ≠ entités JPA, i18n, accessibilité.
Rends un rapport classé Bloquant / Important / Mineur avec corrections proposées. Ne modifie pas le code.
```

## Rôle de la personne qui pilote (vous)

- Trancher les décisions D1 à D9 et les questions ouvertes du lot 0.
- Valider le MPD et la matrice de permissions avant le lot 2 : une erreur ici coûte cher plus tard.
- Relire le rapport du Relecteur et décider de la fusion de chaque lot.
- Faire valider les définitions des échelles et les seuils d'escalade par un référent métier risques.
- Choisir l'hébergeur et autoriser la mise en production.
