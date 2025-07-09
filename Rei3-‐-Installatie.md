## 1. Wat is Rei3?

Volgens Google AI: "REI3 is a free, open-source, low-code platform for building and deploying multi-user applications. It allows users to create applications for various purposes, from simple task management to complex business processes, and can be self-hosted on-premise or in the cloud."


## 2. Rei3 Installatie

Hoe installeer je Rei3?
Ga naar de website van Rei3: [rei3.de](https://rei3.de/).
Kies voor: Download.

Ik heb gekozen voor de optie: `REI3 with Docker`.
Druk op één van de 2 knoppen `Docker (x64)` of `Docker (arm64)`.

Vervolgens wordt een docker-compose.yml bestand gedownload.
Onderstaand de versie zoals die in juni 2025 op de website stond.

```docker
services:
    r3_db:
        container_name: r${R3_VERSION:-3.10.6}_db
        environment:
            POSTGRES_DB: ${R3_DB_NAME:-app}
            POSTGRES_USER: ${R3_DB_USER:-app}
            POSTGRES_PASSWORD: ${R3_DB_PASS:-app}
        image: postgres:16
        restart: always
        volumes:
            - data_db:/var/lib/postgresql/data
    r3:
        build:
            context: https://github.com/r3-team/r3_docker.git#main
            args:
                r3_version: ${R3_VERSION:-3.10.6}
                r3_db_host: r3_db
                r3_db_name: ${R3_DB_NAME:-app}
                r3_db_user: ${R3_DB_USER:-app}
                r3_db_pass: ${R3_DB_PASS:-app}
                r3_os_arch: x64
                im_policy: /etc/ImageMagick-6/policy.xml
        container_name: r${R3_VERSION:-3.10.6}_app
        image: r3:${R3_VERSION:-3.10.6}
        depends_on:
            - r3_db
        ports:
            - "14000:80"
        pull_policy: never
        restart: always
        volumes:
            - data_app:/opt/r3/data
volumes:
    data_db:
    data_app:
```

Voor een eerste kennismaking met het programma is het voldoende dit docker-compose bestand te runnen, er hoeft niets aan veranderd te worden.
Ga naar poort 14000 en login met als gebruiker `admin` en het wachtwoord `admin`.

Na een eerste verkenning heb ik besloten een test projectje te bouwen
en daarom de volume instellingen aangepast en gekozen voor mappen
die ik eenvoudig kan backup-en.
Eveneens heb ik een volume toegevoegd waar Rei3 backups kan opslaan.


## 3. Docker

Meestal wordt voor een Docker programma een image gedownload van Docker hub.
Hier is dat anders.
Er wordt geen Docker image gedownload, maar een Dockerfile bestand. Vervolgens wordt daarmee het image op je computer gebouwd.


## 4. Rei3 configuratie bestand

In de map `data` wordt een configuratie bestand aangemaakt, naam: `config.json`.

Dat ziet er als volgt uit.

```config
{
    "cluster": {
        "nodeId": "c6a5324d-4309-47cf-b6a6-87b63d11077e"
    },
    "db": {
        "host": "r3_db",
        "port": 5432,
        "name": "dbname",
        "user": "dbuser",
        "pass": "dbpassword",
        "embedded": false,
        "ssl": false,
        "sslSkipVerify": false,
        "connsMax": 0,
    "connsMin": 0
    },
    "mirror": false,
    "paths": {
        "certificates": "data/certificates/",
        "embeddedDbBin": "pgsql16/bin/",
        "embeddedDbData": "data/database/",
        "files": "data/files/",
        "temp": "data/temp/",
        "transfer": "data/transfer"
    },
    "portable": false,
    "web": {
        "cert": "cert.crt",
        "key": "cert.key",
        "listen": "0.0.0.0",
        "port": 80,
    "tlsMinVersion": "1.2"
    }
}
```

Dit is een belangrijk bestand. Het wordt aangemaakt als de eerste keer Rei3 wordt opgestart. Het kan nodig zijn hierin enkele waarden aan te passen, bijvoorbeeld de database connectie gegevens of het poort nummer.


## 5. Extra mappen

Het Rei3 systeem functioneert niet volledig nadat ik het opstart. Het heeft nog een aantal mappen nodig. Deze zouden automatisch moeten worden aangemaakt.

Op hoofd niveau zijn er deze 2 mappen. Maak ze aan als ze nog niet bestaan.

- `data`
- `backups`, voor backups.

In de map `data` moeten de volgende mappen aanwezig. Als die nog niet zijn aangemaakt maak ze dan zelf aan.

- `certificates`, voor certificaten, gebruik ik niet, heb die van letsencrypt.
- `files`, voor opslag van documenten, bijvoorbeeld plaatjes.
- `temp`, voor tijdelijke bestanden.
- `transfer`, voor export van een project / applicatie.
