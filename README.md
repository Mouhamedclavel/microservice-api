# 📘 Microservice API - Spring Boot

## 📝 Introduction
Ce projet s’inscrit dans le cadre d’un travail pratique visant à **mettre en œuvre un microservice** en utilisant **Java et Spring Boot**.  
L’objectif principal est de comprendre les principes fondamentaux de l’**architecture REST**, la **persistance des données avec JPA/Hibernate**, et l’**interaction entre les différentes couches** (contrôleur, service, repository).

Le projet met en avant deux entités principales :  
- **Sector** : représentant un domaine d’activité ou une filière.  
- **Classe** : représentant une classe académique rattachée à un secteur.  

## 🎯 Objectifs pédagogiques
À travers ce projet, l’étudiant apprend à :
1. Concevoir une **API RESTful** conforme aux standards.  
2. Utiliser **Spring Boot** pour la création rapide d’un microservice.  
3. Implémenter la **séparation des responsabilités** (Controller, Service, Repository).  
4. Gérer la **persistance des données** avec **JPA/Hibernate**.  
5. Comprendre l’**intégration d’un microservice** dans une architecture logicielle plus large.

## 🛠️ Technologies et outils
- **Java 17+**
- **Spring Boot 3+**
- **Spring Data JPA / Hibernate**
- **MySQL** (ou autre SGBD relationnel)
- **Maven**
- **IDE** : IntelliJ IDEA / Eclipse
- **Git & GitHub** pour la gestion de version

## 📂 Structure du projet

<img width="560" height="383" alt="image" src="https://github.com/user-attachments/assets/91867a5d-533f-4d21-9f27-fedda97f3406" />

## ⚙️ Configuration et exécution
1. **Configurer la base de données** dans `application.properties` :
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/microservice_db
   spring.datasource.username=root
   spring.datasource.password=
   spring.jpa.hibernate.ddl-auto=update
2: Compiler et lancer le projet :
mvn spring-boot:run

3:  Accéder à l’API (par défaut sur http://localhost:8080) :
GET /api/sectors → Obtenir la liste des secteurs

POST /api/sectors → Ajouter un nouveau secteur

GET /api/classes → Obtenir la liste des classes

POST /api/classes → Ajouter une nouvelle classe
