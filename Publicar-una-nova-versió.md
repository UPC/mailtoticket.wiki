1. Integreu els canvis desitjats a master.
1. Actualitzeu el fitxer `CHANGELOG.md` amb els canvis introduïts des de la versió anterior.
1. Etiqueteu master amb una anotació i preferiblement amb signatura OpenPGP:
   ```
   git checkout master
   git pull --ff-only origin master
   git tag -sam "Release v1.2.3" v1.2.3
   git push --tags
   ```
1. Creeu un [nou release](https://github.com/UPC/mailtoticket/releases/new)
   1. Trieu l'etiqueta que heu creat.
   1. Poseu un títol al _release_.
   1. Feu un breu resum dels canvis introduïts (podeu fer-vos-en una idea amb `git log --oneline v1.2.2..v1.2.3`) i expliqueu si afecten els usuaris existents.
1. Envieu un correu a la llista anunciant la nova versió i l'enllaç. [Per exemple](https://mylist.upc.edu/wws/arc/comunitat.mailtoticket/2020-10/msg00000.html):
   ```
   Hola tiquetaires,
   gràcies a l'inesgotable dedicació d'en Jaume Moral, ja tenim el mailtoticket migrat a la versió 3 de Python:

   https://github.com/UPC/mailtoticket/releases/tag/v3.0.0

   Aquesta versió suposa un canvi força important a nivell de la sintaxi del codi i les dependències.

   Les funcionalitats són pràcticament les mateixes, però si heu fet canvis a la vostra còpia del mailtoticket,
   els haureu d'adaptar al nou entorn d'execució sobre Python 3.
   Salut i tiquets!
   Alex
   ```
1. Envieu un missatge a la sala de xat anunciant la nova versió i l'enllaç.
