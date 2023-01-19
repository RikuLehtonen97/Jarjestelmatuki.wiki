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
Edition | Windows Server 2022 Standard |
Version | 21H2
Installed on | ‎10.‎1.‎2023
OS build | 20348.825

### Asennetut roolit

Kone on metsän ensimmäinen kontrolleri. Siinä on seuraavat roolit

1. Active Directory Domain Services
2. Domain Name Services

ADDS:n asetukset ovat seuraavat:

```powershell
#
# Windows PowerShell script for AD DS Deployment
#

Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\Windows\NTDS" `
-DomainMode "WinThreshold" `
-DomainName "systemmaintenance.intra" `
-DomainNetbiosName "SYSTEMMAINTENAN" `
-ForestMode "WinThreshold" `
-InstallDns:$true `
-LogPath "C:\Windows\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\Windows\SYSVOL" `
-Force:$true
```
AD:n palautuksen salasana:Q2werty

AD-asennus luo myös DNS-Palvelimen siihen lisätään **forwarer**-asetukset luokan DNS-palvelimiin

Forwarder-Palvelimina toimivat Rasekon sisäiset DNS-palvelimet:

| DNS osoitteet ||
|---|---|
| Koulu Labra | 10.66.0.2 |
|| 10.66.0.3 |

DNS vyöhykkeet ovat seuraavat:



## JDAD2

Järjestelmän toinen hakemistopalvelin on nimeltään _JDAD2.sysmaintenance.intra_ ja sillä on kiinteä ip-osoite `192.168.192.11`

| Asetus | Arvo |
|---|---|
Keskusmuisti | 4 GB
Ytimet | 4
Levytila | 60 GB
Verkkokortti | Host only (VMnet2)

Käyttöjärjestelmänä on Microsoft Windows server 2019 Standard.

| Asetus | Arvo |
|---|---|
Edition | Windows Server 2019 Standard |
Version | 10.0.17763
OS build | 17763

### Asennetut roolit

Kone on metsän toinen kontrolleri. Siinä on seuraavat roolit

1. Active Directory Domain Services
2. Domain Name Services
3. Dynamic Host Configuration Services

AD-asennus luo myös DNS-Palvelimen siihen lisätään **forwarer**-asetukset luokan DNS-palvelimiin

Forwarder-Palvelimina toimivat Rasekon sisäiset DNS-palvelimet:

| DNS osoitteet ||
|---|---|
| Koulu Labra | 10.66.0.2 |
|| 10.66.0.3 |