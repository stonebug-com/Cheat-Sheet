# Cheat-Sheet
Cheat Sheet for Ubuntu, Bash, GitHub, Docker and more...
- [Ubuntu](#ubuntu)
- [Bash](#bash)
- [GitHub](#github)
- [Curl](#curl)
- [Docker](#docker)
- [SSL](#ssl)
- [MariaDB](#mariadb)
- [InfluxDB](#influxdb)
- [NodeRed](#nodered)
- [Grafana](#grafana)
- [nginx](#nginx)
- [CertBot](#certbot)
- [Hugo](#hugo)
- [Angular](#angular)

## Ubuntu
```
ps -Al f
df -h
tar -cf archive.tar foo bar
tar -xf archive.tar

sudo apt update
sudo apt upgrade
sudo ln -sf /usr/share/zoneinfo/Europe/Zurich /etc/localtime
sudo dpkg-reconfigure -fnoninteractive tzdata

for f in backup-*; do mv -- "$f" "my-${f%.backup.tar}"; done
rsync export myApp.zip ubuntu@192.168.0.1:/home/ubuntu/myApp.zip

getent passwd
getent group
groupadd -g 2005 myGroup
adduser --disabled-login --shell /bin/false --no-create-home --gid 2005 --uid 2005 myUser
usermod -aG myGroup myApp
```

## Bash
```
ls -al
alias ll="ls -al"
```

## GitHub
```
git config --global user.name "stonebug-com"
git config --global user.email claude.marksteiner@gmx.net
git clone https://bitbucket.org/stonebug/flexlayoutteams-demo.git
git init  
git pull
git status
git add --all
git commit -a -m "initial upload"
git push
```

## Curl
```
```

## Docker
```
sudo docker ps
sudo docker stats
sudo docker top myApp
sudo docker port myApp
sudo docker inspect myApp
sudo docker rm myApp
sudo docker rmi myImage
sudo docker exec -it myApp bash
sudo docker run -d -it -p 8081:80 --network=myNetwork -v /home/ubuntu/myApp/config/myApp.conf:/myApp/myApp.conf -e "MY_VARE=myVar" --restart unless-stopped --name myApp myApp-image

sudo docker network create myNetwork
sudo docker network connect myNetwork myApp
sudo docker cp myApp:/myApp/config/myApp.pwd /myApp/config/myApp.pwd
```

Install
```
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

## SSL
```
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 > private_key.pem
openssl pkey -pubout -in private_key.pem > public_key.pem
ssh-keygen -t rsa -P "" -b 256 -m PEM -f jwtRS256.key
ssh-keygen -t rsa -P "" -b 1024 -m PEM -f jwtRS256.key
ssh-keygen -t rsa -P "" -b 4096 -m PEM -f jwtRS256.key
ssh-keygen -e -m PEM -f jwtRS256.key > jwtRS256.key.pub

ssh-keygen -t rsa -o -C "BitBucket"

openssl genrsa -out jwtRSA256-private.pem 512
openssl genrsa -out jwtRSA256-private.pem 2048
openssl rsa -in jwtRSA256-private.pem -pubout -outform PEM -out jwtRSA256-public.pem

openssl enc -aes-256-cbc -d -in db.sql.enc -out db.sql
```

## MariaDB
```
mariadb --user=root --password=myPassword
mariadb -u root -p --database=dbname < "db.sql"

CREATE DATABASE myDB;
CREATE OR REPLACE USER 'myUser'@'%' IDENTIFIED BY 'myPassword';
GRANT ALL PRIVILEGES ON myDB . * TO 'myUser'@'%';
```

## InfluxDB
```
create database myDB

influx_inspect export -database myDB -compress -start 2026-01-01T00:00:00.000Z -end 2026-12-31T23:59:59.999Z -datadir /influxdb/data/data -waldir /influxdb/data/wal -out /root/myDB.zip
influx -import -compressed -path=myDB.zip
```

## NodeRed
```
node-red admin hash-pw
```

## Grafana
```
node-red admin hash-pw
```

## nginx
```
```

## CertBot
```
apt install certbot
certbot certonly --manual -d www.myDomain.com
cat /etc/letsencrypt/live/www.myDomain.com/cert.pem 
sudo cp /home/ubuntu/certbot/etc/live/www.myDomain.com/fullchain.pem www.myDomain.com.fullchain.pem
```

## Hugo
```
hugo server
hugo
```

## Angular
```
ng new MyApp
ng generate component elements/myComponent
ng build
ng serve
```
