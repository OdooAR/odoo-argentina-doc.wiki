Ubicar la carpeta con el/los módulo/s deseado/s en un directorio dedicado (se aconseja `/opt/odoo/sources`) sobre el cual tenga permisos el usuario odoo:odoo.

Para dar de alta el directorio como directorio de addons editamos el archivo de configuración de odoo (normalmente /etc/odoo.conf) agregando la siguiente línea:

```
addons_path = /opt/odoo/addons, /opt/odoo/sources
```

Reiniciamos el servicio de Odoo.

En la plataforma web de Odoo nos dirigimos, en Modo Desarrollador, a `Ajustes > Aplicaciones` y hacemos click en "Actualizar Lista de Aplicaciones". 

Si todo está correcto podremos buscar el Módulo/App en la lista para su instalación. 