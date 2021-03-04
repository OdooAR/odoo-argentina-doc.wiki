A partir de la versión 12 de Odoo el MultiSitio viene disponible en el módulo Website. Para que funcione la configuración del proxy debe ser la siguiente:

### Nginx

```
server {
 server_name 127.0.0.1:8069;
 add_header Strict-Transport-Security max-age=2592000;
 location / {
  proxy_pass http://127.0.0.1:8069/;
  proxy_next_upstream error timeout invalid_header http_500 http_502 http_503 http_504;
  proxy_redirect off;
  proxy_set_header Host $host;
  proxy_set_header X-Real-IP $remote_addr;
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_set_header X-Forwarded-Proto https;
 }
}
```

Recordar el que `server_name` debe ser el dominio en cuestión. Si utilizamos un sitio por dominio se deberá agregar la lista de dichos dominio a ese `server_name`