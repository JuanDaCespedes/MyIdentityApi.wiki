# Configuración para registrar Usuario

## UnitOfWork And Repositories
1. **UnitOfWork (_Unidad de Trabajo_)**:
   * Es un patrón de diseño que se utiliza para gestionar transacciones en una aplicación.
   * Agrupa un conjunto de operaciones de base de datos en una sola transacción.
   * Permite realizar operaciones de inserción, actualización, eliminación y consulta en una o más entidades de base de datos de forma coherente.
   * Proporciona un contexto de trabajo para realizar operaciones relacionadas con la base de datos de manera eficiente y con un alto grado de control.
2. **Repositories (_Repositorios_)**:
   * Es un patrón de diseño que se utiliza para abstraer el acceso a datos subyacente de la lógica de negocio.
   * Proporciona una capa de abstracción entre la lógica de la aplicación y el almacenamiento de datos.
   * Define una interfaz común para acceder a los datos independientemente del origen de los mismos (base de datos, servicio web, archivo, etc.).
   * Permite centralizar la lógica de acceso a datos y facilita la mantenibilidad y extensibilidad del código.
### En la capa **Domain** 
* Vamos a crear la _Interfas_ **IUserRepository**:
```cs
public interface IUserRepository
{
    Task<IdentityResult> CreateAsync(User user, string password);
    Task<IdentityResult> AddToRoleAsync(User user, string role);
    Task<IdentityResult> AddClaimAsync(User user, Claim claim);
}
```
* Tambien se va a ajustar la entidad **User** agregando el parametro **userName** de tipo _string_ al constructor:
```cs
public class User : IdentityUser
{
    public string FirstName { get; private set; }

    public string LastName { get; private set; }
    
    public string CountryCodePhoneNumber { get; private set; }
    
    public User(string firstName, string lastName, string userName, string email, string phoneNumber, string countryCodePhoneNumber)
    {
        FirstName = firstName;
        LastName = lastName;
        UserName = userName;
        NormalizedUserName = UserName.ToUpper();
        Email = email;
        NormalizedEmail = email.ToUpper();
        PhoneNumber = phoneNumber;
        CountryCodePhoneNumber = countryCodePhoneNumber;
    }
}
```

### En la capa **Infrastructure** 
* Vamos a crear la carpeta **Repositories**, aqui creamos la clase **UserRepository**
```cs
public class UserRepository(UserManager<User> userManager) : IUserRepository
{
    private readonly UserManager<User> _userManager = userManager ?? throw new ArgumentNullException(nameof(userManager));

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
}
```
* Crearemos una carpeta **UnitOfWork** en esta vamos a agregar la interfas **IUnitOfWork** y la clase **UnitOfWork**:
```cs
public interface IUnitOfWork
{
    IUserRepository Users { get; }
    Task<bool> SaveChangesAsync();
    Task BeginTransactionAsync();
    Task CommitTransactionAsync();
    Task RollbackTransactionAsync();
}

public class UnitOfWork(MyIdentityApiDbContext context, IServiceProvider serviceProvider)
    : IUnitOfWork, IDisposable
{
    private readonly MyIdentityApiDbContext _context = context ?? throw new ArgumentNullException(nameof(context));
    private readonly IServiceProvider _serviceProvider = serviceProvider ?? throw new ArgumentNullException(nameof(serviceProvider));

    private IUserRepository _userRepository;

    public IUserRepository Users => _userRepository ??= _serviceProvider.GetRequiredService<IUserRepository>();

    public async Task<bool> SaveChangesAsync()
    {
        return await _context.SaveChangesAsync() > 0;
    }

    public async Task BeginTransactionAsync()
    {
        await _context.Database.BeginTransactionAsync();
    }

    public async Task CommitTransactionAsync()
    {
        try
        {
            await _context.Database.CommitTransactionAsync();
        }
        catch
        {
            await _context.Database.RollbackTransactionAsync();
            throw;
        }
    }

    public async Task RollbackTransactionAsync()
    {
        await _context.Database.RollbackTransactionAsync();
    }

    public void Dispose()
    {
        _context.Dispose();
    }
}
```
* En la clase **MyIdentityApiDbContext** vamos a agregar un HasData para cargar los Roles y poder crear los usuarios asociados a los roles:
```cs
public class MyIdentityApiDbContext(DbContextOptions<MyIdentityApiDbContext> options) : IdentityDbContext<User>(options)
{
    protected override void OnModelCreating(ModelBuilder builder)
    {
        base.OnModelCreating(builder);
        
        builder.Entity<IdentityRole>().HasData(
            new IdentityRole { Id = Guid.NewGuid().ToString(), Name = "Admin", NormalizedName = "ADMIN", ConcurrencyStamp = Guid.NewGuid().ToString()},
            new IdentityRole { Id = Guid.NewGuid().ToString(), Name = "Manager", NormalizedName = "MANAGER", ConcurrencyStamp = Guid.NewGuid().ToString()},
            new IdentityRole { Id = Guid.NewGuid().ToString(), Name = "User", NormalizedName = "USER", ConcurrencyStamp = Guid.NewGuid().ToString()}
        );
    }
}
```
## Configuraciones Generales
### Capa Api

* En la clase **ApplicationServiceExtensions** Vamos a agregar unos metodos:
   * **AddIdentityConfiguration**: este metodo lo vamos a usar para pasar la configuración de Identity agregando el parametro **IdentityRole**, con esto le quitamos boques de codigo al **Program.cs**
   * **AddRepositories**: en este metodo vamos a contener las _Interfases_ que se van a encargar de la persistencia de datos **Repositories** incluyendo **UnitOfWork**:
```cs
public static void AddIdentityConfiguration(this IServiceCollection services, IConfiguration configuration)
    {
        services.AddDbContext<MyIdentityApiDbContext>(options =>
            options.UseNpgsql(configuration.GetConnectionString("DefaultConnection")));
        
        services.AddIdentity<User, IdentityRole>()
            .AddEntityFrameworkStores<MyIdentityApiDbContext>()
            .AddDefaultTokenProviders();
    }

public static void AddRepositories(this IServiceCollection services)
    {
        // AddUnitOfWork
        services.AddScoped<IUnitOfWork, UnitOfWork>();
        
        services.AddScoped<IUserRepository, UserRepository>();
    }
```
### Configuración de Command
* En el command **CreateUserCommand** vamos a agregar un nuevo parametro de entrada **UserName** de tripo _string_, se ajustara el retorno de la Request con **IdentityResult** quedando así:
```cs
public class CreateUserCommand(
    string firstName,
    string lastName,
    string userName,
    string email,
    string password,
    string countryCodePhoneNumber,
    string phoneNumber)
    : IRequest<IdentityResult>
{
    public string FirstName { get; private set; } = firstName;

    public string LastName { get; private set; } = lastName;
    
    public string UserName { get; private set; } = userName;

    public string Email { get; private set; } = email;

    public string Password { get; private set; } = password;

    public string CountryCodePhoneNumber { get; private set; } = countryCodePhoneNumber;

    public string PhoneNumber { get; private set; } = phoneNumber;
}
```
* Se configura el _Handler_:
```cs
public class CreateUserCommandHandler(IUnitOfWork unitOfWork)
    : IRequestHandler<CreateUserCommand, IdentityResult>
{
    private readonly IUnitOfWork _unitOfWork = unitOfWork ?? throw new ArgumentNullException(nameof(unitOfWork));

    public async Task<IdentityResult> Handle(CreateUserCommand request, CancellationToken cancellationToken)
    {
        await _unitOfWork.BeginTransactionAsync();

        try
        {
            var user = new User(request.FirstName, request.LastName, request.UserName, request.Email, request.PhoneNumber,
                request.CountryCodePhoneNumber);
            var result = await _unitOfWork.Users.CreateAsync(user, request.Password);
            if (!result.Succeeded) 
            {
                await _unitOfWork.RollbackTransactionAsync();
                return result;
            }
        
            await _unitOfWork.Users.AddToRoleAsync(user, "Admin");
            await _unitOfWork.Users.AddClaimAsync(user, new Claim("role", "Admin"));
            await _unitOfWork.Users.AddClaimAsync(user, new Claim("permission", "user_edit"));

            await _unitOfWork.CommitTransactionAsync();
            return result;
        }
        catch (Exception e)
        {
            await _unitOfWork.RollbackTransactionAsync();
            throw new Exception( "An error occurred while creating a user.", e);
        }
    }
}
```
* Por ultimo ajustamos la clase **Program**, eliminamos la cofiguración de Indentity y la conexió a base de datos ya que se van a agregar los metodos:
```cs
builder.Services.AddIdentityConfiguration(builder.Configuration);
builder.Services.AddRepositories();
```

### Ejecución de migración
* Teniendo todo configurado vamos a ejecutar los comandos **dotnet ef migrations** y **dotnet ef database update** desde la carpeta raíz de la solución para crear los datos de los roles en base de datos:
```console
 dotnet ef migrations add AddRoles --project MyIdentityApi.Infrastructure --startup-project MyIdentityApi.Api
 dotnet ef database update --project MyIdentityApi.Infrastructure --startup-project MyIdentityApi.Api
```
* Si ejecuta con exito los comando se podra ver refrejado los registros en la tabla **AspNetRoles**:
![image](https://github.com/JuanDaCespedes/MyIdentityApi/assets/76915299/42715195-ccac-4da3-aae4-b36c46d080d3)
