# Instalación y configuración de WSL en Windows

Windows permite instalar desde su store un ambiente de terminar de Ubuntu, permitiendo así acceder a una terminar de Linux sin tener que salir de este sistema operativo. Así, podremos ejecutar comandos como ssh y git, configurar nuestro bashrc y nuestro vim como si estuvieramos trabajando dentro de Ubuntu. Más información sobre el Windows Subsystem for Linux (WSL) se puede encontrar en [este link](https://ubuntu.com/wsl)

A continuación, se explicará cómo instalarla y configurarla para que quede lista para su uso en un computador con Windows 10.

## Habilitar el WSL en Windows 10

Lo primero que se debe realizar para poder utilizar el WSL es habilitarlo en Windows 10. Para esto, se deben seguir los siguientes pasos:

1. Ir a inicio y escribir "Windows PowerShell". Aparecerá esta aplicación:

![](https://user-images.githubusercontent.com/8922367/87991093-075d6100-caab-11ea-98ce-fe9f070573fb.png)

2. Dar click derecho para ejecutar como administrador.

![](https://user-images.githubusercontent.com/8922367/87991125-193f0400-caab-11ea-9815-f205cb82b37f.png)

3. Se abrirá la consola de Windows y en ella se debe copiar lo siguiente:
   `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`

![](https://user-images.githubusercontent.com/8922367/87991127-1a703100-caab-11ea-8d83-9c845b3acb2a.png)

4. Ejecutar el comando anterior

![](https://user-images.githubusercontent.com/8922367/87991131-1d6b2180-caab-11ea-96fc-2785ec4200ff.png)

5. Reiniciar el computador cuando termine


## Descargar Ubuntu 20.04 

1. Ir a inicio y buscar Microsoft Store

![](https://user-images.githubusercontent.com/8922367/87991430-cf0a5280-caab-11ea-9ebc-b80bf5a47892.png)

2. Buscar "Ubuntu" en la barra superior y seleccionar la versión 20.02

![](https://user-images.githubusercontent.com/8922367/87991431-cf0a5280-caab-11ea-9770-5dc14cb9a51d.png)

3. Descargar la aplicación

![](https://user-images.githubusercontent.com/8922367/87991559-0f69d080-caac-11ea-8ccc-ac3a452db976.png)

4. Iniciar la aplicación

![](https://user-images.githubusercontent.com/8922367/87991946-bfd7d480-caac-11ea-9d3c-56cd1bae297c.png)


## Configuración de Ubuntu 20.04 

1. La primera vez que se inicia la consola, se realizará una instalación. Se debe esperar a que termine:

![](https://user-images.githubusercontent.com/8922367/87991948-c1090180-caac-11ea-95dc-faf6c4950785.png)

2. Una vez se termine la instalación, se solicitará un nombre de usuario para el usuario administrador. Suele ser una palabra corta, normalmente relacionada con el nombre de quien usará la consola:

![](https://user-images.githubusercontent.com/8922367/87992763-8acc8180-caae-11ea-84bd-ec24ae3afdf2.png)

3. Luego solicitará una contraseña. Esta contraseña corresponde al usuario creado anteriormente, y se necesitará para instalar cosas como usuario administrador, por eso es importante no olvidarla y siempre tenerla muy presente.

![](https://user-images.githubusercontent.com/8922367/87992764-8b651800-caae-11ea-8cb2-19a65a919ff5.png)

4. Una vez termine la configuración del usuario, la consola se verá así:

![](https://user-images.githubusercontent.com/8922367/87992765-8b651800-caae-11ea-98ab-f7096d4d8f65.png)

## Configuración de .profile

Se recomienda realizar una configuración extra sobre el archivo .profile ya que, cuando se cierra la consola y se vuelve a abrir, puede no procesarse correctamente el archivo bashrc y, por ende, pueden no ejecutarse bien las configuraciones que allí tengamos alojadas. Una forma de cargar estas configuraciones es ejecutar el comando `source ~/.bashrc` cada vez que se inicie la consola pero, si se añade esta linea al archivo .profile, ubicado en $HOME, se guardará esta configuración de forma permanente. 

1. Abrir el archivo .profile, ubicado en $HOME

![](https://user-images.githubusercontent.com/8922367/87993292-c1ef6280-caaf-11ea-9ed8-0f465f31b33c.png)

2. Añadir la linea `source ~/.bashrc`

![](https://user-images.githubusercontent.com/8922367/87993299-c3208f80-caaf-11ea-91ce-495f2fd0cba1.png)

3. Guardar con `:wq`

## Actualización de paquetes

Para no tener ningún problema en el futuro en la instalación de nuevos paquetes, se recomienda ejecutar el comando `sudo apt-get update`. Cuando se utiliza el comando sudo, se solicitará la clave de usuario que se proporcionó en el paso 3 de la Configuración de Ubuntu.

![](https://user-images.githubusercontent.com/8922367/87994079-b866fa00-cab1-11ea-872e-b37d604bd9ed.png)

Ejecutar también el comando sudo apt-get upgrade; dar tecla 'y' cuando se pregunte si se desea continuar

![](https://user-images.githubusercontent.com/8922367/87994268-20b5db80-cab2-11ea-9810-2f23882709e0.png)

Esperar a que termine la descarga, cerrar la consola y volverla a abrir para que su uso esté totalmente disponible.

_Nota: Esta es una opción para poder trabajar con bash sin salir de Windows pero no es la única. _
_Existen otras consolas que proporcionan estas funcionalidades, como por ejemplo [cygwin](https://www.cygwin.com/)_

_Cualquier sugerencia es siempre bienvenida 👍💯_  




