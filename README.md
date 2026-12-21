# Sur quel ton ?

Jeu d'ambiance coopératif : un joueur joue un mot, un geste ou un son dans une situation secrète, et les autres devinent laquelle.

- **Chacun son téléphone** : une personne crée une partie, les autres la rejoignent avec un code de 4 lettres ou un lien.
- **Un seul téléphone** : on se le passe. Ce mode marche aussi hors ligne.
- **4 paquets** : Classique, Travail, Kids (pour jouer avec des enfants), +18.
- **Installable** sur l'écran d'accueil, comme une vraie appli.

---

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | Le jeu |
| `config.js` | Vos réglages Supabase (déjà remplis) |
| `manifest.webmanifest`, `sw.js`, `icons/` | Ce qui rend l'appli installable et utilisable hors ligne |
| `extras/keepalive.yml` | Optionnel, voir « Garder Supabase éveillé » |

---

## Étape 1 : Supabase, pour jouer chacun sur son téléphone

✅ **Déjà fait** : `config.js` contient l'URL et la clé publique de votre projet. Cette section sert seulement si vous changez un jour de projet.

1. Créez un compte gratuit sur **supabase.com**, puis **New project**. Choisissez un nom (par exemple `sur-quel-ton`), un mot de passe et une région en Europe. Attendez une à deux minutes que le projet se prépare.
2. Récupérez deux valeurs, avec le bouton **Connect** en haut du tableau de bord ou dans **Project Settings → API Keys** :
   - l'**URL du projet**, du type `https://abcdefghijkl.supabase.co`
   - la **clé publique** : `publishable` (commence par `sb_publishable_`) ou, sur les anciens projets, `anon`.
3. Ouvrez `config.js` et collez-les entre les guillemets :

```js
window.SQT_CONFIG = {
  supabaseUrl: "https://abcdefghijkl.supabase.co",
  supabaseKey: "sb_publishable_xxxxxxxx"
};
```

> ⚠️ Ne mettez **jamais** la clé `secret` ni la clé `service_role` dans ce fichier : il sera visible par tout le monde. La clé publique, elle, est faite pour ça.

Rien d'autre à configurer : le jeu n'utilise que la messagerie en temps réel de Supabase, sans base de données.

---

## Étape 2 : mettre le jeu en ligne avec GitHub Pages (5 min)

1. Créez un compte gratuit sur **github.com**.
2. Cliquez sur **+ → New repository**. Nom : `sur-quel-ton`, visibilité **Public** (obligatoire pour GitHub Pages avec un compte gratuit), puis **Create repository**.
3. Sur la page du dépôt, cliquez sur **uploading an existing file**. Glissez **tout le contenu du dossier** (fichiers et dossier `icons`, pas le zip lui-même), puis **Commit changes**.
4. Allez dans **Settings → Pages**. Sous *Build and deployment*, choisissez **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
5. Après une ou deux minutes, le jeu est en ligne à l'adresse :
   **`https://VOTRE-PSEUDO.github.io/sur-quel-ton/`**

---

## Étape 3 : installer l'appli sur les téléphones

- **iPhone (Safari)** : ouvrez l'adresse, touchez **Partager**, puis **Sur l'écran d'accueil**.
- **Android (Chrome)** : ouvrez l'adresse, menu **⋮**, puis **Installer l'application** (ou **Ajouter à l'écran d'accueil**).

L'appli s'ouvre alors en plein écran avec son icône.

---

## Jouer

1. Chacun entre son prénom.
2. Une personne touche **Créer une partie**, choisit les paquets et le nombre de tours, puis touche **Inviter avec un lien** pour envoyer le lien par message.
3. Les autres ouvrent le lien, ou touchent **Rejoindre** et tapent le code.
4. L'hôte lance la partie.

Le téléphone de l'hôte gère la partie : il doit garder l'appli ouverte. En cas de coupure (tunnel, appli fermée), la partie reprend toute seule où elle en était quand le réseau revient.

---

## Mettre à jour le jeu

Remplacez `index.html` dans le dépôt (**Add file → Upload files**) et changez la ligne `const VERSION = 'sqt-v1';` dans `sw.js` (par exemple en `sqt-v2`). Les téléphones récupèrent la nouvelle version à la deuxième ouverture de l'appli.

---

## En cas de problème

- **« Le mode en ligne n'est pas encore configuré »** : `config.js` est vide ou mal rempli (étape 1).
- **« Impossible de joindre le serveur »** :
  - Votre projet Supabase gratuit s'est peut-être **mis en pause** : Supabase met en pause les projets gratuits peu actifs pendant 7 jours. Ouvrez le tableau de bord Supabase, sélectionnez le projet et cliquez sur **Resume project**.
  - Dans **Realtime → Settings**, vérifiez que **Allow public access to channels** est activé (c'est le réglage par défaut).
- **Personne ne voit ma partie** : vérifiez que tout le monde a bien la même adresse et le même code, et que l'hôte a l'appli ouverte.

### Garder Supabase éveillé (optionnel)

Si vous jouez rarement, ce petit robot GitHub sollicite votre projet tous les 3 jours pour limiter les mises en pause.

1. Dans Supabase, ouvrez **SQL Editor**, collez la ligne suivante et cliquez sur **Run** :
   ```sql
   create table if not exists public.pings (id int);
   ```
2. Sur GitHub, cliquez sur **Add file → Create new file**. Nommez-le exactement `.github/workflows/keepalive.yml` et collez le contenu de `extras/keepalive.yml`, puis **Commit changes**.

Ça réduit fortement le risque de pause, sans le supprimer. Au pire, un clic sur **Resume project** suffit.
