# Píndola 1: Nmap, descobrir dispositius i serveis a la teva xarxa

Nmap és una eina per descobrir dispositius connectats a una xarxa i comprovar quins ports i serveis hi estan accessibles. Aquesta píndola se centra en l'ús defensiu a la xarxa pròpia.

> **Utilitza Nmap només en xarxes i dispositius teus o per als quals tinguis autorització explícita.** Un escaneig genera trànsit que pot activar alarmes o afectar serveis.

## 1. Comprovar si Nmap està instal·lat

```bash
nmap --version
```

Si no hi és, en sistemes basats en Debian o Ubuntu es pot instal·lar així:

```bash
sudo apt update
sudo apt install nmap
```

Després, comprova'n la instal·lació:

```bash
nmap --version
```

## 2. Descobrir dispositius de la xarxa

L'opció `-sn` fa descoberta d'equips sense escanejar-ne els ports:

```bash
nmap -sn 192.168.1.0/24
```

Substitueix `192.168.1.0/24` pel rang de la teva xarxa. Si hi apareix un dispositiu desconegut, no vol dir necessàriament que sigui un intrús: contrasta'l amb la llista de dispositius del router, les adreces MAC i els equips de casa o de l'organització.

La descoberta no sempre detecta tots els dispositius: un tallafoc, un equip apagat o l'aïllament de la xarxa Wi-Fi poden amagar-los.

<!-- Secció de la primera pàgina -->

<div style="page-break-after: always;"></div>

<!-- Secció de la segona pàgina -->

## 3. Entendre els ports

Els ports identifiquen punts de comunicació d'un dispositiu. Els intervals normalitzats són:

| Interval | Nom habitual |
| --- | --- |
| 0–1023 | Ports coneguts |
| 1024–49151 | Ports registrats |
| 49152–65535 | Ports dinàmics o privats |

Una adreça com `192.168.1.25:51000` identifica un punt final de comunicació (adreça IP i port). Una conversa de xarxa també inclou l'altre punt final i el protocol, TCP o UDP.

Nmap escaneja TCP per defecte i, si no s'indica un interval, prova els 1.000 ports TCP més habituals; no tots els ports. Per veure'n el resultat:

```bash
nmap 192.168.1.1
```

Substitueix l'adreça per la d'un dispositiu propi. Els estats més habituals són `open` (hi ha un servei escoltant), `closed` (el dispositiu respon però no hi ha cap servei escoltant) i `filtered` (un tallafoc o un filtre impedeix determinar-ne l'estat).

### Escanejar ports concrets

```bash
nmap -p 22,80,443 192.168.1.1
```

Per comprovar aquests ports als dispositius de tota la xarxa autoritzada:

```bash
nmap -p 21,22,23,445,3389 192.168.1.0/24
```

Per fer una comprovació ràpida dels 100 ports TCP més habituals:

```bash
nmap -F 192.168.1.1
```

Per escanejar tots els ports TCP (1–65535), cosa que pot trigar més:

```bash
nmap -p- 192.168.1.1
```

Els ports alts també poden allotjar serveis legítims; comprovar només els ports més habituals no garanteix que la resta estiguin tancats.

### Ports UDP

UDP és un protocol diferent de TCP. Sovint els serveis UDP no responen a una consulta, de manera que els resultats poden ser inconclusos i l'escaneig pot trigar més. Per comprovar, per exemple, DNS i NTP en un dispositiu propi:

```bash
sudo nmap -sU -p 53,123 192.168.1.1
```

`-sU` activa l'escaneig UDP. En alguns sistemes cal executar-lo amb privilegis d'administrador.

## 4. Serveis i versions

L'opció `-sV` prova d'identificar els serveis i les seves versions als ports detectats:

```bash
nmap -sV 192.168.1.1
```

La detecció no sempre és exacta. Les versions antigues poden tenir vulnerabilitats conegudes; actualitza els serveis i desactiva els que no necessitis. Fes aquesta comprovació només en equips propis o autoritzats.

També es pot provar d'identificar el sistema operatiu:

```bash
sudo nmap -O 192.168.1.1
```

La identificació és una estimació i pot fallar. L'opció `-A` combina diverses tècniques de detecció i pot generar més trànsit; no és necessària per començar i s'ha de reservar per a entorns controlats i autoritzats.

## 5. Alguns ports que convé conèixer

| Port | Servei habitual | Observacions defensives |
| --- | --- | --- |
| 21/TCP | FTP | El FTP tradicional no xifra les credencials ni les dades. |
| 22/TCP | SSH | Accés remot xifrat; limita qui s'hi pot connectar i mantén-lo actualitzat. |
| 23/TCP | Telnet | No xifra la comunicació; desactiva'l si no és imprescindible. |
| 25/TCP | SMTP | Enviament de correu entre servidors. |
| 53/TCP i UDP | DNS | Resolució de noms; el protocol pot utilitzar TCP i UDP. |
| 80/TCP | HTTP | Web sense xifratge. |
| 110/TCP | POP3 | Recepció de correu; la versió bàsica no xifra la comunicació. |
| 143/TCP | IMAP | Accés al correu; la versió bàsica no xifra la comunicació. |
| 443/TCP | HTTPS | Web xifrada. |
| 445/TCP | SMB | Comparteix fitxers i recursos; no l'exposis directament a Internet. |
| 3306/TCP | MySQL | Base de dades; limita'n l'accés als clients que ho necessitin. |
| 3389/TCP | RDP | Escriptori remot; no l'exposis directament a Internet. |
| 8080/TCP | HTTP alternatiu | Pot correspondre a una aplicació o un panell d'administració; comprova què és abans de deixar-lo accessible. |

El port, per si sol, no confirma quin servei hi ha al darrere: els serveis es poden configurar en ports diferents. Un port obert tampoc no és, per si mateix, prova que el dispositiu sigui vulnerable.

## 6. Desar i comparar resultats

Per desar la descoberta de dispositius en un fitxer de text:

```bash
nmap -sn 192.168.1.0/24 -oN setmana1.txt
```

Desa els resultats en un lloc protegit: poden revelar informació sobre els dispositius i serveis de la xarxa. Comparar escaneigs fets amb el mateix abast pot ajudar a detectar canvis, però cal investigar-los abans de concloure que són sospitosos.

Per fer més de pressa una comprovació limitada als 100 ports més habituals:

```bash
nmap -T4 -F 192.168.1.1
```

`-T4` accelera el ritme de les proves i pot generar més trànsit o ser més visible per als sistemes de monitoratge. No el facis servir per evitar deteccions.

## 7. Mesures de defensa

- Tanca o desactiva els serveis i ports que no necessitis.
- Configura el tallafoc perquè bloquegi per defecte les connexions entrants i permeti només les necessàries.
- Mantén actualitzats el sistema operatiu i els serveis.
- Evita redirigir ports d'Internet cap a càmeres o panells d'administració. Si necessites accés remot, utilitza una VPN ben protegida.
- Restringeix l'accés a serveis com SMB, bases de dades i escriptoris remots a dispositius de confiança.
- En una xarxa gestionada, eines IDS com Snort o Suricata poden ajudar a detectar activitat sospitosa; requereixen configuració i supervisió.

## Resum

```bash
nmap -sn 192.168.1.0/24                 # Descobrir dispositius
nmap -p 22,80,443 192.168.1.1           # Comprovar ports TCP concrets
nmap -sV 192.168.1.1                    # Provar d'identificar serveis i versions
nmap -sn 192.168.1.0/24 -oN setmana1.txt # Desar el resultat en text
```

Canvia els exemples perquè corresponguin a la teva xarxa i escaneja només sistemes propis o autoritzats.
