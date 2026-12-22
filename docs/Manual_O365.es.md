



# O365
  
Conectate a tu cuenta de correo Outlook y a tu espacio de trabajo Sharepoint.  

*Read this in other languages: [English](Manual_O365.md), [Português](Manual_O365.pr.md), [Español](Manual_O365.es.md)*
  
![banner](imgs/Banner_O365.jpg)
## Como instalar este módulo
  
Para instalar el módulo en Rocketbot Studio, se puede hacer de dos formas:
1. Manual: __Descargar__ el archivo .zip y descomprimirlo en la carpeta modules. El nombre de la carpeta debe ser el mismo al del módulo y dentro debe tener los siguientes archivos y carpetas: \__init__.py, package.json, docs, example y libs. Si tiene abierta la aplicación, refresca el navegador para poder utilizar el nuevo modulo.
2. Automática: Al ingresar a Rocketbot Studio sobre el margen derecho encontrara la sección de **Addons**, seleccionar **Install Mods**, buscar el modulo deseado y presionar install.  

 | 
## Descripción de los comandos

### Conectar a O365
  
Conectar a una instancia de la aplicación de O365
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|Tipo de autenticación|Delegada mantiene el comportamiento anterior y utiliza la sesión de un usuario. Aplicación usa client credentials, requiere user_id y no utiliza refresh token.|--- Select ---|
|client_id||client_id|
|client_secret||client_secret|
|tenant_id||tenant_id|
|Usuario objetivo (user_id)|Solo para autenticación de Aplicación. UPN (correo) u Object ID del usuario sobre el que operará el robot.|robot@test.com or object ID|
|session||session|
|Conectarse a Sharepoint|Solo para autenticación Delegada. En modo Aplicación, los permisos se configuran en Azure.|-|
|Habilitar buzón compartido|Solo para autenticación Delegada. En modo Aplicación, los permisos se configuran en Azure.|-|
|Proxy HTTPS||https://192.168.00.00:4000|
|Proxy HTTP||http://192.168.00.00:4000|
|Asignar a variable||Variable|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Listar todos los emails
  
Listar todos los emails, se puede especificar un filtro
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|Filtro||subject eq 'compras'|
|Ordenar por||importance desc|
|ID Carpeta||Inbox|
|Cantidad de emails a listar||25|
|Buzón compartido (Opcional)|Email del buzón compartido al que se quiere acceder|sharedmailbox@outlook|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Listar emails no leidos
  
Listar todos los emails no leidos de tu casilla de correo
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|Filtro||subject eq 'compras'|
|Ordenar por||importance desc|
|ID Carpeta||Inbox|
|Cantidad de emails a listar||25|
|Buzón compartido|Email del buzón compartido al que se quiere acceder|sharedmailbox@outlook|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Leer email por ID
  
Leer un email utilizando su ID
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del email||345|
|Ruta para descargar adjuntos||C:\User\Desktop|
|Descargar adjuntos||-|
|Ruta para descargar mensaje html||C:\User\Desktop|
|Descargar mensaje como HTML||-|
|Marcar como leído||-|
|Cuerpo de email en HTML|Si se marca esta casilla, devolvera el cuerpo del email en versión HTML.||
|Email completo en HTML|Si se marca esta casilla, devolvera el email completo en versión HTML.||
|Cuerpo de email RAW|Si se marca esta casilla, devolvera el cuerpo del email en versión RAW.||
|Buzón compartido|Email del buzón compartido al que se quiere acceder|sharedmailbox@outlook|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Enviar Email
  
Envia un email
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|Para||to@mail.com, to1@mail.com|
|Cc||to2@mail.com, to3@mail.com|
|Bcc||to4@mail.com, to5@mail.com|
|Buzón compartido (Opcional)|Email del buzón compartido desde el que se quiere enviar el correo|sharedmailbox@outlook|
|Asunto||Nuevo mail|
|Mensaje||Esto es una prueba|
|Archivo Adjunto||C:\User\Desktop\test.txt|
|Carpeta (Varios archivos)||C:\User\Desktop\Files|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Responder Email
  
Responder un email utilizando su ID
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del email||345|
|Cc||to2@mail.com, to3@mail.com|
|Bcc||to4@mail.com, to5@mail.com|
|Buzón compartido (Opcional)|Email del buzón compartido desde el que se quiere responder el correo|sharedmailbox@outlook|
|Mensaje||Esto es una prueba|
|Archivo Adjunto||C:\User\Desktop\test.txt|
|Carpeta (Varios archivos)||C:\User\Desktop\Files|
|Marcar como leído||-|
|Responder al remitente||-|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Reenviar Email
  
Reenviar un email utilizando su ID
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del email||345|
|Para||to@mail.com, to1@mail.com|
|Cc||to2@mail.com, to3@mail.com|
|Bcc||to4@mail.com, to5@mail.com|
|Buzón compartido (Opcional)|Email del buzón compartido desde el que se quiere reenviar el correo|sharedmailbox@outlook|
|Mensaje||This is a test.|
|Archivo Adjunto||C:\User\Desktop\test.txt|
|Carpeta (Varios archivos)||C:\User\Desktop\Files|
|Marcar como leído||-|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Descargar adjuntos
  
Descarga los archivos adjuntos de un correo
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del email||345|
|Ruta para descargar adjuntos||C:\User\Desktop|
|Marcar como leído||-|
|Buzón compartido|Opcional. Se debe proporcionar el email del buzón compartido.|shared@mailbox.com|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Marcar como no leido
  
Marcar un email como no leido
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del email||345|
|Buzón compartido|Opcional. Se debe proporcionar el email del buzón compartido.|shared@mailbox.com|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Descargar .eml
  
Descargar un correo en formato .eml
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del email||345|
|Folder path||C:/Users/user/Documents/|
|Filename||Mail|
|Buzón compartido|Opcional. Se debe proporcionar el email del buzón compartido.|shared@mailbox.com|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Listar carpetas del correo
  
Lista todas las carpetas del correo
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|Filtro||displayName eq 'Processed'|
|Carpeta padre|||
|Buzón compartido|Opcional. Se debe proporcionar el email del buzón compartido.|shared@mailbox.com|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Mover email
  
Mover un email de una carpeta a otra
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del email||345|
|ID de carpeta||345|
|Buzón compartido|Opcional. Se debe proporcionar el email del buzón compartido.|shared@mailbox.com|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Crear carpeta
  
Crea una nueva carpeta en el correo electrónico.
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID carpeta padre||Inbox or 345...|
|Nombre de la nueva carpeta||new_folder|
|Buzón compartido|Opcional. Se debe proporcionar el email del buzón compartido.|shared@mailbox.com|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Obtener grupos
  
Obtener lista de Grupos a los que pertenece la cuenta
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|Filtro|Filtra los grupos que empiezan con el texto ingresado.||
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Obtener grupo
  
Obtener Grupo por su ID
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del Grupo||ID|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Obtener sitio
  
Obtener el sitio del Grupo
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del Grupo||ID|
|Hostname|Ejemplo del link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH sacar tusitio.sharepoint.com|tusitio.sharepoint.com|
|Ruta al sitio|Ejemplo del link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH sacar /sites/RecursosHumanos/SubsitioRRHH|/sites/RecursosHumanos/SubsitioRRHH|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Obtener listas
  
Obtener las listas del Sitio
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del Grupo||ID|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Obtener listas por ID del Sitio
  
Obtener las listas del Sitio
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del Sitio||ID|
|Asignar a variable||Variable|
|Session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Obtener columnas de lista
  
Obtener las columnas editables de una Lista específica del Sitio
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del Sitio||ID|
|ID de Lista||ID|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Crear Lista
  
Crear una nueva lista
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del Sitio||ID|
|Datos de lista||{'displayName': 'example_name'}|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Obtener items de lista
  
Obtener los items de una Lista utilizando su nombre
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del Sitio||ID|
|Hostname|Ejemplo del link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH sacar tusitio.sharepoint.com|tusitio.sharepoint.com|
|Ruta al sitio|Ejemplo del link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH sacar /sites/RecursosHumanos/SubsitioRRHH|/sites/RecursosHumanos/SubsitioRRHH|
|Nombre de Lista||name|
|Limite||10|
|Filtro de consulta||field/id1 eq 'value'|
|Ordenar por||column|
|Campos a expandir||['id1','id2',...]|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Obtener Item
  
Obtener un Item, utilizando su ID, de una Lista
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del Sitio||ID|
|Hostname|Ejemplo del link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH sacar tusitio.sharepoint.com|tusitio.sharepoint.com|
|Ruta al sitio|Ejemplo del link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH sacar /sites/RecursosHumanos/SubsitioRRHH|/sites/RecursosHumanos/SubsitioRRHH|
|Nombre de Lista||name|
|ID del Item||ID|
|Campos a expandir||['id1','id2',...]|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Crear Item
  
Crear un Item dentro de una Lista
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del Sitio||ID|
|Nombre de Lista||name|
|Datos del Item||{'title': 'data'}|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Borrar Item
  
Borrar un Item, usando su ID, de una Lista
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del Sitio||ID|
|Nombre de Lista||name|
|ID del Item||ID|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Actalizar Item
  
Actualizar datos de un Item usando si ID
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del Sitio||ID|
|Nombre de Lista||name|
|ID del Item||ID|
|Datos del Item||{'title': 'data'}|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Obtener bibliotecas de documentos
  
Obtener una lista de las bibliotecas de documentos dentro del sitio
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del Sitio||ID|
|Hostname|Ejemplo del link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH sacar tusitio.sharepoint.com|tusitio.sharepoint.com|
|Ruta al sitio|Ejemplo del link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH sacar /sites/RecursosHumanos/SubsitioRRHH|/sites/RecursosHumanos/SubsitioRRHH|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Obtener documentos
  
Obtenga una lista de los documentos dentro de una biblioteca
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del Sitio||ID|
|Hostname|Ejemplo del link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH sacar tusitio.sharepoint.com|tusitio.sharepoint.com|
|Ruta al sitio|Ejemplo del link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH sacar /sites/RecursosHumanos/SubsitioRRHH|/sites/RecursosHumanos/SubsitioRRHH|
|ID de la Biblioteca|Puede obtener el ID de la biblioteca utilizando el módulo 'Obtener bibliotecas de documentos'|ID|
|Empezar desde|Ruta dentro de la biblioteca desde donde empezar a obtener los documentos. Ejemplo /Documentos compartidos/Carpeta1|Path/to/folder|
|Contiene|Obtener solo los documentos que contienen este texto en su nombre. Dejar vacío para obtener todos los documentos.|Text|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Subir documento
  
Subir un documento a una biblioteca del sitio
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del Sitio||ID|
|ID de la Biblioteca||ID|
|ID de la Carpeta||ID|
|Ruta|||
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Descargar o modificar documento
  
Subir un documento a una biblioteca del sitio
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID del Sitio||ID|
|ID de la Biblioteca||ID|
|ID del Item||ID|
|Datos a modificar||{'name': 'new_name.jpg', 'description':'new_description'}|
|Actualizar datos de documento|||
|ID de la carpeta destino||ID|
|Mover documento|||
|Ruta|||
|Descargar documento|||
|Borrar documento|||
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|

### Crear carpeta SharePoint
  
Crea una nueva carpeta sharepoint.
|Parámetros|Descripción|ejemplo|
| --- | --- | --- |
|ID de la biblioteca||Id de la biblioteca...|
|ID Carpeta Contenedora||ID de la carpeta contenedora o 'root'|
|ID del Grupo/Sitio||ID del Grupo de M365|
|Nombre de la nueva carpeta||new_folder|
|Asignar a variable||Variable|
|session||session|
|Timeout opcional (segundos)|Timeout opcional para cada solicitud en segundos. Vacio usa los valores predeterminados.|segundos|
