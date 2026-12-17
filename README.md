# MarieTeam – Portail de réservation de traversées maritimes

Projet d'AP 3-4 – BTS SIO option SLAM (2SLAM), Lycée Gaston Berger, année 2026-2027.

MarieTeam est une compagnie de transport maritime qui dessert les îles du littoral atlantique (Belle-Île-en-Mer, Groix, Ouessant, Houat, etc.). Ce dépôt contient le travail réalisé pour la société de services VDEV.

## Équipe

| Membre | Rôle |
|---|---|

| Oumaima  | 
| Adel | 

## Contenu du sujet

| Réalisation | Description | État |
|---|---|---|
| RP1 | Application web (client léger) : liaisons, tarifs, horaires, réservation, fidélisation, espace gestionnaire | En cours |
| RP2 | Client lourd (technologies objet) : édition de la brochure `BateauVoyageur.pdf` | À faire |
| RP3 | Application mobile native pour les capitaines (saisie hors ligne + synchronisation) | À faire |
| Transversale | Gestion des incidents avec GLPI | À faire |

## Technologies

- PHP (PDO) et JavaScript natif
- MySQL / MariaDB (script `marieteam.sql`)
- HTML / CSS responsive (`style.css`)

## Installation

1. Installer un serveur local avec PHP et MySQL (WAMP, XAMPP, Laragon…).
2. Copier le dossier `marieteam/` dans le dossier web du serveur.
3. Importer `marieteam.sql` dans MySQL. Le script crée la base `marieteam`, les tables, le jeu d'essai et la vue `v_places_restantes`.
4. Vérifier la connexion dans `inc.php` (hôte `localhost`, base `marieteam`, utilisateur `root` sans mot de passe par défaut).
5. Ouvrir `creer_admin.php` dans le navigateur (accès local uniquement) pour créer le compte gestionnaire, puis **supprimer ce fichier**.
6. Ouvrir `index.php`.

## Structure du projet

```
marieteam/
├── index.php             Accueil + recherche (destination → liaison → date)
├── traversees.php        Départs d'une liaison pour une date + tarifs
├── horaires.php          Tous les départs d'une journée
├── flotte.php            Bateaux voyageurs (capacités, équipements) et fret
├── reserver.php          Réservation (contrôle des places, transaction avec verrou)
├── mes_reservations.php  Réservations du client connecté
├── auth.php              Inscription / connexion / déconnexion
├── creer_admin.php       Création du compte gestionnaire (à supprimer ensuite)
├── inc.php               Connexion PDO, fonctions communes, en-tête/pied de page
├── style.css             Styles (responsive)
├── marieteam.sql         Création de la base + jeu d'essai
└── admin/                Espace gestionnaire (tableau de bord + CRUD sur toutes les tables)
```

## Ce qui est déjà fait

### Base de données
- [x] Modèle relationnel issu du MCD : secteurs, ports, liaisons, périodes, catégories, types, tarifs, bateaux (voyageur / fret), équipements, capacités, clients, traversées, réservations
- [x] Contraintes strictes : clés étrangères, `CHECK` (distance > 0, ports différents, dates cohérentes, quantités > 0)
- [x] Spécialisation voyageur / fret sans possibilité d'incohérence
- [x] Vue `v_places_restantes` (places restantes par catégorie et par traversée)
- [x] Jeu d'essai avec traversées générées de décembre 2026 à septembre 2027 (près de 18 000 traversées)

### Application web
- [x] Consultation des liaisons par secteur (liste liée destination → liaison)
- [x] Consultation des horaires et des places disponibles
- [x] Consultation des tarifs selon la période
- [x] Page « Notre flotte » (dimensions, vitesse, capacités, équipements)
- [x] Réservation en ligne avec calcul du total en direct
- [x] Protection contre la sur-réservation (transaction + verrou `FOR UPDATE`)
- [x] Inscription et connexion (mots de passe hashés, régénération de l'ID de session)
- [x] Espace « Mes réservations »
- [x] Espace gestionnaire protégé (rôle `admin`), ajout / modification / suppression des liaisons et des autres données, jeton CSRF
- [x] Affichage adapté aux mobiles

## Ce qu'il reste à faire

### 1. Priorité : compléter la RP1 (web)
- [x] **Fidélisation** : 25 points de bonus si la réservation est faite au moins 2 mois avant la traversée (trigger à l'insertion), ristourne de 25 % sur la réservation suivante à partir de 100 points. Ajouter la colonne `points` au client et le montant de la réduction à la réservation.
- [ ] **Récapitulatif de réservation** comme en annexe 1D : numéro, détail, montant de la réduction, montant total
- [x] **Statistiques du gestionnaire** (`admin/stats.php`) sur une période : chiffre d'affaires, nombre de passagers, passagers par catégorie et par type
- [x] **Places disponibles des catégories A, B et C** dans la liste des traversées (annexe 1C)
- [ ] **jQuery / Ajax**, champs auto-complétés et DatePicker
- [ ] **Architecture MVC**
- [ ] **Référencement** (balises meta, titres, URL)
- [ ] **Sécurité** : utilisateur SQL dédié (plus de `root`), CSRF sur connexion et réservation, limitation des tentatives de connexion, cookies de session sécurisés, HTTPS
- [ ] Tests multi-navigateurs et sur mobile

### 2. Base de données
- [x] Jeu d'essai aligné sur les annexes (bateaux Kor' Ant, Ar Solen, Al'xi, Luce isle, Maëllys ; 10 secteurs, 22 ports, 26 liaisons ; type C3 Camion ; tarifs exacts des liaisons 15 et 19 ; 24 clients et près de 2 000 réservations de démonstration)
- [ ] Déplacer `longueur` et `largeur` dans la table `bateau` (classe mère) et ajouter l'image du bateau voyageur
- [ ] Ajouter les tables nécessaires à la RP3 (capitaines, observations par traversée)
- [ ] Procédures stockées et triggers (PL/SQL)
- [ ] Version **PostgreSQL** sur Ubuntu Server virtualisé en plus de MySQL sous Windows
- [ ] Dictionnaire de données, MCD (extensions Merise 2), MLD

### 3. RP2 – Client lourd
- [ ] Classes métier `Bateau`, `BateauVoyageur`, `BateauFret`, `Equipement`
- [ ] Classes techniques `Passerelle`, `JeuEnregistrement`, `PDF`
- [ ] Procédure `BrochurePDF` générant `BateauVoyageur.pdf`
- [ ] Interfaces graphiques pour modifier et ajouter les informations de la brochure
- [ ] Documentation JavaDoc (ou équivalent) au format HTML, gestion fine des erreurs, tests unitaires
- [ ] Respect des règles de nommage (Pascal pour les classes, Camel pour méthodes et variables)

### 4. RP3 – Application mobile native
- [ ] Choix et justification du smartphone
- [ ] Base SQLite locale (schéma + code de sauvegarde) : état de la mer, commentaire, durée du retard
- [ ] Synchronisation avec la base du serveur
- [ ] Consultation de la base serveur depuis le smartphone

### 5. Gestion des incidents (GLPI)
- [ ] Installation et paramétrage : une entité par client, utilisateur limité à ses tickets, responsable client limité à son entité, développeurs VDEV sur toutes les entités, vue globale par application
- [ ] Jeu de tests validant chaque règle

### 6. Documents et organisation
- [ ] Pour chaque réalisation : diagramme et description des cas d'utilisation, maquettes IHM, choix d'architecture, rapport de tests, code commenté
- [ ] Diagramme de classes UML (RP2), charte graphique et règle de nommage (RP1)
- [ ] Planning de projet sur logiciel et suivi d'avancement
- [ ] Veille technologique et étude d'une technologie par membre
- [ ] Gestion du patrimoine informatique (outil de gestion de configurations, évaluation de l'investissement)
- [ ] Portefeuille de compétences (E4, E5, E6)

## Règles de travail

- Une branche par fonctionnalité, fusion par *pull request* relue par un autre membre.
- Chaque technologie doit être maîtrisée par les trois membres (l'épreuve E5 peut porter sur le travail d'un autre).
- Les spécifications doivent rester à jour : l'épreuve E6 modifie une situation réalisée en AP.

## Identifiants de test

Les 24 clients de démonstration ont tous le mot de passe `Client123!` (à ne pas utiliser en production). Le compte gestionnaire est créé par `creer_admin.php`. Changer immédiatement le mot de passe par défaut et ne jamais le publier en production.

## Support pour l'oral de passage

### 1. Répartition des tâches

| Membre | Tâches réalisées | Réalisations concernées |
|---|---|---|
| Oumaima | … | RP1 / RP2 / … |
| Adel | … | RP1 / RP3 / … |

![Planning / tableau de répartition](docs/screens/repartition-taches.png)
*Capture du planning ou du tableau de bord du projet (GitHub Projects, Trello…).*

### 2. Correctifs de l'analyse

![MCD corrigé](docs/screens/mcd-corrige.png)
![Diagramme des cas d'utilisation](docs/screens/cas-utilisation.png)
![Maquettes IHM](docs/screens/maquettes.png)

### 3. Base de données

#### 3.1 Structure
![MLD / schéma relationnel](docs/screens/mld.png)
![Structure des tables sous phpMyAdmin](docs/screens/structure-tables.png)

#### 3.2 Jeu d'essai
![Contenu de la table traversée](docs/screens/jeu-essai-traversee.png)
![Contenu de la table réservation](docs/screens/jeu-essai-reservation.png)

#### 3.3 Requêtes de vérification de la cohérence des données
```sql
-- Exemple : réservations dépassant la capacité d'une traversée
SELECT ... ;
```
![Résultat de la requête de cohérence](docs/screens/requete-coherence-1.png)

```sql
-- Exemple : liaisons dont les deux ports sont identiques (doit renvoyer 0 ligne)
SELECT ... ;
```
![Résultat de la requête de cohérence](docs/screens/requete-coherence-2.png)

#### 3.4 Triggers
```sql
-- Trigger de fidélisation (+25 points si réservation ≥ 2 mois avant la traversée)
CREATE TRIGGER ... ;
```
![Test du trigger : avant](docs/screens/trigger-avant.png)
![Test du trigger : après](docs/screens/trigger-apres.png)

### 4. Développement

#### 4.1 Premiers résultats
![Page d'accueil et recherche](docs/screens/accueil.png)
![Liste des traversées avec places A, B, C](docs/screens/traversees.png)
![Réservation](docs/screens/reservation.png)
![Espace gestionnaire et statistiques](docs/screens/admin-stats.png)

#### 4.2 Outils utilisés

| Outil | Usage |
|---|---|
| PHP (PDO) / JavaScript | Développement de l'application web |
| MySQL / MariaDB | Base de données |
| Git / GitHub | Versionnage et travail collaboratif |
| … | … |

#### 4.3 Environnement collaboratif
![Branches et pull requests](docs/screens/github-pr.png)
![Historique des commits](docs/screens/github-commits.png)
![Tableau de suivi (issues / projet)](docs/screens/github-projet.png)
