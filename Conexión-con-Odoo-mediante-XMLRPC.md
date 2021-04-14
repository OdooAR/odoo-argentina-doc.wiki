# XMLRPC

## Python - xmlrpclib

### Conexión a Servidor de Odoo

```python
import xmlrpclib

username = 'admin'                # Odoo user
pwd = 'admin'                     # Odoo password
db = 'odoo'                       # Odoo base de datos
url = 'http://localhost:8069'     # Odoo URL

common = xmlrpclib.ServerProxy('{}/xmlrpc/2/common'.format(url))
common.version()
```

### Autentificación (obtener UID)

```python
uid = common.authenticate(db, username, pwd, {})
```