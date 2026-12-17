# MIAM BOX

La boîte à outils cuisine simple de Diyothe, spécialement conçue pour smartphone.

- Minuteur à œufs (coque, mollet, dur).
- Assistant pâtes (quantités, minuteur selon le paquet).
- Calculateur de portions.
- Assistant cuisson des viandes et poissons (rappel indicatif, vérification à cœur).

## Web

Le site statique se trouve dans `docs/`. Pour l'héberger sur GitHub Pages : Settings → Pages → Deploy from a branch → main → /docs → Save.

Adresse après activation : https://hellxbone.github.io/MIAM-BOX/

Politique de confidentialité : https://hellxbone.github.io/MIAM-BOX/privacy.html

## Android

Application Android distincte, sans compte, sans publicité, sans autorisation Internet. Les fichiers web sont embarqués dans le paquet ; l’application reste utilisable hors ligne. L’écran reste allumé en premier plan pendant l’utilisation. Ne pas se fier à un minuteur après avoir fermé l'application.

- Package : `com.hellxbone.miambox`
- Version : 1.0.0 (versionCode 1)
- SDK cible : 36 (Android 16)
- Min SDK : 24

Le workflow **Android — APK et AAB** compile automatiquement un APK de test (signature debug) et un AAB de release non signé. Les fichiers se trouvent dans les artefacts du workflow. Un AAB de production doit être signé avec une clé d'importation privée conservée hors du dépôt. Ne jamais publier le keystore ou ses mots de passe.

Construction locale avec Android SDK 36, Java 17 et Gradle 8.11.1 :
```sh
cd android
gradle :app:assembleDebug :app:bundleRelease
```

Le dossier `play/` contient les éléments graphiques et textes permettant de préparer la fiche Google Play. Ne soumettre à Google qu'après avoir testé un APK sur un appareil Android et confirmé les déclarations de conformité.
