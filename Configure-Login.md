# Configuración para login de usuarios

## Cónfiguración Finder CQRS
* En el contexto de **CQRS** (_Command Query Responsibility Segregation_), los **Finders** son componentes que se utilizan para realizar consultas de solo lectura en un modelo de datos, mientras que los "repositories" son responsables de manejar operaciones de escritura en el modelo de datos.

* Los finders son componentes que se utilizan para realizar consultas de solo lectura en una base de datos o cualquier otra fuente de datos.
* Proporcionan métodos para recuperar datos específicos o realizar consultas complejas sin modificar el estado de los datos.
* Los finders son parte del lado de consulta de la arquitectura CQRS y se utilizan para consultar información para su visualización o análisis.

### Configuración de dapper
* **Dapper** es conocido por su rendimiento excepcional. Utiliza consultas SQL simples y optimizadas para interactuar con la base de datos, lo que resulta en tiempos de ejecución más rápidos en comparación con otros **ORM** (_Object-Relational Mapping_) más complejos.
* en la capa Infrastructura vamos a ejeuctar los comandos para instalar **Dapper**, desde la carpeta raíz de proyecto:
```console
cd MyIdentityApi.Infrastructure
dotnet add package Dapper
cd ..
```

[Mas Información Dapper](https://www.learndapper.com/)

### Configuración de FinderBase
* En la capa Infrastructura creamos la carpeta **Finder** y en esta agregamos la clase abstracta **FinderBase**, esta clase nos servira para configuración general de conexión a base de datos, tambien agregamos unos metodos de **Dapper** como metodos protegidos para base de las ejecuciones de consultas:
```cs
public abstract class FinderBase(IDbConnection connection)
{
    protected readonly IDbConnection Connection = connection ?? throw new ArgumentNullException(nameof(connection));
    
    protected async Task<T> ExecuteFirstOrDefaultAsync<T>(string query, object? parameters = null)
    {
        return await Connection.QueryFirstOrDefaultAsync<T>(query, parameters);
    }
    
    protected async Task<T> ExecuteQuerySingleOrDefaultAsync<T>(string query, object? parameters = null)
    {
        return await Connection.QuerySingleOrDefaultAsync<T>(query, parameters);
    }
}
```
* Para configurar la conexión vas a la clase **ApplicationServiceExtensions** de la capa Api y agregamos:
```cs
public static void AddConfigurationDapper(this IServiceCollection services, IConfiguration configuration)
    {
        services.AddScoped<IDbConnection>(x =>
            new NpgsqlConnection(configuration.GetConnectionString("DefaultConnection")));
    }
```
* Agregamos el metodo en **Program**, tambien agregamos la autenticación y autorización:
```cs
builder.Services.AddConfigurationDapper(builder.Configuration);


//
app.UseAuthentication();
app.UseAuthorization();
```

## Estructura para el login

* En la capa Domain, en **MyIdentityApi.Domain/Aggregates/UserAggregate** se va a crear la _interfas_ **IUserFinder**, con un metodo FindByNameAsync para consultar un usuario existente que vamos a usar para el login:
```cs
public interface IUserFinder
{
    Task<User> FindByNameAsync(string userName);
}
```

### Configuración Repository y Finder para login
* En la _interfas_ **IUserRepository** vamos a agergar los metodos CheckPasswordAsync y SignInAsync para la validación de _contraseña_ y _login_ quedando así:
```cs
public interface IUserRepository
{
    Task<IdentityResult> CreateAsync(User user, string password);
    Task<IdentityResult> AddToRoleAsync(User user, string role);
    Task<IdentityResult> AddClaimAsync(User user, Claim claim);
    Task<bool> CheckPasswordAsync(User user, string password);
    Task SignInAsync(User user, bool isPersistent);
}
```
* En la capa Infrastructure vamos a implemetar los metodos de las interfases **IUserFinder** y **IUserRepository**
1. En la carpeta finder en la clase UserFinder heredamos la clase **FinderBase** e implementamos la interfas **IUserFinder**:
```cs
public class UserFinder(IDbConnection connection) : FinderBase(connection), IUserFinder
{
    
    public Task<User> FindByNameAsync(string userName)
    {
        const string query = """SELECT * FROM "AspNetUsers" WHERE UserName = @UserName""";
        return ExecuteFirstOrDefaultAsync<User>(query, new { UserName = userName });
    }
}
```
* Para poder ejecutar Dapper requerimos que las clases tengan un constructor vacio asi que agregamos el contructos a la entidad **User**:
```cs
public User(){}
```

2. En el **IUserRepository** vamos a inyectar la clase **SignInManager** e implementar los metodos agregados a la interfas, quedando de la siguiente manera:
```cs
public class UserRepository(UserManager<User> userManager, SignInManager<User> signInManager) : IUserRepository
{
    private readonly UserManager<User> _userManager = userManager ?? throw new ArgumentNullException(nameof(userManager));
    private readonly SignInManager<User> _signInManager = signInManager ?? throw new ArgumentNullException(nameof(signInManager));

    public async Task<IdentityResult> CreateAsync(User user, string password)
    {
        return await _userManager.CreateAsync(user, password);
    }

    public async Task<IdentityResult> AddToRoleAsync(User user, string role)
    {
        return await _userManager.AddToRoleAsync(user, role);
    }

    public async Task<IdentityResult> AddClaimAsync(User user, Claim claim)
    {
        return await _userManager.AddClaimAsync(user, claim);
    }
    
    public async Task<bool> CheckPasswordAsync(User user, string password)
    {
        return await _userManager.CheckPasswordAsync(user, password);
    }
    
    public async Task SignInAsync(User user, bool isPersistent)
    {
        await _signInManager.SignInAsync(user, isPersistent);
    }
}
```
* En la clase **ApplicationServiceExtensions** agregamos un metodo para contener a los **finder**:
```cs
    public static void AddFinder(this IServiceCollection services)
    {
        services.AddScoped<IUserFinder, UserFinder>();
    }
```
* Agregamos el metodo en **Program**:
```cs
builder.Services.AddFinder();
```

### Commad Login
* Ahora agregamos la clase **LoginUserCommand** en **MyIdentityApi.Api/Application/Commands/UserCommands**, en este vamos a inyectar la _unidad de trabajo_ y el _Finder de usuario_, tmabien vamos a ejecutar los metodos creados para el login:
```cs
public class LoginUserCommand(string userName, string password) : IRequest<IdentityResult>
{
    public string UserName { get; private set; } = userName;
    public string Password { get; private set; } = password;
}
```
* Agregamos el **Handler**
```cs
public class LoginUserCommandHandler(IUnitOfWork unitOfWork, IUserFinder userFinder) : IRequestHandler<LoginUserCommand, IdentityResult>
{
    private readonly IUserFinder _userFinder = userFinder ?? throw new ArgumentNullException(nameof(userFinder));
    private readonly IUnitOfWork _unitOfWork = unitOfWork ?? throw new ArgumentNullException(nameof(unitOfWork));

    public async Task<IdentityResult> Handle(LoginUserCommand request, CancellationToken cancellationToken)
    {
        var user = await _userFinder.FindByNameAsync(request.UserName);

        if (user == null) return IdentityResult.Failed(new IdentityError { Description = "Invalid login attempt" });
        var result = await _unitOfWork.Users.CheckPasswordAsync(user, request.Password);
        if (!result)
            return IdentityResult.Failed(new IdentityError { Description = "Invalid login attempt" });
        await _unitOfWork.Users.SignInAsync(user, isPersistent: result);
        return IdentityResult.Success;
    }
}
```
* Por Ultimo vamos a crear el enpoint en el **UserController**:
```cs
[HttpPost("login")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> LoginUser([FromBody] LoginUserCommand body)
    {
        try
        {
            return Ok(await _mediator.Send(body));
        }
        catch (Exception ex)
        {
            return StatusCode(500, "An error occurred while processing your request.");
        }
    }
```

* Ya con esto podemos probar la implemetación basica de login por medio de **swagger**
![image](https://github.com/JuanDaCespedes/MyIdentityApi/assets/76915299/f3bff63e-5403-4521-93bd-e90c751b45ca)

![image](https://github.com/JuanDaCespedes/MyIdentityApi/assets/76915299/dd42ffdc-1260-4c63-a56b-8656bb4286af)
