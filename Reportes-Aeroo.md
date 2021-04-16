# Reportes Aeroo

Los reportes Aeroo se utilizan como dependencia para la creación de reportes en ciertos módulos, como recibos y localización. Se utilizaban mucho en la localización de la versión 12 hacia atrás pero incluso en versiones actuales se lo suele ver en módulos de extensión. Para que el módulo de Odoo funcione hace falta dar de alta el servicio en el servidor de la siguiente manera:

## Dependencias

```
sudo apt-get install default-jre git python3-setuptools python3-uno python3-lxml -y
sudo pip3 install jsonrpc2 daemonize
```

## Instalar Aeroo

```
sudo mkdir /opt/aeroo
cd /opt/aeroo
sudo mkdir /var/log/aeroo-docs
cat <<EOF > ~/aeroo-docs.conf
[start]
interface = localhost
port = 8989
oo-server = localhost
oo-port = 8100
spool-directory = /tmp/aeroo-docs
spool-expire = 1800
log-file = /var/log/aeroo-docs/aeroo_docs.log
pid-file = /tmp/aeroo-docs.pid
[simple-auth]
username = anonymous
password = anonymous
EOF
sudo cp ~/aeroo-docs.conf /etc/aeroo-docs.conf
sudo chown root:root /etc/aeroo-docs.conf
sudo git clone https://github.com/aeroo/aeroo_docs.git
#yes | sudo python3 /opt/aeroo/aeroo_docs/aeroo-docs start -c /etc/aeroo-docs.conf
sudo ln -s /opt/aeroo/aeroo_docs/aeroo-docs /etc/init.d/aeroo-docs
sudo update-rc.d aeroo-docs defaults
sudo service aeroo-docs start
sudo service aeroo-docs restart
```