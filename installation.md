# Guide d'Installation Généraliste 📦

`pyLogBook` est une application portable en Python 3 pur utilisant des fichiers CSV pour le stockage. Elle ne requiert aucune installation lourde, base de données complexe ou compilation.

---

## 🏗️ Prérequis Systèmes

* **Python 3** requis pour l'ensemble de l'application.
* **Tkinter** nécessaire uniquement pour la version graphique (`logbook_gui.py`) (intégrée sous Windows, à installer sur Linux/BSD).

---

## 🐧 1. Linux & BSD

1. **Installer les paquets :**
   * *Debian/Ubuntu/Lubuntu/Mint :* `sudo apt update && sudo apt install python3 python3-tk -y`
   * *FreeBSD :* `sudo pkg install python3 tk-wrapper`
2. **Récupérer le projet :**
   ```bash
   git clone https://github.com
   cd pyLogBook-HAMRADIO
   ```
3. **Lancer :**
   ```bash
   chmod +x logbook.py logbook_gui.py
   ./logbook.py        # Version Console
   ./logbook_gui.py    # Version Graphique
   ```

---

## 🪟 2. Windows

1. **Installer Python :** Téléchargez [python.org](https://python.org) en cochant **"Add Python to PATH"** (Tkinter est inclus).
2. **Déplacer et lancer :** Extrayez le projet ZIP dans un dossier dédié. Double-cliquez sur `logbook_gui.py` pour l'interface graphique, ou exécutez `python logbook.py` dans une invite de commande/PowerShell pour la version console.

---

## 🗃️ Base de Données

Au premier démarrage, l'application génère automatiquement `logbook_config.txt` (indicatif de station) et `radio_logbook.csv` (carnet de trafic). *Les scripts `.py` doivent impérativement rester dans le même dossier pour partager les données.*

---

## 🚀 Prochaine étape
👉 **[[2. Optimisations Spécifiques & Retours d'Expérience](Optimisations-Systemes)]**
