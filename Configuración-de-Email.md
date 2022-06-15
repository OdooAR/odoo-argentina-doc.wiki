# Configuración de Email

## Correo Saliente

### Gmail / G Suite / Google WorkSpace

En modo dev, ir a Ajustes > Técnico > Servidores de correo saliente y crear uno nuevo. Colocarle en Descripción un nombre descriptivo, seguido de los siguientes datos:

* Servidor SMTP: smtp.gmail.com
* Puerto SMTP: 465
* Seguridad de la conexión: SSL/TLS
* Nombre de usuario: <mail de google en cuestión>
* Contraseña: <contraseña creada con Contraseñas de Aplicación>

Para crear la contraseña, ingresar a la cuenta de Google en cuestión, utilizando la Aplicación Cuenta. Dirigirse a la pestaña de Seguridad y Activar la Verificación en 2 pasos. Una vez activada, se habilitará la opción Contraseñas de Aplicación debajo de la Verificación en 2 pasos. Click en Contraseñas de Aplicación para crear una contraseña, y una vez realizado copiarla (serán 16 dígitos). Utilizar dicha contraseña como contraseña del usuario en la configuración del mail saliente.