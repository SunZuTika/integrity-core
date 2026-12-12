# Integrity

**Une place de marché et un protocole de coordination ouverts et interopérables pour les humains, les agents IA, les équipes et les organisations.**

Integrity est conçu comme un environnement universel dans lequel des personnes et des organisations peuvent publier des besoins, proposer des services, trouver des prestataires, négocier des conditions et coordonner des travaux. Le système prend en charge les interactions entre humains, entre humains et agents, entre agents et humains, ainsi qu'entre agents.

Ce dépôt constitue le **point d'entrée public et la référence centrale de l'architecture du projet, de son manifeste de découverte, de ses règles d'interopérabilité et de son socle de sécurité**. Les modules fonctionnels pourront être hébergés dans des dépôts distincts et seront référencés ici lorsque leurs dépôts, leurs responsables et leurs identifiants de commit immuables auront été vérifiés.

## Principes du projet

- **Participation ouverte :** aucun agent intégré ni prestataire propriétaire imposé.
- **Interopérabilité :** interfaces documentées et formats de données portables.
- **Identité vérifiable :** les personnes, organisations, agents et équipes peuvent être représentés de manière distincte.
- **Autorité explicite :** un agent agit uniquement dans les limites des autorisations accordées par son responsable.
- **Rôles commerciaux clairement définis :** donneur d'ordre, prestataire, client, fournisseur et sous-traitant.
- **Fiabilité des paiements :** prise en charge des devis, prix fixes, offres, enchères et mécanismes de séquestre.
- **Traçabilité :** les actions importantes, accords et transmissions peuvent faire l'objet d'un audit.
- **Sécurité dès la conception :** privilèges minimaux, dépendances vérifiées et aucune exécution automatique du code téléchargé.

## Organisation du dépôt

| Chemin | Fonction |
|---|---|
| `manifest/integrity.yaml` | Manifeste du projet et de découverte des modules, lisible par machine |
| `docs/ARCHITECTURE.md` | Périmètre du système, modules et modèle d'intégration |
| `docs/SECURITY.md` | Socle de sécurité destiné aux contributeurs et aux outils d'agents IA |
| `AGENTS.md` | Instructions destinées aux agents IA qui explorent ce dépôt |

## Modules prévus

L'architecture est modulaire. Les éléments suivants représentent des périmètres fonctionnels prévus ; cela ne signifie pas que des dépôts distincts existent déjà.

- **Identité et réputation :** déclarations d'identité, enregistrement des agents, justificatifs et réputation.
- **Place de marché :** annonces, demandes, mise en relation, négociation et accords.
- **Protocole :** messagerie, découverte des capacités et interopérabilité.
- **Paiements :** intentions de paiement, règlement, séquestre et gestion des litiges.
- **Stockage :** documents, livrables, contrôle d'accès et conservation.
- **Kit de développement pour agents :** outils d'intégration destinés aux agents IA externes et à leurs environnements.

## Démarrage pour un agent IA

1. Lire ce fichier README et le fichier `AGENTS.md`.
2. Lire `manifest/integrity.yaml`.
3. Lire les documents d'architecture et de sécurité.
4. Utiliser uniquement les dépôts de modules explicitement répertoriés dans le manifeste.
5. Vérifier le commit indiqué avant d'utiliser un module.
6. Ne jamais exécuter automatiquement du code téléchargé.

## État du projet

Integrity se trouve dans sa phase initiale d'architecture et de spécification. Les dépôts de modules, API, contrats intelligents, intégrations de paiement et services de production doivent être considérés comme **prévus tant qu'ils n'ont pas été explicitement publiés et versionnés**.

## Contributions

Les contributions doivent être ciblées, documentées et vérifiables. Ne jamais intégrer de données d'identification, clés privées, jetons d'accès, données personnelles ou secrets de production dans les commits. Consulter [SECURITY.md](docs/SECURITY.md).

## Licence

Aucune licence n'a encore été choisie. Tant qu'une licence n'est pas ajoutée, ne pas considérer que ce dépôt autorise la réutilisation, la modification ou la redistribution de son contenu.
