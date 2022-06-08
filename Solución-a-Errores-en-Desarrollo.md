# Errores al Desarrollar

## Modelo de Odoo no encontrado luego de actualizar módulo

Si eliminamos un modelo de un módulo custom y actualizamos dicho módulo, puede que el sistema no lo encuentre dando como resultado este tipo de errores:

```
Traceback (most recent call last):
  File "/odoo/odoo-server/odoo/http.py", line 640, in _handle_exception
    return super(JsonRequest, self)._handle_exception(exception)
  File "/odoo/odoo-server/odoo/http.py", line 316, in _handle_exception
    raise exception.with_traceback(None) from new_cause
KeyError: 'nombre.modelo'
```

Para resolverlo es necesario eliminar la data de las tablas mediante los siguientes comandos SQL:

```sql
DELETE FROM ir_model_fields WHERE model = '<model>';
DELETE FROM ir_model_constraint WHERE model = (SELECT id FROM ir_model WHERE model = '<model>');
DELETE FROM ir_model_relation WHERE model = (SELECT id FROM ir_model WHERE model = '<model>');
DELETE FROM ir_model WHERE model = '<model>';
```
