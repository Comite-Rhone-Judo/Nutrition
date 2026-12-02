# Suivi nutrition

Application iPhone pour remplir la fiche hebdomadaire de suivi nutritionnel, puis l'exporter au format Word (même mise en page que la fiche papier) pour le nutritionniste.

Elle s'installe depuis Safari sur l'écran d'accueil, sans App Store, et fonctionne **sans réseau**. Les données restent sur le téléphone ; une sauvegarde automatique sur un dépôt GitHub privé est possible.

## Utilisation

- **Saisir aujourd'hui** : ouvre directement la journée du jour (la semaine est créée si besoin).
- **Nouvelle semaine** : saisissez une date, elle est ramenée au lundi.
- **Semaine** : les 7 jours (un « + » pour ajouter un jour) et le **bilan de la semaine** : poids, jour de pesée, résultat jugé, effort, état général, motivation, activité sportive. Tout se coche d'un appui.
- **Jour** : pour chaque repas, l'heure, le lieu (D, R, F, A, T, C) et les aliments, **un par ligne**.
  - L'heure par défaut et le lieu D se remplissent dès qu'on tape un aliment ; il suffit de les corriger si besoin.
  - **Comme la veille** recopie le repas de la veille (pratique pour le petit déjeuner).
  - Les **suggestions** sous chaque repas reprennent les aliments les plus souvent saisis pour ce repas : un appui les ajoute.
  - **N/A** marque un repas ou une collation non pris. Une collation vide d'un jour saisi sort aussi en N/A.
  - Entraînement Oui/Non et bilan de la journée, avec des raccourcis (Faim, Ration trop importante…).
  - **Veille / Lendemain** pour passer d'un jour à l'autre, y compris d'une semaine à la suivante.

## Export pour le nutritionniste

**Exporter** : cochez les semaines voulues, puis :

- **Document Word** : un seul fichier `Suivi_Hebdo_W2645.docx` (ou `Suivi_Hebdo_W2645-W2647.docx`), une page A4 paysage par semaine. L'iPhone propose ensuite de l'envoyer (Mail, Messages…) ou de l'enregistrer dans Fichiers. Si la sauvegarde GitHub est active, le fichier est aussi déposé dans le dossier `export/` du dépôt de données.
- **PDF (impression)** : ouvre l'impression ; sur iPhone, *Partager > Enregistrer dans Fichiers* produit un PDF.

Les saisies apparaissent en bleu, comme sur la fiche modèle.

## Installation

1. Créez un dépôt GitHub (par exemple `nutrition`) et déposez à la racine tous les fichiers de ce dossier.
2. **Settings > Pages** : *Deploy from a branch*, branche `main`, dossier `/ (root)`.
3. Attendez l'adresse `https://VOTRE-COMPTE.github.io/nutrition/` (onglet **Actions**, coche verte).
4. Sur l'iPhone, ouvrez cette adresse dans **Safari**, **Partager > Sur l'écran d'accueil**.
5. Ouvrez l'application depuis son icône, puis une fois en mode avion pour vérifier qu'elle marche sans réseau.

> **Attention** : supprimer l'icône de l'écran d'accueil efface les données. Activez la sauvegarde GitHub ou enregistrez une copie avant toute réinstallation.

## Sauvegarde automatique sur GitHub

Les données ne vont **jamais** dans le dépôt de l'application (public pour GitHub Pages), mais dans un dépôt **privé**. Vous pouvez réutiliser votre dépôt de données existant : l'application utilise son propre fichier (`nutrition.json` par défaut) et le dossier `export/`.

1. Dépôt privé : réutilisez-en un ou créez-en un (par exemple `nutrition-data`, avec un README).
2. Jeton : **Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token**, limité à ce dépôt, permission *Contents* en **Read and write**. Si vous réutilisez le jeton de l'application de tournée et le même dépôt, rien à créer.
3. Dans l'application : **Réglages**, saisissez `compte/dépôt`, collez le jeton, **Vérifier et activer**.

L'envoi part 15 s après une saisie, quand on quitte l'application et au retour du réseau (iOS n'exécute rien quand l'application est fermée). L'accueil affiche l'heure du dernier envoi ou l'échec. Après une réinstallation, refaites l'étape 3 : l'application propose de récupérer les données.

| Message | Solution |
|---|---|
| Jeton refusé ou expiré | Recollez le jeton ou créez-en un autre |
| Dépôt introuvable avec ce jeton | Corrigez le nom ou ajoutez le dépôt au jeton |
| Le jeton n'a pas le droit d'écrire | Passez *Contents* en *Read and write* |
| Ce dépôt est public | Passez le dépôt de données en privé |

## Réglages

- **Heures proposées** pour chaque repas.
- **Lieux** : une ligne par lieu (`D = domicile`…), repris dans la légende du document. `C = cantine` est une supposition : corrigez-la.
- Copie des données dans un fichier, et restauration.

## Mise à jour

Remplacez les fichiers dans le dépôt de l'application. À l'ouverture suivante avec réseau, un bandeau **Nouvelle version installée** apparaît ; sinon **Réglages > Rechercher une mise à jour**. Les données sont conservées.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | L'application complète (saisie, export Word/PDF, sauvegarde) |
| `sw.js` | Fonctionnement hors ligne et mises à jour |
| `manifest.webmanifest` | Nom et icône de l'application installée |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | Icônes (logo A) |
| `logos/` | Les trois logos proposés, en SVG |

Données : stockage local du navigateur, clé `suivi-nutrition-v1`.
