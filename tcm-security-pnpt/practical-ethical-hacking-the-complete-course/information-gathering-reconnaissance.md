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

## Information Gathering with Burp Suite

#### Burp Suite – Setup e Analisi Traffico HTTP

* **Cos'è:** Web proxy utilizzato per intercettare, analizzare e modificare il traffico HTTP/HTTPS tra browser e server (la versione **Pro** include anche uno scanner attivo di vulnerabilità).
* **Configurazione Proxy (Firefox):**
  1. Avviare Burp Suite con un _Temporary project_.
  2. Su Firefox: _Settings > Network Settings_ → impostare **Manual proxy configuration** su `localhost` porta `8080` e spuntare _Use this proxy server for all protocols_.
  3. Visitare `http://burp` (o `https://burp`), scaricare il **CA Certificate** e importarlo su Firefox (_Settings > Privacy & Security > View Certificates > Authorities > Import_) per evitare errori TLS/HTTPS.
* **Utilizzo e Analisi:**
  * **Proxy > Intercept:** blocca le richieste in uscita permettendo di inoltrarle (_Forward_), scartarle o alterarle (es. cambio metodo da `GET` a `POST`).
  * **Target:** mostra l'albero delle risorse, chiamate API e domini di terze parti contattati.
  * **Information Disclosure:** l'analisi degli header di risposta (es. nomi di server interni o tecnologie) può costituire un finding _Informational / Low_ in fase di assessment.

## Google Fu

È fondamentale essere bravi nel cercare su Google, nel mondo dell'IT.

Importante ed utile saper utilizzare la sintassi di Google (cercare Google Search Syntax):

[https://ahrefs.com/blog/google-advanced-search-operators/](https://ahrefs.com/blog/google-advanced-search-operators/)

* Site:tesla.com per cercare solo siti da tesla.com
* Site:tesla.com -www per dire che vogliamo rimuovere tutto ciò che appartiene a [www.tesla.com](http://www.tesla.com)
* Site:tesla.com -www -ir per rimuovere i due sottodomini indicati da -
* Site:tesla.com filetype:docx per cercare i file docx nei domini di tesla.com (o pdf o xlsx o csv al posto di docx)
* In questo caso stiamo cercando dei file sensibili della compagnia. File interni che contengono informazioni.

## OSINT – Ricognizione Passiva sui Social Media

* **Obiettivo:** raccogliere informazioni interne sull'organizzazione target senza interagire direttamente con la sua infrastruttura.
* **Fonti principali:** **LinkedIn** e **Twitter / X**.
* **Informazioni ricercate:**
  * **Dettagli visivi / fisici:** foto pubblicate dai dipendenti che mostrano badge aziendali, postazioni di lavoro, scrivanie, schermi o ambienti interni.
  * **Personale e organigramma:** individuazione dei dipendenti dell'azienda target, estratti anche tramite script di scraping per creare liste di utenti/nomi su file (utili per successive fasi di password spraying o phishing).
* **Next Step:** completata la raccolta passiva, si passa alla fase attiva di **Scanning & Enumeration**\[cite: 2].
