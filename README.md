# Mini-Projet DevOps : Conteneurisation et Pipeline CI/CD

## Équipe
* **Makhlouf Yamine**
* **Mekraldi Ayoub**
* **Boudali Youcef**

**Formation :** Master 1 Sécurité Informatique — Université Oran 1 Ahmed Ben Bella  
**Dépôt GitHub :** https://github.com/ryuzaki26/projet  
**Image Docker (GHCR) :** `ghcr.io/ryuzaki26/projet:latest`

---

## Présentation du projet
Ce projet consiste à conteneuriser une application web Flask de gestion d'annuaire de contacts (`app.py`) qui sauvegarde les données dans un fichier `contacts.csv`, puis à mettre en place un pipeline CI/CD automatisé avec GitHub Actions.

### Structure des fichiers
* `app.py` : Code principal de l'application Flask (port `5000`).
* `contacts.csv` : Fichier utilisé pour stocker les contacts de manière persistante.
* `test_app.py` : Tests unitaires exécutés avec `pytest`.
* `requirements.txt` : Liste des dépendances Python nécessaires.
* `Dockerfile` : Fichier de configuration basé sur `python:3.11-slim` pour créer l'image de l'application.
* `.github/workflows/ci-cd.yml` : Configuration du pipeline GitHub Actions.

---

## Fonctionnement du Pipeline CI/CD
À chaque `push` sur la branche `main`, le workflow GitHub Actions lance automatiquement trois étapes :

1. **Build :** Construction de l'image Docker à partir du `Dockerfile` et envoi automatique vers le registre GitHub Container Registry (`ghcr.io`).
2. **Test :** Installation des dépendances Python dans l'environnement runner et lancement des tests automatisés avec `pytest`.
3. **Deploy :** Récupération de l'image depuis `ghcr.io`, démarrage du conteneur sur le port `5000` en montant un volume pour conserver `contacts.csv` (`-v $(pwd)/data/contacts.csv:/app/contacts.csv`), puis vérification que le serveur répond correctement avec `curl`.

---

## Captures d'écran

### 1. Exécution réussie du pipeline (Build, Test et Deploy)
![Pipeline CI/CD](screenshots/pipeline.png)

### 2. Publication de l'image sur GitHub Container Registry
![Package GHCR](screenshots/package.png)

---

## Problèmes rencontrés et solutions
* **Configuration de l'environnement sous Windows :** Sous PowerShell, l'activation de l'environnement virtuel et le lancement de Python ont nécessité d'utiliser `.\venv\Scripts\Activate.ps1` et la commande `py` au lieu de `python3`.
* **Synchronisation initiale avec GitHub :** Lors du premier `push`, Git a refusé l'envoi à cause d'un historique différent sur le dépôt distant. Nous avons réglé ce blocage avec `git pull origin main --allow-unrelated-histories --rebase`.
* **Erreur WSL 2 avec Docker Desktop en local :** Sur notre machine Windows, Docker Desktop n'a pas pu démarrer à cause d'une erreur système liée à WSL (`Wsl/Service/RegisterDistro/CreateVm/HCS/ERROR_NOT_FOUND`). Pour ne pas rester bloqués, nous avons exécuté et validé toute la partie construction d'image Docker, tests et déploiement avec volume persistant directement sur les machines Linux (`ubuntu-latest`) de GitHub Actions.
