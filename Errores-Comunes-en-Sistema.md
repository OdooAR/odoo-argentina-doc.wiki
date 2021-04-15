# Errores Comunes en el Sistema

## Liberar Espacio en Disco, servidor no levanta

Mostrar los procesos de archivos borrados que no liberaron espacio:

```
sudo lsof / | grep "deleted"
```

Luego se matan esos procesos y se libera el espacio. XXXX es el id del proceso:

```
sudo kill -9 XXXX
```