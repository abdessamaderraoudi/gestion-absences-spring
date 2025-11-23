# 🎓 Système de Gestion des Absences - FSTT

Application web de gestion des absences des étudiants développée avec Spring Boot 3, Thymeleaf et MySQL.

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.0-brightgreen)
![MySQL](https://img.shields.io/badge/MySQL-8.0-blue)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-3.1-green)

## 📋 Description

Cette application permet de gérer les étudiants et leurs absences au sein de la Faculté des Sciences et Techniques de Tanger (FSTT). Elle offre une interface moderne et intuitive basée sur le thème Bootstrap Materia.

## ✨ Fonctionnalités

### Gestion des Étudiants
- ✅ Ajouter un étudiant (nom, prénom, CNE, filière)
- ✅ Modifier les informations d'un étudiant
- ✅ Supprimer un étudiant
- ✅ Consulter la liste complète des étudiants
- ✅ Voir les absences par étudiant

### Gestion des Absences
- ✅ Enregistrer une absence (date, matière, nombre d'heures)
- ✅ Marquer une absence comme justifiée/non justifiée
- ✅ Modifier une absence existante
- ✅ Supprimer une absence
- ✅ Consulter toutes les absences
- ✅ Filtrer les absences par étudiant

## 🛠️ Technologies Utilisées

- **Backend**: Spring Boot 3.x
- **Frontend**: Thymeleaf, Bootstrap 5 (Materia theme)
- **Base de données**: MySQL 8.0
- **ORM**: Spring Data JPA / Hibernate
- **Build**: Maven
- **Lombok**: Pour réduire le code boilerplate

## 📦 Structure du Projet

```
spring-etud/
├── src/main/java/ma/fstt/spring_etud/
│   ├── controller/
│   │   ├── HomeController.java
│   │   ├── EtudiantController.java
│   │   └── AbsenceController.java
│   ├── entity/
│   │   ├── Etudiant.java
│   │   └── Absence.java
│   ├── repository/
│   │   ├── EtudiantRepository.java
│   │   └── AbsenceRepository.java
│   ├── service/
│   │   ├── EtudiantService.java
│   │   └── AbsenceService.java
│   └── SpringEtudApplication.java
├── src/main/resources/
│   ├── templates/
│   │   ├── index.html
│   │   ├── etudiant/
│   │   │   ├── list.html
│   │   │   └── form.html
│   │   └── absence/
│   │       ├── list.html
│   │       ├── form.html
│   │       └── par-etudiant.html
│   └── application.properties
└── pom.xml
```

## 🚀 Installation et Démarrage

### Prérequis

- Java 17 ou supérieur
- Maven 3.6+
- MySQL 8.0+
- IDE (IntelliJ IDEA, Eclipse, VS Code)

### Étapes d'installation

1. **Cloner le repository**
```bash
git clone https://github.com/MEHDILAGHRISSI/gestion-absences-fstt.git
cd gestion-absences-fstt
```

2. **Configurer la base de données**

Créer une base de données MySQL :
```sql
CREATE DATABASE gestion_absences;
```

3. **Configurer application.properties**

Modifier le fichier `src/main/resources/application.properties` :
```properties
spring.application.name=spring-etud

# MySQL Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/spring_etud?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
spring.datasource.username=root
spring.datasource.password=votre_mot_de_passe

# JPA / Hibernate
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect

# Thymeleaf
spring.thymeleaf.cache=false
```

4. **Compiler et lancer l'application**
```bash
mvn clean install
mvn spring-boot:run
```

5. **Accéder à l'application**

Ouvrir votre navigateur et aller sur : `http://localhost:8080`



## 🗃️ Modèle de Données

### Entité Etudiant
```java
- id (Long, Primary Key)
- nom (String, required)
- prenom (String, required)
- cne (String, optional)
- filiere (String, optional)
- absences (List<Absence>, OneToMany)
```

### Entité Absence
```java
- id (Long, Primary Key)
- dateAbsence (LocalDate, required)
- matiere (String)
- nbrHeures (Integer)
- justifiee (boolean)
- etudiant (Etudiant, ManyToOne, required)
```

## 🎨 Interface Utilisateur

L'interface utilise le thème **Materia** de Bootswatch pour un design moderne et Material Design :
- Navbar colorée avec navigation intuitive
- Cards avec ombres et effets hover
- Tableaux responsives
- Formulaires avec validation
- Badges colorés pour les statuts
- Icônes Font Awesome

## 📝 Routes de l'Application

| Route | Méthode | Description |
|-------|---------|-------------|
| `/` | GET | Page d'accueil |
| `/etudiants` | GET | Liste des étudiants |
| `/etudiants/new` | GET | Formulaire nouvel étudiant |
| `/etudiants` | POST | Enregistrer un étudiant |
| `/etudiants/edit/{id}` | GET | Formulaire modification étudiant |
| `/etudiants/delete/{id}` | GET | Supprimer un étudiant |
| `/absences` | GET | Liste des absences |
| `/absences/new` | GET | Formulaire nouvelle absence |
| `/absences` | POST | Enregistrer une absence |
| `/absences/edit/{id}` | GET | Formulaire modification absence |
| `/absences/delete/{id}` | GET | Supprimer une absence |
| `/absences/etudiant/{id}` | GET | Absences d'un étudiant |




## 👨‍💻 Auteur

**Votre Nom**
- GitHub: [@MEHDILAGHRISSI](https://github.com/MEHDILAGHRISSI)
- Email: laghrissi.mehdi@etu.uae.ac.ma


 ---
## 🏫 Contexte

Projet développé dans le cadre d'un mini-atelier Spring Boot à la Faculté des Sciences et Techniques de Tanger (FSTT).


