Encara que l'objectiu inicial del Mailtoticket no és classificar els tickets, sino crear-los al grup de dispatchers, hi ha varies formes de fer que un determinat ticket acabi en un cert equip resolutor, i, per tant, treure-li feina al nostre pobre dispatcher.

Suposem que tenim una instància de gn6 amb els següents equips

* Dispatchers: 666
* Audiovisuals: 111
* Reserves: 222

I que tenim 2 adreces de mail que van a la mateixa bústia gestionada per Mailtoticket

* suport@unitat.upc.edu
* reserves@unitat.upc.edu

Anem a veure quines opcions tenim per classificar automàticament els tickets.

h2. En funció de qui reenvia el mail

Suposem que ens arribem molts mails a la nostra bustia personal (perico.palores@upc.edu) i que volem que aquests mails acabin creats com a ticket. Una forma de fer-ho es redirigint els mails a una bústia gestionada per Mailtoticket.

Suposem ara nosaltres som el cap de l'area d'audiovisuals. Doncs bé, ens pot interessar que els mails que redigirim nosaltres no acabin a l'equip "Dispatchers", sino a l'equip "Audiovisuals". Per fer aixo tindrem al nostre fitxer de configuració:

```
  "valors_defecte":{
    "perico.palotes@upc.edu": {"equipResolutor":"111"},
  },
```

Amb aixo, el Mailtoticket, si detecta que el mail perico.palotes@upc.edu ha redirigit un mail, l'assignarà directament a l'equip 111, es a dir, Audiovisuals. El ticket es crearà a nom de la persona que originàriament havia enviat el mail.

h2.En funció de qui som

Si en comptes de redirigir un mail d'un altre usuari, n'enviem un nosaltres directament, el comportament serà exactament el mateix, pero lògicament el ticket es crearà a nom nostre.

Aquest cas d'us es més dificil de trobar. Un cas podria ser "autocrearnos" un ticket.

h2.En funció d'on enviem el mail

Si tenim més d'una adreça de correu que va a la mateixa bústia, podem fer que es crei en un equip o un altre depenent de l'adreça destí. Per exemple, podem fer que reserves@unitat.upc.edu vagi directament a l'equip Reserves.

  "valors_defecte":{
    "reserves@unitat.upc.edu": {"equipResolutor":"222"},
  },

h2. Resumint

Tota aquesta casuística es configura sempre als valors_defecte. Aixi doncs, podem tenir algo aixi:
```
  "valors_defecte":{
    "reserves@unitat.upc.edu": {"equipResolutor":"222"},
    "perico.palotes@upc.edu": {"equipResolutor":"111"}
  },
```
I mailtoticket ho interpretarà de la següent forma

- Si estem redirigint un mail personal des de l'usuari perico.palotes cap a suport@unitat.upc.edu, anirà a l'equip 111
- Si estem enviant un a suport@unitat.upc.edu mail des de reserves, anirà al 222. Si es desde perico.palotes, anirà al 111
- Si estem enviant un mail a reserves@unitat.upc.edu, anirà al 222.
- I si simplement enviem un mail a suport@unitat.upc.edu i desde qualsevol altre mail, es crearà a l'equip Dispatchers (666=