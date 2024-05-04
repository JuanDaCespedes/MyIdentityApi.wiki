# Registro de usarios y Claims

* Los **claims** son piezas de información que representan declaraciones sobre el usuario. En el contexto de la seguridad de la información y la autenticación, los claims contienen datos sobre la identidad del usuario, como su nombre, correo electrónico, roles, permisos, etc. Estas declaraciones son emitidas por una entidad de confianza, como un proveedor de identidad, y pueden ser utilizadas para tomar decisiones de autorización y autenticación dentro de una aplicación.
* En Identity de .NET, los claims son fundamentales para representar la identidad del usuario autenticado. Cuando un usuario se autentica en una aplicación, Identity asigna claims que representan los atributos del usuario, como su nombre, correo electrónico, roles, etc.

   * **Claims de rol**: Son claims que representan los roles que tiene asignados un usuario dentro de la aplicación. Por ejemplo, un usuario puede tener el claim de "administrador" si tiene permisos administrativos en la aplicación. Estos claims se utilizan para controlar el acceso a funciones específicas de la aplicación basadas en los roles del usuario.
   * **Claims de usuario**: Son claims que representan atributos específicos del usuario, como su nombre, correo electrónico, fecha de nacimiento, etc. Estos claims proporcionan información adicional sobre la identidad del usuario y se pueden utilizar para personalizar la experiencia del usuario o para tomar decisiones de autorización más granulares.

* En cuanto a cómo se usan, en una aplicación **.NET** con **Identity**, puedes acceder a los claims del usuario autenticado a través del objeto ClaimsPrincipal. Puedes verificar los claims de rol para determinar si un usuario tiene permiso para acceder a ciertas partes de la aplicación y utilizar los claims de usuario para personalizar la interfaz de usuario o realizar operaciones específicas basadas en los atributos del usuario.

## Claims User
* En la configuración del **UserRepository** al registrar usuario por defecto le asignamos un _rol_ y unos _claims_ de usuarios:
```cs
   await _unitOfWork.Users.AddToRoleAsync(user, "Admin");
   await _unitOfWork.Users.AddClaimAsync(user, new Claim("role", "Admin"));
   await _unitOfWork.Users.AddClaimAsync(user, new Claim("permission", "user_edit"));
```
* Estas ejecución van encapsuladas en una transacción de unidad de trabajo, este ejercicio es para entender que es un caso especifico de configuración de usuario y no de rol:
![image](https://github.com/JuanDaCespedes/MyIdentityApi/assets/76915299/b5ea5878-f5ad-4279-998a-ca3edd4dd628)


* Como se muestra en la imagen al realizar la petición en **swagger** el _endpoint_ nos registra el usaurio en base de datos con exito:
![image](https://github.com/JuanDaCespedes/MyIdentityApi/assets/76915299/835d92d2-409e-4e87-bb4c-7eff8a0b45ce)


* Tambien podemos notar que nos ha registrado los **claims** de usuario:
![image](https://github.com/JuanDaCespedes/MyIdentityApi/assets/76915299/bd4358ee-3613-4dbf-914f-6865cffd8ddc)
