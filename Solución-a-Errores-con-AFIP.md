# Errores con AFIP

## AttributeError: 'bytes' object has no attribute 'encode'

Al intentar conectarse a AFIP se recibe el siguiente error:

```
Could not connect. This is the what we received: AttributeError: 'bytes' object has no attribute 'encode'
```

Este error se ha registrado en una instalación realizada sobre CentOS 7.
Solución: Ingresar al paquete pyafipws instalado en el directorio de python y editar el archivo `wsaa.py`. Buscar la línea `return tra.as_xml().encode('utf-8')` y reemplazarla por `return tra.as_xml()`. Reiniciar el servidor de Odoo.