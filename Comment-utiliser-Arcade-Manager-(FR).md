# Installer des overlays

Lors du premier lancement de l'application, celle-ci vous demandera si vous utilisez Retropie, Recalbox, ou un autre sytème.

Cliquez ensuite sur "Install Overlays" dans le menu principal, puis :

* le type d'overlay : réaliste (avec des griffures et reflets sur l'écran, des bordures "comme dans une salle d'arcade", etc) ou artistique (avec une décoration simple qui se contente de masquer les parties noires)
* le dossier où se trouvent vos roms, et, si vous n'avez pas choisi Retropie ou Recalbox, le dossier que votre émulateur va lire pour récupérer les configuration de chaque rom.

L'application installe ensuite automatiquement les overlays correspondants aux ROMS présentes dans vos dossiers.

# Gérer ses roms

Gérer ses roms se fait généralement en 2 temps : décider ce qu'on veut faire, puis le faire.

Il y a 2 cas de figure fréquents :

* je ne sais pas quels roms récupérer
* j'ai trop de roms, et j'en veux moins

Le premier cas est facile à traiter : téléchargez une liste "classics" à l'aide de l'outil, puis utilisez la fonction de copie de roms.

Le second cas est plus complexe : il faut déterminer quels types de jeux vous voulez supprimer.  
Créez-vous (ou récupérez à l'aide de l'outil) une liste de jeux qui ne fonctionnent pas ; une liste de jeux qui utilisent des contrôles que vous n'avez pas (un lightgun, des contrôles analogiques pour votre borne avec un stick arcade, etc) ; une liste de jeux notoirement mauvais ; etc.  
Utilisez ensuite la fonction de suppression pour retirer tous les éléments de ces listes.

Dans les deux cas, je vous conseille de déplacer votre fullset dans un coin, et d'utiliser plutôt la fonction de copie, quitte à utiliser par la suite la fonction de suppression sur vos copie pour améliorer vos filtres.

## Etape 1 : gérer ses listes

Vous pouvez télécharger des listes pré-faites : dans l'application, sélectionnez "manage games lists", puis "download a pre-built CSV file", puis sélectionnez votre émulateur préféré.

## Etape 2 : utiliser les listes pour trier ses roms

Ensuite, utiliser ces listes est très simple :

* choisir "manage roms" dans l'application
* si on veut copier des roms : "copy listed roms" ; si on veut nettoyer : "delete listed roms"
* sélectionner le fichier voulu, le(s) chemin(s) vers les roms (et/ou le romset)
* cliquer sur le bouton

# Créer une liste avec ArcadeItalia

Si vous souhaitez utiliser une autre version de MAME, ce n'est pas très compliqué :

## Créer une liste personnalisée

* ouvrir http://adb.arcadeitalia.net/lista_mame.php?lang=en
* ouvrir "additional filters", ligne "version", "to" : choisir la version de son romset à trier puis faire une recherche avec les filtres que vous souhaitez
* enfin, faites un export : dans "options", "export the results", choisir "Excel (CSV)" ou "Detailed (CSV)".
* dernière opération car il y a un bug dans ArcadeItalia : supprimer les 2 ou 3 dernières colonnes du CSV.

## Exemples

Si j'ai un romset complet dans un coin, et je veux copier une plus petite sélection :
- cocher "parents"
- activer "arcade" et désactiver "casino", "mahjong", "bios", "mature", etc
- choisir émulation "working & imperfect"
- dans l'onglet "input" cocher "buttons only" et "joystick" ; si on a un contrôleur analogique on peut rajouter "wheel", "dial", "pedal", "trackball", "stick"

Si j'ai déjà un gros paquet de roms et je veux en supprimer, il vaut mieux faire plusieurs listes :
- exporter une liste de clones
- exporter une liste de "non working"
- dans l'onglet "input", exporter tout ce qui a "gambling", "keyboard", "mahjong", etc

## Filtres supplémentaires

Ne pas hésiter à fouiller les onglets de la recherche avancée, il y a des tonnes de filtres intéressants :
- dans l'onglet "driver" on peut filtrer sur les drivers, pour retirer tout ce qui est trop lent par exemple (voir ici les "slow" : https://github.com/cosmo0/arcade-manager-data/blob/master/FILTERS.md )
- dans l'onglet "input" on peut limiter le nombre de boutons (pratique si on a un bartop à moins de 8 boutons) ou le nombre de joueur (si on cherche des jeux versus)
- dans l'onglet "video" on peut filtrer sur les jeux verticaux/horizontaux, le nombre d'écrans, la résolution, etc. Parfait si on veut se faire un mini bartop ou une borne verticale par exemple.
- dans l'onglet "categories" on peut filtrer sur les "best games" (si on ne veut que les meilleurs jeux ou qu'on veut virer les mauvais et moyens)

## Après l'export

Une fois qu'on a la liste avec laquelle on veut travailler, évidemment il vaut mieux la vérifier, d'une part parce que parfois il y a des choses étranges dans l'export, et d'autre part parce qu'on ne veut pas faire d'erreur, surtout si on a appliqué plusieurs filtres.  
Le mieux c'est de l'ouvrir avec Excel (ou similaire). On peut en profiter pour virer des lignes qui ne nous plaisent pas, individuellement.  
On peut aussi faire des filtres personnalisés pour virer plein de lignes d'un coup : c'est exactement pour ça que les listes sont au format CSV... pour que ça soit facile à manipuler à la main.

Au lieu de faire plein de filtres sur Arcadeitalia, on peut convertir des fichiers DAT ou INI, et faire des manipulation des fichiers, avec Excel ou avec mon soft. Mais c'est pas forcément plus facile.
