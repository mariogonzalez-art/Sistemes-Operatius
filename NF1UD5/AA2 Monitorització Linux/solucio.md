# Monitorització servidors Linux

## Enunciat de l'activitat

### Requeriments previs

Necessiteu el servidor Ubuntu en funcionament i amb el gestor web instal·lat a l'activitat anterior (Cockpit, Webmin o Ajenti).

### Part 1. Característiques de les eines de monitoratge

Primer, entrem per SSH

![](./img/1.png)

1. Recol·lecció d'informació del sistema:

   - Executa les comandes `dmidecode`, `lshw` i `lscpu` per obtenir informació del maquinari del sistema. Documenta els resultats obtinguts.

![](./img/2.png)

Amb la comanda es pot veure els seguents resultats: És una màquina virtual, fabricant innotek GmbH, versió 1.2.

![](./img/3.png)

La comanda et mostra el llistat resumit de tot el maquinari virtual. Hi ha 4 GiB de memòria, un processador Intel Core Ultra 5 235, un disc virtual de 26 GB i dues targetes de xarxa.

![](./img/4.png)

Amb la comanda es veu que el processador és de 64 bits, té 4 nuclis i un sol sòcol. També llista les memòries cau i l'estat davant d'errors o fallades conegudes dels xips.

2. Comparativa d'eines de monitoratge en temps real:

   - Prova les comandes de text `top` i `htop` per examinar l'ús de CPU i memòria RAM.

![](./img/5.png)

La comanda mostra el sistema encès des de fa 7 minuts, amb 175 tasques i gairebé cap càrrega de CPU (el 99,7 % està lliure). Hi ha uns 3.398 MiB de RAM total i 2.045 MiB de swap sense fer servir.

![](./img/6.png)

Amb la comanda `htop`, es veu molt més visual que el `top`, amb colors i barres per a cada nucli, la memòria i la swap, a més de les opcions amb les tecles F1 a F10 a baix.

   - Executa `free -h` i `vmstat` per analitzar l'estat de la memòria i de l'espai d'intercanvi (swap). Explica els resultats obtinguts i les diferències entre les dues eines.

![](./img/7.png)

Amb `free -h` es veu clarament la memòria i la swap . `Amb vmstat` es veuen dades numèriques d'un moment concret, 1 procés executant-se, memòria lliure, lectura/escriptura de disc i la CPU gairebé tota lliure.

   - Instal·la i prova l'eina `btop`. Documenta les diferències amb les eines anteriors.

![](./img/btop.png)

3. Anàlisi de la configuració de xarxa:

   - Mostra la configuració de xarxa del sistema utilitzant la comanda `ip addr`.

![](./img/8.png)

Hi ha tres interfícies: lo (127.0.0.1), enp0s3 amb la IP 10.0.2.9/24, i enp0s8 també activa amb la IP 192.168.56.108/24. Totes dues tenen les seves adreces IPv4 i IPv6 configurades

   - Utilitza la comanda `ss` per llistar els sockets actius, la taula de connexions i els ports en escolta al servidor.
   - Identifica els ports que estan escoltant a la xarxa i documenta els resultats.

![](./img/9.png)

Amb la comanda es veuen ports TCP en estat LISTEN, el 9090, el 111, el 2049 o el 10000, a més de ports UDP UNCONN com el 53 o el 68. Com que no s'ha posat sudo, la columna Process surt buida i no es pot veure quin programa exacte fa servir cada port.

### Part 2. Monitorització i diagnòstic d'emmagatzematge

1. Anàlisi de l'espai de disc:

   - Executa `df -h` per veure l'espai utilitzat i disponible en els sistemes de fitxers muntats.

![](./img/10.png)

   - Utilitza `du -sh /var/log` per comprovar quant espai ocupa el directori de registres del sistema.

![](./img/11.png)

   - Instal·la i prova l'eina `ncdu` per analitzar l'ús de l'espai de disc. Observa com et permet explorar els directoris i identificar quins fitxers o carpetes ocupen més espai.

![](./img/12.png)

2. Diagnòstic de rendiment de I/O (lectura i escriptura):

   - Executa `iostat -xz 1` per mostrar els resultats, refrescant cada segon i amagant dispositius inactius. Observa les següents mètriques:
       - `r/s` i `w/s`: Nombre de lectures i escriptures per segon.
       - `rkB/s` i `wkB/s`: Quantitat de dades llegides i escrites per segon (en KB).
       - `%util`: Percentatge d'utilització del dispositiu.
       - `await`: Temps mitjà d'espera per a les operacions d'I/O.

![](./img/13.png)
       

### Part 3. Logs del sistema

1. Consulta i filtre de logs amb journalctl:

    - Examina els esdeveniments emmagatzemats a `/var/log` mitjançant el dimoni journalctl. Utilitza la comanda `journalctl`.

![](./img/14.png)
    
    - Executa `journalctl -u ssh` per veure exclusivament les traces del servei SSH.

![](./img/15.png)

    - Executa `journalctl -f` per veure l'arribada de registres en temps real.

Deixem la comanda oberta per veure la fallida

![](./img/16.png)

    - Realitza un intent de connexió SSH fallit des d'un altre equip i localitza la línia de registre generada.

Obrim una altra linea de codi desde PowerShell per fer la connexió per SSH fallida i intenem entrar a la sessió:

![](./img/17.png)

Anem a veure la comanda `journalctl -f` per veure què ha passat:

![](./img/18.png)


    - Filtra els logs del sistema per prioritat d'error utilitzant:
      - `journalctl -p err` per veure només els errors.

![](./img/19.png)

2. Consulta des del gestor web:

    - Accedeix al gestor web instal·lat a l'activitat anterior i localitza la secció de logs del sistema. Documenta les funcionalitats que ofereix per a la consulta i filtratge de logs.
    - Mostra els logs corresponents a l'autenticació d'usuaris i identifica els intents de connexió fallits.

Utilitzem Webmin i mirem els logs desde la web.

![](./img/20.png)


### Part 4. Automatització de tasques de manteniment

1. Podem automatitzar tasques, com podem ser la neteja de fitxers temporals, la gestió de serveis o l'actualització del sistema. Per això, utilitzarem el programador de tasques cron.

    - Configura una tasca programada al fitxer de crontab de l'administrador (sudo crontab -e) perquè cada dia a les 20:00 hores s'executi la comanda `apt update && apt upgrade -y` per actualitzar el sistema. Documenta els passos seguits i comprova que la tasca s'ha afegit correctament.

Fem la comanda `sudo crontab -e`.

![](./img/21.png)

Després al nano afegim a l'última línea el seguent `0 20 * * * apt update && apt upgrade -y`.

![](./img/22.png)

El 0 són els minuts, el 20 l'hora, i els tres * volen dir cada dia, cada mes i cada dia de la setmana

Al fer això, després comprovem que s'hagi afegit correctament.

![](./img/23.png)

