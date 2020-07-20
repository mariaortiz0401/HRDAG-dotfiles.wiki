# Instalación y configuración de WSL en Windows

Windows permite instalar desde su store un ambiente de terminar de Ubuntu, permitiendo así acceder a una terminar de Linux sin tener que salir de este sistema operativo. Así, podremos ejecutar comandos como ssh y git, configurar nuestro bashrc y nuestro vim como si estuvieramos trabajando dentro de Ubuntu. Más información sobre el Windows Subsystem for Linux (WSL) se puede encontrar en [este link](https://ubuntu.com/wsl)

A continuación, se explicará cómo instalarla y configurarla para que quede lista para su uso en un computador con Windows 10.

## Habilitar el WSL en Windows 10

Lo primero que se debe realizar para poder utilizar el WSL es habilitarlo en Windows 10. Para esto, se deben seguir los siguientes pasos:

1. Ir a inicio y escribir "Windows PowerShell". Aparecerá esta aplicación:

2. Dar click derecho para ejecutar como administrador.

3. Se abrirá la consola de Windows y en ella se debe copiar lo siguiente:
   `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux`

4. Ejecutar el comando anterior

5. Reiniciar el computador cuando termine

