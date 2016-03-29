Aquest document recull les pràctiques que s'han de seguir si voleu contribuïr al codi de MailToTicket.

# Versió de Python

MailToTicket està implementat en Python v2.7.

A més dels requisits del propi codi del  projecte, també utilitza aquests paquets per les comprovacions de qualitat (les podeu instal·lar amb `pip`):

*   pep8
*   radon

# Guia d'estil del codi

A l'hora de codificar s'han de seguir les recomanacions descrites al document [PEP8](https://www.python.org/dev/peps/pep-0008/).

# Eines de desenvolupament

## Git

Podeu configurar aquest *hook* de git per comprovar la sintaxi i els tests abans d'acceptar un *commit* al fitxer `.git/hooks/pre-commit` (vegeu l'exemple `pre-commit.sample` del repositori de codi).

## PyDev

Si feu servir l'entorn de desenvolupament PyDev, podeu configurar-ho per formatar el codi seguint les regles del PEP8. Per fer-ho, aneu a la opció _Window -> Preferences_, i al panell esquerre aneu a l'apartat _PyDev -> Editor -> Code Style -> Formatter_ i activeu la casella etiquetada _«Use autopep8.py for code formatting?»_.

En PyDev la drecera per formatar el codi del fitxer actual és Ctrl+f.

Si voleu que PyDev formati el codi automàticament cada cop que guardeu el fitxer, aneu al menú _Window -> Preferences_, i al panell esquerre aneu a l'apartat _PyDev -> Editor -> Save Actions_ i marqueu la casella etiquetada _«Autoformat editor contents before saving?»_.

## Travis ##

El Travis utilitza contenidors amb recursos limitats que de vegades poden donar maldecaps. Per investigar com [depurar](https://docs.travis-ci.com/user/common-build-problems/#Troubleshooting-Locally-in-a-Docker-Image) aquests problemes es poden utilitzar les imatges de Docker al vostre ordinador.

## CodeClimate ##

Us caldrà tenir instal·lat el paquet `jq` del sistema:

*   Obtenir els resultats per un fitxer:

        radon cc --codeclimate filtres/nou.py | jq .

*   Veure l'explicació de la puntuació:

        echo -e $(radon cc --codeclimate filtres/nou.py | jq .content.body)
