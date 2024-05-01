# ¡Bienvenido a la API MyIdentityApi!

## Tu portal para la autenticación segura y robusta en .NET 8 C#
![Seguridad](https://png.pngtree.com/png-vector/20231123/ourmid/pngtree-padlock-vector-png-image_10689287.png)

### Introducción

Esta wiki te guiará a través de la configuración de una API .NET 8 C# para un proyecto con arquitectura **DDD** (Diseño Dirigido por Dominio) y **CQRS** (Command Query Responsibility Segregation), utilizando **Entity Framework** e **Identity**. 

MyIdentityApi se centrará en el registro e inicio de sesión de usuarios, buscando crear un sistema de autenticación escalable, flexible y fácil de mantener.

### Requisitos previos

* Tener instalado SDK .NET 8: [Descargar SDK NET 8](https://dotnet.microsoft.com/es-es/download/dotnet/8.0)

* Verifique instalación en su sistema con los siguientes comandos:

```console 
dotnet --list-sdks
```

```console
dotnet --list-runtimes
```


* Tener instalado Visual Code: [Descargar Visual Code](https://code.visualstudio.com/download)

* Tener instalado Visual Studio: [Descargar Visual Studio](https://visualstudio.microsoft.com/es/downloads/?cid=learn-onpage-download-install-visual-studio-page-cta)



#### Pasos para la instalación de Entity Framework
* Abrir una consola de comandos y ejecutar:
```console
dotnet tool install --global dotnet-ef
```
* Para actualizar:
```console
dotnet tool update --global dotnet-ef
```