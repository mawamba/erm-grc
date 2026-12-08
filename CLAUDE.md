# CLAUDE.md — Plateforme SaaS ERM / GRC

Ce fichier est lu par chaque agent au démarrage. Il fixe le contexte, la stack, les conventions et les règles non négociables. En cas de doute, ne pas improviser : consulter `docs/` ou poser la question.

## 1. Contexte

Plateforme SaaS multi-tenant de gestion des risques (ERM/GRC) : registre des risques, évaluations inhérentes/résiduelles versionnées, contrôles, plans d'actions, appétence/tolérance/capacité, campagnes, cartographie, KRI, workflows configurables.

**Périmètre de la V1 = Phase 1 uniquement (socle ERM).** Audit, incidents, conformité, tiers, continuité, actifs, gouvernance, stratégie, low-code complet et marketplace sont HORS périmètre V1. Ne pas les implémenter, ne pas créer de tables pour eux, mais ne pas bloquer leur ajout futur.

Documents de référence (dans `docs/`) :
- `docs/01-cahier-des-charges.md`
- `docs/02-specifications-fonctionnelles.md`
- `docs/03-specifications-techniques.md`
- `docs/decisions/` : décisions d'architecture (ADR). Une décision ADR l'emporte sur les PDF d'origine en cas de contradiction.

## 2. Stack (V1)

| Couche | Choix |
|---|---|
| Frontend | React + TypeScript + Vite, i18n (fr par défaut, en prévu) |
| Backend | Java 21 + Spring Boot 3.x, Maven |
| API | REST `/api/v1/`, JSON UTF-8, OpenAPI 3.x |
| Persistance | Spring Data JPA/Hibernate, PostgreSQL, Flyway |
| Multi-tenant | PostgreSQL partagé + `tenant_id` + Row-Level Security |
| Auth | OAuth2/OIDC (Keycloak en dev), MFA configurable |
| Fichiers | S3-compatible (MinIO en dev) |
| Recherche | PostgreSQL FTS (pas d'OpenSearch en V1) |
| Async | Scheduler + file en base (Outbox) ; RabbitMQ seulement si nécessaire |
| Tests | JUnit 5, Mockito, Testcontainers, Playwright |
| Déploiement | Docker (Kubernetes-ready, mais Kubernetes non requis en V1) |

## 3. Structure du dépôt

```
/backend      Spring Boot, monolithe modulaire
/frontend     React + TypeScript
/infra        docker-compose, scripts de déploiement, CI
/docs         spécifications, ADR, MCD/MLD/MPD
```

Backend : un package par module (`security`, `tenant`, `identity`, `organization`, `process`, `risk`, `control`, `action`, `indicator`, `scenario`, `document`, `workflow`, `notification`, `reporting`, `audit`). Dans chaque module : `api` → `application` → `domain` → `infrastructure`. Un module n'accède aux autres que par leurs interfaces publiques ou par événements, jamais par leurs entités ou repositories.

## 4. Règles NON NÉGOCIABLES

1. **Isolation des tenants.** Toute table métier porte `tenant_id` NOT NULL, avec une politique RLS. Toute requête s'exécute avec un `TenantContext` résolu depuis l'identité authentifiée, jamais depuis un paramètre fourni par le client. Aucun accès, lecture, modification ni export inter-tenant.
2. **Le backend est l'autorité de sécurité.** Aucune règle de droits uniquement côté frontend.
3. **Aucune modification silencieuse des données validées.** Une évaluation validée est immuable ; toute correction crée une nouvelle version.
4. **Pas de suppression physique** des objets métier critiques : suppression logique/archivage.
5. **Traçabilité.** Toute opération sensible écrit une entrée d'audit (utilisateur, tenant, objet, action, ancienne/nouvelle valeur, motif, date, IP/session). L'audit est append-only.
6. **Séparation des tâches (SoD).** Créateur ≠ validateur final ; propriétaire d'action ≠ validateur d'effectivité ; administrateur technique ≠ approbateur métier. Effectivité validée par le Pilote ; efficacité validée par le Risk Manager.
7. **Les simulations n'écrivent jamais dans les données de production.**
8. **Aucun secret** (clé, mot de passe, token) dans le code, les images Docker, les tests ou les logs.
9. **PostgreSQL est la source de vérité.** Redis/cache ne sont jamais autoritatifs.
10. **Rôles, permissions, échelles, matrices, seuils et workflows sont stockés en base et configurables**, jamais codés en dur. Pas de SQL ou code arbitraire dans les règles configurables.

## 5. Conventions

**Base de données** : snake_case, tables au singulier, clé technique UUID, code métier lisible (ex. `RSK-2026-000001`, unique par tenant), colonnes `created_at/by`, `updated_at/by`, index sur `tenant_id`, codes, statuts, FK, propriétaires, dates. Toute évolution passe par une migration Flyway ; ne jamais modifier une migration déjà appliquée.

**Backend** :
- Controllers minces ; orchestration dans les use cases ; règles métier dans le domaine.
- DTO séparés des entités JPA. Ne jamais exposer une entité JPA.
- Opérations sensibles exposées comme commandes métier explicites (`CreateRisk`, `SubmitRisk`, `ValidateRisk`, `RejectRisk`, `EvaluateRisk`, `ReassessRisk`, `AcceptRisk`, `CloseRisk`), avec en-tête `Idempotency-Key`.
- Événements métier via Transactional Outbox.
- Pagination, filtrage et tri sur toutes les listes ; erreurs au format Problem Details (RFC 7807) ; `correlation-id` propagé.
- Les calculs de score passent par le moteur configurable ; formule par défaut Gravité × Probabilité.

**Frontend** :
- Aucun texte en dur : tout passe par l'i18n (fr + en).
- Accessibilité WCAG 2.2 AA visée. Responsive/PWA.
- Les appels API utilisent un client généré depuis OpenAPI.

**Git** : une branche par lot (`feat/lot-XX-nom`), commits atomiques, messages à l'impératif, PR avec description et liste de critères de recette couverts. Jamais de push direct sur `main`.

## 6. Définition de « terminé » (pour chaque lot)

- [ ] Code + migrations Flyway reproductibles sur base vide.
- [ ] Tests unitaires et d'intégration (Testcontainers) verts.
- [ ] Tests d'isolation inter-tenant et d'autorisation (IDOR, périmètre, SoD) pour tout nouvel endpoint.
- [ ] OpenAPI à jour.
- [ ] Audit trail vérifié pour les opérations sensibles.
- [ ] Textes i18n (fr/en) ajoutés.
- [ ] Documentation du lot mise à jour dans `docs/`.
- [ ] Lint/format et build CI verts, aucun secret détecté.
- [ ] Critères de recette du lot (voir `docs/PLAN_LOTS_AGENTS.md`) démontrés.

## 7. Commandes (à ajuster dès le lot 1)

```
backend  : ./mvnw verify            # build + tests
backend  : ./mvnw spring-boot:run
frontend : npm ci && npm run dev
frontend : npm run lint && npm test
tout     : docker compose -f infra/docker-compose.yml up
```

## 8. Comportement attendu de l'agent

- Lire ce fichier et le lot assigné avant d'écrire du code ; reformuler brièvement le plan avant de commencer.
- Travailler uniquement dans le périmètre du lot. Signaler tout hors-périmètre au lieu de le faire.
- Si une spécification est ambiguë ou contradictoire, **s'arrêter et poser la question** ; ne pas inventer une règle métier. Consigner la réponse dans un ADR.
- Ne jamais désactiver un test, une règle RLS ou un contrôle de sécurité pour « faire passer » le build.
- Terminer chaque lot par un compte rendu : ce qui est fait, ce qui reste, hypothèses prises, risques.
