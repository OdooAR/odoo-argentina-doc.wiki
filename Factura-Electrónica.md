# Factura Electrónica AFIP

## Localización Codize-Exemax [odoo 14+]

Instalar y configurar el paquete `l10n_ar` que viene en Odoo.

Clonar los paquetes referentes a la localización Argentina en la carpeta de addons de terceros:

```sudo git clone https://github.com/codize-app/odoo-argentina/ -b 14.0```

Seguir las instrucciones del README (suelen usarse las dependencias típicas de python, no tiene dependencias de OCA ni externas)

## Localización Moldeo Interactive [odoo 13+]

### Localización

Instalar y configurar el paquete `l10n_ar` que viene en Odoo.

Clonar los paquetes referentes a la localización Argentina en la carpeta de addons de terceros:

```sudo git clone https://github.com/ctmil/odoo-argentina/ -b 13.0```

Nota: Cambiar `-b 13.0` por la versión desea, si es que esta existe (comprobar el repositorio)

Instalar dependencias:

```
sudo pip3 install -r requirements.txt
sudo apt-get install python-m2crypto
```
```
sudo chown -R odoo:odoo /opt/odoo/sources
```

Agregar el path de `odoo-argentina` en el archivo de configuración de Odoo, reiniciar el servidor.

### Factura Argentina

Instalar PyAfipWS:

```
git clone https://github.com/pyar/pyafipws.git -b py3k
cd pyafipws
sudo pip3 install -r requirements.txt
sudo python setup.py install
```

Si hay errores usar:
```
sudo python3 setup.py install
```

Actualizar la lista de módulos en Odoo e instalar los paquetes `l10n_ar_afipws` y `l10n_ar_afipws_fe`.