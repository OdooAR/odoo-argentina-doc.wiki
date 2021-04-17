### Descargar Docker de la pagina oficial según su sistema operativo

[https://www.docker.com/get-started](https://www.docker.com/get-started)

#### Ejecutar el siguiente comando, descarga la ultima versión de odoo disponible

```
docker pull odoo
```

#### En caso de necesitar alguna versión en particular, puede ejecutar el siguiente comando

```
docker pull odoo:13.0
```

#### Reemplazar el "13.0" por la versión que necesite.

#### Para instalar Odoo en docker primero debemos adquirir PostgreSQL server

```
docker run -d -e POSTGRES_USER=odoo -e POSTGRES_PASSWORD=odoo -e POSTGRES_DB=postgres --name db postgres:12
```

#### Correr una instancia de odoo

```
docker run -p 8069:8069 --name odoo --link db:db -t odoo
```

#### Comandos útiles en para la instancia de Odoo

```
docker stop odoo
docker start -a odoo
```

#### Multiples instancias de Odoo

```
docker run -p 8070:8069 --name odoo2 --link db:db -t odoo
docker run -p 8071:8069 --name odoo3 --link db:db -t odoo
```

Fuente: [https://hub.docker.com/_/odoo?tab=description](https://hub.docker.com/_/odoo?tab=description)