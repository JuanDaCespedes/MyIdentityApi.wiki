## Desde la carpeta raíz de la solución

### Navega al directorio del proyecto de infraestructura
```console
cd MyIdentityApi.Infrastructure
```

### Instala Entity Framework Core y el proveedor de PostgreSQL
```console
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
```

### Instala los paquetes necesarios para Identity en el proyecto de infraestructura
```console
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.AspNetCore.Identity
dotnet add package Microsoft.AspNetCore.Identity.UI
dotnet add package Microsoft.EntityFrameworkCore.Tools
```

### Instala los paquetes necesarios para Identity en el proyecto de Domain
```console
cd ../MyIdentityApi.Domain
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore
```

### Instala los paquetes necesarios para Identity en el proyecto de Api
```console
cd ../MyIdentityApi.Api
dotnet add package Microsoft.EntityFrameworkCore.Design
```

## Configuración de EntityFramework - Identity .
* Ahora usando **Visual Studio**, **Visual Code**, **Rider**, etc:

### Crear una clase User dentro del proyecto de Domain /Aggregates/UserAggregate.
* Esta clase hereda de IdentityUser en la cual vamos a agregar unos campos y un constructor:

```cs 
public class User : IdentityUser
{
    public string FirstName { get; private set; } = null!;

    public string LastName { get; private set; } = null!;
    
    public string CountryCodePhoneNumber { get; private set; } = null!;
    
    public User(string firstName, string lastName, string email, string phoneNumber, string countryCodePhoneNumber)
    {
        FirstName = firstName;
        LastName = lastName;
        UserName = $"{firstName} {lastName}";
        NormalizedUserName = UserName.ToUpper();
        Email = email;
        NormalizedEmail = email.ToUpper();
        PhoneNumber = phoneNumber;
        CountryCodePhoneNumber = countryCodePhoneNumber;
    }
}
```

### Crear una clase MyIdentityApiDbContext dentro del proyecto de infraestructura.
```cs 
public class MyIdentityApiDbContext : IdentityDbContext<User>
{
    public MyIdentityApiDbContext(DbContextOptions<MyIdentityApiDbContext> options) : base(options)
    {
    }
    
    protected override void OnModelCreating(ModelBuilder builder)
    {
        base.OnModelCreating(builder);
    }
}
```

### En la clase Program dentro del proyecto de Api.

* Se agrega los using:
```cs 
using Microsoft.EntityFrameworkCore;
using MyIdentityApi.Domain.Aggregates.UserAggregate;
using MyIdentityApi.Infrastructure;
```

* Configuración de entityFramework:
```cs 
// Asegúrate de que la cadena de conexión está correcta y accesible
builder.Services.AddDbContext<MyIdentityApiDbContext>(options =>
    options.UseNpgsql(builder.Configuration.GetConnectionString("DefaultConnection")));
```

* Configuración de Identity:
```cs 
// Configura Identity para usar tu clase User extendida
builder.Services.AddDefaultIdentity<User>(options => options.SignIn.RequireConfirmedAccount = true)
    .AddEntityFrameworkStores<MyIdentityApiDbContext>();
```

### Configuración general de Api en Program:
* En **.net 8 webapi** program tiene por configuración maps para endpoints de minimal api, asi que se debe configurar la exposición de los controller:
1. Se agrega el servicio para leer los _Controllers_:
```cs 
builder.Services.AddControllers();
```

2. Se ajusta el mapeo de los _Controllers_:
```cs 
app.MapControllers();
```

## Entity Migration And Update

* En estos pasos estamos siguiendo el concepto de **Code First**. Por medio del **ORM** (Object Relational Mapping o Mapeo Objeto-Relacional) **Entity Framework** e **Indentity** se va a migrar la estructura de la base de datos hacia el motor de base de datos **Postgresql** en este caso.

### Ajustar conexión a base de datos
* En el archivo **appsettings.json** configuarar la conection string hacia la base de datos postgres (_ajustar las respectiva conexión_):
```json
"ConnectionStrings": {
    "DefaultConnection": "Host=myhost; Database=mydatabase; Username=myuser; Password=mypassword; port=port"
  },
```

### Navega a la carpeta raíz de la solución
* Ejecuta el comando **dotnet ef migrations** para crear la miragración:
```console
dotnet ef migrations add InitialCreate --project MyIdentityApi.Infrastructure --startup-project MyIdentityApi.Api
```

* Para crear las entidades en la base de datos se ejecuta el comando **dotnet ef database update**:
```console
dotnet ef database update --project MyIdentityApi.Infrastructure --startup-project MyIdentityApi.Api
```

* Una vez se ejecute estos comando con exito la base de datos tendra sus respectivas tablas de **identity**
* En la tabla _AspNetUsers_ se reflejara los campos que agregamos desde la clase **User**:


![327636265-2195a3be-e688-4786-a207-0ce7777e0680](https://github.com/JuanDaCespedes/MyIdentityApi/assets/76915299/13a14465-6b1d-4c6a-9fc6-a25866449a69)
