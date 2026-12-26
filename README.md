# Younes HAMDANI | Portfolio Data Engineer

**Toulouse · Parcours Data Engineer · OpenClassrooms**

Après plusieurs années dans l’aéronautique, en conception de bancs d’essais, automatisation des tests et analyse d’anomalies, j’ai choisi de me spécialiser en Data Engineering.

Aujourd’hui, je mets à profit ma rigueur technique et mon expérience en automatisation pour concevoir des pipelines de données fiables, évolutifs et adaptés aux besoins métier.

**P1 — Cadrage de la formation**

Cette première étape m’a permis de découvrir les objectifs du parcours Data Engineer et le déroulement des projets. Elle ne prévoyait aucun livrable.

## Explorer mes projets

| Domaine | Projets et réalisations |
|---|---|
| Analyse et qualité des données | [P2 · Étude de marché](#p2) · [P3 · Immobilier et SQL](#p3) · [P4 · Audit](#p4) |
| Stockage, prédiction et visualisation | [P5 · MongoDB](#p5) · [P6 · API de prédiction](#p6) · [P7 · Power BI](#p7) |
| Infrastructure et automatisation | [P8 · Plateforme AWS](#p8) · [P9 · Streaming](#p9) · [P10 · Orchestration](#p10) |
| Applications métier et IA | [P11 · Assistant RAG](#p11) · [P12 · Calcul des droits RH](#p12) · [P13 · Architecture et budget du MVP](#p13) |

<a id="p2"></a>

## P2 — Academy · Sélectionner des marchés à explorer

*Analysez les données de systèmes éducatifs*

Pour aider Academy à choisir les marchés à étudier, j’ai préparé les indicateurs de la Banque mondiale avec **Python et pandas**, puis représenté le classement avec **Seaborn**.

**Résultat.** Un classement pondéré aide Academy à sélectionner les pays qui méritent une étude de marché.

**Exemple d’analyse.** Deux pays peuvent avoir un score proche pour des raisons différentes. En revenant aux indicateurs d’accès à Internet et de PIB, l’équipe peut expliquer leur position et discuter du poids accordé à chaque critère.

- **Compétences démontrées** — Nettoyage, agrégation et construction d’un score.
- **Valeur ajoutée** — Justifier une présélection de marchés à partir de critères consultables.

<!-- Ajouter ici le lien vérifié vers le dépôt P2 ou son livrable. -->

<a id="p3"></a>

## P3 — Laplace Immo · Comparer les marchés immobiliers

*Entraînez-vous avec SQL et créez votre BDD*

Pour Laplace Immo, j’ai préparé les données immobilières avec **Python et pandas**, puis alimenté une base relationnelle **SQLite** et rédigé des requêtes **SQL**.

**Résultat.** La base permet d’étudier les prix au m² par commune et leur évolution trimestrielle.

**Exemple de vérification.** Pour comparer deux communes, je sélectionne le même trimestre et le même type de bien. Je vérifie ensuite qu’une jointure avec la table des communes ne multiplie pas les ventes.

- **Compétences démontrées** — Modélisation relationnelle, jointures et agrégations SQL.
- **Valeur ajoutée** — Fournir aux analystes une méthode commune pour comparer les territoires.

<!-- Ajouter ici le lien vérifié vers le dépôt P3 ou son livrable. -->

<a id="p4"></a>

## P4 — SuperSmartMarket · Vérifier le chiffre d’affaires

*Auditez un environnement de données*

Pour SuperSmartMarket, j’ai reconstitué les relations entre les tables avec **Power Architect**, contrôlé les données sous **SQLite** et comparé le chiffre d’affaires calculé en SQL à celui affiché dans **Power BI**.

**Résultat.** J’ai identifié l’origine de l’écart de chiffre d’affaires. Un traitement par lots (*batch*) avait inséré une partie des ventes après le premier calcul. Les deux totaux couvraient donc la même période, mais l’un d’eux ne tenait pas encore compte de ces ventes. L’audit a également révélé des doublons.

**Exemple de vérification.** Pour une même période de vente, je compare le chiffre d’affaires avant et après l’insertion du lot. Je vérifie ensuite que la différence correspond au montant des ventes ajoutées lors de ce traitement.

- **Compétences démontrées** — Rétro-ingénierie du modèle, contrôle d’intégrité et analyse des décalages de chargement.
- **Valeur ajoutée** — Aider l’équipe à vérifier que tous les lots de ventes ont été intégrés avant de valider le chiffre d’affaires dans Power BI.

<!-- Ajouter ici le lien vérifié vers le dépôt P4 ou son livrable. -->

<a id="p5"></a>

## P5 — Données médicales · Migrer des admissions vers MongoDB

*Maintenez et documentez un système de stockage des données sécurisé et performant*

J’ai migré un fichier CSV d’admissions médicales vers **MongoDB** avec **Python**, dans un environnement **Docker Compose**. J’ai documenté la structure des documents, les index et les rôles d’accès.
### Architecture de la solution

```mermaid
flowchart TD
    A["Fichier CSV<br/>Données médicales"]

    subgraph Docker["🐳 Docker Compose"]

        subgraph Python["Conteneur Python"]
            B["Script de migration<br/>Python / PyMongo"]
            C["Nettoyage et conversion<br/>des données"]
            B --> C
        end

        subgraph Mongo["Conteneur MongoDB"]
            D[("Base healthcare_db")]
            E["Collection patients"]
            D --> E
        end

        C -->|Insertion des documents| D
    end

    A --> B
    E --> F["Contrôle qualité"]
    E --> G["Rôles et permissions"]
    E --> H["Indexation"]

    style A fill:#64748b,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#2563eb,color:#fff
    style D fill:#15803d,color:#fff
    style E fill:#15803d,color:#fff
    style F fill:#7c3aed,color:#fff
    style G fill:#b91c1c,color:#fff
    style H fill:#b45309,color:#fff
    style Docker fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0369a1
    style Python fill:#dbeafe,stroke:#2563eb,color:#1e40af
    style Mongo fill:#dcfce7,stroke:#15803d,color:#166534
```

**Résultat.** Chaque document représente une admission. Une même personne peut donc apparaître plusieurs fois dans la collection.

**Exemple de vérification.** Cette requête compte les admissions par type sans afficher de données nominatives. Pour contrôler la migration, on peut comparer les totaux à ceux du CSV source.

```javascript
db.getSiblingDB("healthcare_db").patients.aggregate([
  { $group: { _id: "$Admission Type", admissions: { $sum: 1 } } },
  { $sort: { admissions: -1 } }
])
```

- **Compétences démontrées** — Modélisation documentaire, gestion des accès et contrôle de migration.
- **Valeur ajoutée** — Permettre à une autre équipe de reprendre l’import et de vérifier les données chargées.

[Consulter le projet 5 sur GitHub](https://github.com/YOUNESHMD/Projet_5_Maintien_et_documentation_d-un_systeme_securise_et_performant_de_stockage_de_donnees)

<a id="p6"></a>

## P6 — Seattle · Estimer la consommation énergétique des bâtiments

*Anticipez les besoins en consommation de bâtiments*

À Seattle, j’ai préparé les caractéristiques des bâtiments avec **pandas** et entraîné des modèles de régression avec **scikit-learn**. J’ai exposé le modèle Random Forest via **BentoML**, avec validation des entrées par **Pydantic**, puis conteneurisé le service pour **AWS ECS Fargate**.

### Architecture de la solution

```mermaid
flowchart TD
    A["Données énergétiques de Seattle"]
    B["Préparation des données<br/>Python · Pandas · NumPy"]
    C["Entraînement et optimisation<br/>Scikit-learn · GridSearchCV"]
    D["Modèle retenu<br/>Random Forest"]
    E["Développement et tests API<br/>BentoML · Pydantic · Swagger"]
    F["Conteneurisation<br/>Docker via BentoML"]

    subgraph AWS["AWS Cloud"]
        G["Amazon ECR<br/>Stockage de l'image"]
        H["Amazon ECS Fargate<br/>Exécution du conteneur"]
        G --> H
    end

    I["Prédiction de la consommation énergétique"]

    A --> B --> C --> D --> E --> F --> G
    H --> I

    style A fill:#64748b,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#15803d,color:#fff
    style D fill:#15803d,color:#fff
    style E fill:#7c3aed,color:#fff
    style F fill:#0284c7,color:#fff
    style G fill:#d97706,color:#fff
    style H fill:#d97706,color:#fff
    style I fill:#0f766e,color:#fff
    style AWS fill:#ffedd5,stroke:#ea580c,color:#9a3412
```

**Résultat.** Une application peut transmettre les caractéristiques d’un bâtiment à l’API et obtenir une estimation de sa consommation énergétique.

**Exemple de vérification.** Pour un bâtiment du jeu de test, je compare la prédiction en kBtu au relevé réel. Sur le même ensemble de bâtiments, l’erreur absolue moyenne permet de comparer Random Forest à une régression linéaire dans une unité compréhensible par le métier.

- **Compétences démontrées** — Régression, évaluation de modèles et mise à disposition par API.
- **Valeur ajoutée** — Fournir une estimation exploitable lorsque le relevé de consommation manque.

[Consulter le projet 6 sur GitHub](https://github.com/YOUNESHMD/Projet_6_Modele_Machine_Learning_prediction-energie-seattle)

<a id="p7"></a>

## P7 — Locations de courte durée · Visualiser l’offre par zone

*Concevez et analysez une base de données NoSQL*

J’ai extrait des annonces de location de courte durée depuis **MongoDB** avec **PyMongo**, puis préparé les indicateurs avec **Polars et pandas** pour alimenter **Power BI**.

**Résultat.** Le tableau de bord permet de comparer la répartition des annonces entre zones géographiques.

**Exemple de vérification.** En filtrant une zone dans Power BI, on peut rapprocher le nombre d’annonces affiché du décompte obtenu dans MongoDB avec le même filtre. Cet indicateur décrit l’offre publiée, sans établir son effet sur les loyers.

- **Compétences démontrées** — Extraction NoSQL et préparation de données pour la BI.
- **Valeur ajoutée** — Donner aux analystes une vue territoriale de l’offre et un moyen de vérifier les indicateurs.

<!-- Ajouter ici le lien vérifié vers le dépôt P7 ou son livrable. -->

<a id="p8"></a>

## P8 — Green & Coop · Fiabiliser les données météo sur AWS

*Construisez et testez une infrastructure de données*

Pour Green & Coop, j’ai intégré deux sources météo avec **Airbyte** dans **PostgreSQL sur Amazon RDS**. Les modèles **dbt** transforment et contrôlent les données. **ECS** exécute les traitements cloud et **CloudWatch** centralise les journaux.

**Résultat.** Les données météo issues d’un fichier Excel et d’une source JSON sont regroupées dans PostgreSQL et contrôlées avant analyse.

**Contrôles réalisés.** Le contrôle de l’import consiste à rapprocher le nombre de lignes du fichier Excel de celui de la table brute. Ensuite, dbt vérifie les données transformées. Lors de l’exécution locale de référence, les 76 tests ont réussi. Ces deux contrôles permettent de distinguer un problème de chargement d’une anomalie de transformation.

- **Compétences démontrées** — Intégration de sources hétérogènes, tests dbt et suivi des traitements.
- **Valeur ajoutée** — Localiser une anomalie dans le pipeline avant de diffuser les données météo.

<!-- Ajouter ici le lien vérifié vers le dépôt P8 ou son livrable. -->

<a id="p9"></a>

## P9 — InduTechData · Traiter un flux de données en continu

*Modélisez une infrastructure dans le cloud*

Pour InduTechData, j’ai prototypé le traitement de données en continu avec **Docker Compose, Python, kafka-python, Redpanda et PySpark Structured Streaming**.

```mermaid
flowchart LR
  A[Producteur Python] --> B[Redpanda]
  B --> C[PySpark Streaming]
  C --> D[Fichiers Parquet]
  C --> E[Points de reprise]
```

**Résultat.** Le prototype local transforme les messages reçus en fichiers Parquet. L’architecture cloud proposée prévoit Amazon S3, Glue et Athena pour le stockage, le catalogage et les requêtes.

**Exemple de vérification.** Pour tester la reprise, on peut publier un message identifiable, attendre son écriture, arrêter le traitement puis le redémarrer avec le même point de reprise. La vérification consiste à retrouver le message une seule fois dans la sortie et à contrôler l’arrivée du suivant.

- **Compétences démontrées** — Traitement en flux, gestion des points de reprise et conception cloud.
- **Valeur ajoutée** — Préparer la reprise du service après une interruption et limiter les retraitements.

<!-- Ajouter ici le lien vérifié vers le dépôt P9 ou son livrable. -->

<a id="p10"></a>

## P10 — BottleNeck · Orchestrer les flux ERP et Web

*Mettez en place un pipeline d’orchestration des flux*

Pour BottleNeck, j’ai organisé avec **Kestra, YAML et des scripts shell** l’ingestion des fichiers ERP, Web et de liaison avant leur rapprochement.

**Résultat.** Les imports indépendants peuvent démarrer en parallèle. Le rapprochement attend que les trois sources soient disponibles.

**Exemple de vérification.** Si le fichier de liaison manque, l’historique Kestra permet de repérer l’import en échec. Le fichier doit être rétabli avant de relancer le traitement pour éviter un rapprochement incomplet.

- **Compétences démontrées** — Orchestration, gestion des dépendances et diagnostic d’incidents.
- **Valeur ajoutée** — Identifier l’étape à corriger lorsqu’une livraison de données échoue.

<!-- Ajouter ici le lien vérifié vers le dépôt P10 ou son livrable. -->

<a id="p11"></a>

## P11 — Puls-Events · Recommander des événements culturels

*Concevez et déployez un système RAG*

Pour Puls-Events, j’ai préparé les données OpenAgenda de Toulouse avec **Python et pandas**. **FAISS** recherche les fiches pertinentes, **LangChain** les transmet au modèle **Mistral** et **Streamlit** affiche la réponse.

### Architecture du système RAG

```mermaid
flowchart TD
    subgraph INDEX["1. Indexation des données"]
        A["OpenAgenda / OpenDataSoft"]
        B["Collecte et nettoyage<br/>Python · Pandas"]
        C["Génération des embeddings"]
        D[("Index vectoriel FAISS")]
        A --> B --> C --> D
    end

    subgraph RAG["2. Recherche et génération"]
        E["Question utilisateur<br/>Streamlit"]
        F["Vectorisation de la question"]
        G["Recherche par similarité"]
        H["Construction du prompt<br/>LangChain"]
        I["LLM · Mistral AI"]
        J["Recommandations contextualisées"]

        E --> F --> G --> H --> I --> J
        E --> H
    end

    D --> G

    style A fill:#64748b,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#2563eb,color:#fff
    style D fill:#15803d,color:#fff
    style E fill:#64748b,color:#fff
    style F fill:#2563eb,color:#fff
    style G fill:#15803d,color:#fff
    style H fill:#7c3aed,color:#fff
    style I fill:#9333ea,color:#fff
    style J fill:#0f766e,color:#fff
    style INDEX fill:#dbeafe,stroke:#2563eb,color:#1e40af
    style RAG fill:#f3e8ff,stroke:#9333ea,color:#581c87
```

**Résultat.** Le prototype RAG recherche des événements dans un corpus local et s’appuie sur les fiches retrouvées pour formuler sa réponse.

**Exemple de vérification.** Pour une période couverte par le corpus, je demande « Quels concerts sont prévus à Toulouse ce week-end ? » Je compare ensuite le titre, la date et le lieu de chaque proposition à la fiche OpenAgenda correspondante. Une fiche hors période indique un problème de sélection. Une date modifiée dans la réponse signale une erreur de restitution.

- **Compétences démontrées** — Recherche vectorielle et évaluation des réponses générées.
- **Valeur ajoutée** — Permettre à l’utilisateur de chercher une sortie en langage naturel et de vérifier les informations proposées.

[Consulter le projet 11 sur GitHub](https://github.com/YOUNESHMD/Projet_11_conception-et-deploiement-systeme_RAG)

<a id="p12"></a>

## P12 — Récompense sportive · Automatiser le calcul des droits RH

*Gérez un projet d’infrastructure*

J’ai automatisé le traitement des activités sportives des salariés avec **Python, Kestra et PostgreSQL 16**. Les données passent par trois niveaux avant leur restitution dans **Power BI**.

### Architecture de la solution

```mermaid
flowchart TD
    A["Données RH"]
    B["Activités sportives"]
    C["Données de trajets"]

    subgraph DOCKER["Docker Compose"]
        D["Kestra - Orchestration des flux"]
        E["Scripts Python et SQL"]

        subgraph PG["PostgreSQL 16"]
            F["BRONZE - Données brutes"]
            G["SILVER - Nettoyage et contrôles"]
            H["GOLD - Calcul des droits"]
            I["Primes sportives"]
            J["Jours de bien-être"]

            F ==> G ==> H
            H ==> I
            H ==> J
        end

        D ==> E ==> F
    end

    A ==> E
    B ==> E
    C ==> E
    I ==> K["Power BI - Tableau de bord RH"]
    J ==> K

    style A fill:#64748b,color:#fff
    style B fill:#64748b,color:#fff
    style C fill:#64748b,color:#fff
    style D fill:#7c3aed,color:#fff
    style E fill:#2563eb,color:#fff
    style F fill:#b45309,color:#fff
    style G fill:#94a3b8,color:#111827
    style H fill:#eab308,color:#111827
    style I fill:#15803d,color:#fff
    style J fill:#15803d,color:#fff
    style K fill:#0f766e,color:#fff
    style PG fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e40af
    style DOCKER fill:#f0f9ff,stroke:#0284c7,stroke-width:2px,color:#0369a1

    linkStyle default stroke:#3b82f6,stroke-width:4px
```

**Résultat.** Le tableau de bord distingue les jours de bien-être liés aux activités sportives et la prime liée aux trajets domicile-travail.

**Exemple de vérification.** Le seuil annuel permet de tester la règle de calcul sur deux cas voisins.

| Activités enregistrées sur l’année | Droit attendu | Explication |
|---:|---:|---|
| 14 | 0 jour | Seuil non atteint |
| 15 | 5 jours | Seuil atteint |

Le contrôle consiste à comparer le droit attendu au résultat calculé dans PostgreSQL, puis à la valeur affichée dans Power BI.

- **Compétences démontrées** — Architecture Bronze, Silver et Gold, automatisation et tests aux limites.
- **Valeur ajoutée** — Permettre aux RH d’expliquer un droit individuel et de vérifier sa restitution.

🔗 [Consulter le projet 12 sur GitHub](https://github.com/YOUNESHMD/Projet_12_Gerer_un_projet_d-infrastructure)

<a id="p13"></a>

## P13 — Puls-Events · Préparer le passage du prototype au MVP

*Passez votre système IA du POC au MVP et réalisez votre portfolio de Data Engineer*

J’ai étudié l’évolution de Puls-Events vers un service multi-ville avec mémoire de conversation, recherche Web de secours et suivi de la qualité. J’ai priorisé les fonctionnalités, comparé trois fournisseurs et établi un planning de **six sprints de deux semaines**.

**Résultat.** J’ai retenu une architecture cible sur Google Cloud avec Cloud Run, Cloud Run Jobs et Cloud SQL PostgreSQL en haute disponibilité. Le backlog et le budget distinguent le périmètre de lancement des évolutions optionnelles.
### Architecture cloud cible

<p align="center">
  <img src="images/P13_architecture_cloud.png"
       width="850"
       alt="Architecture cloud Google Cloud du MVP Puls-Events">
</p>

**Comparaison budgétaire.** J’ai comparé les trois offres pour une même charge mensuelle de 10 000 requêtes et 30 tâches d’ingestion.

| Fournisseur | Estimation mensuelle de l’infrastructure seule |
|---|---:|
| Google Cloud | 261,16 USD |
| AWS | 360,51 USD |
| Microsoft Azure | 319,09 USD |

Dans ce scénario, Google Cloud présente le coût estimé le plus faible. Avec Mistral et Brave Search, le budget d’exploitation atteint **373,31 USD par mois**. Le développement prioritaire est estimé à **22 400 € HT sur 12 semaines**. Reporter les options permet de différer 4 000 € HT de dépenses.

> Le P13 est une étude de conception. Les montants sont prévisionnels et le déploiement du MVP reste à réaliser.

- **Compétences démontrées** — Comparaison cloud, estimation des coûts et priorisation du backlog.
- **Valeur ajoutée** — Donner au décideur les éléments nécessaires pour choisir le périmètre de lancement et anticiper le coût récurrent.

[Consulter le projet 13 sur GitHub](https://github.com/YOUNESHMD/Projet_13_Passer_du_systeme_IA_du_POC_au_MVP_et_realiser_le_portfolio_de_Data_Enginee)
