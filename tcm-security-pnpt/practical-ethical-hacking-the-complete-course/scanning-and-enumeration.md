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

