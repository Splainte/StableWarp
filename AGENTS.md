# StableWarp — guide de travail

Guide pour toute IA qui travaille sur le projet (Claude, Codex, Gemini…). Le mainteneur n'est pas
développeur : lui répondre en français, simplement, sans jargon.

Extension Adobe Premiere Pro (**CEP**) qui stabilise des clips à vitesse modifiée, ce que Premiere refuse
nativement, sans imbrication à la main. Utilisation : [README.md](README.md).

**À lire avant de coder : [DESIGN.md](DESIGN.md)**, qui explique le principe du « nest inversé », la
surveillance des points d'entrée et de sortie, et le détecteur de bandeau bleu, mesures à l'appui.

## État (2026-12-26)
v1.1.3 publiée le 08/10/2026. Portage UXP bloqué : l'API ne permet pas de régler la vitesse ni de
remplacer la source d'un clip (vérifié sur Premiere 26.2, détail dans DESIGN.md).

## Architecture
Tout le panneau est dans `extension/com.splainte.stablewarp/` :
- `CSXS/manifest.xml` : déclaration et numéro de version ;
- `index.html` : interface, minuterie de surveillance, mise à jour ;
- `jsx/stablewarp.jsx` : toute la logique Premiere (ExtendScript et QE DOM) ;
- `js/warpsnap.js` : lit la portion réellement analysée dans un instantané `.prproj`.

`installer/` : installeur Windows. `install/` : installation macOS et de développement.
`spike/` : panneau d'essai historique, à garder comme référence seulement.

## Commandes
- Windows : `install\install-windows.bat`. macOS : `bash install/install-macos.sh`.
- Il n'y a pas de tests automatisés : tout se vérifie dans Premiere, sur une **copie** de projet.
- Journal du panneau : `%TEMP%\stablewarp-panel.log`.

## Publier une version
1. Même numéro à trois endroits : `ExtensionBundleVersion` et `Version` dans le manifest, `SW_VERSION` dans
   `index.html`. Le workflow ne contrôle que le premier. Puis PR vers `main`.
2. Après fusion, pousser un tag `vX.Y.Z` : `.github/workflows/release.yml` compile et **publie** la release.
3. Ne pas créer la release à la main : le workflow échouerait en voulant la créer à son tour.

## Pièges de l'API Premiere (constatés en test réel)
- Les points d'entrée et de sortie d'un clip à vitesse modifiée sont en **temps étiré** :
  temps source = valeur × |vitesse|.
- `createNewSequenceFromClips` ignore le nom donné : renommer après coup.
- `setOutPoint` accepte des valeurs au-delà de la fin du média : lire la vraie durée dans les métadonnées XMP.
- `overwriteClip` ignore les points d'entrée et de sortie source : passer par `createSubClip`.
- Changer `inPoint` / `outPoint` d'un clip déjà posé peut décaler le média.
- Les opérations QE (`addVideoEffect`, `addTracks`…) exigent que la séquence visée soit **active**.
- Créer une séquence change la séquence active et perd la sélection : mémoriser, puis restaurer.
- Reconnaître le Warp par son identifiant `AE.ADBE SubspaceStabilizer`, jamais par son nom, qui change
  selon la langue et la version.
- Ne pas se fier à un nom de propriété lu dans une séquence imbriquée fermée : il peut être périmé.
- Trois analyses simultanées au plus : Premiere plante au-delà d'environ cinq.
- Une suppression d'effet ne doit jamais emporter les autres effets du clip (Lumetri notamment).
- Pas d'annulation groupée en CEP : une stabilisation crée une douzaine d'entrées d'historique.
- ExtendScript est en ES3 : pas de `JSON`, `let` ni fonctions fléchées.

## Règles de travail
- Une branche par sujet, PR vers `main`, jamais de commit direct. Fusion seulement sur accord du mainteneur.
- Dépôt **public** : aucun secret, donnée personnelle ni information interne dans le code, les commits ou les PR.
