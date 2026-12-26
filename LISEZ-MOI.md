# Simulateur GBF : fabriquer l'APK Android

Ce dossier contient le simulateur et tout ce qu'il faut pour obtenir un fichier **APK** que l'on peut partager par WhatsApp, Bluetooth ou clé USB. L'application est embarquée dans l'APK : elle fonctionne **sans Internet, dès l'installation**, et sans hébergeur.

La compilation se fait gratuitement sur GitHub. Vous n'avez rien à installer sur votre ordinateur.

## Obtenir l'APK (environ 10 minutes, une seule fois)

1. Créez un compte gratuit sur github.com, puis un nouveau dépôt (bouton **New**), nommé par exemple `simulateur-gbf`.
2. Ouvrez le dépôt, cliquez sur **Add file → Upload files** et glissez le contenu de ce dossier : `www`, `icons-android`, `package.json`, `capacitor.config.json` et `.gitignore`. Validez avec **Commit changes**.
3. Ajoutez le workflow, qui est dans un dossier caché : **Add file → Create new file**, tapez le nom `.github/workflows/build-apk.yml` (les `/` créent les dossiers), collez le contenu du fichier du même nom, puis **Commit changes**.
4. Ouvrez l'onglet **Actions**. La compilation démarre toute seule (3 à 6 minutes). Si elle ne démarre pas, choisissez « Construire l'APK » puis **Run workflow**.
5. Quand la coche verte apparaît, ouvrez l'exécution et téléchargez **Simulateur-GBF-apk** tout en bas, dans *Artifacts*. C'est un fichier zip qui contient `app-debug.apk`.

## Installer l'APK sur un téléphone Android

1. Envoyez `app-debug.apk` au téléphone (WhatsApp, Bluetooth, câble USB, carte mémoire).
2. Touchez le fichier. Android demande d'autoriser l'installation depuis cette source : acceptez.
3. Si Google Play Protect affiche un avertissement, c'est normal pour une application qui ne vient pas du Play Store : choisissez « Installer quand même ».
4. L'icône « Simulateur GBF » apparaît. L'application s'ouvre sans réseau.

Pour partager l'application, il suffit de transmettre ce même fichier à d'autres téléphones.

## Mettre à jour l'application

Remplacez `www/index.html` dans le dépôt par la nouvelle version. La compilation repart toute seule et produit un nouvel APK à installer par-dessus l'ancien.

## À savoir

- C'est un APK « debug » : il s'installe directement, mais ne peut pas être publié sur le Play Store. Pour le Play Store, il faudrait une version signée avec une clé de publication.
- Ce projet n'a pas pu être compilé là où il a été préparé. Si l'étape « Compiler l'APK » échoue dans l'onglet Actions, copiez le message d'erreur (clic sur l'étape en rouge) et envoyez-le pour correction.
- Android 5.1 ou plus récent est nécessaire (cas de la grande majorité des téléphones actuels). Sur un très vieux téléphone, mettez à jour « Android System WebView » depuis le Play Store si l'écran reste vide.
- iPhone : un APK ne s'installe pas sur iPhone. Utilisez l'application web installable (version précédente).
