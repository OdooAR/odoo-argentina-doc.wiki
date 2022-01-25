# Errores con AFIP

## There is an error in XML document() --→ Input string was not in a correct format

Un error muy común al validar una factura por primera vez es recibir un mensaje de error con la siguiente estructura:

```
AFIP Validation Error. Falla SOAP sopa:Client: Server was unable to read request. --→ There is an error in XML document(5, 1494) --→ Input string was not in a correct format.
```

Posiblemente se deba a que los impuestos no están correctamente configurados con el grupo de impuestos. Para esto nos vamos a dirigir a Facturación / Contabilidad > Configuración > Impuestos y vamos a buscar los impuestos de Ventas (como IVA 21% Ventas o IVA 10.5% Ventas) y a cada
uno de esos impuestos los colocaremos en el grupo de impuestos tipo IVA. Esto se realiza desde la pestaña Opciones Avanzadas, seleccionando el campo Grupo de Impuestos (sin editar, para que nos lleve a dicho grupo). Ya en el grupo en cuestión lo editaremos, modificando el campo Tipo de Impuestos (que normalmente se encontrará vacío) para que diga IVA.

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