
# Bienvenue sur le Wiki de pyLogBook-HAMRADIO 📻💻

Ce Wiki centralise toute la documentation technique, la philosophie d'architecture pour la station **F4NST** (Anthony). 

L'objectif de ce projet est de maintenir un carnet de trafic radioamateur ultra-léger, moderne, ouvert et totalement autonome, capable de s'adapter à toutes les philosophies d'utilisation (Station fixe au QRA, expéditions SOTA/FFF, ou informatique de récupération).

---

## 🌍 Compatibilité Globale & Multiplateforme

Le cœur de `pyLogBook` repose sur du code **Python 3 pur** et une base de données ouverte au format **CSV**. Cette architecture garantit que l'application s'exécute nativement et sans modification sur la quasi-totalité des systèmes d'exploitation du marché :

*   **Linux (Toutes distributions) :** Compatibilité totale avec les environnements graphiques modernes ou les configurations minimales.
*   **BSD :** Fonctionnement validé sur les systèmes de la famille BSD.
*   **Windows :** Support natif (multiplateforme) avec détection automatique de l'interface.

### 🧪 Environnements Réels Déjà Testés et Validés :
Pour rassurer les utilisateurs sur la flexibilité du script, `pyLogBook` a été déployé, éprouvé et validé avec succès sur ces configurations très variées :
1.  **Lubuntu (64 bits) :** Utilisation fluide en station fixe au QRA avec l'interface graphique.
2.  **FreeBSD 14 :** Testé et validé, prouvant la portabilité du code sur les architectures Unix non-Linux.
3.  **Debian 12 (Mode TTY Pur / 32 bits) :** Optimisé pour fonctionner en mode console texte pur sur du matériel ultra-léger de récupération (Asus EeePC), démontrant sa sobriété numérique sur le terrain.

---

## 🧭 Sommaire de la Documentation

### 💻 [1. Guide d'Installation Généraliste](https://github.com/Anthony-F4NST/pyLogBook-HAMRADIO/wiki/Installation%E2%80%90Generale)
Comment déployer et lancer les deux versions du script en quelques secondes sur votre système (Linux, Windows, BSD), avec la gestion des prérequis minimaux (`python3` et `python3-tk` pour la version graphique).

### 🛠️ [2. Optimisations Spécifiques & Retours d'Expérience](Optimisations-Systemes)
Astuces et recettes techniques issues de nos tests réels (ajustement des polices de caractères pour les petits écrans terminaux, configurations réseau en ligne de commande, ou gestion d'énergie pour le portable).

---

## 🚀 Philosophie du Projet
Le logiciel `pyLogBook` fait le pont entre la simplicité du format ouvert (base de données `.csv` brute, modifiable dans n'importe quel tableur) et la flexibilité d'utilisation grâce à ses deux interfaces synchrones :
1. Une version **Console** (`logbook.py`) pour le minimalisme ou les terminaux texte.
2. Une version **Graphique** (`logbook_gui.py`) sous Tkinter pour le confort visuel du bureau.

*73 de F4NST et bon trafic !*
