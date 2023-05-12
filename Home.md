# (Si pas encore fait) Remplissez le formulaire

https://docs.google.com/forms/d/e/1FAIpQLScCNd91CqW-LzsbNX53lcwnvFkyIf2mUTLyw2gayMI5UjhUTw/viewform?usp=sf_link

# 15 mars 2023

- Installer Docker
- Run container Fedora
- Run container Ubuntu

# 12 mai 2023

```
docker network inspect bridge
```
```
...
{
  "Subnet": "172.17.0.0/16",
  "Gateway": "172.17.0.1" <====== Mettre cette IP en dessous
}                                         |
...     
```

```
docker run --name mariadb1 \
           -e MARIADB_ROOT_PASSWORD=insi \
           -e MARIADB_DATABASE=insi \
           -e MARIADB_USER=insi \
           -e MARIADB_PASSWORD=insi \
           --publish 3306:3306 mariadb:latest

```
```
docker run --name pma1 -e PMA_HOST=172.17.0.1 -p 8080:80 phpmyadmin
```

```
docker run --name pg \
  -e POSTGRES_PASSWORD=insi \
  -e POSTGRES_USER=insi \
  -e POSTGRES_DB=insi \
  --publish 5432:5432 postgres
```
```
docker run --name pgadmin \
  -e PGADMIN_DEFAULT_EMAIL=insi@insi.mg \
  -e PGADMIN_DEFAULT_PASSWORD=insi \
  -e PGADMIN_DISABLE_POSTFIX=yes \
  --publish 9080:80 dpage/pgadmin4
```


![Screenshot_2023-05-12_09-48-04](https://github.com/rakotomandimby/insi-linux/assets/488088/187048c7-96df-42a6-9523-88f95a7f99d3)
