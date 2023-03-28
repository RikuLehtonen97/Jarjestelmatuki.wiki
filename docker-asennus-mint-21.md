# Docker
Docker on virtualisointialusta sevellusvirtualisointiin. Sitä käytetään yleensä Linux-alustalla tai Widowsin Linux-alijärjestelmän kautta. sitä voi ajaa myös HyperV:n tai VirtualBox:n avulla. järjestelmässä se on asennettu Linux Mint -kneeseen `www2.sysmaintenance.intra`

Asennus ohjeet: https://computingforgeeks.com/install-docker-docker-compose-on-linux-mint/?utm_content=cmp-true

```
sudo apt update
sudo apt -y install apt-transport-https ca-certificates curl software-properties-common
sudo apt -y remove docker docker-engine docker.io containerd runc

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu jammy stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

cat /etc/apt/sources.list.d/docker.list
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin
 # luodaan käyttäjä ja ryhmä
sudo usermod -aG docker $USER
newgrp docker
 # tarkistetaan docker versio
docker version
 # Testataan dockkerin kontit
docker run --rm -it  --name test alpine:latest /bin/sh
cat /etc/os-release
exit
```

## Docker -komennot
Docker -virtualisointi tehdään Docker image:n avulla. Sen voi luoda itse ohjelmointiympäristössä tai ladata valmiin  sovelluksen sopivasta repositoriost. Yleiseen käytöön tarkoitettuja image-tiedostoja voi ladata dockershub:ista. Dockeria varten on tehty joukko graafisia käyttöliittymiä, mutta yleensä lataus ja docker-kontin luominen tehdään komentoriviltä

Tärkeimmät komennot löytyvät seuraavasta kuvasta:
![docker komennot](https://raw.githubusercontent.com/sangam14/dockercheatsheets/master/dockercheatsheet8.png)


## Trilium Notes
Trilium Notes -palvelin on käytetään docker-kontin kautta. Trillium käyttää porrtia `8080`, joka on jo tomcat-palvelimen käytössä. Portti úudelleen ohjataan porttiin `9000`.

### Asennus
Trilium Notes -palvelimen image asennetaan komennolla `docker pull zadam/trilium`.
Siitä luodaan kontti komennolla docker run -p 9000:8080 zadam/trilium

### Käynnistys ja sammutus
docker `start` `containerID` ja docker `stop` `containerID`

### porttien vaihto valmiiseen containeriin
```
docker stop `container ID`
docker commit `container ID` `new container ID`
docker run -p (from 9000) 9001:8080 -td `new container ID`

docker rm -f `old container ID`
```