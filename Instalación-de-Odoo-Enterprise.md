# Instalación de Odoo Enterprise

## Preparación del servidor

Previo a cualquier instalación es aconsejable ejecutar un `apt-get update` y un `apt-get upgrade` para asegurarnos de trabajar en la última versión. En Debian, además, es aconsejable [configurar el idioma](https://github.com/OdooAR/odoo-argentina-doc/wiki/Idioma-del-Servidor-(Debian)) para evitar problemas de codificación en la base de datos. Recordar que Odoo Enterprise es una versión paga y por lo tanto necesitamos tener nuestro número de suscripción

## Dependencias

### Instalar PosgreSQL

```sudo apt install postgresql -y```

### Instalar WKHTML2PDF

Pese a no ser prioritario, **se recomienda instalar WKHTML2PDF** en este punto. [Ver instalación](https://github.com/OdooAR/odoo-argentina-doc/wiki/Instalaci%C3%B3n-Odoo-Community#instalaci%C3%B3n-de-wkhtml2pdf)

## Descargar Odoo Enterprise

Ir a la página de [Descargas de Odoo](https://www.odoo.com/es_ES/page/download) y descargar el paquete DEB (Ubuntu - Debian).

## Instalar Odoo Enterprise

```
sudo dpkg -i <paquete_odoo>
sudo apt-get install -f
sudo dpkg -i <paquete_odoo>
```