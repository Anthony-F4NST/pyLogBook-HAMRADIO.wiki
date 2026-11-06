# Optimisations Systèmes & Retours d'Expérience 🛠️

Cette page rassemble les configurations spécifiques et les astuces techniques validées lors des tests réels de `pyLogBook` sur différentes architectures.

---

## 💻 1. Optimisation pour Écran Compact (Asus EeePC / Mode TTY)

Sur les machines de terrain dotées de petits écrans (ex: résolution 1024x600), l'affichage de la version console (`logbook.py`) nécessite un ajustement de la police pour éviter que le tableau de 115 colonnes ne se brise visuellement en passant à la ligne.

*   **Configuration de la police TTY (Debian/Ubuntu) :**
    ```bash
    sudo dpkg-reconfigure console-setup
    ```
    *   *Choix recommandés :* Sélectionner l'encodage **UTF-8**, puis la police **Terminus** (ou *Fixed*) en taille **8x16**. Cela permet d'obtenir un terminal net affichant nativement **128 colonnes**, garantissant l'alignement géométrique parfait de l'interface textuelle.

---

## 🔋 2. Gestion de l'Énergie en Portable (Fermeture du Capot)

Pour une utilisation en mode "serveur de trafic" ou pour économiser la batterie sans couper la session en cours, la mise en veille automatique à la fermeture de l'écran doit être désactivée.

*   **Désactiver la mise en veille sur fermeture du capot (`systemd`) :**
    Ouvrir le fichier de configuration :
    ```bash
    sudo nano /etc/systemd/logind.conf
    ```
    Modifier ou ajouter les lignes suivantes :
    ```text
    HandleLidSwitch=ignore
    HandleLidSwitchExternalPower=ignore
    HandleLidSwitchDocked=ignore
    ```
    Appliquer les changements sans redémarrer :
    ```bash
    sudo systemctl restart systemd-logind
    ```
    *Note : Cette astuce évite également les plantages de réveil liés aux anciens chipsets graphiques Intel (GMA) sur le matériel de récupération.*

---

## 🌐 3. Gestion Réseau en Ligne de Commande

En mode console pure (TTY), la connexion au point d'accès Wi-Fi (QRA ou partage de connexion smartphone) se gère efficacement via les outils de `NetworkManager` :

*   **Interface visuelle interactive :** `nmtui`
*   **Commande directe :** `sudo nmcli --ask device wifi connect "NOM_DU_RESEAU"`

*Astuce de dépannage :* Si la carte Wi-Fi apparaît comme "non gérée" (*unmanaged*), vérifiez le fichier `/etc/network/interfaces` et commentez (avec un `#`) les lignes configurées par l'installateur minimal pour redonner le contrôle exclusif à NetworkManager.

---
