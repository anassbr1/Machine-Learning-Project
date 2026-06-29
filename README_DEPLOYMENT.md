# Déploiement gratuit de l'application PneumoScan

## 1) Préparer les fichiers nécessaires

1. Vérifier que `main.py` charge bien le modèle à partir de `API/models/DenseNet121_Pneumonia_20260619_2156.keras`.
2. Vérifier que `requirements.txt` existe à la racine du projet.
3. Vérifier que `Procfile` existe à la racine du projet.
4. Si vous utilisez un dépôt Git, ajouter `.gitignore` pour ne pas committer les environnements virtuels.

## 2) Option recommandée : Render (hébergement gratuit pour petites API Python)

### a) Créer un compte Render
1. Aller sur https://render.com.
2. S’inscrire avec GitHub, Google ou e-mail.
3. Connecter le dépôt Git contenant le projet.

### b) Préparer le dépôt Git
1. Initialiser Git si nécessaire :
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```
2. Créer un dépôt GitHub et pousser le projet :
   ```bash
   git branch -M main
   git remote add origin https://github.com/<votre-utilisateur>/<votre-repo>.git
   git push -u origin main
   ```

### c) Configurer Render
1. Dans Render, cliquer sur `New` → `Web Service`.
2. Sélectionner le dépôt GitHub du projet.
3. Branch : `main`.
4. Build Command : `pip install -r requirements.txt`.
5. Start Command : `uvicorn main:app --host 0.0.0.0 --port $PORT`.
6. Environment : `Python 3`.
7. Ajouter un `Health Check Path` : `/health`.
8. Cliquer sur `Create Web Service`.

### d) Important : charger le modèle dans le repo
- Le fichier `API/models/DenseNet121_Pneumonia_20260619_2156.keras` doit être présent dans le dépôt.
- Si le modèle est trop gros pour GitHub, utiliser Git LFS ou héberger le modèle sur un service de stockage accessible puis adapter le code pour télécharger le modèle au démarrage.

## 3) Option alternative : Railway

### a) Créer un compte Railway
1. Aller sur https://railway.app.
2. S’inscrire.
3. Créer un nouveau projet `Deploy from GitHub`.
4. Importer le dépôt GitHub.

### b) Configurer le déploiement
1. Build Command : `pip install -r requirements.txt`.
2. Start Command : `uvicorn main:app --host 0.0.0.0 --port $PORT`.
3. Déployer.

## 4) Option sans GitHub : Replit (gratuite mais limitée)

### a) Aller sur https://replit.com.
### b) Créer un nouveau Repl Python.
### c) Copier le code dans Replit.
### d) Ajouter un `requirements.txt` et installer.
### e) Lancer `uvicorn main:app --host 0.0.0.0 --port 3000`.

> Note : Replit n’est pas idéale pour les modèles TensorFlow lourds car les ressources CPU/RAM sont limitées.

## 5) Vérification locale avant déploiement
1. Créer un environnement Python 3.11 :
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Lancer localement :
   ```bash
   uvicorn main:app --reload --host 127.0.0.1 --port 8000
   ```
3. Vérifier :
   - http://127.0.0.1:8000/
   - http://127.0.0.1:8000/health
   - http://127.0.0.1:8000/docs

## 6) Cas d’erreur courants
- Le modèle ne se charge pas : vérifier que le chemin est correct.
- Problème `tensorflow-cpu` ou `opencv-python-headless` : vérifier les versions.
- Timeout de déploiement : Render/Railway peut prendre 1 à 3 minutes.

## 7) Résumé des étapes
1. Mettre le code et le modèle dans un dépôt GitHub.
2. Ajouter `requirements.txt` + `Procfile` à la racine.
3. Déployer sur Render ou Railway.
4. Tester l’API et la page web.

## 8) URL de test
- `/<` la page d’accueil.
- `/health` pour vérifier le service.
- `/api/predict` pour envoyer un POST avec une image.
