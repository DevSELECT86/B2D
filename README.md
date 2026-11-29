# B2D – ExcelClosedXML (APK Android)

![Capture d'écran de l'application](<Screenshot_20261129-222519_B2D.jpg>)

Application .NET MAUI Android créé pour la Steco Industries pour ouvrir un fichier Excel de **bon de débit**, l’afficher en grille interactive, modifier des zones de cellules, puis sauvegarder les changements (localement ou via SMB).

## Fonctionnalités

- Ouverture de fichiers Excel **.xlsx** depuis Android (sélecteur de fichiers).
- Affichage de la feuille en grille avec :
  - prise en charge des styles (couleurs, gras/italique, alignements),
  - prise en charge des cellules fusionnées,
  - zone figée (lignes d’en-tête) + zone défilante.
- Interaction rapide sur les cellules :
  - bascule de certaines cellules en **rose/blanc** (zone de marquage),
  - action groupée depuis la colonne F (lignes métier).
- Ouverture de fichiers liés depuis la colonne B (dossier `fichiers`) :
  - extensions supportées : `.tag`, `.dxf`, `.pdf`, `.png`, `.jpg`, `.jpeg`.
- Intégration **Apk4Tag** pour les fichiers `.tag` (si installé).
- Paramètres SMB :
  - configuration serveur/partage,
  - authentification (utilisateur/mot de passe ou anonyme),
  - test de connexion + mesure de débit.
- Sauvegarde automatique des modifications :
  - à la fermeture de la page,
  - lors de la mise en pause de l’application Android.

## Stack technique

- **.NET 10**
- **.NET MAUI**
- **ClosedXML** (lecture/écriture Excel)
- **SMBLibrary** (accès SMB)

## Prérequis

- l'application **Apk4Tag** doit être installée : https://github.com/DevSELECT86/Apk4Tag
- l'application **File Manager Plus** doit être installée : https://play.google.com/store/apps/details?id=com.alphainventor.filemanager&hl=fr


## Utilisation

1. Lancer l’application.
2. Cliquer sur **“Ouvrir un Bon de Débit”**.
3. Sélectionner un fichier `.xlsx`.
4. Modifier les cellules interactives (zones roses / actions de ligne).
5. Ouvrir les pièces liées via la colonne B pour ouvrir le traçage (voir les compatibilités de format de fichier Apk4Tag).
6. La sauvegarde est effectuée automatiquement.


## Notes

- Le format `.xls` n’est pas supporté (conversion en `.xlsx` requise).
- L’application est orientée usage Android/APK.
