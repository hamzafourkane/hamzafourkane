<p align="center">
  <img src="./banniere.svg" width="100%" alt="Hamza Fourkane — Ingénierie logicielle · Salé, Maroc">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/hamza-fourkane-5731222b3/"><strong>LinkedIn ↗</strong></a>
  &nbsp; · &nbsp;
  <a href="mailto:Hamzafourkane1@gmail.com"><strong>Me contacter ↗</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/hamzafourkane?tab=repositories"><strong>Tous mes dépôts ↗</strong></a>
</p>

<!-- presentation:start -->

> **PFE de 6 mois · Février 2027** · Rabat, Casablanca ou en hybride<br>
> Développement full-stack, IA ou ingénierie des données

Élève-ingénieur en dernière année à l’EMSI Rabat (DDSI), certifié Oracle OCP Java SE 17, je suis spécialisé en développement Full-Stack, en architectures distribuées et en intelligence artificielle appliquée. Mes principales technologies sont **Java, Spring Boot, React et Python**.

**Projet de fin d’année en cours.** Je développe une plateforme distribuée de traitement des transactions avec Spring Boot et Kafka. Je travaille sur la traçabilité de chaque opération et la prévention des doublons.

<!-- presentation:end -->

## Projets à explorer

| Projet | Ce qu’on peut suivre dans le code |
| --- | --- |
| [**API bancaire Spring Boot**](https://github.com/hamzafourkane/spring-boot-banking-api) | Un virement effectué via GraphQL apparaît dans l’historique consulté en gRPC. REST, GraphQL, gRPC et SOAP utilisent les mêmes règles métier. |
| [**UrgenceNet**](https://github.com/hamzafourkane/urgencenet-streaming-lakehouse) | Le parcours des événements hospitaliers, de l’ingestion avec Kafka au calcul d’indicateurs et à l’analyse de graphes avec Spark. |
| [**Order Kafka Service**](https://github.com/hamzafourkane/order-kafka-service) | La publication d’une commande par une API Spring Boot et sa lecture par deux groupes de consommateurs indépendants. |
| [**Détection des maladies des plantes**](https://github.com/hamzafourkane/classification-des-plantes) | La préparation d’une image de feuille, sa classification avec TensorFlow et la consultation de l’historique dans Streamlit. |
| [**RendezUp**](https://github.com/hamzafourkane/RendezUp) | La gestion des services et des rendez-vous par une API Express avec MongoDB et des droits distincts selon le rôle. |
| [**LeagueSphere**](https://github.com/hamzafourkane/LeagueSphere) | Le lien entre les résultats des matchs, le classement des équipes et les publications des supporters dans une application ASP.NET Core MVC. |

<details>
<summary><strong>Dans le code · Comment une commande arrive-t-elle au stock et aux notifications ?</strong></summary>

Dans [Order Kafka Service](https://github.com/hamzafourkane/order-kafka-service), le producteur utilise l’identifiant de la commande comme clé du message. Les deux groupes de consommateurs enregistrent séparément leur position dans le flux.

```mermaid
flowchart LR
    A["POST /api/v1/orders"] --> B["OrderEventProducer"]
    B --> C["orders.created"]
    C --> D["Gestion du stock"]
    C --> E["Notifications"]
    classDef event fill:#112c38,stroke:#72f5cb,color:#e6fff7
    class C event
```

Pour observer ce découplage, on peut comparer la progression des groupes `inventory-service-group` et `notification-service-group` après l’envoi d’une commande. Une réponse de l’API ne garantit pas que les deux traitements sont terminés.

</details>

## Expériences en entreprise

**SNRT · Développement logiciel et IA** · Août à septembre 2026<br>
J’ai développé une plateforme de gestion d’archives documentaires et audio (MAM) avec Python, FastAPI et React, déployée sur Linux avec Docker. La recherche hybride fusionne plusieurs classements avec la méthode RRF. Le pipeline RAG utilise ChromaDB et des modèles locaux via Ollama pour répondre aux questions sur les archives. J’ai livré des tests reproductibles et la documentation technique.

**Geofondat · Développement web et systèmes d’information** · Septembre à octobre 2025<br>
J’ai analysé les besoins des équipes puis développé des API REST en Java et Spring Boot pour suivre les commandes, les fournisseurs et l’inventaire des équipements. J’ai automatisé les échanges de données entre ces modules reliés à une base SQL.

**Agence Nieme Conseil · Développement web** · Mai à juin 2024<br>
J’ai développé des formulaires et leur traitement en PHP et MySQL, puis corrigé des anomalies sur des sites clients dans une équipe qui utilisait Git.

## Environnement technique

<!-- technologies:start -->

**Technologies principales** · Java 17 · Spring Boot · Python · FastAPI · C# / .NET · React · Angular · TypeScript · SQL / PL/SQL · PostgreSQL · Docker · Linux · Git

<!-- technologies:end -->

| Domaine | Technologies | Exemple |
| --- | --- | --- |
| Développement full-stack | C# · ASP.NET Core MVC · SQL Server | [LeagueSphere](https://github.com/hamzafourkane/LeagueSphere) |
| Services distribués | Java · Spring Boot · OpenFeign · Eureka | [Services bancaires](https://github.com/hamzafourkane/microservices-bank-app) |
| Traitement par lots | Spring Batch · JDBC · H2 | [Import CSV et rapport PDF](https://github.com/hamzafourkane/customer-batch-pipeline) |
| Messagerie | JMS · ActiveMQ | [Files et abonnements](https://github.com/hamzafourkane/springboot-jms-activemq-service) |
| Données | PySpark · Kafka · MinIO · Parquet | [UrgenceNet](https://github.com/hamzafourkane/urgencenet-streaming-lakehouse) |
| Interfaces web | React · Recharts · JavaScript | [HealthTrack](https://github.com/hamzafourkane/SanteConnect) |
| Applications de bureau | Java Swing · JDBC · MySQL | [BiblioTech](https://github.com/hamzafourkane/gestion-des-bibliotheques) |

<details>
<summary><strong>Formation, certifications et langues</strong></summary>

- **EMSI Rabat** · Informatique et réseaux, option Développement digital et systèmes d’information (DDSI), depuis 2024.
- **ISTA Rabat** · Technicien spécialisé en développement web full-stack, 2022–2024.
- **Oracle Certified Professional (OCP) Java SE 17 Developer** · Septembre 2026.
- **Introduction to Big Data** · Université de Californie à San Diego, mai 2026.
- **Python for Data Science, AI & Development** · IBM, mai 2025.

**Langues** · Arabe (langue maternelle), français et anglais (courants).

</details>
