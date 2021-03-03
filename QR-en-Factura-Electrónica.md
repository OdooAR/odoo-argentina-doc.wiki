Mediante una disposición el Código de Barras del CAE quedó en desuso a favor de un código QR. Las nuevas instalaciones de Odoo ya presentan la implementación en caso de necesitar la feature en una implementación anterior, seguir los siguientes pasos dependiendo el caso:

## Para Localización de AdHoc

## Para Localización de Moldeo Interactive [sólo Odoo 13 en adelante]

Clonar el módulo [l10n_ar_fe_qr](https://github.com/ctmil/l10n_ar_fe_qr) en la carpeta de Addons de terceros, con la branch correspondiente a la versión. Instalar el módulo normalmente. 

## Para otras Localizaciones [menor a Odoo 13]

Clonar el módulo [l10n_ar_fe_qr](https://github.com/ctmil/l10n_ar_fe_qr) en la carpeta de Addons de terceros, con la branch correspondiente a la versión. Instalar el módulo. Editar el archivo ODT correspondiente a la Factura Electrónica para que se muestre el QR. Para ello debe en LibreOffice hay que dirigirse a Insertar > Marco > Marco, editar el tamaño y los márgenes; y agregar en la tab Opciones, campo Nombre lo siguiente: `image: asimage(o.image_qr, size_x=150,size_y=150,hold_ratio=True)`

Reiniciar el servidor de Odoo. Advertencia: es necesario para el uso de este módulo en concreto tener solo una base de datos activa o un dbfilter; de lo contrario dará errores.
