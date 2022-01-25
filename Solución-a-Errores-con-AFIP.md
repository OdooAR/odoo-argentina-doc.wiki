# Errores con AFIP

## AttributeError: 'bytes' object has no attribute 'encode'

Al intentar conectarse a AFIP se recibe el siguiente error:

```
Could not connect. This is the what we received: AttributeError: 'bytes' object has no attribute 'encode'
```

Este error se ha registrado en una instalación realizada sobre CentOS 7.
Solución: Ingresar al paquete pyafipws instalado en el directorio de python y editar el archivo `wsaa.py`. Buscar la línea `return tra.as_xml().encode('utf-8')` y reemplazarla por `return tra.as_xml()`. Reiniciar el servidor de Odoo.

## TypeError: data must be bytes or None, not str

Al intentar conectarse a AFIP se recibe el siguiente error:

```
Could not connect. This is the what we received: AttributeError: 'bytes' object has no attribute 'encode'
```

Este es un error de sistemas y está relacionado con el paquete pyafipws y su instalación. La solución requiere conocimientos básicos en Python. Nos vamos a dirigir a la ruta donde se instaló el paquete y editamos el archivo `wsaa.py`. Debemos buscar cada función `write` y agregarle un `encode('utf-8')`. Por ejemplo en lugar de esto: `f.write(bio.read())` debe quedar asi: `f.write(bio.encode('utf-8').read())`
Reiniciamos el servidor de Odoo.