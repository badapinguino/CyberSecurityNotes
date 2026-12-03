# Information Gathering (Reconnaissance)

## Passive

<figure><img src="../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>

## Discovering email addresses

* Hunter.io : Posso inserire qui un nome di una azienda e mi da gli indirizzi di quell'azienda. Ci sono circa 50 o 100 ricerche gratuite su questo sito al mese. Se ci loggiamo ci fa vedere nome e ruolo della persona, ed è possibile filtrare anche per reparto, ad esempio cliccando il bottone "Human Resources".
* phonebook.cz : È possibile cercare i domani, gli url e gli indirizzi email. Questi indirizzi possono essere salvati ed usati per vedere se uno di questi ha una password semplice come Summer2021! O qualcosa del genere. Di solito qualche email in un elenco con password semplice c'è.
* voilanorbert.com : simile a quelli sopra
* Clearbit Connect Chrome add-on: si connette a gmail e possiamo cercare mail di una azienda nella barra a destra, e ci mostra i social connessi alla persona. Si può cercare anche i ruoli aziendali.
* tools.verifyemailaddress.io (Email Hippo) : sito per verificare validità delle email.
* email.checker.net/validate : verifica mail, come sopra. Hanno anche delle API se si vuole automatizzare con uno script la verifica degli indirizzi email.

In ultimo: NON SOTTOVALUTARE IL: HAI DIMENTICATO LA PASSWORD

## Breached Credentials

### Credential stuffing con breach-parse

Andare su GitHub a: [https://github.com/hmaverickadams](https://github.com/hmaverickadams)

Navighiamo sul progetto: breach-parse: È possibile scaricare il file tramite torrent, è grande circa 44GB scompattato.

Una volta scaricato questo file conterrà tantissime email e password, sono suddivise in cartelle con la lettera o numero del primo carattere della email.

Dato che ci sono tantissimi dati The Cyber Mentor ha creato un tool (uno script) dal nome breach-parse.sh per poter navigare in tutti i dati

Funziona così: si chiama lo script con ./breach-parse.sh seguito dal dominio che si vuole cercare o la parola che si vuole cercare (es: @gmail.com o @tesla.com) e poi si specifica il nome del file sul quale si vuole che i dati vengano salvati (es: gmail.txt o tesla.txt)

```
./breach-parse.sh @tesla.com tesla.txt
```

Lo script crea 3 file di output:

* master (es. tesla-master.txt):  contiene usermail:password
* passwords: contiene le password
* users: contiene gli username (email)

### Hunting Breached Credentials

* dehashed.com: costa, ma permette di cercare per email, username, IP, name, address, phone, VIN, domain scan.\
  Serve per segnarsi tutte le mail password e dati che escono cercando il dominio di un'azienda o nome di una persona.
* hashes.com: per cercare hash.
* Google: Per cercare l'hash tra virgolette

## Hunting Subdomains (web information gathering)

Particolare attenzione ai sottodomini che paiono di sviluppo come sso, api, ...

* sublist3r : tool linux per trovare sottodomini (es. \*.tesla.com)

```
sublist3r -d tesla.com -t 100 -v #t per threads, v per verbose ed avere i risultati mentre va
```

* crt.sh : sito internet dove si possono trovare sottodomini con %.tesla.com
* OWASP Amass : programma che è possibile scaricare ed installare da Github. Trova moltissimi sottodomini, più di sublist3r
* tomnomnom httprobe : Programma su github che permette di inserire una lista di sottodomini (es. output di sublist3r) e indica se ogni sottodominio è attivo o no.

## Identifying Website Technologies

* builtwith.com : sito per capire con cosa è stato creato un sito. Ci mostra tutte le tecnologie utilizzate per realizzare il sito tra cui analytics and tracking, widgets… Le cose importanti che interessano a noi sono i FrameWork utilizzati
* wappalyzer : add-on firefox per vedere le tecnologie effittavemente utilizzate nel sito.
* whatweb : tool linux per identificare le tecnologie e linguaggi utilizzati dai siti internet.

```
whatweb tesla.com
```
