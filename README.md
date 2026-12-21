<p align="center">
  <img src="./banniere.svg" width="100%" alt="Hamza Fourkane — Ingénierie logicielle, backend et IA appliquée · Salé, Maroc">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/hamza-fourkane-5731222b3/"><strong>LinkedIn ↗</strong></a>
  &nbsp; · &nbsp;
  <a href="mailto:Hamzafourkane1@gmail.com"><strong>Me contacter ↗</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/hamzafourkane?tab=repositories"><strong>Tous mes dépôts ↗</strong></a>
</p>

> **Stage de fin d’études · Février 2027 · 5 à 6 mois au Maroc**<br>
> Je cherche à rejoindre une équipe qui développe des services backend en Java ou des applications de recherche par IA.

Je suis **Hamza**, élève-ingénieur en dernière année à l’**EMSI Rabat**, certifié **Oracle Java SE 17**. Deux questions ont guidé mes derniers projets. Comment retrouver une archive audio à partir d’une question en langage naturel ? Comment faire circuler une commande entre plusieurs services sans les obliger à avancer au même rythme ?

## Projets à explorer

| Projet | Ce qu’on peut suivre dans le code |
| --- | --- |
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
J’ai développé une application de recherche dans des archives documentaires et audio. Le moteur fusionne plusieurs classements de résultats avec la méthode RRF, puis un pipeline RAG exploite les documents trouvés avec ChromaDB et des modèles locaux servis par Ollama. J’ai aussi livré les tests et la documentation technique.

**Geofondat · Développement web et systèmes d’information** · Septembre à octobre 2025<br>
J’ai conçu des API REST en Java et Spring Boot pour centraliser les commandes, les fournisseurs et les équipements. J’ai automatisé les échanges de données entre ces activités pour faciliter leur suivi.

**Agence Nieme Conseil · Développement web** · Mai à juin 2024<br>
J’ai développé des formulaires et leur traitement en PHP et MySQL, puis corrigé des anomalies sur des sites clients dans une équipe qui utilisait Git.

## Environnement technique

| Domaine | Technologies | Exemple |
| --- | --- | --- |
| Services distribués | Java · Spring Boot · OpenFeign · Eureka | [Services bancaires](https://github.com/hamzafourkane/microservices-bank-app) |
| Traitement par lots | Spring Batch · JDBC · H2 | [Import CSV et rapport PDF](https://github.com/hamzafourkane/customer-batch-pipeline) |
| Messagerie | JMS · ActiveMQ | [Files et abonnements](https://github.com/hamzafourkane/springboot-jms-activemq-service) |
| Données | PySpark · Kafka · MinIO · Parquet | [UrgenceNet](https://github.com/hamzafourkane/urgencenet-streaming-lakehouse) |
| Interfaces web | React · Recharts · JavaScript | [HealthTrack](https://github.com/hamzafourkane/SanteConnect) |

<details>
<summary><strong>Formation, certifications et langues</strong></summary>

- **EMSI Rabat** · Informatique et réseaux, option Développement digital et systèmes d’information, depuis 2024.
- **ISTA Rabat** · Technicien spécialisé en développement web full-stack, 2022–2024.
- **Oracle Certified Professional, Java SE 17 Developer** · Septembre 2026.
- **Introduction to Big Data** · Université de Californie à San Diego, mai 2026.
- **Python for Data Science, AI & Development** · IBM, mai 2025.

**Langues** · Arabe (langue maternelle), français et anglais (courants).

</details>
