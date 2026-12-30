# 🌿 FloraDesk Shop

## 📌 Présentation du projet

**FloraDesk Shop** est une boutique en ligne développée pour la jardinerie FloraDesk. Elle permet aux visiteurs de consulter les plantes disponibles, aux clients de passer des commandes et aux gestionnaires de gérer le catalogue et les commandes.

Ce projet fait suite à FloraDesk Admin (Sprint 4) et utilise la même base de données.

## 🎯 Objectifs du projet

- Concevoir l'application avec UML.
- Développer le Back-End en PHP orienté objet (POO).
- Utiliser MySQL pour la gestion des données.
- Utiliser PDO pour communiquer avec la base de données.
- Mettre en place un système d'authentification.
- Permettre aux clients de commander des plantes et de suivre leurs commandes.
- Permettre au gestionnaire de gérer les plantes et les commandes.

## 👥 Acteurs de l'application

### 1. Visiteur
- Consulter le catalogue des plantes.
- Rechercher une plante.
- Créer un compte client.

### 2. Client
- Se connecter à son compte.
- Consulter le catalogue.
- Rechercher des plantes.
- Commander des plantes.
- Consulter et suivre ses commandes.

### 3. Gestionnaire
- Se connecter à son compte.
- Ajouter, modifier et supprimer des plantes.
- Gérer le catalogue.
- Consulter les commandes.
- Traiter et mettre à jour les commandes.

## 📊 Conception UML

La conception de FloraDesk Shop est réalisée à l'aide de diagrammes UML.

### 1. Diagramme de cas d'utilisation

Ce diagramme représente les interactions entre les trois acteurs (Visiteur, Client et Gestionnaire) et les fonctionnalités de l'application.

![Diagramme de cas d'utilisation](docs/diagramme-cas-utilisation.png)

### 2. Diagramme de classes

Ce diagramme représente la structure de l'application, les différentes classes, leurs attributs, leurs méthodes et les relations entre elles.

![Diagramme de classes](docs/diagramme-classes.png)

## 🛠️ Technologies utilisées

| Technologie | Utilisation |
|---|---|
| PHP 8 | Back-End |
| PHP POO | Programmation orientée objet |
| MySQL | Base de données |
| PDO | Connexion à la base de données |
| HTML5 | Structure des pages |
| CSS3 | Mise en forme |
| JavaScript | Interactions |
| Git & GitHub | Gestion de versions |

## 📁 Structure du projet

```text
FloraDesk-Shop/
│
├── config/
│   └── Database.php
│
├── classes/
│   ├── User.php
│   ├── Client.php
│   ├── Gestionnaire.php
│   ├── Plant.php
│   ├── Order.php
│   └── OrderDetail.php
│
├── controllers/
│
├── views/
│
├── docs/
│   ├── diagramme-cas-utilisation.png
│   └── diagramme-classes.png
│
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
│
├── index.php
├── login.php
├── register.php
└── README.md
```

## ⚙️ Installation et configuration

### Prérequis
- PHP 8 ou supérieur.
- MySQL.
- Apache ou un serveur PHP.
- PDO et PDO MySQL.

### Installation

1. Cloner le projet :

```bash
git clone <URL_DU_REPOSITORY>
```

2. Accéder au dossier :

```bash
cd FloraDesk-Shop
```

3. Configurer la connexion à la base de données dans le fichier `config/Database.php`.

4. Importer la base de données FloraDesk dans MySQL.

5. Lancer le serveur local et ouvrir le projet dans le navigateur.

## 👨‍💻 Auteur

**Karim Kouram**

Projet réalisé dans le cadre de la formation YouCode.

---

🌿 **FloraDesk Shop – Une boutique en ligne pour simplifier l'achat et la gestion des plantes.**