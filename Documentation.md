# La Criée - Documentation de l'application

Cette documentation fournit une vue d'ensemble du projet "La Criée", une application web de ventes aux enchères de lots de poissons.

## Table des matières

- [Description](#description)
- [Fonctionnalités](#fonctionnalités)
- [Technologies utilisées](#technologies-utilisées)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Auteurs](#auteurs)

## Description

Le projet "La Criée" est un site de ventes aux enchères de lots de poissons. Son objectif est de permettre aux utilisateurs de participer à des enchères, d'enchérir sur des lots de poissons et de finaliser leurs achats.

L'application offre une interface conviviale et intuitive pour faciliter la recherche de lots, l'inscription des utilisateurs, la gestion des enchères et des transactions.

## Fonctionnalités

- Consultation des lots de poissons disponibles pour les enchères
- Enchères en temps réel avec mise à jour automatique
- Inscription des utilisateurs avec fourniture d'informations personnelles
- Enchères avec attribution du statut de "gagnant" à la fin de chaque enchère
- Paiement des lots remportés via différents moyens de paiement (carte de crédit, virement bancaire, paiement à la livraison)
- Confirmation de transaction et détails de livraison après le paiement
- Interface d'administration pour la gestion des lots, des enchères, des utilisateurs et des transactions
- Suivi des enchères en cours, des enchères remportées et des historiques d'enchères pour les utilisateurs inscrits
- Interface responsive pour une utilisation sur différents appareils

## Technologies utilisées

Le projet est développé en utilisant les technologies suivantes :

- Langage de programmation : PHP
- Framework PHP : CodeIgniter
- Base de données : MySQL
- Front-end : HTML, CSS, JavaScript
- API pour le système d’enchère: WebSocket
- Serveur web : Apache

## Installation

Pour installer et exécuter le projet localement, suivez les étapes ci-dessous :

1. Clonez le dépôt GitHub vers votre machine locale avec `git clone https://github.com/alexcpr/criee.git`.
1. Assurez-vous d'avoir PHP, MySQL et Apache installés sur votre système.
1. Importez la base de données fournie dans le fichier `criee.sql`.
1. Configurez les informations de connexion à la base de données dans le fichier `application/config/database.php`.
1. Démarrez le serveur websocket avec la commande suivante `php index.php websocket index`.
1. Démarrez votre serveur Apache et accédez au projet dans votre navigateur.

## Utilisation

Une fois le projet installé et en cours d'exécution, vous pouvez :

- Accéder à l'application via votre navigateur en utilisant l'URL locale correspondante.
- Explorer les différentes pages disponibles, telles que la page d'accueil, la liste des produits, l'inscription, les enchères, le panier, le profil utilisateur, etc.
- Interagir avec les fonctionnalités de l'application, telles que la recherche de lots, l'enchère sur des produits, la finalisation d'une transaction, etc.
- Utiliser l'interface d'administration pour gérer les lots, les enchères, les utilisateurs et les transactions.

## Auteurs

Ce projet a été développé par [Alexandre CIPOR](https://alexandrecipor.com/).

Cette documentation fournit une vue d'ensemble du projet, ainsi que des instructions pour l'installation et l'utilisation.