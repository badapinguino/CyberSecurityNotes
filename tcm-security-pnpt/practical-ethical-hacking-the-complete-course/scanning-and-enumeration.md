# Scanning & Enumeration

## Scanning con nmap

scannerizzare l'intera rete per cercare l'IP dei PC da attaccare

```
netdiscover -r 192.168.57.0/24
```

Scannerizzare tutte le porte con nmap:

```
nmap -T4 -A -p- 192.168.57.134
```

stealth scanning (-sS) ma è di default in realtà se usiamo root.

-sn può essere utile per vedere quali host sono attivi nella rete.

-Pn serve per trattare tutti gli host della rete come se fossero attivi.

-sU per scannerizzare le porte UDP, che è un protocollo connectionless

Nel caso di scan porte UDP meglio togliere il -p- e il -A:

```
namp -sU -T4 -p 192.168.57.134
```

## Enumerating HTTP/HTTPS

### Enumerazione Web & Vulnerability Scanning (Nikto)

* **Priorità sulle porte:** partendo dai risultati di Nmap (`80`, `443`, `139`, `22`), dare priorità ai vettori web (`80`/`443`) e SMB (`139`), lasciando SSH per ultimo.
* **Analisi manuale & Information Disclosure:**
  * Visitare l'IP via browser (`http://<IP>` / `https://<IP>`) e controllare eventuali link o pagine di default (es. manuali) alla ricerca di directory nascoste o servizi dimenticati.
  * Annotare eventuali **Information Disclosure** come versioni dei software dovute a 404 link errati (es. `Apache 1.3.20`) o hostname interni (es. `kioptrix.level1`).
* **Vulnerability Scanning con Nikto:**
  * Scansione HTTP/HTTPS: `nikto -h http://<IP>` oppure `nikto -h https://<IP>` (es. `nikto -h https://192.168.57.134`).
  * Scansione su porte specifiche: `nikto -h <IP> -p 80,443`.
  * Salvataggio output: `nikto -h <target> -o nikto_scan.txt` oppure `nikto -h <target> | tee nikto_scan.txt`. Che contiene dei finding information disclosure e talvolta anche indizi su possibili CVE da sfruttare.
  * Rileva software/moduli obsoleti e potenzialmente exploitabili (es. `mod_ssl` per RCE o DoS), metodi HTTP pericolosi (`TRACE`) ed esegue un primo directory busting via wordlist.
* **Documentazione:** salvare sempre comandi, output e screenshot nella cartella dedicata al target per riferimento futuro.

### Directory Busting & Web Enumeration Avanzata

* **Directory Busting (DirBuster / Gobuster / Dirb):**
  * Avvio: `dirbuster &` (alternative CLI: `gobuster`, `dirb`).
  * Configurazione: inserire URL completo (`http://<IP>:<porta>/`), attivare **Go Faster!** (200 thread), selezionare la wordlist da `/usr/share/wordlists/dirbuster/` (partire da `directory-list-2.3-small.txt`, poi eventualmente `medium`) e impostare le estensioni rilevanti in base alle tecnologie individuate (es. `php`).
  * Analisi risultati: ispezionare ad albero o lista le directory e i file scoperti (es. `/usage`, `/mrtg`) alla ricerca di pannelli, statistiche o **Information Disclosure** (es. Webalizer).
* **Ispezione Sorgente & Fingerprinting:**
  * Controllare sempre il codice sorgente delle pagine per commenti o credenziali hardcoded.
  * Usare estensioni come **Wappalyzer** per identificare rapidamente tecnologie e stack web.
* **Burp Suite (Scope & Repeater):**
  * **Scope:** aggiungere il target in _Target > Scope > Add_ per filtrare ed escludere traffico di terze parti.
  * **Repeater:** inviare le richieste intercettate al Repeater (`Ctrl+R`) per modificarle e testare le risposte, annotando eventuali header o versioni esposte. Negli header delle risposte solitamente ci sono scritte le tecnologie utilizzate e la loro versione (information disclosure).
* **Metodologia di sintesi:** per ogni servizio web individuato verificare sempre versione del servizio, directory nascoste, codice sorgente e vulnerabilità note (Nikto), salvando tutto negli appunti.

## Enumerazione SMB (Porta 139)

* **Identificazione iniziale (Nmap):** SMB su porta `139` (file sharing), workgroup `MYGROUP` e identificazione della versione (es. SMBv2 / `Samba 2.2.1a`).
* **Ricerca ed esecuzione moduli in Metasploit:**
  * Avvio: `msfconsole`
  * Ricerca moduli: `search smb` per individuare moduli `auxiliary/scanner/...` o `exploit/...`.
  * Scanner versione: `use auxiliary/scanner/smb/smb_version`, impostare le opzioni richieste con `set RHOSTS <IP_o_CIDR>` (plurale = singolo target o subnet `/24`, singolare = singolo target) e lanciare con `run`.
  * Annotare sempre le versioni esatte rilevate (es. `Samba 2.2.1a`) per la successiva fase di ricerca exploit.
* **Accesso anonimo con `smbclient`:**
  * Elencare le share: `smbclient -L \\\\192.168.57.134` (password vuota per accesso anonimo).
  * Testare share specifiche (es. `ADMIN$` o `IPC$`): `smbclient \\\\192.168.57.134\\ADMIN$` oppure `smbclient \\\\192.168.57.134\\IPC$`.
  * Una volta entrati su `IPC$`, eseguire `ls` (se restituisce `ACCESS DENIED` è un _dead end_, quindi si esce).

## Enumerazione SSH (Porta 22)

* **Identificazione versione (Nmap):** rilevare la versione del servizio (es. `OpenSSH 2.9p2`, protocollo `1.99`) e annotarla negli appunti.
* **Banner grabbing manuale via `ssh`:** utile se Nmap non rileva la versione esatta o per leggere eventuali banner/informazioni aggiuntive prima dell'autenticazione, chiudendo poi con `CTRL+C`.
* **Algoritmi e cifrari legacy:** su target molto datati il client moderno può fallire la negoziazione KEX o cipher (`no matching key exchange method found` / `no matching cipher found`), richiedendo di forzare quelli offerti dal server:
  * `ssh 192.168.57.134 -oKexAlgorithms=+diffie-hellman-group1-sha1 -c aes128-cbc`
* **Esito:** se non compaiono banner extra utili, si mantiene buona la versione già rilevata da Nmap.

## Ricerca Vulnerabilità & Exploit (Google & `searchsploit`)

* **Priorità di attacco:** ordinare i vettori dal più promettente al meno interessante (es. `80`, `443`, `139`, `445`, `Webalizer`, `SSH`).
* **Ricerca su Google e CVE:** verificare versioni e moduli trovati (es. `mod_ssl 2.8.4` / `< 2.8.7`, `Apache 1.3.20`, `Samba 2.2.1a`) su fonti come Exploit-DB, GitHub, CVE Details e Rapid7, salvando link e note (es. in CherryTree).
  * Valutare architettura, OS e requisiti dell'exploit (es. buffer overflow come `OpenFuckV2` o `trans2open`).
  * Dare priorità a **Remote Code Execution (RCE)** rispetto ai soli **Denial of Service (DoS)**.
* **Ricerca da terminale con `searchsploit`:**
  * Usare query generiche per non perdere risultati (es. `searchsploit Samba 2` invece di stringhe troppo strette; `searchsploit mod ssl 2`).
  * Leggere i percorsi dei risultati per distinguere subito il tipo di exploit (es. `/remote/` per RCE vs `/dos/` per DoS).

## Esempio di note ben prese

<figure><img src="../.gitbook/assets/image (11).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure>

<img src="../.gitbook/assets/Pasted image 2026-12-13 14.43.31.png" alt="" height="630" width="854">

Ho aggiunto dei bordi e ha mostrato con un riquadro rosso dove siano i problemi, in modo tale che se questi screen vadano in un report siano chiari per il cliente.
