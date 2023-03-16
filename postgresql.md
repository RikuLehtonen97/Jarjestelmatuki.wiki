Palvelimena käytetään versioita 15 apt repositoriosta. Asennus suoritetaan komentokehoitteella,apt-get install postgresql-15

joka löytyy postgre.org:n sivulta: https://www.postgresql.org/download/linux/ubuntu/

```
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get -y install postgresql
```

Seuraavasta koodikatkelmassa on keskeiset oletusasetukset:

```
Created symlink /etc/systemd/system/multi-user.target.wants/postgresql.service → /lib/systemd/system/postgresql.service.
Setting up postgresql-14 (14.6-0ubuntu0.22.04.1) ...
Creating new PostgreSQL cluster 14/main ...
/usr/lib/postgresql/14/bin/initdb -D /var/lib/postgresql/14/main --auth-local peer --auth-host scram-sha-256 --no-instructions
The files belonging to this database system will be owned by user "postgres".
This user must also own the server process.

The database cluster will be initialized with locales
  COLLATE:  en_US.UTF-8
  CTYPE:    en_US.UTF-8
  MESSAGES: en_US.UTF-8
  MONETARY: fi_FI.UTF-8
  NUMERIC:  fi_FI.UTF-8
  TIME:     fi_FI.UTF-8
The default database encoding has accordingly been set to "UTF8".
The default text search configuration will be set to "english".

Data page checksums are disabled.
```

# postgresql.conf

Asennuksen jälkeen aktivoidaan kaikki verkkokortit ottamaan vastaan yhteyksiä. Se tehdään muokkaamalla postgresql.conf-tiedostoa sopivalla editorilla esim. nanolla. Muokkaus on tehtävä pääkäyttäjänä. Asetustiedostot löytyvät hakemistosta /etc/postgresql/14/main.

postgresql.conf-tiedostoon muutetaan kaikki verkkokortit ja poistetaan kommenttimerkintä pääkäyttäjäyhteyksien määrästä