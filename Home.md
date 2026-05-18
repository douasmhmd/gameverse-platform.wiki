# GameVerse Academy - Documentation Projet

## 📋 Table des Matières
- [Présentation du Projet](#présentation-du-projet)
- [Objectifs](#objectifs)
- [Exigences](#exigences)
- [Gestion des Versions](#gestion-des-versions)
- [Organisation Scrum](#organisation-scrum)
- [Product Backlog](#product-backlog)
- [Planification des Sprints](#planification-des-sprints)
- [Releases](#releases)

---

## 🎮 Présentation du Projet

**GameVerse Academy** est une plateforme web développée en Jakarta EE qui permet la gestion de mods de jeux vidéo à travers une architecture n-tiers, avec authentification par rôles et opérations CRUD complètes.

### Contexte
Application web Java EE utilisant:
- **Backend**: Jakarta EE, Servlets, JSP
- **Architecture**: MVC n-tiers (Controller → Service → Repository → Model)
- **Base de données**: PostgreSQL
- **Serveur**: Tomcat embarqué
- **Build**: Maven
- **CI/CD**: GitHub Actions

### Vision
Créer une plateforme centralisée où:
- Les **utilisateurs** peuvent soumettre et télécharger des mods pour leurs jeux préférés
- Les **modérateurs** valident la qualité et la sécurité des mods soumis
- Les **administrateurs** gèrent le catalogue de jeux (clients) et supervisent la plateforme
- La communauté peut noter et commenter les mods

---

## 🎯 Objectifs

### Objectifs Business
1. Centraliser la distribution de mods de jeux vidéo
2. Garantir la qualité des mods via un système de modération
3. Faciliter la découverte de nouveaux mods par les joueurs
4. Créer une communauté active de créateurs et joueurs
5. Assurer la sécurité des fichiers téléchargeables

### Objectifs Techniques
1. Architecture n-tiers propre et maintenable (MVC)
2. Authentification sécurisée avec gestion de rôles (RBAC)
3. Pipeline CI/CD automatisé
4. Tests unitaires et d'intégration
5. Performance optimale (< 2s temps de chargement)
6. Upload de fichiers sécurisé

---

## 📝 Exigences

### Exigences Fonctionnelles

#### 🔐 Authentification et Gestion des Rôles
- **RF-001**: Inscription avec email/mot de passe
- **RF-002**: Connexion/déconnexion sécurisée
- **RF-003**: Gestion de 3 rôles: User, Moderator, Admin
- **RF-004**: Restriction d'accès basée sur les rôles
- **RF-005**: Réinitialisation du mot de passe

#### 🎮 Gestion des Clients (Jeux) - ADMIN
- **RF-006**: Ajouter un jeu au catalogue (nom, genre, plateforme, description, image)
- **RF-007**: Modifier les informations d'un jeu
- **RF-008**: Supprimer un jeu du catalogue
- **RF-009**: Lister tous les jeux disponibles
- **RF-010**: Rechercher et filtrer les jeux

#### 🔧 Gestion des Mods - USERS
- **RF-011**: Soumettre un mod (nom, description, version, fichier zip)
- **RF-012**: Associer un mod à un jeu spécifique
- **RF-013**: Lister les mods par jeu
- **RF-014**: Voir les détails d'un mod
- **RF-015**: Télécharger un mod approuvé
- **RF-016**: Modifier son propre mod (avant approbation)
- **RF-017**: Supprimer son propre mod

#### ✅ Modération - MODERATORS
- **RF-018**: Voir la liste des mods en attente de validation
- **RF-019**: Approuver un mod (passe en statut "published")
- **RF-020**: Rejeter un mod avec raison
- **RF-021**: Voir l'historique de modération
- **RF-022**: Notifier l'auteur de la décision

#### ⭐ Fonctionnalités Communautaires
- **RF-023**: Noter un mod (1-5 étoiles)
- **RF-024**: Commenter un mod
- **RF-025**: Voir les statistiques (téléchargements, notes)
- **RF-026**: Filtrer les mods par note, popularité, date

#### 👤 Profil Utilisateur
- **RF-027**: Voir son profil (mods soumis, téléchargements)
- **RF-028**: Modifier ses informations
- **RF-029**: Upload avatar

### Exigences Non Fonctionnelles

#### Performance
- **RNF-001**: Temps de réponse < 2 secondes
- **RNF-002**: Support de 100+ utilisateurs simultanés
- **RNF-003**: Upload de fichiers jusqu'à 50MB (mods)
- **RNF-004**: Download rapide avec reprise possible

#### Sécurité
- **RNF-005**: Hachage des mots de passe (BCrypt)
- **RNF-006**: Protection CSRF
- **RNF-007**: Validation des fichiers uploadés (scan antivirus)
- **RNF-008**: Validation des entrées utilisateur (XSS prevention)
- **RNF-009**: Gestion sécurisée des sessions
- **RNF-010**: Contrôle d'accès basé sur les rôles (RBAC)

#### Qualité du Code
- **RNF-011**: Couverture de tests > 70%
- **RNF-012**: Code review obligatoire
- **RNF-013**: Respect des conventions Java EE
- **RNF-014**: Documentation JavaDoc

#### Architecture
- **RNF-015**: Architecture n-tiers stricte (Controller/Service/Repository/Model)
- **RNF-016**: Séparation des responsabilités
- **RNF-017**: Injection de dépendances
- **RNF-018**: Gestion centralisée des exceptions

#### DevOps
- **RNF-019**: Pipeline CI/CD automatisé
- **RNF-020**: Build automatique sur chaque commit
- **RNF-021**: Tests automatiques
- **RNF-022**: Déploiement automatique

#### Compatibilité
- **RNF-023**: Navigateurs modernes (Chrome, Firefox, Safari, Edge)
- **RNF-024**: Responsive design (mobile, tablette, desktop)

---

## 🌿 Gestion des Versions et Branches Git

### Stratégie de Branching - Git Flow

```
main (production)
  │
  ├── develop (intégration)
  │     │
  │     ├── feature/authentication-roles
  │     ├── feature/client-crud
  │     ├── feature/mod-submission
  │     ├── feature/moderation-system
  │     ├── feature/community-features
  │     └── feature/admin-panel
  │
  └── hotfix/critical-bug (si nécessaire)
```

### Règles de Gestion

#### Branches Principales
- **`main`**: Code en production, toujours stable
- **`develop`**: Branche d'intégration, prochaine release

#### Branches de Fonctionnalités
- **Nomenclature**: `feature/nom-fonctionnalite`
- **Création**: Depuis `develop`
- **Merge**: Vers `develop` via Pull Request
- **Exemples**: 
  - `feature/authentication-roles`
  - `feature/client-crud`
  - `feature/mod-submission`
  - `feature/moderation-system`

#### Branches de Hotfix
- **Nomenclature**: `hotfix/description-bug`
- **Création**: Depuis `main`
- **Merge**: Vers `main` ET `develop`

### Workflow de Développement

1. **Créer une branche feature**
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/client-crud
   ```

2. **Développer et commiter**
   ```bash
   git add .
   git commit -m "feat(client): add CRUD operations for game management"
   git push origin feature/client-crud
   ```

3. **Pull Request vers develop**
   - Code review obligatoire par l'autre membre
   - Tests CI/CD passent
   - Merge après validation

4. **Release**
   ```bash
   git checkout main
   git merge develop
   git tag -a v1.0.0 -m "Release 1.0.0 - MVP"
   git push origin main --tags
   ```

### Convention de Commits

Format: `type(scope): message`

**Types**:
- `feat`: Nouvelle fonctionnalité
- `fix`: Correction de bug
- `refactor`: Refactoring sans changement fonctionnel
- `test`: Ajout/modification de tests
- `docs`: Documentation
- `style`: Formatting, indentation
- `chore`: Tâches de maintenance

**Exemples**:
```bash
feat(auth): add role-based access control
fix(mod): resolve file upload size limit
refactor(service): simplify client service logic
test(repository): add unit tests for ModRepository
docs(readme): update installation instructions
```

### Versioning Sémantique

Format: `MAJOR.MINOR.PATCH` (ex: `1.2.3`)

- **MAJOR**: Changements incompatibles (breaking changes)
- **MINOR**: Nouvelles fonctionnalités (rétrocompatibles)
- **PATCH**: Corrections de bugs

---

## 👥 Organisation Scrum

### Rôles et Responsabilités

#### 🎯 Product Owner
**Nom**: DOUAS Mohamed

**Responsabilités**:
- Définir et prioriser le Product Backlog
- Valider les User Stories
- Accepter ou rejeter les fonctionnalités (Definition of Done)
- Être le point de contact avec les stakeholders
- Maximiser la valeur du produit
- **Participation développement**: 50% du temps (développeur full-stack)
- **Focus**: Architecture backend, services métier, sécurité

#### 🏃 Scrum Master
**Nom**: BOULAHJOUR Omar

**Responsabilités**:
- Faciliter les cérémonies Scrum (Daily, Planning, Review, Retro)
- Éliminer les obstacles (blockers)
- Protéger l'équipe des interruptions externes
- Coacher l'équipe sur les pratiques Agile
- Maintenir la vélocité de l'équipe
- **Participation développement**: 50% du temps (développeur full-stack)
- **Focus**: Frontend, intégration, CI/CD

#### 💻 Development Team
**Membres**: 
- DOUAS Mohamed (Product Owner + Developer)
- BOULAHJOUR Omar (Scrum Master + Developer)

**Organisation**:
- Équipe réduite de 2 personnes avec double casquette
- Collaboration étroite et communication directe
- Pair programming sur fonctionnalités critiques (sécurité, upload fichiers)
- Code review mutuel obligatoire
- Partage des connaissances continu

**Répartition des compétences**:
- **Backend/Services**: Les deux (collaboration)
- **Frontend/JSP**: Principalement Omar
- **Base de données**: Principalement Mohamed
- **CI/CD**: Principalement Omar
- **Architecture**: Décisions communes

### Cérémonies Scrum (Adaptées pour équipe de 2)

#### 📅 Sprint Planning (Début de sprint)
- **Durée**: 1h pour un sprint de 2 semaines
- **Participants**: Mohamed + Omar
- **Format**: Discussion collaborative face-à-face
- **Agenda**:
  1. Review du Sprint Goal (15 min)
  2. Sélection des User Stories du backlog (20 min)
  3. Décomposition en tâches techniques (20 min)
  4. Estimation et assignation (5 min)
- **Objectif**: Sprint Backlog validé avec répartition claire
- **Livrable**: Liste des User Stories + tâches techniques + assignations

#### 🏃 Daily Standup (Quotidien)
- **Durée**: 10 minutes max
- **Horaire**: 9h30 (ou en début de session de travail)
- **Format**: Discussion rapide, debout ou en vocal Discord/Slack
- **Questions simplifiées**:
  1. Qu'est-ce que j'ai terminé hier?
  2. Sur quoi je travaille aujourd'hui?
  3. Est-ce que j'ai besoin d'aide ou un blocker?
- **Note**: Peut être très informel vu la taille de l'équipe
- **Asynchrone possible**: Si pas de session commune, update sur Slack/Discord

#### 🎬 Sprint Review (Fin de sprint)
- **Durée**: 30-45 minutes
- **Participants**: Mohamed + Omar
- **Format**: Démonstration mutuelle des fonctionnalités développées
- **Agenda**:
  1. Démo des User Stories complétées (20 min)
  2. Discussion de ce qui a bien marché (10 min)
  3. Acceptation ou rejet des stories (10 min)
- **Objectif**: Validation du travail accompli
- **Livrable**: Liste des stories DONE + liste des stories à reporter

#### 🔄 Sprint Retrospective (Fin de sprint)
- **Durée**: 30 minutes
- **Participants**: Mohamed + Omar
- **Format**: Discussion ouverte et honnête
- **Questions**:
  - ✅ What went well? (Ce qui a bien marché)
  - ❌ What didn't go well? (Ce qui a moins bien marché)
  - 💡 What can we improve? (Pistes d'amélioration)
  - 🎯 Action items pour le prochain sprint (1-2 max)
- **Focus**: Amélioration continue du processus, collaboration et outils
- **Exemples d'actions**: 
  - "Faire plus de pair programming sur les features complexes"
  - "Améliorer la couverture de tests avant le merge"
  - "Documenter les décisions d'architecture"

### Outils de Communication

#### Quotidien
- **Slack/Discord**: Communication asynchrone, questions rapides
- **GitHub**: Code reviews, discussions sur les PRs
- **Google Meet/Discord**: Daily standup, pair programming

#### Documentation
- **GitHub Wiki**: Documentation projet
- **GitHub Projects**: Board Scrum, suivi des tâches
- **GitHub Issues**: User Stories, bugs, tâches techniques

---

## 📦 Product Backlog

### User Stories Priorisées par Epic

---

#### 🔴 PRIORITÉ HAUTE - Sprint 1: Foundation

**Epic 1: Authentification et Rôles**

| ID | User Story | Story Points | Critères d'Acceptation |
|----|-----------|--------------|------------------------|
| US-001 | En tant qu'utilisateur, je veux créer un compte pour accéder à la plateforme | 5 | - Formulaire inscription (username, email, password)<br>- Validation email unique<br>- Mot de passe min 8 char + majuscule + chiffre<br>- Hachage BCrypt<br>- Assignation rôle "User" par défaut |
| US-002 | En tant qu'utilisateur, je veux me connecter pour accéder aux fonctionnalités | 3 | - Formulaire login (email + password)<br>- Création session HTTP<br>- Redirection selon rôle (User→catalog, Admin→dashboard)<br>- Message erreur si identifiants incorrects |
| US-003 | En tant qu'utilisateur, je veux me déconnecter pour sécuriser ma session | 1 | - Bouton "Déconnexion" dans header<br>- Destruction session<br>- Redirection page login |
| US-004 | En tant que système, je veux gérer 3 rôles distincts (User, Moderator, Admin) | 3 | - Table roles en base<br>- Association User-Role (many-to-one)<br>- Vérification rôle dans AuthUtil<br>- Restriction d'accès par annotation @RoleRequired |

**Epic 2: Gestion Clients (Jeux) - ADMIN**

| ID | User Story | Story Points | Critères d'Acceptation |
|----|-----------|--------------|------------------------|
| US-005 | En tant qu'admin, je veux voir la liste des jeux pour gérer le catalogue | 3 | - Page liste avec tableau<br>- Colonnes: nom, genre, plateforme, actions<br>- Pagination (20/page)<br>- Accès restreint rôle Admin |
| US-006 | En tant qu'admin, je veux ajouter un jeu pour enrichir le catalogue | 5 | - Formulaire: nom, genre, plateforme, description, image<br>- Upload image (max 5MB, jpg/png)<br>- Validation tous champs<br>- Message de confirmation<br>- Redirection liste après ajout |

**Total Sprint 1: 20 Story Points**

---

#### 🟠 PRIORITÉ HAUTE - Sprint 2: Mod Submission & CRUD Clients

**Epic 2: Gestion Clients (suite)**

| ID | User Story | Story Points | Critères d'Acceptation |
|----|-----------|--------------|------------------------|
| US-007 | En tant qu'admin, je veux modifier un jeu pour corriger les informations | 3 | - Formulaire pré-rempli<br>- Modification image optionnelle<br>- Validation données<br>- Historique modifications (log)<br>- Message confirmation |
| US-008 | En tant qu'admin, je veux supprimer un jeu pour maintenir le catalogue à jour | 2 | - Modal confirmation avec warning<br>- Suppression cascade (mods associés?)<br>- Log action admin<br>- Redirection liste |

**Epic 3: Gestion Mods - Soumission**

| ID | User Story | Story Points | Critères d'Acceptation |
|----|-----------|--------------|------------------------|
| US-009 | En tant qu'utilisateur, je veux voir le catalogue de jeux pour choisir un mod à soumettre | 3 | - Page catalogue publique<br>- Grille responsive avec images<br>- Clic sur jeu → page détail jeu<br>- Visible par tous (même non connectés) |
| US-010 | En tant qu'utilisateur connecté, je veux soumettre un mod pour le partager avec la communauté | 8 | - Formulaire: nom, description, version, jeu (dropdown), fichier .zip<br>- Upload fichier (max 50MB)<br>- Validation: nom unique par jeu<br>- Statut initial: "pending"<br>- Notification succès<br>- Stockage fichier sécurisé |
| US-011 | En tant qu'utilisateur, je veux voir mes mods soumis pour suivre leur statut | 3 | - Page "Mes Mods"<br>- Liste avec: nom, jeu, statut (pending/approved/rejected), date<br>- Badge coloré par statut<br>- Liens: éditer (si pending), supprimer |

**Total Sprint 2: 19 Story Points**

---

#### 🟡 PRIORITÉ MOYENNE - Sprint 3: Modération & Consultation

**Epic 4: Modération**

| ID | User Story | Story Points | Critères d'Acceptation |
|----|-----------|--------------|------------------------|
| US-012 | En tant que modérateur, je veux voir les mods en attente pour les valider | 5 | - Page dashboard modération<br>- Liste mods statut "pending"<br>- Colonnes: nom, auteur, jeu, date soumission<br>- Filtre par jeu<br>- Tri par date<br>- Accès: Moderator + Admin |
| US-013 | En tant que modérateur, je veux approuver un mod pour le publier | 3 | - Bouton "Approuver" sur chaque mod<br>- Modal confirmation<br>- Changement statut → "approved"<br>- Notification email auteur<br>- Log action modération |
| US-014 | En tant que modérateur, je veux rejeter un mod avec une raison | 3 | - Bouton "Rejeter"<br>- Modal avec champ "Raison"<br>- Changement statut → "rejected"<br>- Sauvegarde raison en base<br>- Notification email auteur avec raison |

**Epic 3: Gestion Mods - Consultation**

| ID | User Story | Story Points | Critères d'Acceptation |
|----|-----------|--------------|------------------------|
| US-015 | En tant qu'utilisateur, je veux voir les mods approuvés pour un jeu | 5 | - Page détail jeu avec liste mods<br>- Affichage: nom, auteur, version, note moyenne, téléchargements<br>- Seulement mods statut "approved"<br>- Bouton "Télécharger" |
| US-016 | En tant qu'utilisateur, je veux télécharger un mod pour l'installer | 3 | - Bouton "Download" sur mod approuvé<br>- Téléchargement fichier .zip<br>- Incrément compteur downloads<br>- Vérification intégrité fichier (checksum) |

**Total Sprint 3: 19 Story Points**

---

#### 🟢 PRIORITÉ NORMALE - Sprint 4: Communauté & Polish

**Epic 5: Fonctionnalités Communautaires**

| ID | User Story | Story Points | Critères d'Acceptation |
|----|-----------|--------------|------------------------|
| US-017 | En tant qu'utilisateur, je veux noter un mod pour partager mon avis | 5 | - Système 5 étoiles cliquable<br>- Modification possible<br>- Calcul note moyenne temps réel<br>- Affichage nombre de votes<br>- Visible sur page détail mod |
| US-018 | En tant qu'utilisateur, je veux commenter un mod pour donner mon feedback | 5 | - Zone commentaire sous mod<br>- Liste commentaires paginée<br>- Affichage: auteur, date, texte (max 500 char)<br>- Édition/suppression propre commentaire |
| US-019 | En tant qu'utilisateur, je veux filtrer les mods par popularité pour découvrir les meilleurs | 3 | - Filtres: Plus téléchargés, Mieux notés, Plus récents<br>- Application filtre dynamique<br>- Compteur résultats |

**Epic 6: Profil & Administration**

| ID | User Story | Story Points | Critères d'Acceptation |
|----|-----------|--------------|------------------------|
| US-020 | En tant qu'utilisateur, je veux voir mon profil pour gérer mes informations | 5 | - Page profil avec: avatar, username, email, bio<br>- Upload avatar (max 2MB)<br>- Modifier username, bio<br>- Changer mot de passe<br>- Stats: mods soumis, téléchargements, commentaires |

**Total Sprint 4: 18 Story Points**

---

### Récapitulatif Product Backlog

| Epic | User Stories | Total SP | Sprint |
|------|--------------|----------|--------|
| 1. Authentification & Rôles | US-001 à US-004 | 12 | Sprint 1 |
| 2. Gestion Clients (CRUD) | US-005 à US-008 | 13 | Sprint 1-2 |
| 3. Gestion Mods (Submission & Consultation) | US-009 à US-011, US-015 à US-016 | 22 | Sprint 2-3 |
| 4. Modération | US-012 à US-014 | 11 | Sprint 3 |
| 5. Fonctionnalités Communautaires | US-017 à US-019 | 13 | Sprint 4 |
| 6. Profil & Administration | US-020 | 5 | Sprint 4 |
| **TOTAL** | **20 User Stories** | **76 SP** | **4 Sprints** |

---

## 🏃 Planification des Sprints

### Paramètres Scrum

- **Durée d'un sprint**: 2 semaines (10 jours ouvrés)
- **Vélocité estimée**: 18-20 Story Points par sprint
- **Nombre de sprints**: 4
- **Durée totale**: 8 semaines
- **Répartition**: Pair programming sur features critiques, division sur features simples

---

### Sprint 1 - "Foundation & Auth" (Semaines 1-2)

**Sprint Goal**: Mettre en place l'authentification avec rôles et démarrer le CRUD clients

**User Stories**:

| ID | User Story | Assigné | SP | Tâches Techniques |
|----|-----------|---------|----|--------------------|
| US-001 | Inscription | Mohamed | 5 | - Modèle User + roles<br>- UserRepository CRUD<br>- SignupController + JSP<br>- Validation email unique<br>- BCrypt hashing |
| US-002 | Connexion | Mohamed | 3 | - LoginController + JSP<br>- Session management<br>- Redirection par rôle |
| US-003 | Déconnexion | Omar | 1 | - LogoutController<br>- Session invalidate |
| US-004 | Gestion rôles | Mohamed | 3 | - AuthUtil (RBAC)<br>- Filter ou Interceptor<br>- @RoleRequired annotation |
| US-005 | Liste clients | Omar | 3 | - Modèle Client<br>- ClientRepository<br>- ClientListController + JSP |
| US-006 | Ajouter client | Omar | 5 | - ClientAddController + form<br>- Upload image<br>- Validation |

**Total: 20 SP**

**Setup Technique** (partagé):
- ✅ Projet Maven + structure n-tiers
- ✅ PostgreSQL + tables (users, roles, clients)
- ✅ Configuration Tomcat
- ✅ CI/CD pipeline GitHub Actions

**Definition of Done Sprint 1**:
- [ ] Auth complète fonctionnelle (signup, login, logout)
- [ ] 3 rôles créés en base + AuthUtil
- [ ] CRUD Clients démarré (list + add)
- [ ] Tests unitaires services (> 70%)
- [ ] Code review mutuel fait
- [ ] Pipeline CI/CD vert

---

### Sprint 2 - "CRUD Complete & Mod Submission" (Semaines 3-4)

**Sprint Goal**: Finaliser le CRUD clients et permettre la soumission de mods

**User Stories**:

| ID | User Story | Assigné | SP | Tâches Techniques |
|----|-----------|---------|----|--------------------|
| US-007 | Modifier client | Omar | 3 | - ClientEditController<br>- Form pré-rempli<br>- Update avec validation |
| US-008 | Supprimer client | Omar | 2 | - ClientDeleteController<br>- Modal confirmation<br>- Cascade check |
| US-009 | Catalogue jeux | Mohamed | 3 | - Page publique<br>- Grille responsive<br>- ClientService.getAll() |
| US-010 | Soumettre mod | **Pair** | 8 | - Modèle Mod (avec statut)<br>- ModRepository<br>- ModSubmitController<br>- Upload fichier .zip (multipart)<br>- Validation taille/type<br>- Stockage sécurisé |
| US-011 | Mes mods | Mohamed | 3 | - Page "Mes Mods"<br>- ModService.getByUser()<br>- Badges statut |

**Total: 19 SP**

**Tâches Techniques** (partagées):
- Configuration upload fichiers (max 50MB)
- Stockage fichiers: `/uploads/mods/{userId}/{modId}/`
- Table `mods` (id, name, description, version, client_id, user_id, status, file_path, created_at)
- Enum Status: PENDING, APPROVED, REJECTED

**Definition of Done Sprint 2**:
- [ ] CRUD Clients 100% fonctionnel
- [ ] Upload de mods opérationnel
- [ ] Fichiers stockés de manière sécurisée
- [ ] Validation fichiers (taille, extension)
- [ ] Tests upload avec fichiers réels
- [ ] Pipeline vert

---

### Sprint 3 - "Moderation & Download" (Semaines 5-6)

**Sprint Goal**: Système de modération complet et téléchargement de mods

**User Stories**:

| ID | User Story | Assigné | SP | Tâches Techniques |
|----|-----------|---------|----|--------------------|
| US-012 | Dashboard modération | Omar | 5 | - ModController (liste pending)<br>- Filtres par jeu<br>- Tri par date<br>- Accès Moderator only |
| US-013 | Approuver mod | Mohamed | 3 | - Action approve<br>- Update status → APPROVED<br>- Email notification<br>- Log modération |
| US-014 | Rejeter mod | Mohamed | 3 | - Action reject + raison<br>- Update status → REJECTED<br>- Champ rejection_reason<br>- Email notification |
| US-015 | Liste mods par jeu | Omar | 5 | - Page détail jeu<br>- Liste mods approved<br>- Affichage stats<br>- Design cards |
| US-016 | Télécharger mod | Mohamed | 3 | - Download endpoint<br>- Streaming fichier<br>- Incrément compteur<br>- Log downloads |

**Total: 19 SP**

**Tâches Techniques** (partagées):
- Email service (JavaMail API)
- Templates emails HTML
- Table `moderation_logs` (mod_id, moderator_id, action, reason, timestamp)
- Compteur downloads (champ dans `mods`)
- Download servlet avec streaming

**Definition of Done Sprint 3**:
- [ ] Workflow modération complet
- [ ] Emails envoyés automatiquement
- [ ] Download fonctionnel
- [ ] Logs modération en base
- [ ] Tests modération (approve/reject)
- [ ] Pipeline vert

---

### Sprint 4 - "Community & Polish" (Semaines 7-8)

**Sprint Goal**: Features communautaires et finalisation de la plateforme

**User Stories**:

| ID | User Story | Assigné | SP | Tâches Techniques |
|----|-----------|---------|----|--------------------|
| US-017 | Noter mod | Omar | 5 | - Système rating (table ratings)<br>- Calcul moyenne<br>- UI 5 étoiles<br>- AJAX rating |
| US-018 | Commenter mod | Omar | 5 | - Table comments<br>- CRUD commentaires<br>- Pagination<br>- Edit/delete propre comment |
| US-019 | Filtrer mods | Mohamed | 3 | - Filtres: populaires, top rated, recent<br>- Query optimization<br>- UI filtres sidebar |
| US-020 | Profil utilisateur | Mohamed | 5 | - Page profil complet<br>- Upload avatar<br>- Edit infos<br>- Stats mods/downloads |

**Total: 18 SP**

**Tâches Techniques** (partagées):
- Table `ratings` (user_id, mod_id, rating, created_at)
- Table `comments` (user_id, mod_id, text, created_at)
- Optimisation requêtes (indexes)
- Tests end-to-end Selenium
- Documentation utilisateur
- Rapport final

**Definition of Done Sprint 4**:
- [ ] Rating et comments fonctionnels
- [ ] Filtres performants
- [ ] Profil complet
- [ ] Tests E2E passent
- [ ] Documentation complète
- [ ] Prêt pour production

---

## 🚀 Releases

### Stratégie de Release

Nous planifions **4 releases majeures** alignées avec les sprints:

---

### 🎯 Release 1.0 - "MVP Authentication & CRUD" (Fin Sprint 1)

**Date**: Semaine 2  
**Tag Git**: `v1.0.0`  
**Branche**: `main`

**Fonctionnalités**:
- ✅ Authentification complète (inscription, connexion, déconnexion)
- ✅ Gestion de 3 rôles (User, Moderator, Admin)
- ✅ CRUD Clients démarré (liste + ajout)
- ✅ Pipeline CI/CD opérationnel

**Valeur utilisateur**:
- Les admins peuvent gérer le catalogue de jeux
- Les utilisateurs peuvent créer un compte

**Critères de Release**:
- [ ] Tous les tests passent (> 70% coverage)
- [ ] Code review complété
- [ ] Pipeline CI/CD vert
- [ ] Déploiement staging validé
- [ ] Documentation API à jour

**Déploiement**:
```bash
git checkout main
git merge develop
git tag -a v1.0.0 -m "Release 1.0.0 - MVP Auth & CRUD"
git push origin main --tags
```

---

### 🎯 Release 2.0 - "Mod Submission System" (Fin Sprint 2)

**Date**: Semaine 4  
**Tag Git**: `v2.0.0`

**Fonctionnalités**:
- ✅ CRUD Clients complet (add, edit, delete, list)
- ✅ Soumission de mods par les utilisateurs
- ✅ Upload de fichiers sécurisé (jusqu'à 50MB)
- ✅ Page "Mes Mods" pour suivre les soumissions

**Valeur utilisateur**:
- Les utilisateurs peuvent soumettre leurs mods
- Les admins ont un catalogue de jeux complet

**Critères de Release**:
- [ ] Upload fichiers fonctionnel et sécurisé
- [ ] Validation fichiers (taille, type)
- [ ] Tests upload avec vrais fichiers
- [ ] Performance upload < 5s pour 50MB
- [ ] Storage organisé et sécurisé

**Migration Base de Données**:
```sql
-- Table mods avec statut
CREATE TYPE mod_status AS ENUM ('pending', 'approved', 'rejected');
ALTER TABLE mods ADD COLUMN status mod_status DEFAULT 'pending';
```

---

### 🎯 Release 3.0 - "Moderation & Distribution" (Fin Sprint 3)

**Date**: Semaine 6  
**Tag Git**: `v3.0.0`

**Fonctionnalités**:
- ✅ Dashboard de modération pour Moderators/Admins
- ✅ Approbation/rejet de mods avec notifications
- ✅ Liste des mods approuvés par jeu
- ✅ Téléchargement de mods
- ✅ Statistiques de téléchargements

**Valeur utilisateur**:
- Les modérateurs peuvent valider les mods
- Les utilisateurs peuvent télécharger des mods approuvés
- La qualité de la plateforme est garantie

**Critères de Release**:
- [ ] Workflow modération complet
- [ ] Emails notifications fonctionnels
- [ ] Download rapide et fiable
- [ ] Logs modération en base
- [ ] Tests modération end-to-end

**Notification Email Template**:
```html
Subject: Votre mod "{mod_name}" a été approuvé!

Bonjour {username},

Bonne nouvelle! Votre mod "{mod_name}" pour {game_name} 
a été approuvé par notre équipe de modération.

Il est maintenant disponible au téléchargement sur GameVerse Academy.

Voir votre mod: {mod_url}

Merci de contribuer à notre communauté!
```

---

### 🎯 Release 4.0 - "Complete Community Platform" (Fin Sprint 4)

**Date**: Semaine 8  
**Tag Git**: `v4.0.0`

**Fonctionnalités**:
- ✅ Système de notation (1-5 étoiles)
- ✅ Commentaires sur les mods
- ✅ Filtres avancés (popularité, note, date)
- ✅ Profil utilisateur complet avec statistiques
- ✅ Avatar personnalisable

**Valeur utilisateur**:
- Plateforme communautaire complète
- Découverte facilitée des meilleurs mods
- Interaction entre créateurs et joueurs

**Critères de Release**:
- [ ] Toutes les features fonctionnelles
- [ ] Tests end-to-end complets (Selenium)
- [ ] Performance optimisée (< 2s chargement)
- [ ] Sécurité audit passé (OWASP)
- [ ] Documentation utilisateur complète
- [ ] Guide admin/moderator
- [ ] Prêt pour production

**Métriques de Succès**:
| Métrique | Objectif |
|----------|----------|
| Temps chargement | < 2s |
| Upload time (50MB) | < 10s |
| Download speed | > 5MB/s |
| Tests coverage | > 75% |
| Bugs production | < 3 |
| User satisfaction | > 4/5 |

---

## 📊 Métriques et Suivi

### Indicateurs Clés (KPIs)

| Métrique | Objectif | Outil de Mesure |
|----------|----------|-----------------|
| Vélocité | 18-20 SP/sprint | Sprint Burndown Chart |
| Couverture tests | > 70% | JaCoCo Report |
| Code review | < 24h | GitHub PR metrics |
| Bugs en production | < 5/sprint | GitHub Issues |
| Temps build CI/CD | < 2 min | GitHub Actions Dashboard |
| Performance upload | < 10s (50MB) | Tests de charge |
| Temps réponse | < 2s | Monitoring APM |

### Sprint Burndown Chart (Template)

```
Story Points
     │
  20 │ ●
     │  \
  15 │   ●
     │    \
  10 │     ●
     │      \
   5 │       ●
     │        \
   0 │_________●_______________
      1  2  3  4  5  6  7  8  9 10
              Jours du Sprint
```

### Velocity Chart (Prévisionnel)

| Sprint | Planned SP | Completed SP | Velocity |
|--------|-----------|--------------|----------|
| Sprint 1 | 20 | TBD | - |
| Sprint 2 | 19 | TBD | - |
| Sprint 3 | 19 | TBD | - |
| Sprint 4 | 18 | TBD | - |
| **Moyenne** | **19** | **TBD** | **TBD** |

---

## 🛠️ Stack Technique Détaillée

### Backend
- **Java**: 21 (LTS)
- **Jakarta EE**: 10
- **Servlets**: 6.0
- **JSP**: 3.1
- **JSTL**: 3.0

### Base de Données
- **PostgreSQL**: 15
- **JDBC**: Driver 42.x
- **Connection Pool**: HikariCP

### Frontend
- **HTML5/CSS3**
- **Bootstrap**: 5.3
- **JavaScript**: ES6+
- **AJAX**: Fetch API

### Build & Deployment
- **Maven**: 3.9.x
- **Tomcat**: 10 (embarqué)
- **GitHub Actions**: CI/CD

### Tests
- **JUnit**: 5
- **Mockito**: 5.x
- **JaCoCo**: Coverage
- **Selenium**: E2E (optionnel)

### Sécurité
- **BCrypt**: Password hashing
- **OWASP**: Security guidelines
- **JavaMail**: Email notifications

---

## 📚 Ressources

### Documentation
- **Repository GitHub**: https://github.com/douasmhmd/gameverse-platform
- **Wiki**: [GitHub Wiki]
- **API Documentation**: [JavaDoc généré]

### Outils de Gestion
- **Board Scrum**: GitHub Projects
- **Issues**: GitHub Issues
- **CI/CD**: GitHub Actions Dashboard

### Communication
- **Daily Updates**: Slack/Discord
- **Code Review**: GitHub Pull Requests
- **Documentation**: GitHub Wiki

---

**Équipe**: DOUAS Mohamed (Product Owner) & BOULAHJOUR Omar (Scrum Master)  
**Dernière mise à jour**: 18 Mai 2026  
**Version du document**: 2.0.0 (Application réelle - Gestion de Mods)
