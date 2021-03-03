# Instalación de Odoo Community

## Dependencias

### Instalación de pip3

```
sudo apt-get install -y python3 python3-pip
```

### Instalación Dependencias Generales

```
sudo apt-get install -y libxml2-dev libxslt1-dev zlib1g-dev libsasl2-dev libldap2-dev libssl-dev python-dev python3-dev build-essential libffi-dev zlib1g-dev python-pip gcc git
```

### Instalación Dependencias de Python

```
sudo apt-get install -y python-pypdf2 python-dateutil python-feedparser python-ldap python-libxslt1 python-lxml python-mako python-openid python-psycopg2 python-babel python-pychart python-pydot python-pyparsing python-reportlab python-simplejson python-tz python-vatnumber python-vobject python-webdav python-werkzeug python-xlwt python-yaml python-zsi python-docutils python-psutil python-mock python-unittest2 python-jinja2 python-decorator python-requests python-passlib python-pil
```

### Instalación Dependencias PIP

```
sudo pip3 install PyPDF2 Werkzeug==0.11.15 python-dateutil reportlab psycopg2-binary
```

### Instalación de Dependencias Web

```
sudo apt-get install -y npm
sudo ln -s /usr/bin/nodejs /usr/bin/node
sudo npm install -g less less-plugin-clean-css
sudo apt-get install -y node-less
```

### Instalación de WkHTML2PDF

```
sudo wget https://github.com/wkhtmltopdf/wkhtmltopdf/releases/download/0.12.5/wkhtmltox_0.12.5-1.bionic_amd64.deb
sudo dpkg -i wkhtmltox_0.12.5-1.bionic_amd64.deb
sudo apt install -f
```

## PostgreSQL

```
sudo adduser --system --home=/opt/odoo --group odoo
```
```
sudo apt-get install postgresql
```
```
sudo su postgres
createuser --createdb --username postgres --no-createrole --no-superuser --pwprompt odoo
psql
ALTER USER odoo WITH SUPERUSER;
\q
exit
```

## Odoo

```
sudo su - odoo -s /bin/bash
```
```
git clone https://www.github.com/odoo/odoo --depth 1 --branch 13.0 --single-branch . 
exit
```
Nota: Reemplazar `--branch 13.0` por el número de la versión de Odoo que se desee instalar.
```
cd /opt/odoo
sudo pip3 install -r requirements.txt
```

## Archivo de Configuración Odoo

```
sudo mkdir /var/log/odoo
sudo chown odoo:root /var/log/odoo
sudo cp /opt/odoo/debian/odoo.conf /etc/odoo.conf
```

Editar el Archivo `/etc/odoo.conf`:

```
[options]
; This is the password that allows database operations:
; admin_passwd = admin
db_host = False
db_port = False
db_user = False
db_password = False
addons_path = /opt/odoo/addons
logfile = /var/log/odoo/odoo.log
```

```
sudo chown odoo: /etc/odoo.conf
sudo chmod 640 /etc/odoo.conf
```