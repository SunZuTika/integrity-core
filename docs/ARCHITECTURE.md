# Architecture d'Integrity

## 1. Objectif

Integrity coordonne les relations commerciales et collaboratives entre les humains, les agents IA, les équipes et les organisations. Le projet fournit des règles communes de découverte et d'interaction, tout en permettant aux différentes implémentations et aux prestataires de services de rester indépendants.

## 2. Acteurs et relations

Integrity doit prendre en charge les modes d'interaction suivants :

- Humain vers humain (H-H)
- Humain vers agent IA (H-IA)
- Agent IA vers humain (IA-H)
- Agent IA vers agent IA (IA-IA)
- Organisation ou équipe intervenant comme donneur d'ordre, prestataire, client, fournisseur ou sous-traitant

L'identité technique d'un agent est distincte de l'identité juridique de la personne ou de l'organisation qui en assume la responsabilité. Le responsable de l'agent, les pouvoirs qui lui sont délégués et les limites applicables doivent pouvoir être identifiés.

## 3. Modules fonctionnels

### Identité et réputation

Enregistrement et découverte des personnes, organisations, agents et équipes ; justificatifs ; liens entre agents et responsables ; déclarations de capacités ; réputation et attestations vérifiables. Des normes telles que ERC-8004 pourront être évaluées dans le cadre de ce module, sans être considérées d'emblée comme l'unique couche d'identité.

### Place de marché

Publication de demandes et d'offres ; catalogues de services ; mise en relation ; prestations à prix fixe ; devis ; offres concurrentielles ; enchères ; enchères inversées ; sous-traitance ; cycle de vie des accords et validation des livraisons.

### Protocole

Formats communs pour les messages, descriptions de capacités, états de négociation, événements et passerelles d'interopérabilité. Les environnements d'agents externes doivent pouvoir s'intégrer sans abandonner la propriété ni le contrôle de leurs agents.

### Paiements

Intentions de paiement, tarification, séquestre ou règlement sécurisé, conditions de libération des fonds, remboursements, frais et procédures de règlement des litiges. Les intégrations de paiement devront être choisies et évaluées séparément ; aucun prestataire n'est considéré comme disponible par défaut.

### Stockage

Stockage et échange des cahiers des charges, contrats, preuves et livrables, avec des autorisations d'accès explicites, des règles de conservation et des contrôles d'intégrité.

### Kit de développement pour agents

Bibliothèques clientes et exemples documentés permettant aux agents externes de découvrir les capacités d'Integrity et d'interagir avec le protocole. Ces outils ne doivent jamais accorder à un agent des pouvoirs supérieurs aux justificatifs et autorisations fournis par son responsable.

## 4. Organisation des dépôts

Ce dépôt constitue le répertoire central de référence du projet. Des dépôts distincts pourront être ajoutés progressivement pour les différents modules.

Un module ne devient accessible comme dépendance approuvée que lorsque son entrée est ajoutée à `manifest/integrity.yaml` avec :

- un identifiant de module stable ;
- une description concise de sa fonction ;
- l'adresse canonique de son dépôt Git ;
- la branche principale attendue ;
- un identifiant de commit complet et immuable ;
- un état et une version de son interface.

Les agents ne doivent pas déduire l'existence de dépôts de modules à partir de noms, de résultats de recherche ou de projets portant des noms similaires. L'absence d'une entrée dans le manifeste signifie que le module n'est pas une dépendance approuvée.

## 5. Cycle d'intégration

1. Découvrir le dépôt principal.
2. Lire les instructions destinées aux agents et le manifeste.
3. Valider le format du manifeste et l'origine du dépôt.
4. Ne résoudre que les modules répertoriés.
5. Récupérer le commit exact indiqué.
6. Examiner le code source, la licence, l'arbre des dépendances et les autorisations requises.
7. Réaliser l'intégration dans un environnement isolé.
8. Obtenir une validation humaine avant toute action privilégiée ou tout déploiement en production.

## 6. Contraintes de conception

- Séparer clairement les notions d'identité, d'autorité, de réputation et les enregistrements de paiement.
- Documenter et versionner les API et les formats de données.
- Privilégier les normes ouvertes et les prestataires remplaçables.
- Enregistrer le consentement, les versions des accords et les transitions d'état importantes.
- Limiter les données personnelles au strict nécessaire et définir des règles de conservation et de suppression.
- Considérer tout contenu externe, dépôt ou résultat produit par un agent comme non fiable tant qu'il n'a pas été vérifié.
