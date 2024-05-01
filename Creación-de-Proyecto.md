# Creación de Proyecto

En el enfoque de Arquitectura Dirigida por Dominio (**DDD**) aplicado a .NET, se utilizan las capas API WebAPI, Domain Classlib e Infrastructure Classlib por las siguientes razones:

**1. Separación de responsabilidades:**
* **Capa API WebAPI**: Se encarga de exponer los puntos de entrada de la aplicación al mundo exterior, definiendo las rutas, métodos HTTP y los formatos de datos para la interacción con los clientes. No contiene lógica de negocio ni detalles de implementación.

* **Capa Domain Classlib**: Encapsula el modelo de dominio de la aplicación, definiendo las entidades, valores, agregados y reglas de negocio. Se centra en el "_qué_" del sistema, sin preocuparse por el "_cómo_".

* **Capa Infrastructure Classlib**: Implementa los detalles técnicos de acceso a datos, persistencia, mensajería y otras tecnologías subyacentes. Abstrae la complejidad de la infraestructura del dominio y la API.

Esta separación de responsabilidades promueve los siguientes beneficios:
* **Mayor claridad y modularidad**: El código está mejor organizado y dividido en capas con funciones específicas, facilitando su comprensión, mantenimiento y evolución.

* **Mayor flexibilidad y testabilidad**: Las capas son independientes entre sí, lo que permite cambios en una capa sin afectar significativamente a las demás. Además, facilita la realización de pruebas unitarias y de integración.

* **Reutilización de código**: La capa Domain Classlib puede ser reutilizada en otras aplicaciones o proyectos que compartan el mismo dominio.

**2. Alineación con los principios de DDD:**

* **Ubiquitity of Language**: Cada capa utiliza un lenguaje específico para su dominio. La _API_ utiliza términos relacionados con los recursos expuestos, el _dominio_ utiliza un lenguaje del negocio y la _infraestructura_ utiliza términos técnicos.

* **Bounded Contexts**: Cada capa representa un contexto delimitado, con sus propias responsabilidades y límites claros.

* **Layering**: Las capas se apilan una sobre otra, con la capa de dominio en el núcleo y las capas de API e infraestructura a su alrededor.

**3. Beneficios adicionales:**

* **Escalabilidad**: La arquitectura permite escalar la aplicación de forma independiente en cada capa, según las necesidades.
* **Mantenibilidad**: El código es más fácil de mantener y modificar debido a su modularidad y separación de responsabilidades.
* **Comprensibilidad**: La arquitectura favorece la comprensión del código por parte de diferentes equipos o desarrolladores con roles específicos.

## Creación de solución y proyectos:

### Crea la carpeta raíz del proyecto
```console
mkdir MyIdentityApi
cd MyIdentityApi
```

### Inicializa una nueva solución
```console
dotnet new sln -n MyIdentityApi
```

### Creación de los proyectos de la API:
* Web Api
* biblioteca de clases Domain
* biblioteca de clases Infrastructure
```console
dotnet new webapi -n MyIdentityApi.Api
dotnet new classlib -n MyIdentityApi.Domain
dotnet new classlib -n MyIdentityApi.Infrastructure
```

### Agrega todos los proyectos a la solución
```console
dotnet sln add MyIdentityApi.Api/MyIdentityApi.Api.csproj
dotnet sln add MyIdentityApi.Domain/MyIdentityApi.Domain.csproj
dotnet sln add MyIdentityApi.Infrastructure/MyIdentityApi.Infrastructure.csproj
```

### Validar proyectos en solución
```console
dotnet sln list
```

## Desde el directorio raíz de la solución
* Desde la directorio accedemos a los proyectos pra referenciar:

### La API necesita conocer la infraestructura y el dominio
```console
cd MyIdentityApi.Api
dotnet add reference ../MyIdentityApi.Domain/MyIdentityApi.Domain.csproj
dotnet add reference ../MyIdentityApi.Infrastructure/MyIdentityApi.Infrastructure.csproj
cd ..
```

### La infraestructura necesita conocer el dominio
```console
cd MyIdentityApi.Infrastructure
dotnet add reference ../MyIdentityApi.Domain/MyIdentityApi.Domain.csproj
cd ..
```