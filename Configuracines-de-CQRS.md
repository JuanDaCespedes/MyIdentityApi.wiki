# Configuracines de **CQRS**

* MediatR es una biblioteca .NET que facilita la implementación del patrón Mediator. En el contexto de arquitecturas basadas en **CQRS** (Command Query Responsibility Segregation) MediatR ofrece varios beneficios:
1. **Desacoplamiento**: MediatR promueve un desacoplamiento sólido entre componentes.
2. **Centralización de la lógica de manejo**: Al usar MediatR, la lógica para manejar comandos y consultas se centraliza en clases de manejo separadas.
3. **Reutilización de código**: MediatR fomenta la reutilización del código al permitir que múltiples controladores envíen solicitudes a los mismos manejadores.
4. **Escalabilidad**: Al separar la lógica de manejo de solicitudes de los controladores, MediatR facilita la escalabilidad de la aplicación.

[Mas información Microsoft](https://learn.microsoft.com/es-es/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/cqrs-microservice-reads)

## Configuración de Mediator
### Intalación de la libreria MediatR en la capa **Api**

```console
cd MyIdentityApi.Api/
dotnet add package MediatR
dotnet add package MediatR.Extensions.Microsoft.DependencyInjection
```
* En la capa **Api** se crea una carpeta Infrastructure en esta se agrega la clase ApplicationServiceExtensions de tipo static y en el metodo AddMediator se configura el servicio de **MediatR**:
```cs
public static class ApplicationServiceExtensions
{
    public static void AddMediator(this IServiceCollection services)
    {
        services.AddMediatR(cfg =>
        {
            cfg.RegisterServicesFromAssemblyContaining<Program>();
            cfg.Lifetime = ServiceLifetime.Scoped;
        });
    }
}
```
* En la clase Program llamamos el metodo para inicar el servicio:
```cs
using MyIdentityApi.Api.Infrastructure;

// Add services to the container.
builder.Services.AddMediator();
```

* En la misma capa **Api** creamos 2 carpetas **Controllers** _y_ **Application** en **Controllers** se va a manejar el un _Controller Base_ y los controladores necesarios para los casos de uso, en **Application** se va a manejar con _Commands CommandHandler_ y los _Queries QueryHandler_, los _comandos_ y las _consultas_ se manejan de manera separada para mejorar la simplicidad y el rendimiento de la aplicación:
 1. **Commands (Comandos)**:
    * Representan intenciones de cambiar el estado de la aplicación.
    * Los CommandHandlers (Manejadores de Comandos) son responsables de ejecutar la lógica de los comandos y actualizar el estado de la aplicación en consecuencia.
    * Simplifican el modelo mental del desarrollador al enfocarse únicamente en la modificación de datos.
 2. **Queries (Consultas)**:
    * Representan solicitudes de información o lecturas de datos.
    * Los QueryHandlers (Manejadores de Consultas) son responsables de recuperar datos del almacenamiento y retornarlos como respuesta.
    * Permiten una optimización del rendimiento al separar las operaciones de lectura de las de escritura.

### Creación de los UserCommand
* En **MyIdentityApi.Api/Application/Commands/UserCommands** camos a crear la clase **CreateUserCommand**
```cs
public class CreateUserCommand(
    string firstName,
    string lastName,
    string email,
    string password,
    string countryCodePhoneNumber,
    string phoneNumber)
    : IRequest
{
    public string FirstName { get; private set; } = firstName;

    public string LastName { get; private set; } = lastName;

    public string Email { get; private set; } = email;

    public string Password { get; private set; } = password;

    public string CountryCodePhoneNumber { get; private set; } = countryCodePhoneNumber;

    public string PhoneNumber { get; private set; } = phoneNumber;
}
```
* Tambien vamos a agregar su manejador, la clase **CreateUserCommandHandler**
```cs
public class CreateUserCommandHandler : IRequestHandler<CreateUserCommand>
{
    public async Task Handle(CreateUserCommand request, CancellationToken cancellationToken)
    {
        Console.WriteLine(request.FirstName);
        Console.WriteLine(request.LastName);
        Console.WriteLine(request.Email);
        Console.WriteLine(request.Password);
        Console.WriteLine(request.CountryCodePhoneNumber);
        Console.WriteLine(request.PhoneNumber);
    }
}
```
* Con esto completamos el comando y el manejado de comando que por medio de **IRequest** y **IRequestHandler** MediaR hace su magia de comunicación y asi le quitamos responsabilidades directas al controlador.

### Creación de controladores:
* Creamos una clase **MyIdentityApiController** esta clase nos va a ayudar a las configuraciones generales de los controller:
```cs
[ApiController]
[Route("api/[controller]")]
public class MyIdentityApiController : ControllerBase
{
    
}
```
* Ahora creamos el controlador para las funciones de usuario:
```cs
public class UserController(IMediator mediator) : MyIdentityApiController
{
    private readonly IMediator _mediator = mediator ?? throw new ArgumentNullException(nameof(mediator));
    
    [HttpPost("create-user")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status400BadRequest)]
    public async Task<IActionResult> CreateUser([FromBody] CreateUserCommand body)
    {
        try
        {
            await _mediator.Send(body);
            return Ok();
        }
        catch (Exception ex)
        {
            return StatusCode(500, "An error occurred while processing your request.");
        }
    }
}
```
* Al controlador de le inyecta la interfas **IMediator** para darle la comunicación con los comandos y manejadores de comandos. Tambien se le agrego el metodo CreateUser en donde se va a ejecutar el _Mediator_ para posrteriormente conectarlo con la funcionalidad **CRUD**.


* A partir de este momento se puede ejecutar la app y usar **suagger** para probar el la exposición del _endpoint_ **create-user**:
![image](https://github.com/JuanDaCespedes/MyIdentityApi/assets/76915299/983293d2-fcdc-4d65-b280-4cc03aef0c64)


* La respues que se espera es un 200:
![image](https://github.com/JuanDaCespedes/MyIdentityApi/assets/76915299/c4ceeae7-47cc-42eb-a019-5db266f74e47)



* En la consola de ejecución se puede comprobar que se imprimieron los datos:
![image](https://github.com/JuanDaCespedes/MyIdentityApi/assets/76915299/4d2e7990-29ec-40ff-bfaa-fc817abe6bf5)
