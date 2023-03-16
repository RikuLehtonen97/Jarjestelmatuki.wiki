# NGINX-palvelin

Web-palveluita ja niiden kuormituksen tasausta verkon järjestelmään listättiin NGINX-palvelin. Se toimii sekä web-palvelimena että välityspalvelimena (reverse proxy) kahteen muuhun www-palvelimeen.
![nginx1](https://user-images.githubusercontent.com/111054044/225544969-2d4e556a-0f6c-48a8-aa2f-c2ecbfeb0996.png)
Organisaation ulkopuolelle näkyväksi web-palvelimeksi määritellään NGINX-palvelin. Palomuurisäännöt mahdollistavat liikenteen koneen http ja https portteihin. Palvelimelle voidann sijoittaa yksinkertaisia staattisia www-sivuja. Dynaamiset, esim: tietokantaa käyttävät www-sivut on sijoitettu kahdelle identtiselle palvelimelle. NGINX-palvelin jakaa liikenteen tasan näiden kahden palvelimen välillä, jolloin kumpikaan dynaamisista www-palveluista ei tukehdu internetistä tuleviin sivupyyntöihin. suoraa liikennettä internistä näihin kahteen palvelimeen ei sallita.

# Palvelimen asetuksista 
Palvelimen asetusten osalta tärkein tiedosto on nginx.conf. Se määrittelee palvelimen käyttämät hakemistot ja tiedostotyypit sekä käytössä olevat osoitteet ja porttinumerot. Tiedostossa on joukko määreitä (directive), joilla palvelimen toimintaa ohjataan. Seuraavassa taulukossa tärkeimmät määreet:

| määre | käyttötarkoitus |
|---|---|
| include | kirjaston tai tiedoston lataus osaksi konfiguraatiota, esim. include mime.types lataa määrityksen erilaisista tunnistettavista tiedostotyypeistä |
| listen | kuuntelevan portin määritys, esim. listen80  |
| root | hakemisto, joka toimii sivuston juurihakemistona, esim. root /var/sysmaintenance määrittelee hakemiston, jonka alle sivut on tallennettu  |
| location | url-määritys, esim. location /services määrittelee, mihin hakemistoon http-kysely ohjataan. Staattisessa palvelimessa tämä yleensä yhdistetään root-hakemistoon. |
| alias | ohjaus toiseen hakemistoon location määrityksen yhteydessä |
| try_files | määritys, minkä nimisiä tiedostoja voidaan käyttää url:n lataamiseen |
| upstream | välityspalvelinlohko, jonka sisään määritellään taustapalvelimet (backend servers) |
| proxy_pass | uudelleenohjauskomento välityspalvelinlohkoon  |

