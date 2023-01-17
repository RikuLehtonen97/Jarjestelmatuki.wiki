# Järjestelmätuen ympäristö

Palveliment on toteutetty virtualisoidun **VMWare** -alustalle. Sen rakenne on seuraava


![JD verkko](https://user-images.githubusercontent.com/111054044/212891769-10debe69-3003-4a44-9ddf-cfde284aa090.png)

## JDAD1

Järjestelmän ensimmäinen hakemistopalvelin on nimeltään _JDAD1.sysmaintenance.intra_ ja sillä on kiinteä ip-osoite `192.168.192.10`

Laiteasetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|---|---|
Keskusmuisti | 4 GB
Ytimet | 4
Levytila | 60 GB
Verkkokortti | Host only (VMnet2)

Käyttöjärjestelmänä on Microsoft Windows server 2022 Standard.
| Asetus | Arvo |
|---|---|
Edition	Windows Server 2022 Standard |
Version | 21H2
Installed on | ‎10.‎1.‎2023
OS build | 20348.825


## JDAD2

| Asetus | Arvo |
|---|---|