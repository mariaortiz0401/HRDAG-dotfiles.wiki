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

## Configuración de Ubuntu 20.04 