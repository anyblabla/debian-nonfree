# ⚙️ `debian-nonfree`

## Transformation de Debian 11 (Bullseye) vers une Installation NON-FREE

-----

### 🇫🇷 Description du Projet

Ce projet fournit un ensemble de commandes et le fichier `firmware.list` nécessaire pour transformer une installation **Debian 11 (Bullseye)** standard (qui n'inclut que les paquets "Free") en une installation complète en ajoutant le support des paquets **`non-free`** et **`contrib`**.

L'objectif principal est d'installer la **totalité des micrologiciels (firmwares) non libres** pour assurer la compatibilité matérielle (cartes Wi-Fi, graphiques, etc.) qui n'est pas garantie par défaut.

### 🇬🇧 Project Description

This project provides a set of commands and the necessary `firmware.list` file to transform a standard **Debian 11 (Bullseye)** installation (which only includes "Free" packages) into a full installation by adding support for **`non-free`** and **`contrib`** packages.

The primary goal is to install **all non-free firmwares** to ensure hardware compatibility (Wi-Fi cards, graphics cards, etc.) that is not guaranteed by default.

-----

### ⚠️ Étape 1 : Prérequis – Modification des Sources

Avant d'exécuter les commandes d'installation, vous devez **impérativement** ajouter les composantes `non-free` et `contrib` à vos sources de paquets.

1.  **Ouvrir le fichier de sources :**

    ```bash
    sudo nano /etc/apt/sources.list
    ```

2.  **Modifier chaque ligne :**
    Pour chaque ligne de type `deb http://...`, ajoutez `non-free contrib` à la fin.

    **Exemple :**

    ```
    deb http://deb.debian.org/debian/ bullseye main
    ```

    devient :

    ```
    deb http://deb.debian.org/debian/ bullseye main non-free contrib
    ```

-----

### 🛠️ Étape 2 : Installation

Une fois vos sources mises à jour et le fichier `firmware.list` copié dans votre répertoire personnel (ou le répertoire où vous exécutez les commandes), suivez ces étapes :

1.  **Activer l'architecture i386 (facultatif mais recommandé pour la compatibilité) :**

    ```bash
    sudo dpkg --add-architecture i386
    ```

2.  **Mettre à jour la liste des paquets :**

    ```bash
    sudo apt-get update
    ```

3.  **Installer `dselect` (nécessaire pour la commande suivante) :**

    ```bash
    sudo apt-get install dselect
    ```

4.  **Installer tous les firmwares non libres listés :**
    Cette commande utilise le fichier `firmware.list` pour installer tous les paquets de micrologiciels propriétaires nécessaires.

    ```bash
    sudo apt-get install $(cat firmware.list | awk '{print $1}')
    ```

-----

### 📺 Démonstration

Pour une explication détaillée de la problématique des pilotes libres et non libres sur Debian, et une démonstration manuelle de ce processus :

| Vidéo | Chaîne | Lien |
| :--- | :--- | :--- |
| **Debian FREE transformation Debian NONFREE 😈️** | Blabla Linux | [Regarder la Démonstration](http://www.youtube.com/watch?v=CQ9kPMaeFts) |

-----

### 📝 Licence

Ce projet est sous licence **[À compléter - Ex: MIT, GPL, etc.]**.
http://googleusercontent.com/youtube_content/5
