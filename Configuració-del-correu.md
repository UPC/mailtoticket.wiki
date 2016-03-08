Hi ha dues opcions possibles: al servidor MTA o per IMAP.

# Configuració al servidor MTA

**Nota:** Aquest exemple utilitza `maildrop` com MDA i `dmail` per gestionar les bústies locals.

Afegiu un àlias de correu amb aquesta pinta (per exemple al fitxer `~/.forward`) per l'adreça que rep el correu dels tiquets:

```
"| /usr/bin/maildrop -d ${USER}"
```

Creeu el fitxer `~/.mailfilter`:

```
MAILBOX="$HOME/nsmail"
logfile "/tmp/maildrop.log"
log "Inicio log maildrop"
log $SHELL
SHELL="/bin/bash"
log $SHELL
log $DEFAULT
VERBOSE=5
MARK=afd25dad494b9345fa2e0a34dc2aa4c11594c3e7b672f772a7fa003ad80bd09f045a170213ae2ba4f47eb8043ac61a56e44ff031a014b82f7508bc5543960138

RESPALDO="Backup"
PROCESADO="Processat"
NOPROCESADO="INBOX"

log "Copia de seguretat a $RESPALDO"
cc "| /usr/bin/dmail +nsmail/$RESPALDO"

xfilter "/path/to/mailtoticket/mailtoticket.py"

log "MailToTicket executat"

if (/$MARK/)
{
        log "Missatge processat"
        EXITCODE=0
        to "| /usr/bin/dmail +nsmail/$PROCESADO"
        exception {
                log "Error guardant el missatge a $PROCESADO"
        }
}
log "El mensaje no processat"
EXITCODE=0
to "| /usr/bin/dmail +nsmail/$NOPROCESADO"
```

# Configuració via IMAP

**Nota:** Aquest exemple utilitza `sieveshell` per configurar els filtres IMAP (podeu fer-ho amb el correu web de la UPC, si ho preferiu), `fetchmail` per llegir el correu IMAP i `procmail` per processar-lo.

Configureu un filtre al servidor IMAP amb `sieveshell` perquè mogui les respostes dels tiquets a la carpeta _mailtoticket_ i els processats a la carpeta _processed_:

```
require ["fileinto"]

# Backup de tot el correu que arriba fins aquí (és recomanable filtrar
# prèviament l'spam, els virus, etc.). Podria ser útil en cas d'errors
# no desitjats, però recordeu de purgar-lo periòdicament.
fileinto "backup";

# Els correus processats correctament pel mailtoticket queden arxivats.
if header :contains "X-Mailtoticket" "SUCCESS" {
   fileinto "processed";
   stop;
}

# Els comentaris de tiquets existents van directament al mailtoticket
# (la comparació amb octets facilita la combinació de codificacions diferents).
if allof (
  header :contains :comparator "i;octet" "Subject" "[Suport Unitat ",
  not exists "X-Mailtoticket" 
) {
   fileinto "mailtoticket";
   stop;
}
```

**Nota:** Si voleu crear un tiquet per qualsevol correu que rebeu a la bústia d'entrada indiqueu **INBOX** com a carpeta i no configureu el filtre sieve que mou els correus entrants a la carpeta _mailtoticket_.

Creeu el fitxer `~/.fetchmailrc`:

```
poll imap.upc.edu proto imap:

username  "suport.tic.unitat"
password  "contrasenya"
folder    "mailtoticket"
mda       "/usr/bin/procmail -f %F"
ssl
nokeep
```

**Nota:** Podeu indicar `nokeep` perquè si es produeix algun problema rebreu un informe de l'error amb el correu original adjunt.

Creeu el directori `~/Mail` i després el fitxer `~/.procmailrc`:

```
MAILDIR=$HOME/Mail
LOGFILE=.procmail.log
LOGABSTRACT=all
VERBOSE=yes

# Processem els correus de la bustia mailtoticket
:0
* !^x-mailtoticket: .*
| sh $HOME/mailtoticket/mailtoticket.sh

# No hauria d'arribar res per aqui, vegeu el fitxer ~/Mail/mailtoticket
:0
mailtoticket
```

Afegiu aquestes línies al `crontab` de l'usuari perquè s'executi el fetchmail cada 5 minuts:

```
MAILTO=mailtoticket@unitat.upc.edu
*/5 * * * * /usr/bin/fetchmail --silent
```
