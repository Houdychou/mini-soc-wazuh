# Mini-SOC Wazuh — Détection et analyse d'événements de sécurité

Projet académique individuel réalisé en B2 cybersécurité à Oteria Cyber School, en octobre 2026.

L'objectif est de découvrir le fonctionnement d'un environnement de supervision de sécurité : centraliser les événements d'un poste Windows, observer les alertes dans Wazuh et analyser les événements générés lors de tests en laboratoire.

## Environnement technique

- VMware Workstation, réseau NAT (VMnet8).
- Ubuntu Server 22.04 LTS : 4 vCPU, 8 Go de RAM, 50 Go de stockage.
- Wazuh : installation all-in-one (Manager, Indexer et Dashboard).
- Windows 11 Professionnel : VM dédiée avec un agent Wazuh.

## Architecture

![Architecture du mini-SOC](architecture.png)

Le serveur Ubuntu centralise les événements transmis par l'agent Windows. Le dashboard est accessible depuis le navigateur du poste principal.

J'ai d'abord testé l'agent sur mon PC principal, puis créé une VM Windows dédiée afin de séparer les tests de mon environnement personnel.

![Agent Windows-Client actif](agent-windows.png)

## Scénarios de détection

### 1. Échec d'ouverture de session Windows

- **Test :** saisie volontaire d'un mauvais mot de passe sur la VM Windows-Client.
- **Résultat :** alerte d'échec de connexion dans Wazuh (règle 60122, niveau 5).
- **Événement Windows associé :** Event ID 4625.

![Détection d'un échec de connexion](echec-connexion.png)

Un échec de connexion ne suffit pas à caractériser une attaque. Il constitue un événement à examiner dans son contexte.

### 2. Surveillance de l'intégrité des fichiers (FIM)

- **Test :** configuration de la surveillance en temps réel du dossier `C:\Wazuh-Test`, puis modification du fichier `test.txt`.
- **Résultat :** événement `modified` et alerte de changement de somme de contrôle (règle 550, niveau 7).

![Détection d'une modification de fichier](fim.png)

## Diagnostic d'un problème de communication

Lors de l'ajout de la VM Windows, le service de l'agent fonctionnait, mais la machine n'apparaissait pas dans le dashboard.

1. Consultation des logs de l'agent : impossibilité de joindre le service d'enrôlement sur le port TCP 1515.
2. Test de connectivité depuis Windows.
3. Vérification des ports en écoute sur le serveur Ubuntu.
4. Redémarrage du service Wazuh et vérification de la remise en écoute du port.
5. Validation de l'état actif de l'agent dans le dashboard.

Cette démarche m'a appris à consulter les logs et à vérifier la connectivité et l'état des services avant d'envisager une réinstallation.

## Limites et pistes d'amélioration

Il s'agit d'un laboratoire d'apprentissage, et non d'un SOC de production : un seul endpoint dédié et deux scénarios de détection ont été testés. Les prochaines pistes seraient d'ajouter d'autres endpoints, de tester des règles personnalisées et d'étudier des scénarios de détection plus avancés.

Ce dépôt documente les manipulations et les résultats du projet, sans distribuer de machines virtuelles ni de configurations sensibles.
