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

### Search

```python
models = xmlrpclib.ServerProxy('{}/xmlrpc/2/object'.format(url))
partner_id = models.execute_kw(db, uid, pwd, 'res.partner', 'search', [[('is_company', '=', True)]])
```

### Write

```python
models = xmlrpclib.ServerProxy('{}/xmlrpc/2/object'.format(url))
partner_id = models.execute_kw(db, uid, pwd, 'res.partner', 'write', [[id], vals])
```

### Create

```python
models = xmlrpclib.ServerProxy('{}/xmlrpc/2/object'.format(url))
partner_id = models.execute_kw(db, uid, pwd, 'res.partner', 'create', [vals])
```

### Unlink

```python
models = xmlrpclib.ServerProxy('{}/xmlrpc/2/object'.format(url))
partner_id = models.execute_kw(db, uid, pwd, 'res.partner', 'unlink', [[id]])
```