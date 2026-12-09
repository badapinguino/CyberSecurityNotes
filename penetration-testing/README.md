# Penetration Testing & Assessment Playbook (GitBook Reference)

### 1. Ricognizione e Analisi del Perimetro (OSINT & Attack Surface)

**Obiettivo:** Mappare l'infrastruttura esposta, identificare tecnologie, domini, sottodomini e potenziali esposizioni informative pubbliche prima di interagire attivamente con i sistemi.

* **Dominio e sottodomini esposti** -> Verifica quali asset rispondono su Internet e se esistono ambienti di staging/sviluppo dimenticati.
  * `subfinder -d target.com -o subs.txt` — Raccoglie sottodomini da fonti passive.
  * `curl -s "https://crt.sh/?q=%25.target.com&output=json" | jq -r '.[].name_value' | sort -u` — Estrae host dai log dei certificati SSL/TLS.
* **Configurazione DNS e posta** -> Verifica record MX, SPF/DMARC/DKIM e controlli contro trasferimenti di zona non autorizzati.
  * `dig any target.com @<DNS_IP>` — Ispeziona i record DNS principali.
  * `dig axfr @<DNS_IP> target.com` — Verifica se il server DNS consente il trasferimento completo della zona.
* **Metadati, codice pubblico e fughe di dati** -> Controlla se documenti pubblici o repository contengono nomi utente, percorsi interni o chiavi esposte.
  * `exiftool documento.pdf` — Estrae metadati (autori, software, percorsi) dai file pubblici.
  * Analisi manuale su GitHub/GitLab pubblici e database di credenziali compromesse per valutare rischi di password reuse.

***

### 2. Enumerazione Servizi di Rete (Infrastruttura Esterna e Interna)

**Obiettivo:** Identificare tutte le porte aperte, le versioni dei servizi e le configurazioni deboli sui protocolli di rete.

* **Mappatura porte e fingerprinting** -> Evita di fermarti alle sole top-1000 porte TCP.
  * `nmap -p- --min-rate 5000 -oN tcp_all.txt <IP>` — Scansiona tutte le 65.535 porte TCP.
  * `nmap -p <PORTE> -sC -sV -oN services.txt <IP>` — Rileva versioni esatte dei daemon ed esegue script di enumerazione sicuri.
  * `nmap -sU --top-ports 50 -oN udp_top.txt <IP>` — Controlla servizi UDP rilevanti (DNS, SNMP, NTP, Kerberos).
* **SMB / NetBIOS / RPC (Porte 135, 139, 445)** -> Verifica se sono attive null session, share leggibili senza autenticazione o versionamenti obsoleti (es. SMBv1).
  * `smbclient -L //<IP>/ -N` — Elenca le condivisioni accessibili anonimamente.
  * `netexec smb <IP> -u '' -p '' --shares` — Verifica permessi `READ`/`WRITE` sugli share.
  * `rpcclient -U "" -N <IP>` — Verifica l'esposizione di utenti e gruppi via RPC anonimo (`enumdomusers`, `enumdomgroups`).
* **SNMP (Porta 161/UDP)** -> Controlla l'uso di community string di default (`public`, `private`) in SNMPv1/v2c.
  * `snmpwalk -v2c -c public <IP>` — Estrae informazioni di sistema, processi e interfacce di rete esposte.
* **SMTP / Mail (Porte 25, 465, 587)** -> Verifica open relay, enumerazione utenti (`VRFY`/`EXPN`) e policy TLS.
  * `nmap -p 25 --script smtp-enum-users,smtp-open-relay <IP>` — Controlla configurazioni SMTP non restrittive.
* **Database e servizi gestionali esposti (MSSQL 1433, MySQL 3306, PostgreSQL 5432, Redis 6379, WinRM 5985/5986, RDP 3389)** -> Verifica se sono raggiungibili direttamente da reti non fidate, se accettano connessioni senza autenticazione (es. Redis) o se espongono banner/certificati con nomi di dominio interni.

***

### 3. Assessment Applicazioni Web e API (OWASP Top 10)

**Obiettivo:** Analizzare logicamente e tecnicamente portali web, pannelli admin e API tramite proxy (Burp Suite) e strumenti di enumerazione.

* **Discovery di rotte, file e virtual host** -> Individua pannelli amministrativi, file `.bak`/`.env`/`.git` o vhost interni.
  * `gobuster dir -u http://<IP> -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x php,asp,aspx,json,txt,bak,zip` — Enumera directory e file nascosti.
  * `ffuf -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -u http://target.com -H "Host: FUZZ.target.com" -fs <SIZE>` — Individua virtual host configurati sul web server.
* **Analisi sorgente client-side e JavaScript** -> Ispeziona HTML, file `.js` e risposte API in Burp Suite alla ricerca di commenti di sviluppo, endpoint non documentati, chiavi API o logica di validazione solo lato client.
* **Autenticazione, Session Management e Controllo Accessi (IDOR / Broken Access Control):**
  * Verifica se modificando identificativi numerici o UUID nelle richieste (`GET /api/users/102`) è possibile leggere o modificare dati di altri utenti (**IDOR**).
  * Controlla la presenza dei flag `HttpOnly`, `Secure` e `SameSite` sui cookie di sessione e la validazione dei token JWT (algoritmo `none`, scadenza, firma).
  * Verifica la presenza di meccanismi anti-bruteforce / rate limiting sui form di login e reset password.
* **Injection Flaws (SQLi, Command Injection, SSTI):**
  * **SQL Injection (Error-based, Boolean-based, Time-based):** osserva come l'applicazione reagisce a caratteri speciali o variazioni logiche nei parametri (`GET`, `POST`, header `User-Agent`/`X-Forwarded-For`, cookie). Usa `sqlmap -u "http://<IP>/page?id=1" --batch --risk=1 --level=1` solo per confermare in modo controllato l'esistenza del difetto.
  * **Command Injection:** verifica se parametri passati a funzioni di sistema (es. ping, diagnosi rete, conversione file) vengono sanitizzati correttamente.
  * **Server-Side Template Injection (SSTI):** valuta se input utente inseriti in template (Jinja2, Twig, Freemarker) vengono interpretati dal motore lato server.
* **Cross-Site Scripting (XSS — Reflected, Stored, DOM):**
  * Verifica come l'applicazione codifica i caratteri HTML (`<`, `>`, `"`, `'`) in ogni punto in cui l'input viene riflesso o salvato (profili utente, commenti, parametri di ricerca).
* **Path Traversal / Local File Inclusion (LFI) & SSRF:**
  * **LFI / Path Traversal:** controlla parametri che caricano file o viste (`?lang=`, `?template=`, `?download=`) per verificare l'assenza di normalizzazione dei percorsi.
  * **Server-Side Request Forgery (SSRF):** analizza funzioni che accettano URL esterni (webhook, importazione immagini, anteprime link) per verificare se il server può essere indotto a interrogare risorse interne o metadata cloud.
* **File Upload non sicuro:**
  * Verifica se i controlli su estensione, `Content-Type` e magic bytes avvengono lato server, se i file caricati vengono rinominati e se la cartella di destinazione impedisce l'esecuzione di script.

***

### 4. Analisi Configurazioni Host & Privilege Escalation

**Obiettivo:** Una volta ottenuto l'accesso su un sistema durante un assessment, valutare quali configurazioni locali consentirebbero a un attaccante di elevare i propri privilegi.

#### A. Sistemi Windows

* **Privilegi utente e gruppi:**
  * `whoami /all` — Verifica l'appartenenza a gruppi privilegiati e token speciali (es. `SeImpersonatePrivilege`, `SeDebugPrivilege`).
  * `systeminfo` — Identifica build del sistema operativo e livello di aggiornamento delle patch.
* **Servizi, permessi e attività pianificate:**
  * `wmic service get name,displayname,pathname,startmode | findstr /i "auto" | findstr /i /v "c:\windows\\"` — Individua servizi di terze parti con percorsi non racchiusi tra virgolette (_Unquoted Service Paths_) o permessi di scrittura sulle directory dei binari.
  * `schtasks /query /fo LIST /v` — Controlla attività pianificate eseguite con privilegi elevati che richiamano script modificabili.
* **Credenziali e configurazioni esposte:**
  * `cmdkey /list` — Verifica la presenza di credenziali salvate nel Credential Manager.
  * `reg query HKLM /f password /t REG_SZ /s` — Cerca parametri di auto-logon o password in chiaro nel registro di sistema.
  * `.\winPEASx64.exe` — Esegue un audit automatizzato delle configurazioni locali di sicurezza.

#### B. Sistemi Linux

* **Permessi sudo, SUID e Capabilities:**
  * `id && sudo -l` — Verifica i gruppi dell'utente e i comandi eseguibili con `sudo` (valutando eventuali binari che permettono escape verso shell privilegiate).
  * `find / -perm -4000 -type f 2>/dev/null` — Individua binari con bit SUID impostato.
  * `getcap -r / 2>/dev/null` — Elenca eseguibili con Linux Capabilities assegnate.
* **Processi, cronjob e rete interna:**
  * `ps aux | grep root` — Analizza i servizi attivi con privilegi `root` e gli argomenti passati da riga di comando.
  * `cat /etc/crontab && ls -la /etc/cron*` — Verifica permessi di scrittura sugli script eseguiti periodicamente.
  * `ss -tulpn` — Identifica servizi esposti solo su `127.0.0.1` (es. pannelli locali o database).
  * `./linpeas.sh` — Esegue un audit automatizzato dei vettori di privilege escalation Linux.

***

### 5. Rete Interna & Active Directory Assessment

**Obiettivo:** Valutare la segmentazione di rete e la postura di sicurezza del dominio Active Directory (permessi, protocolli legacy, deleghe e policy credenziali).

* **Segmentazione e pivoting:**
  * `ipconfig /all` (Windows) / `ip a && ip route` (Linux) — Identifica eventuali interfacce collegate a VLAN interne segregate.
  * Utilizzo di tunnel controllati (`ligolo-ng` o `chisel`) per analizzare le subnet interne autorizzate nello scope.
* **Protocolli legacy e firma SMB:**
  * `netexec smb 10.10.10.0/24 --gen-relay-list targets.txt` — Verifica su quali host della rete interna **SMB Signing** non è obbligatorio (rischio di relay NTLM).
  * Verifica dell'abilitazione di **LLMNR / NBT-NS / mDNS** sulla rete locale (analizzabile passivamente con Responder in modalità analisi `-A` per rilevare traffico broadcast esposto).
* **Audit di Active Directory (ACL, Gruppi, Kerberos):**
  * `bloodhound-python -u <USER> -p '<PASS>' -d domain.local -ns <DC_IP> -c all` — Mappa oggetti, sessioni, relazioni di trust, GPO e permessi ACL (`GenericAll`, `WriteDacl`, `ForceChangePassword`, deleghe Kerberos) per identificare percorsi di escalation verso gruppi amministrativi.
  * `netexec smb <DC_IP> -u <USER> -p '<PASS>' --users --groups --shares --pass-pol` — Verifica complessità della password policy, gruppi privilegiati, condivisioni SYSVOL/NETLOGON e attributi `Description` degli utenti.
  * **Audit configurazioni Kerberos (AS-REP & SPN):**
    * `impacket-GetNPUsers domain.local/ -dc-ip <DC_IP> -usersfile users.txt` — Identifica account con pre-autenticazione Kerberos disabilitata.
    * `impacket-GetUserSPNs domain.local/<USER>:'<PASS>' -dc-ip <DC_IP>` — Identifica account utente con Service Principal Name (SPN) associati (esposti a Kerberoasting se usano password deboli).
  * **Audit ADCS (Active Directory Certificate Services):**
    * `certipy find -u <USER>@domain.local -p '<PASS>' -dc-ip <DC_IP> -vulnerable` — Verifica se i template dei certificati interni presentano configurazioni vulnerabili (es. ESC1–ESC8).

***

### 6. Struttura del Report, Evidenze e Remediation (PNPT & Consulenza Reale)

**Obiettivo:** Tradurre i risultati tecnici in un documento chiaro per il management e azionabile per i team IT/sistemistici.

#### Struttura consigliata del Report

1. **Executive Summary (1–2 pagine, linguaggio non tecnico):**
   * Obiettivo e perimetro dell'assessment (scope, date, tipologia black/grey box).
   * Sintesi dello stato di sicurezza complessivo e **Attack Narrative ad alto livello** (come un attaccante partirebbe da zero fino agli asset critici).
   * Tabella riepilogativa delle vulnerabilità per severità (Critical, High, Medium, Low, Informational).
   * Raccomandazioni strategiche prioritarie (quick win vs interventi strutturali).
2. **Attack Narrative / Walkthrough Tecnico:**
   * Ricostruzione cronologica e logica della catena d'attacco, evidenziando come singole debolezze minori (es. information disclosure + password debole + mancanza SMB signing) si combinano tra loro.
3. **Dettaglio Tecnico dei Finding (una scheda per ogni vulnerabilità):**
   * **Titolo e Severità (CVSS v3.1/v4.0)** + asset impattati.
   * **Descrizione tecnica e Impatto di business:** cosa succede se viene sfruttata.
   * **Evidenze (Proof of Concept):** screenshot a schermo intero leggibili (con comando eseguito, output, IP/hostname visibili e dati sensibili oscurati se necessario).
   * **Remediation:** azione correttiva specifica e verificabile.
4. **Pulizia e Debriefing:**
   * Conferma della rimozione di eventuali file, account o modifiche temporanee create durante il test.
   * Presentazione orale (15 minuti nella PNPT): partire **sempre dall'impatto di business e dalle priorità di fix**, lasciando i dettagli dei comandi solo alle eventuali domande tecniche.

#### Tabella rapida delle Remediation più richieste

| Vulnerabilità riscontrata                    | Remediation consigliata                                                                                                                                                                     |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **LLMNR / NBT-NS attivi**                    | Disabilitare LLMNR via GPO (`Turn off multicast name resolution`) e disabilitare NetBIOS over TCP/IP sulle schede di rete.                                                                  |
| **SMB Signing disabilitato**                 | Abilitare e rendere obbligatoria la firma SMB (`Microsoft network server: Digitally sign communications (always)`) tramite Group Policy su tutti gli host.                                  |
| **Kerberoasting / Password deboli su SPN**   | Migrare gli account di servizio a **gMSA (Group Managed Service Accounts)** o imporre password casuali superiori a 25 caratteri.                                                            |
| **ACL / Deleghe AD eccessive**               | Applicare il principio del minimo privilegio (Tiering Model), rimuovere permessi `GenericAll`/`WriteDacl` non necessari e proteggere gli account privilegiati nel gruppo _Protected Users_. |
| **SQL Injection / XSS / IDOR**               | Utilizzare query parametrizzate (Prepared Statements), context-aware output encoding e verifiche di autorizzazione lato server su ogni risorsa richiesta.                                   |
| **Unquoted Service Paths / Permessi deboli** | Racchiudere tra virgolette i percorsi dei servizi nel registro e restringere le ACL delle cartelle applicative ai soli amministratori.                                                      |
