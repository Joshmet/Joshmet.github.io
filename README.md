# Site développeur — Ma Parole de Vie

Fichiers statiques pour **GitHub Pages** (gratuit) : page d'accueil, politique de confidentialité, `app-ads.txt` pour AdMob.

## 1. Générer les pages HTML

Depuis la racine du projet :

```bash
npm run build:website
```

Cela met à jour `politique-confidentialite.html`, `privacy-policy.html` et `suppression-compte.html` à partir de `docs/`.

## 2. Créer le dépôt GitHub Pages

1. Allez sur [github.com/new](https://github.com/new)
2. Nom du dépôt : **`Joshmet.github.io`** (exactement, avec votre pseudo GitHub)
3. Public → **Create repository**
4. Ne cochez pas « Add a README » (dépôt vide)

## 3. Publier les fichiers

Dans un terminal, depuis le dossier `website/` :

```bash
cd website
git init
git add .
git commit -m "Site développeur Ma Parole de Vie"
git branch -M main
git remote add origin https://github.com/Joshmet/Joshmet.github.io.git
git push -u origin main
```

> Remplacez `Joshmet` par votre pseudo GitHub si différent.

## 4. Activer GitHub Pages

1. GitHub → dépôt **Joshmet.github.io** → **Settings** → **Pages**
2. **Build and deployment** → Source : **Deploy from a branch**
3. Branch : **main** / **/(root)** → **Save**
4. Attendez 1 à 5 minutes

## 5. Vérifier

Ouvrez dans le navigateur :

- https://joshmet.github.io/
- https://joshmet.github.io/app-ads.txt
- https://joshmet.github.io/politique-confidentialite.html

Le fichier `app-ads.txt` doit afficher la ligne AdMob (sans page HTML autour).

## 6. Play Console

1. **Présence sur le Store** → **Coordonnées** → **Site Web du développeur** :  
   `https://joshmet.github.io`
2. **Politique de confidentialité** :  
   `https://joshmet.github.io/politique-confidentialite.html`
3. **Suppression de compte** (si demandé) :  
   `https://joshmet.github.io/suppression-compte.html`

L'URL du site doit être **identique** au domaine où `app-ads.txt` est hébergé.

## 7. AdMob

Attendez **24 h à 7 jours** après publication. AdMob crawle `https://joshmet.github.io/app-ads.txt` automatiquement.

## Mises à jour

Après modification de `docs/PRIVACY.*.md` :

```bash
npm run build:website
cd website
git add .
git commit -m "Mise à jour politique de confidentialité"
git push
```
