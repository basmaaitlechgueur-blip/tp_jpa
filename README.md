# Projet Hibernate & JPA avec Maven et H2

## Description

Ce projet est une application Java réalisée avec **Hibernate et JPA** dans le cadre des travaux pratiques.
L'objectif est d'apprendre à utiliser Hibernate pour faire des opérations de base avec une base de données.

Le projet utilise :

* Maven pour la gestion des dépendances
* Hibernate comme framework ORM
* JPA pour la persistance
* H2 comme base de données en mémoire
* IntelliJ IDEA comme IDE

---

## Structure du projet

Le projet contient :

* **Classe Produit**

  * id
  * nom
  * prix

* **Classe Categorie**

  * id
  * nom
  * relation OneToMany avec Produit

* **Classe App**

  * insertion des produits
  * lecture des produits
  * modification du prix
  * suppression d’un produit
  * recherche par plage de prix

---

## Fonctionnalités réalisées

Ce projet permet de :

* Créer une base de données automatiquement
* Ajouter des produits
* Afficher la liste des produits
* Modifier le prix d’un produit
* Supprimer un produit
* Rechercher des produits par prix
* Utiliser une relation entre Produit et Categorie

---

## Technologies utilisées

* Java
* Maven
* Hibernate
* JPA
* H2 Database
* IntelliJ IDEA

---

## Exécution du projet

Exécuter la classe :

```
App.java
```

Hibernate va :

* créer les tables
* insérer les données
* afficher les résultats dans la console

---

## Auteur

Basma Lech

---
