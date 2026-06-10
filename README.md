# lab-4
markdown_content = """# LAB-13 : Bypass de la Détection de Root Android avec Objection

> **Avertissement de sécurité :** Ce lab est réalisé dans un environnement contrôlé à des fins strictement pédagogiques. L'application cible appartient à la famille OWASP UnCrackable.

## 📝 Contexte et Introduction
Ce lab s'inscrit dans la continuité du **LAB 11 sur Frida**. Cette fois-ci, nous franchissons une étape supérieure en utilisant **Objection**, un toolkit d'exploration mobile basé sur le framework Frida. 

Alors que Frida nécessite l'écriture manuelle de scripts d'injection JavaScript (hooks), Objection fournit une interface en ligne de commande interactive capable d'automatiser les tâches de rétro-ingénierie et de test de pénétration les plus courantes. Parmi ces automatisations, le contournement (bypass) des mécanismes de détection de root est l'une des fonctionnalités les plus puissantes.

L'application cible reste dans la famille **OWASP UnCrackable (Level 1)**, et l'architecture globale repose sur un modèle client-serveur : un agent léger (`frida-server`) s'exécute sur l'appareil Android cible tandis qu'Objection pilote l'analyse depuis la machine de l'auditeur.

---

## 🎯 Objectifs du Laboratoire
1. **Installer** Objection et la suite d'outils Frida sur le poste de travail.
2. **Déployer et exécuter** le binaire `frida-server` adapté à l'architecture de l'émulateur Android.
3. **Établir et valider** la communication bidirectionnelle entre le PC et l'appareil mobile via ADB.
4. **Injecter le gadget Objection** au sein du processus de l'application cible dès son initialisation.
5. **Exécuter la routine automatisée** de bypass de la détection de root.
6. **Vérifier le succès de l'opération** et analyser le comportement de l'application avant/après injection.
7. **Comprendre les limitations** du hook au niveau de la couche d'abstraction Java et appréhender l'utilité de Frida pour le code natif (C/C++).

---

## 🛠️ Environnement de Travail

| Élément | Spécification / Détail |
| :--- | :--- |
| **Système PC** | Windows (PowerShell ou CMD avec privilèges requis) |
| **Appareil Android** | Émulateur Android (ex: Genymotion ou Android Studio AVD avec accès Root) |
| **Outils Requis** | Android Debug Bridge (ADB), Python 3.x, Frida, frida-server, Objection |
| **Langages sous-jacents** | Python (outils), JavaScript (moteur d'injection de Frida) |
| **Cible du Test** | Application Android OWASP UnCrackable App (avec détection active de Root) |

---

## 🚀 Guide Opérationnel Étape par Étape

### Étape 1 — Installation d'Objection

L'approche moderne et recommandée pour installer Objection consiste à utiliser `pipx`. Cet outil isole l'application et ses dépendances dans un environnement virtuel dédié, évitant ainsi de corrompre l'installation globale de Python sur votre système.
