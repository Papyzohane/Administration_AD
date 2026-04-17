# Administration_AD
Ce projet présente la mise en place complète d'une infrastructure Active Directory complexe, réalisée dans le cadre du module R501. L'objectif est de simuler la gestion IT de deux entités distinctes et d'assurer l'interopérabilité entre elles.

📋 Scénario du projet

Mise en place d'une forêt Active Directory gérant deux domaines avec des politiques de sécurité et des besoins métiers différents :

    Domaine 1 : Lepal.local (Gestion d'un parc d'attractions avec 7 pôles métiers).

    Domaine 2 : Veto.local (Gestion d'une clinique vétérinaire).

🚀 Compétences techniques mises en œuvre

    Services de Domaine : Installation et configuration de contrôleurs de domaine sous Windows Server 2022 et 2019.

    Gestion des Objets : Création d'une structure d'Unités d'Organisation (OU), de groupes de sécurité et de listes d'utilisateurs basées sur un organigramme réel.

    Stratégies de Groupe (GPO) :

        Personnalisation des environnements (fonds d'écran dynamiques selon le métier).

        Restriction de sécurité (interdiction de l'accès au registre, modification d'écran de veille).

        Gestion des privilèges (délégation d'administration locale pour le pôle IT).

    Interconnexion : Mise en place d'une relation d'approbation (Trust Relationship) entre les deux forêts pour permettre l'accès aux ressources partagées.

📂 Architecture Système

L'environnement est composé de 3 machines virtuelles :

    SRV-2022 : Contrôleur de domaine principal (Lepal.local).

    SRV-2019 : Contrôleur de domaine secondaire (Veto.local).

    Win11-Client : Poste de test pour valider l'application des GPO et la connexion multi-domaines.

📦 Contenu du dépôt et ressources

Ce dépôt rassemble l'ensemble des livrables permettant de documenter et de reproduire cette infrastructure multi-domaines :

    Compte-rendu technique : Un document détaillé (PDF) expliquant la méthodologie, les choix d'architecture (IP, masques, hiérarchie) et les tests de validation de la relation d'approbation.

    Quelques ressources importantes: Organigrammes et Structure, Scripts PowerShell, Documentation GPO...
