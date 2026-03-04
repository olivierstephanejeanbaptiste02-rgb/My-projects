# Projet Sol / Oli (SternoSol)

Application de gestion de tontine (Sol) avec paiements sécurisés via Stripe et gestion des membres.

## 📋 Prérequis

Avant de commencer, assurez-vous d'avoir installé :
* [Node.js](https://nodejs.org/) (v16 ou supérieur)
* [MySQL](https://www.mysql.com/)
* Un compte [Stripe](https://stripe.com/) (pour les clés API)

## 🚀 Installation

1.  **Cloner le projet**
    ```bash
    git clone [https://github.com/TON_NOM/TON_PROJET.git](https://github.com/Vaillantval/mon-projet.git)
    cd TON_PROJET
    ```
2.  **Installer les dépendances du Backend**
    ```bash
    cd server
    npm install
    ```

3.  **Installer les dépendances du Frontend**
    ```bash
    cd ../web
    npm install
    ```

## ⚙️ Configuration

Le projet nécessite des variables d'environnement pour fonctionner.

1.  **Backend (`/server`)**
    * Dupliquez le fichier `server/.env.example` et renommez-le en `.env`.
    * Remplissez les informations (DB_USER, DB_PASSWORD, et votre Clé Secrète Stripe `sk_test_...`).

2.  **Frontend (`/web`)**
    * Dupliquez le fichier `web/.env.example` et renommez-le en `.env`.
    * Ajoutez votre Clé Publique Stripe (`pk_test_...`).

## 🗄️ Base de Données

1.  Ouvrez votre gestionnaire MySQL (phpMyAdmin ou Workbench).
2.  Créez une base de données vide nommée `sternosol`.
3.  Lancez le serveur (voir ci-dessous) : les tables seront créées automatiquement au démarrage.

## ▶️ Démarrage

Il faut lancer deux terminaux séparés :

**Terminal 1 : Backend**
```bash
cd server
node server.js
# Le serveur tourne sur http://localhost:5000